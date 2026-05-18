# 東京觀光行程 OR 專案說明

本資料夾（`data/OR_data/`）存放 **OR 模型使用的靜態參考資料**。  
求解程式在專案根目錄的 `or_model/`，由 `optimize_trip()` 讀取本資料夾的 CSV 後計算行程順序。

```
期末專案/
├── data/OR_data/          ← 本 README、靜態 CSV
├── or_model/              ← 成本矩陣 + TSP 求解
├── schemas/trip_request.json   ← UI → OR 請求格式（JSON Schema）
├── run_or_demo.py         ← 本地 demo
└── output_or_demo.json    ← demo 輸出範例（執行後產生）
```

---

## 1. 系統架構與分工

```
使用者（UI）
    │  POST JSON（景點、預算、偏好）
    ▼
OR 模組（or_model/）          ← 本專案：算「最佳順序 + 捷運段」
    │  JSON 結果（順序、每段時間/票價/路線）
    ▼
AI 說明層（另一位同學）        ← 只解釋，不應重新發明路線
    │  自然語言說明
    ▼
使用者
```

| 層級 | 責任 | 不負責 |
|------|------|--------|
| UI | 選景點、輸入時間/預算/偏好 | 不算最短路徑 |
| OR | 在約束下排順序、算捷運 leg | 不產生自然語言 |
| AI | 依 OR 輸出解釋原因 | 不修改 `ordered_attraction_ids` |

---

## 2. 本資料夾檔案一覽

| 檔案 | 筆數（約） | 用途 |
|------|------------|------|
| `attractions.csv` | 801 | 景點候選主表（ID、座標、類別、評分等） |
| `attraction_station_access.csv` | 801 | 景點 ↔ 最近捷運站：步行時間、壓力分數 |
| `station_info.csv` | 186 | 車站主表（Tokyo Metro 為主） |
| `station_pair_routes.csv` | 84,390 | **任意兩站**最短路：時間、轉乘次數、路徑 |
| `station_pair_fares.csv` | 84,390 | 站對站票價（日圓） |
| `station_graph_edges.csv` | 798 | 鄰接圖（相鄰站 + 轉乘邊），進階用途 |
| `station_crowd_by_time.csv` | 5,082 | 車站 × 時段擁擠 proxy（非實際人流） |
| `train_frequency_by_time.csv` | 28,421 | 車站 × 時段等車時間、班次 |
| `weather_daily.csv` | 731 | 每日天氣（雨量、炎熱等） |
| `data_quality_report.md` | — | 欄位來源、NA、proxy 說明 |

### 2.1 景點與壓力分數

- `attractions.csv` 來自 ~800 筆 POI 候選清單；**每次求解只使用使用者選的子集**。
- `access_walk_time_min = distance_to_station_m / 60`（步行 1 m/s，60 m = 1 分鐘）。
- `pressure_score` 來自 `tourism_pressure_index`，為**相對人潮壓力 proxy**，不是實際人數。

### 2.2 路網與時間

- `station_pair_routes.csv`：291 站完整 OD 矩陣；欄位 `in_train_time_min`、`transfer_time_min`、`transfer_count`、`route_path`。
- 同站（例如 `G16 → G16`）在 routes 表內**沒有列**；OR 程式內視為「零捷運、僅步行」。
- 站間時間為**靜態**；時段差異透過 `train_frequency`（等車）與 `station_crowd`（擁擠）補強，而非逐時改寫站間行車時間。

### 2.3 資料限制（建模時須知道）

| 項目 | 說明 |
|------|------|
| 擁擠 | 僅部分車站有 `station_crowd`；缺值在程式中當 0 |
| 天氣 | 僅**日**層級，無逐時天氣 |
| 景點接駁 | 每景點只連**最近一站**（hub-and-spoke） |
| 異常 OD | 少數列 `in_train_time_min=0` 且 `fare=0`；程式會視為不可行弧 |

---

## 3. 如何執行 OR 模型（本地）

### 3.1 環境

```bash
cd 期末專案
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt   # numpy, pandas
```

### 3.2 Demo

```bash
python run_or_demo.py
```

會呼叫 `or_model.optimize_trip()`，並將結果寫入 `output_or_demo.json`。

### 3.3 程式內呼叫

```python
from or_model import optimize_trip

request = {
    "trip_date": "2024-06-15",
    "day_type": "holiday",
    "start_time": "09:00",
    "end_time": "18:00",
    "start_station_id": "G16",
    "end_station_id": "G16",
    "attractions": [
        {"attraction_id": "P0001", "stay_minutes": 90},
        {"attraction_id": "P0003", "stay_minutes": 60},
    ],
    "budget_yen": 2500,
    "preferences": {
        "time_weight": 0.5,
        "fare_weight": 0.2,
        "crowd_weight": 0.3,
        "avoid_rain": True,
        "max_transfers": 3,
        "include_wait_time": True,
    },
}

result = optimize_trip(request)
print(result["ordered_attraction_names"])
```

### 3.4 程式碼位置

| 步驟 | 檔案 | 函數 |
|------|------|------|
| 載入 CSV | `or_model/data_loader.py` | `ORDataStore.load()` |
| 建成本矩陣 | `or_model/cost_matrix.py` | `build_problem()`, `_leg_between()` |
| **求解** | `or_model/tsp_solver.py` | `solve_tsp()` |
| 組裝輸出 | `or_model/optimizer.py` | `optimize_trip()` |

**未使用 Gurobi / CPLEX。** 目前為自寫 TSP 求解（見第 4 節）。

---

## 4. 求解邏輯（具體）

### 4.1 問題類型

**開放式 TSP（Open TSP）**：從起點站出發 → 造訪使用者選定的所有景點各一次 → 抵達終點站。  
不從 801 個景點中再「選子集」（除非日後實作 `allow_skip_attractions`）。

節點定義：

```
節點 0      = __start__（start_station_id）
節點 1..n-2 = 使用者景點 P0001, P0003, ...
節點 n-1    = __end__（end_station_id）
```

### 4.2 弧成本（景點 i → 景點 j）

對每一對節點計算一段 **leg**，包含：

```
步行（出發側 + 抵達側，下雨時 × rain_mult）
+ 捷運 in_train_time_min + transfer_time_min
+ [可選] 等車 avg_wait_time_min（train_frequency_by_time）
+ [可選] 擁擠 crowd_score（station_crowd_by_time）
+ 下雨額外懲罰（avoid_rain）
+ 戶外景點懲罰（prefer_indoor_on_rain，例如 park / zoo）
```

**目標函數（加權，用於 TSP 比較弧好壞）：**

```
objective = w_time × (步行+捷運+等車+戶外懲罰)
          + w_fare × fare_yen
          + w_crowd × crowd_score × 60
          + rain_penalty
```

預設權重：`time_weight=0.5`, `fare_weight=0.2`, `crowd_weight=0.3`（可由 request 覆寫）。

求解後另算 **實際** `travel_time_min`、`total_fare_yen`，並與時間窗、預算比對（見 4.4）。

### 4.3 TSP 求解器

| 景點數（中間節點） | 方法 |
|--------------------|------|
| ≤ 8 | **精確解**：`itertools.permutations` 窮舉 |
| > 8 | **啟發式**：最近鄰 + 2-opt |

實作：`or_model/tsp_solver.py` → `solve_tsp()`。

### 4.4 約束處理

| 約束 | 類型 | 實作 |
|------|------|------|
| 時間窗 `start_time`–`end_time` | **硬檢查（求解後）** | 總移動 + 停留 ≤ 預算分鐘；違反則 `binding` 含 `"time"` |
| 預算 `budget_yen` | **硬檢查（求解後）** | 總票價 ≤ 預算；違反則 `binding` 含 `"budget"` |
| `max_transfers` | **軟性** | 每超過 1 次轉乘，`metro_time` **+12 分鐘**（啟發常數，非官方資料） |
| 不可行弧 | **硬** | 無 route、零時間零票價等 → 該弧不建立，可能 `status: infeasible` |

> **關於 +12 分鐘**：目前為實作時設定的懲罰係數，避免 `max_transfers=3` 時大量 OD 直接 infeasible。報告中應註明為假設，或改為 `preferences.extra_transfer_penalty_min` 可調參數。

### 4.5 下雨偏好（`avoid_rain`）

1. 以 `trip_date` 查 `weather_daily.csv`。
2. 依 `rain_severity`、`rain_mm` 放大步行時間（`rain_mult`）。
3. 若 `prefer_indoor_on_rain` 且為戶外類別（park、zoo 等），抵達該景點時加固定戶外懲罰（目前 15 分鐘）。

此為**軟性偏好**，不是「絕對不戶外」。

---

## 5. 與前端串接

### 5.1 請求格式

契約定義：`schemas/trip_request.json`（JSON Schema + `examples`）。

**必填欄位摘要：**

- `trip_date`, `day_type`（`weekday` | `holiday`）
- `start_time`, `end_time`（`HH:MM`）
- `start_station_id`, `end_station_id`（須出現在 `station_pair_routes` 的 291 站內）
- `attractions[]`：`attraction_id`（`P0001` 格式）、`stay_minutes`
- `budget_yen`
- `preferences`：`time_weight`, `fare_weight`, `crowd_weight` 等

### 5.2 建議 API（後端實作時）

```
POST /api/v1/itinerary/optimize
Content-Type: application/json
Body: trip_request（同上）

200 OK
Body: trip_response（見下方）
```

目前 **尚未** 包 FastAPI；UI 可暫時：

1. 將表單組成 JSON；
2. 呼叫本機 Python `optimize_trip`；或
3. 由後端包一層 HTTP。

### 5.3 回應格式（OR → UI / AI）

`optimize_trip()` 回傳 Python `dict`，主要欄位：

```json
{
  "request_id": "demo-001",
  "status": "optimal",
  "solver": "exact",
  "ordered_attraction_ids": ["P0003", "P0008", "P0001"],
  "ordered_attraction_names": ["...", "...", "..."],
  "legs": [
    {
      "from": "__start__",
      "to": "P0003",
      "from_station_id": "G16",
      "to_station_id": "Z01",
      "walk_time_min": 1.08,
      "metro_time_min": 55.9,
      "wait_time_min": 2.14,
      "transfer_count": 4,
      "fare_yen": 296,
      "route_path": "G16→G15→...→Z01",
      "total_leg_time_min": 62.15
    }
  ],
  "totals": {
    "travel_time_min": 244.54,
    "stay_time_min": 210,
    "total_time_min": 454.54,
    "total_fare_yen": 770,
    "objective_cost": 319.8
  },
  "constraints": {
    "time_budget_min": 540,
    "budget_yen": 2500,
    "binding": [],
    "feasible": true
  },
  "meta": {
    "day_type": "holiday",
    "time_slot_used": "09:00",
    "trip_date": "2024-06-15"
  }
}
```

| `status` | 意義 |
|----------|------|
| `optimal` | 已求解且時間/預算皆可行 |
| `optimal_with_violation` | 有順序但超過時間或預算 |
| `infeasible` | 無法建立必要弧（例如兩景點間無路） |

正式版可另增 `schemas/trip_response.json` 與 request 對齊。

### 5.4 UI 實作檢查清單

- [ ] `attraction_id` 必須存在於 `attractions.csv`
- [ ] `start_station_id` / `end_station_id` 建議從 `station_info` 或 routes 涵蓋站點挑選
- [ ] `day_type` 與實際假日邏輯一致（週末是否算 `holiday` 需團隊統一）
- [ ] 權重建議加總為 1（非強制）
- [ ] 收到結果後以 `ordered_attraction_ids` 順序顯示地圖/時間軸

### 5.5 AI 層串接建議

傳給 LLM 的內容建議包含：

- 使用者原始 `preferences`（例如 `avoid_rain: true`）
- OR 輸出的 `ordered_attraction_names`、`legs`、`totals`、`constraints.binding`

Prompt 應明確要求：**解釋既有順序，不要自行改寫景點順序**，除非 `status` 為 `infeasible` 並建議使用者調整輸入。

---

## 6. 常見問題

**Q: 為什麼不用 Gurobi？**  
A: 目前問題建模為 TSP + 預先算好的成本矩陣，小規模用窮舉即可。若課程要求 MILP，可另寫 `x[i,j]` 二元變數 formulation 接 Gurobi，輸入輸出介面可沿用本 README 的 request/response。

**Q: 為什麼 `station_info` 186 站，routes 卻 291 站？**  
A: routes 涵蓋較大路網；景點 `nearest_station_id` 可能在兩者皆有。以 **routes 表** 為準檢查站碼是否可路由。

**Q: 時段會動態更新嗎？**  
A: 目前用 `start_time` 對應單一 `time_slot`（例如 09:00 → slot `09:00`）查等車/擁擠，**不會**隨行程推進逐段更新 slot。進階版可做時間軸模擬。

**Q: `data_quality_report.md` 提到 `station_edges_by_time.csv`？**  
A: 本資料夾目前**沒有**該檔；站間時間以 `station_pair_routes.csv` 為準。

---

## 7. 後續可改進項目

- [ ] `schemas/trip_response.json` 正式化
- [ ] FastAPI `/optimize` endpoint
- [ ] `max_transfers` 改可調軟懲罰或切換硬限制
- [ ] `allow_skip_attractions`：超時時可省略非必訪景點
- [ ] 依行程推進動態更新 `time_slot`
- [ ] 選點 + 路徑（Orienteering）而非僅排順序
- [ ] 接 Gurobi / OR-Tools 作為可選求解後端

---

## 8. 相關文件

- 欄位中文說明：`數據說明/data_explain.txt`
- 資料品質：`data/OR_data/data_quality_report.md`
- 請求 Schema：`schemas/trip_request.json`

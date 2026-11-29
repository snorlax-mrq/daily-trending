# Notion 資料模型

> 目標：**Notion 是上游，不是輸出目的地。**
> 現況（2026-11-02）是反向：`notion_push.py` 每天 `archive 舊列 → 建新列`，
> 而專案裡沒有任何一支程式讀 Notion，所以「改在 Notion 的內容」隔天就被蓋掉。
> 這份文件定義改法與資料模型。

## 一、為什麼要拆表：實測的重複程度

14 天快照（10/20–11/02）逐項統計：

| 榜單 | item 實例 | 不重複項目 | 重複倍率 | 固定欄位占位元組 |
|---|---|---|---|---|
| HF | 140 | 28 | **5.0×** | 88% |
| GH | 71 | 36 | 2.0× | 45% |
| AA | 50 | 10 | **5.0×** | 64% |
| 合計 | **261** | **74** | 3.5× | **73%** |

- 261 個實例裡只有 74 個不同的東西 → 每天在重寫同一批描述
  （`deepseek-ai/DeepSeek-V4.1-Flash-1017` 連續 14 天，授權／參數／語言被抄了 14 份）
- 快照總 157 KB 中，另有 15.3 KB（10%）是**衍生字串**：
  `kicker`（= tag／lang 的鏡像）、`note`（下載‧讚‧日期的格式化結果）、
  `paramsText`、`paramsBreakdown`、`detail`、`paramsActiveText`
- 這些衍生值**根本不該入庫**，需要時由原始欄位算出來

### 誠實的界線

拆表省的是**屬性**，不是**列數**。「某天第幾名」是不可壓縮的時間序列：
45 筆/日 × 365 = 16,425 列/年，這點不會因為拆表而變少。
拆表的真正收益：

1. 一份描述只存在一處（改 license 是改 1 列，不是 14 列）
2. 實體表可排序／篩選（「授權 Apache-2.0 且參數 < 10B 的模型」）
3. 匯出不必去重，資料一致性由結構保證
4. 觀測列變瘦（6 個數字 vs 25 個欄位）

## 二、四層結構

```
資料層（新）     實體 ×3 ──relation──▶ 每日名次 ×1
                     ▲                      │
編輯層（既有）  日報 ×3（導讀／註記／今日異動，人工可改）
                     │                      │
                     └──── export ──────────┘
                              ▼
                     data/snapshots/*.json + data/headlines/*.json
                              ▼
                     build.ts → dist/ → gh-pages
```

- **資料層**：機器寫，人讀。一列一實體／一列一觀測。
- **編輯層**：既有的「HuggingFace／GitHub／Artificial Analysis 每日整理」三個 DB。
  人寫導讀、補註記。**改成 in-place upsert，人工寫的區塊不被覆蓋。**
- **快照 JSON**：變成 export 的產物（同時保留本地 fallback）。
- 網站照舊由 `build.ts` 產生。

## 三、Schema

### 3.1 實體：HF 模型（`HF 模型`）

| 屬性 | 型別 | 來源 | 變動頻率 |
|---|---|---|---|
| 名稱 | title | `id`（`deepseek-ai/DeepSeek-V4.1-Flash-1017`） | 永不 |
| 網址 | url | `url` | 極少 |
| 分類 | select | `stats.tag` | 少 |
| Pipeline | select | `stats.pipeline` | 少 |
| Library | select | `stats.library` | 少 |
| 授權 | select | `stats.license` | 少 |
| 語言 | rich_text | `stats.langs` join `, ` | 少 |
| 參數 | number | `stats.params` | 罕 |
| 參數來源 | select | `stats.paramsSrc`（safetensors／name） | 少 |
| 生效參數 | number | `stats.paramsActive` | 少 |
| 精度 | select | `stats.quant` | 少 |
| 基底模型 | rich_text | `stats.baseModel` | 少 |
| 發布日 | date | `stats.createdAt` | 永不 |
| 最後更新 | date | `stats.lastModified` | 每天 |
| 最新熱度 | number | 當日 `metric`（刻意反正規化，供瀏覽） | 每天 |
| 最新下載 / 讚 | number | 當日 `stats` | 每天 |
| 首次收錄 | date | 首次觀測日 | 一次 |
| 最近在榜 | date | 最後觀測日 | 每天 |
| 觀測 | relation → 每日名次 | — | 每天 |
| 在榜天數 / 最高名次 / 連續在榜 | rollup／公式 | 由 relation 算 | 自動 |

### 3.2 實體：GitHub 專案（`GitHub 專案`）

`名稱`(title, `owner/repo`)、`網址`、`語言`(select)、`描述`(rich_text, 160 字)、
`總 stars`、`forks`、`最新今日 stars`、`首次收錄`、`最近在榜`、`觀測`(relation)、rollup 三件。

> `描述` 是**真實來源資料**（repo description），不是衍生字串，要存。

### 3.3 實體：AA 模型（`AA 模型`）

`名稱`(title, slug)、`網址`、`開發商`(select)、`II 分數`、`輸入價`、`輸出價`、
`tok/s`、`每次任務成本`、`開放權重`(checkbox)、`首次收錄`、`最近在榜`、`觀測`(relation)、rollup 三件。

### 3.4 觀測：每日名次（`每日名次`，共用一張）

| 屬性 | 型別 | 說明 |
|---|---|---|
| 標題 | title | `2026-11-02 · deepseek-ai/DeepSeek-V4.1-Flash-1017`（僅供顯示） |
| 日期 | date | 快照日 |
| 榜單 | select | HF／GitHub／AA |
| 名次 | number | 1–25 |
| 指標 | number | 該榜原始指標（HF 熱度／GH stars/day／AA II） |
| 漲跌 | number | + 上升 / − 下降 / 0 持平 |
| 狀態 | select | 新進／上升／下降／持平 |
| 下載 / 讚 | number | 僅 HF 有意義（觀測當日值） |
| 今日 stars | number | 僅 GH |
| 累計 stars | number | 僅 GH（觀測當日值） |
| HF 模型 / GitHub 專案 / AA 模型 | relation ×3 | 只有一個有值 |

**為什麼共用一張而不是三張**：跨榜查詢是常見需求（「今天有哪些新面孔」），
Notion 的 view 可以免費拆出「HF 榜」「GitHub 榜」「AA 榜」三個視圖，
不需要三份 schema。空著的 relation 屬性沒有成本。

## 四、寫入規則（`src/notion-items.ts`）

1. **自然鍵**：HF `id`、GH `owner/repo`、AA `slug`
2. **本地快取** `data/notion_entities.json`：`{ hf: {id: page_id}, gh: {...}, aa: {...} }`
   - 命中 → 直接用 `page_id` 建觀測，**0 次查詢**
   - 未命中 → query 一次（filter：`名稱` equals id）→ 有就補進快取，沒有就建實體
3. **實體只在變動時 PATCH**：本地存 `data/notion_entity_state.json`（id → hash），
   比對穩定欄位；未變則跳過。每日值（熱度／下載／stars）不參與 hash。
4. **觀測列 upsert**：同 `(日期, 榜單, 項目)` 已存在就 PATCH，避免同日重跑產生重複。
   內容以 hash 記在快取（`data/notion_obs.json`：key → `{page, hash}`），**沒變就跳過 PATCH**
   ——否則每日全量跑會把整表重寫一遍（2026-11-29 時 1,194 列 ≈ 7 分鐘，而且每天 +36 列），
   這正是每日 cron 撞 10 分鐘 worker 上限、依序丟失 relay／AA 新列／build deploy 的根因。
5. **節流**：3 req/s（每次寫入間隔 0.35s），429 依 `Retry-After` 退避。

每日請求量估算：觀測 45 + 新實體 9 + 實體更新 45 + 日報 3 ≈ **102 req/日 ≈ 40 秒**。

### 容量（實測）

| | 現在 | 年增 |
|---|---|---|
| 三榜日報 blocks（含表格列） | **543** | — |
| 拆分後 blocks | 543 +（74 實體） | 實體 3.4k + 觀測 16.4k |
| 每日新增 blocks | 47（表格列） | → 54（觀測 45 + 新實體 9） |

Notion Free（多成員）有 1,000 lifetime blocks 上限，但 personal access token 與
單人 Free 不受限；本 workspace 目前 543 blocks 仍在運作，暫無風險。
若日後逼近上限，觀測列可加保留策略（例如只留 12 個月，舊資料留在 git 的 JSON）。

## 五、匯出（`src/notion-export.ts`）

兩段，順序固定：

1. **實體 + 觀測 → `data/snapshots/<date>.json`**（還原成現行 Snapshot 格式）
   - 衍生字串由 `src/format.ts` 重算（從 `fetch-*.ts` 抽出來，兩邊共用）
   - 還原後與本地既有 JSON 逐欄 diff，**必須完全相同**才算回填成功
2. **日報的編輯區 → `data/headlines/<date>.json`**
   - 只取人工寫的段落（導讀／人工註記），不動自動區塊

### 錯誤處理

```
collect → push items → export → build → subset → deploy
                       │
                       └ 失敗 → 沿用本地 JSON，cron 回報警告（不擋建站）
```

## 六、日報 in-place upsert（改 `scripts/notion_push.py`）

現況：`find_row_by_date` → `archive` 全部 → `POST` 新頁。

改成：

1. 找到當日列 → **保留 page_id**
2. `PATCH /pages/{id}` 更新屬性（名稱／摘要／冠軍模型…）
3. 內文分區重建：
   - `heading_2 == "導讀（編輯）"` 之後到下一個 `heading_2` 之前的段落 → **人工區，不動**
   - 其餘（榜單表格、註記、今日異動、footer）→ `DELETE` 後重插
4. 若 `導讀（編輯）` 不存在（新的一天）→ 依現行格式建立

> 表格欄數建立後不可改（Notion 限制）：要加欄位時只能刪表重建，
> 重建時同樣只動 generated 區塊。

## 七、回填步驟

| # | 動作 | 產出 | 時間 |
|---|---|---|---|
| 1 | 建 4 個 DB（3 實體 + 1 觀測），寫入 schema | DB id 進 `data/notion_*.json` | 20 分 |
| 2 | `src/format.ts` 抽 formatter；`src/notion-items.ts` 寫入器 | — | 2 小時 |
| 3 | **回填 74 實體 + 261 觀測** | Notion 可見 261 列 | ~90 秒 + 開發 |
| 4 | `src/notion-export.ts` 匯出 → 與本地 JSON diff | diff 必須為空 | 1.5 小時 |
| 5 | `notion_push.py` 改 in-place upsert | 導讀不再被覆蓋 | 1 小時 |
| 6 | 接 cron、更新 README 每日步驟 | — | 30 分 |

### 歷史欄位的誠實原則

10/20–10/28 的 HF 快照沒有 `license`／`langs`／`quant`／`baseModel`（10/29 才加）。
回填時**照原樣留空**，不推測、不回填——與 `backfill-hf-params.ts` 只補
「會隨時間失效的數字」的原則一致。實體表新建時以「首次觀測日」為準。

## 八、實作現況（2026-11-02 完成）

| 指令 | 做什麼 | 狀態 |
|---|---|---|
| `src/notion-db.ts` | 建 4 個 DB、補屬性、加 rollup | ✅ 已建（id 在 `data/notion_items_db.json`） |
| `src/notion-items.ts` | 實體 upsert ＋ 觀測 upsert（3 req/s、429 退避、快取） | ✅ 28／36／10 實體、261 觀測 |
| `src/notion-relay.ts` | notes／events／generatedAt／長版導讀 → 日報「榜單中繼」 | ✅ 24 列 |
| `src/notion-export.ts` | Notion → 快照 JSON，並逐欄 diff | ✅ **14／14 天完全一致** |
| `src/notion-dedupe.ts` | 清重複觀測列 | ✅ |
| `scripts/notion_push.py --in-place` | 就地更新日報列，保留人工導讀 | ✅ 已驗證（人工段落存活） |

### 實測數字

- 14 天快照：261 個 item → **74 個實體**（HF 28／GH 36／AA 10）
- Notion 寫入：實體 74 ＋ 觀測 261 ＋ 日報 24；全量重跑一次約 3 分鐘（3 req/s）
- 每日增量：觀測 45 ＋ 實體變動 ≈ 50 次寫入 ≈ 20 秒

### 三個實作上的坑（已解）

1. **表格欄數不可改**：`table_width` 建立後不能透過 API 變更，所以日報的生成區塊一律
   「刪掉重建」，只有 `導讀（編輯）` 底下的段落不動。
2. **rich_text 只有 2000 字**：「榜單中繼」的 JSON 約 1.2–1.6 KB，仍可能超過，
   所以 `props_from_payload` 改成自動分塊（最多 100 塊＝200KB）。
3. **行內 HTML 會被 Notion 洗掉**：日報頁的 `boards` 段落拿不回 `<span class="em">`，
   所以 `boards[]` 以「榜單中繼」的 JSON 為準；頁面段落是給人讀的鏡像。

### 歷史缺口（誠實記錄）

10/20–10/28 的快照從未記錄 `downloads`／`likes`／`downloadsAllTime`／`lastModified`，
這些是**逐日觀測值，無法回溯**，因此在 Notion 裡也是 null，匯出後同樣是 null。
`createdAt`／`library`／`license`／`langs`／`quant`／`baseModel` 屬於不隨時間改變的規格，
已用 HF detail API 補齊（22 個模型全部查得到，0 筆留空）。

## 九、視圖（`src/notion-views.ts`）

Notion 的視圖是「免費」的：同一張表可以掛多個視圖，各自有不同的篩選、排序、顯示欄位。
所以「每日名次」不必為了三個榜拆成三張表，靠視圖就能拆。

| 表 | 視圖 | 型別 | 條件 | 筆數（2026-11-02 實測） |
|---|---|---|---|---|
| HF 模型 | 參數 100B 以上 | table | 參數 ≥ 1e11，依參數遞減 | 4 |
| HF 模型 | 授權一覽 | board | 依「授權」分欄，filter bar 有授權 pill | 28 |
| HF 模型 | 常客（在榜 ≥ 7 天） | table | rollup 在榜天數 ≥ 7 | 7 |
| GitHub 專案 | 依語言 | board | 依「語言」分欄 | 36 |
| GitHub 專案 | 在榜最久 | table | 在榜天數 ↓，最高名次 ↑ | 36 |
| AA 模型 | 開放權重 | table | checkbox = true | **0**（AA 前十目前沒有開放權重模型） |
| AA 模型 | 依開發商 | board | 依「開發商」分欄 | 10 |
| 每日名次 | HF 榜 | table | 榜單 = HF，日期 ↓ 名次 ↑ | 140 |
| 每日名次 | GitHub 榜 | table | 榜單 = GitHub | 71 |
| 每日名次 | AA 榜 | table | 榜單 = AA | 50 |
| 每日名次 | 新面孔 | table | 狀態 = 新進 | 80 |
| 每日名次 | HF 單日熱度排行 | table | 榜單 = HF，指標 ↓，日期 pill | 140 |
| 每日名次 | GitHub 單日 stars 排行 | table | 榜單 = GitHub，指標 ↓ | 71 |
| 每日名次 | AA 單日 II 排行 | table | 榜單 = AA，指標 ↓ | 50 |
| 每日名次 | 每日收錄筆數 | chart | 折線：日期 × count | 261 |

三個榜的筆數（140 + 71 + 50 = 261）與「每日名次」總列數一致，這就是資料完整性的即時檢查。

### 兩個實作細節

1. **視圖 API 需要 `Notion-Version: 2026-03-11`**（data source 概念），
   與 `notion-items`／`notion-export` 用的 `2022-06-28` 並存，各支程式自己帶版本號。
   DB id 要先 `GET /databases/{id}` 取 `data_sources[0].id`。
2. **`group_by` 與圖表軸要吃「屬性 id」不是名稱**，而且 data source 回的 id 是 URL-encoded
   （`授權`＝`s__q`、`日期`＝`Fsz%3E` → decode 成 `Fsz>`）。腳本會自動查表換掉，
   寫視圖定義時照樣用中文名稱就好。
3. **rollup 的篩選要用 `rollup` 鍵**，不是 `number`：
   `{"property":"在榜天數","rollup":{"number":{"greater_than_or_equal_to":7}}}`。

### 驗證方式

`bun run src/notion-views.ts --verify` 會對每個視圖 `POST /views/{id}/queries`（回 `total_count`），
把實際筆數抓回來跟預期比對。這比「看起來對」可靠：
授權一覽 28 筆＝HF 全部模型、依語言 36 筆＝GitHub 全部專案，都跟本機計算的 4／7 一致。

## 十、健檢（`src/notion-health.ts`，每週 cron）

每日 cron 只看「今天」順不順；安靜壞掉的情況（例如某天只用舊快取、某個榜悄悄少寫）要另外查。
這支腳本一次驗七件事：

| # | 檢查 | 失敗代表 |
|---|---|---|
| 1 | 每日名次列數 = 本機 items 總數 | 漏寫或重複寫 |
| 2 | 沒有「榜單×日期×名次」重複 | 中斷或併發造成的重複列 |
| 3 | 最近 N 天每天的觀測筆數對得上 | 某天只寫了一半 |
| 4 | 最近 N 天的日報都有「榜單中繼」 | relay 沒跑 |
| 5 | 每個視圖的 `total_count` 等於預期 | 視圖壞掉／篩選條件被改 |
| 6 | 匯出回歸 0 處不同 | Notion 與本機資料漂移 |
| 7 | `notion_obs.json` 快取覆蓋所有 item | 快取沒跟上，下次會查很慢 |

退出碼 1 代表有問題，cron 會把報告貼出來。`--quiet` 在全部通過時只印一行。

實測：正常時 7 項全過（約 25 秒，含 11 個視圖查詢與一次匯出比對）；
故意把預期值 +1 時正確列出「每日名次 261 列 ≠ 本機 261 筆」並以 1 退出。

## 十一、未決

- 觀測列的保留策略（目前決定永久保留；blocks 撞牆再談 12 個月歸檔）
- 是否要把 `events`（今日異動）也結構化成獨立 DB（目前存在日報的 JSON 屬性）
- AA 的價格欄位是否算「實體屬性」（會變）→ 目前放觀測列，實體只留「最新值」的 rollup

# 設定一覽

最後核對：2026-11-24（來源審視，見第八節變更紀錄）

這份文件記錄**現在實際生效的參數值、它在哪個檔案、以及為什麼是這個值**，
用來在調整或優化前先確認現況。三份文件的分工：

| 文件 | 回答的問題 |
|---|---|
| `README.md` | 這個系統是什麼、怎麼跑、設計上為什麼這樣做 |
| **`SETTINGS.md`（本檔）** | **現在的設定值是多少、要改去哪裡改** |
| `HANDOVER.md` | 還有什麼沒做完、待決定、已知限制 |

**之後要調整或優化，把這一份（`ai-daily-digest/SETTINGS.md`）給我就夠了。**
每個參數的現值、所在檔案、以及改動的副作用都在這裡；需要設計背景或待辦事項時，
我會自己去翻上表那兩份。

改動參數時請一併更新本檔的對應列與最下方的變更紀錄。

---

## 一、排程與執行環境

| 項目 | 值 | 位置 |
|---|---|---|
| **主要觸發** | **Cloudflare Worker `ai-digest-trigger`**：UTC **23:40 / 00:35**（台北 **07:40** 主要、**08:35** 備援），呼叫 `workflow_dispatch` 並帶 `trigger=cloudflare` | `trigger-worker/`（`wrangler.toml` 的 `crons`） |
| 觸發權杖 | Fine-grained PAT `ai-digest-trigger`，只授權本 repo、Actions: Read and write，**2027-11-25 到期**，存在 Cloudflare secret `GITHUB_TOKEN` | 更新方式見 HANDOVER 第十一節 |
| GitHub 排程（備援） | `cron` 三次：UTC 18:07 / 19:37 / 21:07＋ `guard` job 擋掉重複。2026-11 延遲已達 +10 小時，只當備援 | `.github/workflows/daily.yml` |
| 手動觸發 | 有（`workflow_dispatch`） | 同上 |
| 執行環境 | `ubuntu-latest` | 同上 |
| 逾時 | `timeout-minutes: 75` | 同上 |
| 併發 | group `daily-digest`，`cancel-in-progress: false` | 同上 |
| 權限 | `contents: write`（要把 `docs/` 與 `state/` 推回 repo）、`issues: write`（來源連續失敗通知） | 同上 |
| 來源失敗通知 | 某來源**剛好**連續失敗 3 天時開一張 issue（GitHub 寄信）；持續壞掉不重複開 | `collect.update_source_health()` ＋ workflow「來源連續失敗通知」 |
| 認證 | GitHub Secret `CLAUDE_CODE_OAUTH_TOKEN` | repo Settings → Secrets |
| 執行報告 | `out/` 上傳為 artifact，保留 14 天（失敗時也上傳） | 同上 |
| 看門狗 | `cron` 三次：UTC 01:17 / 03:17 / 05:17（名目台北 09:17 / 11:17 / 13:17，**實際延遲 5～7 小時，真正跑在台北 14:30～20:16**；2026-12 延遲已到 12～17 小時，會落到隔天凌晨，**09:00 前一律不動作**） | `.github/workflows/watchdog.yml` |

**為什麼避開整點**：整點是全球最熱門的 cron 時間，GitHub 排程佇列會延遲更久；
且 Anthropic 端同樣是尖峰（實測 UTC 00:00 觸發時策展呼叫收到 529 Overloaded）。

**為什麼排三次而不是一次**（2026-10-06 定案）：GitHub 的排程佇列延遲既大又不穩定
（實測 +2.3～+7.2 小時），單一時段設在哪裡都賭不贏。改成多撒幾次、誰先跑到誰出稿，
其餘由 `guard` job 在幾秒內跳過，所以正常情況每天仍只有一次完整執行。
前兩個時段在延遲 2.3～4.7 小時的範圍內都會落在台北 08:30 之前，第三個是最後的保險。
代價是日報通常會在台北 05:00～07:00 發布，比以前早；當天 05:00 之後的新聞等隔天
（不會漏，時間窗是 48 小時）。完整權衡與實測數字見 HANDOVER 第八節。

**`guard` job 在做什麼**：查 main 上有沒有 `docs/<台北日期>.html`，有就讓 `build`
整個跳過。**只擋排程，手動觸發一律照跑。** 沒有它的話，同一天跑第二次會因為
`seen.json` 已記下第一批而去撿名次 31-60，把第一批整個覆寫掉——2026-10-06 真的發生過。

**為什麼要有看門狗**：GitHub 的 `schedule` 是 best-effort，尖峰時會**靜默跳過**——那次執行
根本沒有被建立，所以也不會有失敗通知信。2026-08-26 23:23 UTC 那一次就這樣消失了，
連續八天的自動更新斷在那裡，直到隔天早上人工發現才補跑。

看門狗每天早上檢查 `docs/<台北日期>.html` 在不在 `main` 上，然後：

| 現況 | 動作 |
|---|---|
| 檔案已存在 | 安靜退場 |
| `daily.yml` 還在跑 | 不動作，交給下一個時段 |
| 今天還沒補觸發過 | 觸發 `daily.yml` 重跑 |
| 今天補觸發過了、仍然沒有檔案 | 開 issue + 讓自己失敗（兩條獨立的通知管道） |

判斷依據是**現況**而不是「這是第幾個時段」，所以三個時段裡任何一個被 GitHub 跳過，
剩下的都會自己接上正確的動作。排三次而不是一次，就是為了讓看門狗自己也有備援。
補跑是安全的：`collect.py` 的時間窗 48 小時、`state/seen.json` 會擋掉已發布過的項目，
既不會漏新聞也不會重複刊登。

**看門狗擋不住的情況**：三個時段全部被 GitHub 跳過。機率很低但不是零，而且沒有辦法
在 GitHub 內部解決——要真正保證，得有一個 GitHub 以外的東西來戳它。目前判斷不值得。

---

## 二、管線五步與參數

工作流程實際執行的指令，依序：

```
python preflight.py                       # 檢查 CLI 與認證
python collect.py --hours 48 --top 50 --max-papers 3   # 收集、去重、評分、選候選
python extract.py                         # 補抓原文全文
python translate.py --target 35           # 策展、翻譯、事實核對（呼叫模型）
python render.py                          # 產生網頁
```

### 2-1 收集　`collect.py`

| 參數 | 現值 | 預設 | 說明 |
|---|---|---|---|
| `--hours` | 48 | 48 | 時間窗。大於執行間隔 24 小時，某天失敗也不會漏新聞；重複由 `state/seen.json` 擋 |
| `--top` | **50** | 30 | 候選數。**刻意大於策展目標 30**，策展才有得裁 |
| `--min-score` | **1.6** | 1.6 | 一般新聞的分數下限。官方公告與論文豁免 |
| `--max-pinned` | 12 | 12 | 官方公告最多佔幾則 |
| `--max-papers` | **3** | 3 | 論文區最多幾則（獨立區，不與新聞競爭）。2026-11-24 由 5 降為 3 |
| `--min-game` | 6 | 6 | 遊戲類（`cat: game`）在候選名單的保障則數，見 3-2 第 4 點 |
| `--max-per-source` | 3 | 3 | 單一來源在名單裡最多幾席 |
| `--workers` | 8 | 8 | 抓取併發數 |
| `--no-health` | — | — | 不更新 `state/source-health.json`。**本機測試一律加**，否則本機結果會污染 CI 的連續失敗計數 |

模組常數（`collect.py`）：

| 常數 | 值 | 說明 |
|---|---|---|
| `PER_SOURCE_CAP` | 12 | 每個來源進入池子的則數上限 |
| `PAPER_SOURCE_CAP` | 8 | 論文來源的上限（arXiv 單日數百篇會淹沒整池） |
| `SIMILARITY_THRESHOLD` | 0.78 | 標題相似度達此值視為同一則新聞 |
| `MIN_SUBSTANCE` | 80 | 摘要少於此字數才進「無內容」判定 |
| `SOCIAL_HN_DISCOUNT` | **0.5** | 社群貼文的 HN 熱度加成乘數 |
| `MIN_SCORE` | **1.6** | 分數下限的預設值 |
| `MIN_GAME` | 6 | `--min-game` 的預設值 |
| `MIN_SECURITY` | 7 | `--min-security` 的預設值：資訊安全類（`cat: security`）的候選保障則數 |
| `GAME_FLOOR` | 1.2 | 遊戲保障席次也要高於這個分數，擋掉 AI 只是順帶一提的項目 |
| `FAIL_ALERT_DAYS` | 3 | 來源連續失敗幾天開 issue |

`sources.yaml` 每個來源可選填的欄位（2026-11-24 新增，給版本發布類 feed 用）：
`max_items`（取代 `PER_SOURCE_CAP`）、`title_prefix`（標題只是版號時補產品名）、
`skip_title`（正規式，符合就略過，例如 Codex 的 alpha 版）。

其他旗標：`--no-hn`、`--ignore-seen`、`--no-scrape`（皆為除錯用）。

### 2-2 補抓原文　`extract.py`

| 項目 | 值 | 說明 |
|---|---|---|
| `MAX_CHARS` | 6000 | 超過對摘要沒幫助，只是燒 token |
| `MIN_GAIN` | 200 | 抓到的內文至少要比 feed 摘要多這麼多字才值得換掉 |
| `--workers` | 6 | |
| 論文 | **預設不抓正文**，要加 `--include-papers` | |

### 2-3 策展與翻譯　`translate.py`

| 項目 | 值 | 說明 |
|---|---|---|
| `--target` | **35** | 策展後保留幾則（上限，可以更少）。2026-11-25 由 30 增 |
| `GROUP_CAPS` | `{"資訊安全": 5}` | 各組每日上限，**程式強制**（策展第一次實測選了 10 則資安） |
| `BATCH_SIZE` | 5 | 翻譯與事實核對的分批大小 |
| `TRANSLATE_WORKERS` | 3 | 翻譯與事實核對同時跑幾批（2026-11-25 起平行） |
| `INPUT_CHARS` | 4000 | 送進翻譯的單則字數上限 |
| 策展模型 | `claude-opus-5-6`，effort `high` | `llm.MODEL_CURATE`、`EFFORT_CURATE`。Opus 5.5／5.6 預設 effort 是 medium，要明確設 |
| 翻譯模型 | `claude-sonnet-5-6` | `llm.MODEL_TRANSLATE`。單則失敗時改用 `MODEL_TRANSLATE_FALLBACK`（`claude-sonnet-5-5`）再試 |
| 事實核對模型 | `claude-opus-5-6`，effort `high` | `llm.MODEL_FACTCHECK`。逐則比對譯文與原文（數字／名稱／日期／語氣／無中生有）；問題必須附上逐字對得上的引文才採信，修正版要再過 `verify()`。確認有錯卻修不好的事實類錯誤會捨棄整則 |
| 分組 | 模型與產品發布／產業與資本／研究與論文／遊戲與娛樂／**資訊安全**／政策與法規／工程與工具／其他 | `GROUPS`（頁面順序在 `render.GROUP_ORDER`，資訊安全排在遊戲之後） |
| 標記種類 | 譯／摘／僅標題 | `KINDS` |

策展編輯只做三件事：合併跨語言重複、剔除、分組排序。
**它只能刪不能加**，而且提示詞明文禁止用自身既有知識判斷**重要性**——
排序依據只能是輸入提供的訊號（HN 分數、報導家數、來源類型、標題資訊量）。
判斷舊聞與主題相關性時則相反，該用就用（第 2.5、2.7 點有明文豁免）。

剔除規則共五條，後三條是程式判不了、只能靠模型的：

| 規則 | 剔除什麼 | 由來 |
|---|---|---|
| 2 | 純引言、連結轉貼、與 AI 無關、重複的週報彙整 | 原有 |
| 2.5 | 舊聞（HN 舊文重貼的最後一道） | 2026-09-16，見 Hacker News 段 |
| 2.6 | 抓不到內文、標題又看不懂的「僅標題」項目 | 2026-09-30 |
| 2.7 | AI 只是背景的社會新聞 | 2026-09-30 |
| 2.8 | 純股市行情（股價、大盤、市場情緒、目標價、富豪榜）一天最多留 1 則；AI 公司本身的併購／IPO／募資／財報不受限 | 2026-11-24，使用者要求股市財經減量 |
| 2.9 | Claude Code／Codex 版本說明：有新功能、計價、安全修補、預設模型更換才留 | 2026-11-24，新增版本發布來源 |

**2.6 的由來**：`extract.py` 抓不到內文時，HN 項目會空著一路走到最後。
9 月 876 則裡有 46 則（5.3%）是僅標題，**全部來自 Hacker News**。
多數是通訊社標題、本身就是完整資訊，該留；問題只在標題是雙關語或口號的那一小類
（2026-09-26 第 30 則「Too AI; Didn't Read」，HN 105 分，讀者看不出那是什麼）。
配套是把候選行的「（無摘要）」改成「⚠ 抓不到內文。這則登出去，讀者看到的整則
就只有上面那行標題」——原本那句太輕描淡寫，模型不知道代表什麼後果。
規則裡明文寫「**這一條壓過 HN 分數**」，否則 105 分會讓模型不敢剔除。

**2.7 的由來**：AI 關鍵字過濾只看標題有沒有出現 AI，當形容詞用的社會新聞也會混進來
（2026-09-27 第 12 則「灣區 AI 派對屋爆出性騷擾與性侵指控」）。
**程式判不了這種差別**：那則的 `ai_strength` 是 2，而必須保留的
「五角大廈稱過度依賴 AI 導致誤擊」也是 2，兩者在程式眼中完全相同。
判準寫成「**把 AI 拿掉，這則還成立嗎**」，並附正反例界定邊界——
Anthropic 遞交 IPO、控告 OpenAI 違法協議這類必須留。

實測（2026-09-30，用 `claude-opus-5` 實跑）：兩條規則的目標案例全部剔除，
四個邊界案例（五角大廈誤擊、Anthropic IPO、反壟斷訴訟、一般日文新聞）全部保留。
改動只讓 prompt 長約 200 token，日常成本不變。

使用者偏好寫在 `CURATE_SYSTEM` 裡：**遊戲與娛樂產業的 AI 應用**（目標每天 5 則以上，
博弈產業的 AI 應用與監理也歸這組）、各大 AI 公司的最新消息、當下熱門議題，
以及 Claude Code／Codex 等寫程式工具的更新、AI 代理相關的資安事件（2026-11-24 補）。

### 2-4 產生網頁　`render.py`

| 項目 | 值 | 說明 |
|---|---|---|
| `SEEN_DAYS` | 21 | 已發布清單保留三週 |
| `DAYS_SHOWN` | 7 | 「近 7 日」列出幾天 |
| 時區 | UTC+8 | `TPE` |
| 版面寬度 | 1280px | `CSS` |
| 卡片排列 | 兩欄 grid，視窗 <900px 收成一欄 | 同上 |
| 旗標 | `--replay`（重畫最後一次發布，不花錢）、`--no-index`（只寫存檔頁，回補用） | |
| 收藏 | 見 2-5 | |

每次執行的最後會呼叫 `refresh_shell()`，把所有既有存檔頁的「外殼」重刷成最新版：
「近 7 日」導覽的日期清單，以及收藏腳本。只做字串替換，不重畫內容、不花錢。

### 2-5 收藏（全站唯一的 JavaScript）

| 項目 | 值 |
|---|---|
| 儲存位置 | 瀏覽器 localStorage，key `ai-digest-favs` |
| 資料格式 | `{原文網址: {t 標題, s 來源, d 日期, g 分類, ts 收藏時間}}` |
| 識別碼 | **原文網址**，不是內部的 id |
| 收藏頁 | `docs/favorites.html`，內容全部由 JS 從 localStorage 畫出來 |
| 進入點 | 每頁導覽列的「收藏 N」連結（`a.fav-link`，筆數由腳本填） |
| 收藏按鈕 | 每張卡片標題右上角的 ☆／★ |
| 匯出／匯入 | 收藏頁上的按鈕，JSON 檔 |
| 舊頁支援 | `refresh_shell()` 每次 render 把腳本注入所有既有存檔頁 |
| 程式位置 | `render.FAV_CSS`、`render._FAV_JS`、`render.fav_js()`、`render.render_favorites()` |

**這是全站唯一用到 JavaScript 的地方。** 其餘功能（含分類篩選器）都刻意用純錨點，
關掉 JS 一樣能用。收藏做不到不用 JS，所以採漸進增強：關掉 JS 頁面完全照舊可讀，
只是不會出現收藏按鈕，既有內容一個字都不依賴腳本。一樣不引任何外部資源。

**識別碼為什麼用網址**：卡片標記裡本來就有原文連結，不必為了收藏改每張卡片的 HTML，
舊存檔頁也能靠注入腳本直接支援。同一篇文章跨兩天出現也只會是一筆收藏。

**資料只存在瀏覽器裡**，不會上傳、不經過本站伺服器，所以：換裝置、換瀏覽器、
清除網站資料都會消失，唯一的退路是「匯出 JSON」。每筆約 200 bytes，
localStorage 上限約 5MB，等於幾千則都放得下。


---

## 三、選稿規則

### 3-1 評分公式（`collect.score()`）

```
分數 = 有效來源權重 + 跨來源加成 + HN 熱度加成 + 新鮮度 − 推估時間罰分
```

| 項 | 算法 | 範圍 |
|---|---|---|
| 有效來源權重 | 綜合型來源（`ai_filter: true` 且權重 >1）：`1 + (權重−1) × min(1, AI強度/4)`；其餘直接用來源權重 | 0.7 ~ 2.2 |
| 跨來源加成 | `0.8 × (報導家數 − 1)` | 0 起 |
| HN 熱度加成 | `min(1.6, √(HN分數/400))`，**社群貼文再乘 0.5** | 0 ~ 1.6 |
| 新鮮度 | `max(0, 1 − 年齡小時/時間窗) × 0.5` | 0 ~ 0.5 |
| 推估時間罰分 | feed 無時間欄位、改用抓取時間者 −0.3 | −0.3 或 0 |

HN 加成用平方根壓縮，避免單一爆紅文章分數失控：50 分 → 0.35、200 分 → 0.71、800 分 → 1.41。

綜合型來源的加權必須落在「AI × 該領域」的交集，否則遊戲媒體的一般遊戲新聞
會靠 ×2 加權壓過真正的 AI 新聞。

### 3-2 名額分配（`collect.select()`）

依序處理：

1. **論文**獨立成區，取分數最高的 `--max-papers`（5）則。**不與新聞競爭、豁免分數下限**
2. **官方公告**（`pinned: true` 的來源）取分數最高的 `--max-pinned`（12）則。**豁免分數下限**
3. **其餘新聞**先濾掉低於 `--min-score`（1.6）的，再依分數排序填滿剩餘名額；
   單一來源最多 `--max-per-source`（3）席，名額沒填滿才回頭補被壓下的項目
4. **遊戲保障席次**（2026-11-24）：名單裡的遊戲類不到 `--min-game`（6）則，就從沒選上的
   遊戲項目依分數**追加**（含低於 1.6 的，但要 ≥ `GAME_FLOOR` 1.2）。是追加不是替換，
   候選數會略多於 `--top`。策展只能刪不能加，候選裡先有，策展才有得留

**為什麼論文與官方公告要豁免**：論文權重 0.8–0.9，加滿新鮮度也構不到 1.6，
一併套用會整批清空；官方公告是日報的骨幹，超過 40 小時的舊公告也會掉到 1.6 以下。

**為什麼下限只擋一般新聞**：權重 1.0 的來源就算全新也只有 1.5，
等於規定「沒有 HN 分數、也沒有跨來源佐證的普通來源不上稿」。
目的不是湊滿數量，而是寧可當天少幾則——來源薄的日子本來就該看起來比較薄。

### 3-3 社群貼文

`fetchlib.SOCIAL_HOSTS`：`twitter.com`、`mobile.twitter.com`、`x.com`、`bsky.app`、
`threads.net`、`threads.com`、`mastodon.social`、`fosstodon.org`、`hachyderm.io`、
`linkedin.com`、`t.me`、`reddit.com`、`old.reddit.com`

**降權而非排除**：各家 AI 公司的重大宣布確實常常首發在 X 上，排除會誤殺。
熱度加成乘 0.5，並在頁面標「社群貼文」讓讀者自己判斷。

實例：一則 HN 151 分的 twitter 個人推文，分數從 2.145 降到 1.838——
仍在下限之上，還是會上稿，只是排名下降。要讓它掉出候選得把折扣壓到 0.11 以下。

### 3-4 「無內容」判定（`collect.is_contentless()`）

摘要少於 80 字**且**標題是純版號或短於 6 個字，才會被剔除。
門檻壓到 6 是因為中日文標題天生就短（「AI 教父辭職」只有 7 個字卻是完整資訊）。
標題有實質內容的一律留給策展階段判斷。

---

## 四、來源

`sources.yaml`，共 **70 個 RSS + 1 個爬蟲**（2026-11-24 起）。

| 面向 | 分布 |
|---|---|
| 分類 | game 19、media 15、vendor 14、eng 7、analysis 5、newsletter 5、paper 3、policy 2 |
| 語言 | en 59、ja 7、zh-CN 3、zh-TW 1 |
| 官方公告（`pinned`） | 7 個（OpenAI News、Google DeepMind、Google Models & Research、Google Research、Microsoft Source AI、Mistral、**Claude Blog**；另有爬蟲 Anthropic News） |
| 需 AI 關鍵字過濾（`ai_filter`） | 33 個 |
| 權重分布 | 2.2×1、2.0×7、1.8×3、1.7×1、1.6×7、1.5×12、1.4×12、1.3×7、1.2×6、1.1×3、1.0×6、0.9×2、0.8×2、0.7×1 |

爬蟲（`no_feed` 區標 `strategy: scraper`）：**Anthropic News**（只剩公司層級消息，
產品公告看 Claude Blog）。The Batch 已於 2026-11-24 停用。

2026-11-24 的增減（依據：拿同事四份 AI 簡報對照 111 期日報，詳見 HANDOVER 第十節）：

| 動作 | 來源 | 原因 |
|---|---|---|
| 新增 | Claude Blog（pinned） | Anthropic 產品公告搬到 claude.com，Claude Meetings 整則漏掉 |
| 新增 | Claude Code releases、Codex CLI releases、GitHub Blog | coding agent 工具更新原本完全沒有 |
| 新增 | The Hacker News | 原本沒有資安來源，AI 代理資安事件全漏 |
| 新增 | PocketGamer.biz、Game World Observer、AUTOMATON (EN)、GameDiscoverCo | 遊戲 × AI 補強 |
| 新增 | iGaming Business、SBC News、Inside Asian Gaming | 博弈產業的 AI 應用與監理 |
| 修復 | GamesBeat → gamesbeat.com | 舊網址對機房 IP 回 429，連續 81 天失敗 |
| 降權 | Bloomberg Technology 1.6 → 1.3 | 股市財經減量 |
| 移除 | OpenAI Blog (legacy)、Preferred Networks、The Batch | 重複 feed／feed 失效／CI 上幾乎每天 403 |

`dropped` 區記錄 23 個評估過但不採用的來源與原因，`api_sources` 記錄尚未實作的
API 來源（GDELT、arXiv API、Gmail API 等）。**要加來源前先看這兩區，避免重踩。**

### Hacker News（`hn.py`）

熱度訊號主力，兩個作用：對上既有項目補 points，以及補入 RSS 沒有的故事。

| 項目 | 值 |
|---|---|
| API | `https://hn.algolia.com/api/v1/search_by_date`（免認證） |
| `MIN_POINTS` | 10（2026-08-31 由 20 降下來，理由見 `hn.py` 註解） |
| `PAGE_SIZE` / `MAX_PAGES` | 200 / 8 |
| 補入的項目權重 | 1.3、`cat: forum`、`ai_filter: true`（標題本身要命中 AI 關鍵字） |

**重要**：HN 補進來的項目，`published_utc` 是**投稿到 HN 的時間**，不是原文發表日期
（Algolia API 拿不到原文日期）。**這代表 48 小時時間窗對這條路徑完全沒有作用**——
今天有人把 2019 年的舊文投上 HN，它在系統眼中就是「幾小時前的新聞」。
2026-09-14 那期的第 12 則（GPT-2 不釋出公告，2019 年）與第 14 則
（This American Life 舊節目逐字稿）都是這樣進來的；回頭稽核 36 期 987 則，
其中 264 則（27%）走這條路徑。

2026-09-16 加了四道防線，依攔截順序：

| # | 防線 | 位置 | 擋得掉什麼 |
|---|---|---|---|
| 1 | 標題年份標記 | `collect.OLD_TITLE_YEAR` + `merge_hn()` | HN 版主重貼舊文時標的 `(2019)`、`(2021)`。只擋早於今年的年份 |
| 2 | 真實發表日期 | `extract.is_stale()`（`STALE_DAYS = 14`） | **主力**。抓原文網頁時順手用 `trafilatura` 的 metadata 取發表日期，比投稿時間早 14 天以上就剔除。沒有年份標記的舊文靠這道擋 |
| 3 | 策展看得到日期 | `translate._curate_date()` + `CURATE_SYSTEM` 第 2.5 點 | 灰色地帶（差幾天到兩週）。候選行寫「原文發表於 X，Y 才被投稿到 HN」，抓不到日期就寫「可能是舊文重貼」，user 訊息開頭給今天日期 |
| 4 | 呈現層標示 | `render.render_item()` + 頁首 note | 擋不掉的也不會誤導：卡片顯示「原文 2026-07-27・09/16 投稿 HN」 |

第 2 道刻意拿 **`published_utc`（投稿時間）當基準，不是「今天」**——
`backfill.py` 回補歷史日期時，整批項目本來就比今天舊好幾週，
用今天當基準會把回補的每一則都判成舊文。

第 2 道只對 `source == "Hacker News"` 的項目做剔除。別的來源日期來自 feed，
本來就可信，metadata 抓到舊日期多半是網站自己標錯，不該因此丟掉稿子。

實測（2026-09-16）：GPT-2 公告抓到 `2019-02-14`、This American Life 逐字稿
`2026-08-29`、MIT Technology Review `2026-08-18`、The Next Web
`2026-07-27`（這則就在 9/16 當期，51 天前的文章）——四則全部命中，
同期正常的新文章（`mnoukhov.github.io`、`404media.co`）都沒有誤殺。

**觀測點**：`run_report.json` 的 `hn.stale_titles` 是第 1 道擋下的數量；
第 2 道的剔除由 `extract.py` 在執行時印出（`剔除 HN 舊文重貼（N 則…）`）。
**這兩個數字長期都是 0 就代表過濾失效了，要回頭查。**

### HN 的席次上限（`collect.HN_SHARE`）

`--max-per-source 3` 對 HN 形同虛設：`select()` 名額沒填滿時會整批回補被壓下的
項目，HN 候選最多所以永遠排在回補隊伍最前面——2026-09-13 那期 29 則裡有 20 則
來自 HN，整份日報變成 HN 摘要。

2026-09-16 起，回補階段給 HN 一個獨立上限 `round(target × HN_SHARE)`，
`HN_SHARE = 0.34` → target 30 時是 10 席（正常日子的水準）。
其他來源照舊不限，它們背後有自己的編輯把關。

副作用：HN 獨大的日子則數會變少。這符合既有原則——
「來源薄的日子本來就該看起來比較薄」，不要拿雜項硬湊。

### 抓取禮貌（`fetchlib.py`）

| 項目 | 值 |
|---|---|
| `USER_AGENT` | `ai-daily-digest/0.4 (+https://github.com/girlmagician/ai-daily-digest)` |
| `DEFAULT_TIMEOUT` | 20 秒 |
| 每網域最小間隔 | 預設 0.4 秒；reddit 3.0 秒；rsshub.app 2.0 秒 |
| `MIN_ARTICLE_CHARS` | 400 |

---

## 五、模型呼叫與成本

**使用者的方案無法申請 Anthropic API key。** 所有模型呼叫都走 Claude Code CLI
（`llm.py`），CI 用 `claude setup-token` 產生的 OAuth token。
**不要提議改用 anthropic SDK 或 API key。**

| 項目 | 值 |
|---|---|
| CLI 尋找順序 | `claude` → `claude.cmd` → `claude.CMD` |
| 重試等待 | 10、30、60、120、240 秒（總計約 7.5 分鐘後放棄） |
| 每日成本 | 約 **US$2.9**（2026-11-25 起：新模型＋事實核對；本機實測 US$2.86），整條流程約 7 分鐘。改版前約 US$0.4～0.9、20 分鐘 |
| 逐筆用量紀錄 | `out/llm_calls.jsonl`，每次呼叫一行（模型、effort、token、成本），隨 artifact 上傳 |
| CLI 參數 | `--strict-mcp-config`：不載入 MCP。本機不加的話每次呼叫多帶約 1.7 萬 token 的連接器定義，試跑成本變四倍 |
| 歷史回補成本 | 每天 US$0.9–2.5，八天合計 US$10.87 |

成本主力是**翻譯階段約 4 萬輸出 token**。策展階段的輸入只有約 3,600 token，
所以調 `--top`（候選數）對成本影響很小——每則候選約 120 token。

---

## 六、狀態檔與產出

| 路徑 | 進版控 | 內容 |
|---|---|---|
| `docs/index.html` | 是 | 首頁（等於最新那天的存檔頁） |
| `docs/YYYY-MM-DD.html` | 是 | 每日存檔 |
| `docs/archive.html` | 是 | 歷史索引，每次 render 依 `docs/*.html` 重算 |
| `docs/favorites.html` | 是 | 收藏頁外殼，內容由瀏覽器端的 localStorage 畫 |
| `docs/feed.xml` | 是 | RSS |
| `state/seen.json` | 是 | 已發布清單 `{"ids": {項目雜湊: 日期}}`，保留 21 天 |
| `state/last-digest.json` | 是 | 首頁內容快照，`--replay` 用 |
| `state/last-report.json` | 是 | 上次執行的統計 |
| `state/source-health.json` | 是 | 目前失敗中的來源：連續天數、開始日期、錯誤。成功的來源不列 |
| `out/source_alert.md` | 否 | 當天有來源剛好達到告警門檻時才產生，workflow 讀它開 issue |
| `out/` | 否 | 中間產物（`candidates.json`、`digest.json`、`run_report.json`） |
| `sources_verified.yaml`、`feed_report.md` | 否 | `verify_feeds.py` 的快照，不是設定檔 |

---

## 七、想調整什麼 → 改哪裡

| 想達成 | 改什麼 | 注意 |
|---|---|---|
| 每天登多／少幾則 | `translate.py --target`（workflow 第 76 行） | 翻譯成本與則數成正比 |
| 策展有更多／更少可裁 | `collect.py --top`（workflow 第 67 行） | 成本影響小，但 `extract.py` 要多抓，CI 時間變長 |
| 內容太雜、想更嚴 | 調高 `--min-score` | 來源薄的日子則數會明顯變少 |
| 某天則數太少 | 調低 `--min-score`（例如 1.5） | 1.6 落在分數分布的密集帶上，動 0.1 影響很大 |
| 某個來源太常出現 | 調低該來源 `weight`，或調低 `--max-per-source` | |
| 想加新來源 | `sources.yaml` 的 `sources`，先確認不在 `dropped` 裡 | 用 `verify_feeds.py` 先驗 |
| 社群貼文太多／太少 | `collect.SOCIAL_HN_DISCOUNT` | 壓到 0.11 以下會誤殺 X 上的官方宣布 |
| HN 佔比太高／太低 | `collect.HN_SHARE`（預設 0.34） | 調低會讓 HN 多的日子則數變少，不會自動補其他來源 |
| 舊文剔除太嚴／太鬆 | `extract.STALE_DAYS`（預設 14） | 只影響 HN 來源。調到 7 以下會開始誤殺「發表後幾天才被投上 HN」的正常文章 |
| 除錯時想保留舊文 | `python extract.py --keep-stale` | 只給人工檢查用，正常執行與 CI 不要開 |
| 超大網頁的解析上限 | `fetchlib.MAX_HTML_BYTES`（預設 5 MB） | `extract.py` 與 `scrape.py` 共用。防 libxml2 在原生層 abort（見 HANDOVER 第三節）。多數文章頁 < 1 MB，調低會開始誤殺正常的長文頁 |
| 論文太多／太少 | workflow 的 `collect.py --max-papers`（現 3） | 論文豁免分數下限 |
| 遊戲太多／太少 | `collect.MIN_GAME`（候選保障）＋ `translate.CURATE_SYSTEM` 的「目標每天 5 則」 | 兩邊要一起調；只調候選數，策展仍可能剔掉 |
| 股市新聞太多／太少 | `CURATE_SYSTEM` 第 2.8 點、Bloomberg 的 `weight` | |
| 新增版本發布類來源 | `sources.yaml` 加 `max_items`／`title_prefix`／`skip_title` | 權重低於 1.6 就永遠過不了下限（llama.cpp 等三個就是這樣） |
| 來源失敗告警太吵／太慢 | `collect.FAIL_ALERT_DAYS`（預設 3） | 只在剛好達到門檻那天通知一次 |
| 只調版面 | `render.py` 的 `CSS`，然後 `python render.py --replay` | 不呼叫模型、不花錢、三秒完成 |
| 改分組名稱 | `translate.GROUPS` 與 `render.GROUP_ORDER` **兩邊都要改** | 不一致會讓分類篩選器排序錯亂 |
| 改執行時間 | workflow 的 `cron`（UTC） | 避開整點，理由見第一節 |
| 改收藏的外觀 | `render.FAV_CSS` | 改完 `render.py --replay`，所有舊頁會一起更新 |
| 改收藏的行為 | `render._FAV_JS` | 同上。改完建議用 jsdom 實測，不要只看語法 |
| 收藏資料搬家 | 收藏頁的「匯出 JSON」→ 新裝置「匯入」 | localStorage 不跨裝置同步 |

---

## 八、變更紀錄

| 日期 | 變更 | commit |
|---|---|---|
| 2026-12-22 | 模型升級 Opus 5.6／Sonnet 5.6（單價不變），翻譯備援改為 Sonnet 5.5。同批候選本機 A/B：5.6 翻譯 0 則失敗（5.5 漏 1 則）、Gemini 兩模型盲測 5.6 勝 16、18／26 組、半形標點 0 處（5.5 有 53 處）、US$3.04 vs 3.08。紀錄：`..\_作業紀錄_20261222_模型5.6比較\` | |
| 2026-12-14 | 看門狗加「台北 09:00 以前不動作」：GitHub 延遲拉長到 +12～+17 小時，前一天的看門狗拖到隔天凌晨才跑，把當天日報提早觸發（12/1～12/14 有 10 天凌晨出稿，12/14 只剩 16 則），07:40 準時觸發反被跳過。同日 GitHub Pages 部署出現 0 位元組檔案（archive.html、12-14／index 的 gzip 版），以空 commit 重新部署修復 | |
| 2026-11-25 | 新增「資訊安全」組：12 個資安來源（`cat: security`）、候選保障 7 則、策展每天 3～5 則且程式強制上限 5；日報 30→35 則、`--top` 45→50。本機實測 34 則、US$2.66（Opus $1.96＝策展＋核對、Sonnet $0.70＝翻譯） | |
| 2026-11-25 | 主要觸發改由 Cloudflare Worker（台北 07:40／08:35）；`guard` 把 `trigger=cloudflare` 當排程；模型升級 Opus 5.5／Sonnet 5.5；新增事實核對（Opus 5.5）；翻譯與核對 3 批平行；翻譯單則失敗改用 Sonnet 5 再試；CLI 加 `--strict-mcp-config`；逐筆用量紀錄；遊戲類取消「每天 5 則」目標改為寧缺勿濫 | |
| 2026-11-24 | 來源審視：新增 11 個來源、修復 GamesBeat、移除 3 個、Bloomberg 降權（見第四節）；論文 5→3；遊戲保障席次 `--min-game 6`；策展規則 2.8 股市從嚴、2.9 版本更新；來源連續失敗 3 天開 issue；`sources.yaml` 新增 `max_items`／`title_prefix`／`skip_title` | |
| 2026-10-13 | 翻譯整批失敗改為逐則重試，單則翻不出來就捨棄該則而非中止整份日報（安全分類器誤判資安新聞所致）；頁尾揭露被捨棄的項目 | |
| 2026-10-06 | 排程改為三時段 UTC 18:07/19:37/21:07 ＋ 新增 `guard` job（今天發過就跳過，只擋排程）。10/05 的單一時段提前方案作廢：20:47 UTC 實測延遲 4h40m，比原本的 23:23 還糟 | |
| 2026-10-05 | ~~排程提前 2h36m：cron `23 23` → `47 20`~~ **已於 10/06 作廢**，改用多時段方案 | |
| 2026-10-05 | 補抓原文被 SIGABRT 帶走時不再擋下日報：`daily.yml` 該步加 `continue-on-error`、新增 `fetchlib.MAX_HTML_BYTES`（5 MB）、`extract.py` 解析前印出 URL 當線索 | `3cf521d` |
| 2026-09-30 | 策展加兩條剔除規則：2.6 看不懂的「僅標題」項目（明文壓過 HN 分數）、2.7 AI 只是背景的社會新聞；候選行的「（無摘要）」改成寫明後果 | |
| 2026-09-16 | 擋 HN 舊文重貼（四道防線）：標題年份標記、`extract.py` 取真實發表日期後剔除、策展候選行補上日期與「剔除舊聞」規則、卡片標示原文日期；並補上 HN 席次上限 `HN_SHARE` | |
| 2026-08-19 | 新增收藏功能：卡片 ☆ 按鈕、`favorites.html` 收藏頁、匯出／匯入，腳本注入既有存檔頁 | `219e8bc` |
| 2026-08-19 | 選稿調整：`--top` 30→45、社群貼文熱度乘 0.5 並標示、分數下限 1.6、HN 日期標成「投稿 HN」 | `c042ebf` |
| 2026-08-19 | 每次 render 重刷所有存檔頁的「近 7 日」導覽 | `702635f` |
| 2026-08-19 | 回補 8/14–8/17，歷史存檔補齊為 8/10–8/19 連續十天 | `040b029` |
| 2026-08-18 | 版面：1280px、兩欄卡片、分類篩選器、近 7 日切換；新增 The Information、Bloomberg Technology、FT 人工智慧 | `7c7105e`、`703f356` |

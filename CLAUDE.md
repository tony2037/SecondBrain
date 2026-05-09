<!-- ONBOARDING-START -->
> ⚠️ **Claude:首次部署檢查 — 最高優先**
>
> 進入這個 vault 後,**第一件事**就是讀 `context/profile.md`。
> 若該檔案第一行是 `# TEMPLATE`,代表使用者剛 clone 這份範本、尚未個性化。
>
> 此時請立刻停下任何其他任務,讀 `.setup/onboarding.md`,依該劇本引導使用者完成部署。
> Onboarding 完成的最後一步,是把這整段 `<!-- ONBOARDING-START -->` 到 `<!-- ONBOARDING-END -->` 之間的內容刪除,讓本檔案不再觸發第二次。
<!-- ONBOARDING-END -->

# Second Brain — {{NAME}}

這是 {{NAME}} 的個人第二大腦(Obsidian + Claude Code)。每次新 session 進來,先讀這份 CLAUDE.md。

## 關於使用者
- 開始任何任務前,讀 `context/profile.md` 了解使用者是誰
- 寫作類任務,額外讀 `context/brand.md` 了解使用者的表達風格

## 強制規則

1. **進入任何子資料夾之前**,必須先讀該資料夾的 `instructions.md`
2. **不要一次掃整個 vault** — 漸進式披露,只讀當下需要的那一層
3. **每個 session 結束時**,把今天做了什麼、卡到哪、明天接續什麼,寫進 `daily-notes/YYYY-MM-DD.md`
4. **新 session 接續工作**:讀最近 3-7 天的 daily notes 即可拿到上下文,不要讀整個 vault

## 資料夾地圖

| 資料夾 | 用途 | 何時讀 |
|---|---|---|
| `context/` | 使用者的身份、目標、表達風格 | 每個 session 開始 |
| `daily-notes/` | 每日筆記、碎碎念、session log | 接續工作時(讀最近 3-7 天) |
| `books/` | 書籍 PDF 與轉換後的讀書筆記 | 處理書籍時 |
| `reading/` | 文章、論文、非書籍類閱讀筆記 | 處理文章類筆記 |
| `ideas/` | 創業想法、靈感發想 | 整理或拓展點子時 |
| `work/` | 工作安排與筆記 | 工作相關任務 |
| `projects/` | 進行中的個人/副業專案 | 推進專案時 |
| `clippings/` | Web Clipper 抓的原始素材 | 整理外部資源時 |
| `canvas/` | Obsidian Canvas 思維導圖 | 視覺化思考時 |
| `skills/` | 可重複使用的 Claude 工作流 | 執行特定任務前 |

## 任務路由速查

| 使用者說 | 路徑 |
|---|---|
| 「幫我寫 X」 | 讀 `context/brand.md` 後再動筆 |
| 「整理這本書」/「這本 PDF 幫我做筆記」 | 跑 `skills/pdf-to-notes/SKILL.md` 流程 |
| 「把今天/最近的碎碎念整理成文章」 | 讀 `daily-notes/` 最近幾天 |
| 「我想到一個點子」 | 寫進 `ideas/sparks/` |
| 「今天/這週要做什麼」 | 讀最近 daily note + `work/tasks.md` + `projects/` |
| 「會議筆記」 | 寫到 `work/meetings/YYYY-MM-DD-<topic>.md` |

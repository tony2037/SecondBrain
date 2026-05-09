# skills/ 使用說明

可重複使用的 Claude 工作流(skills)。每個 skill 一個資料夾,包含 `SKILL.md`。

## 為什麼放在 vault 裡(而非 `~/.claude/skills/`)

- 隨著筆記庫成長,skills 會根據使用者的風格與規則持續演化
- 跟 vault 一起 sync,跨裝置一致
- skill 裡的 reference 可以直接連結到 `context/`、`books/` 的真實內容

## 已有的 skills

| Skill | 用途 |
|---|---|
| `pdf-to-notes/` | PDF 書籍 → 結構化的 .md 讀書筆記 |

## SKILL.md 結構

每個 SKILL.md 開頭要有 frontmatter:

```yaml
---
name: <skill-id>
description: <一句話描述>
when_to_use: <觸發條件 — Claude 什麼時候該用這個 skill>
---
```

接下來是流程步驟、輸入/輸出格式、注意事項。

## AI 行為

- 開始任務前,**檢查 `skills/` 是否有對應的工作流**
- 有的話,**讀 SKILL.md 後依流程執行**,不要憑印象做
- 跑完一次發現 SKILL.md 不夠精準時,可以提議更新(但實際更新前先問使用者)
- 新增 skill 時:資料夾名 = skill id(全小寫、hyphen 分隔)

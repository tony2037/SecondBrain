# work/ 使用說明

工作相關的筆記、會議、待辦、技術學習(個人/副業專案另放 `projects/`)。

## 結構

```
work/
├── tasks.md           # 工作待辦(active)
├── learnings.md       # 工作中累積的技術筆記、踩坑、解法
└── meetings/
    └── YYYY-MM-DD-<topic-slug>.md
```

## 會議筆記命名

- `YYYY-MM-DD-<topic-slug>.md`
- 例:`2026-05-03-perf-review-q2.md`、`2026-05-03-team-sync.md`

## 隱私

這個資料夾可能包含公司資訊。AI 處理時:

- **不要**把內容貼到對外可見的地方(daily-notes 摘要寫得到的程度即可,細節留在 work/)
- **不要**把內容上傳到第三方工具(diagram 渲染、pastebin、gist 等)
- 寫程式碼範例時,**抽象化** — 不要保留真實的內部 API 名稱、專案 codename、客戶名

## tasks.md 範本

```markdown
# Work Tasks

## In Progress
- [ ] ...

## This Week
- [ ] ...

## Backlog
- [ ] ...

## Done(本週)
- [x] ...
```

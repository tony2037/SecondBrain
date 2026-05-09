# projects/ 使用說明

進行中的個人/副業專案(公司工作另放 `work/`)。

## 結構

每個專案一個資料夾:

```
projects/<project-slug>/
├── README.md          # 專案概覽、目標、現況、技術棧
├── decisions.md       # 重要決策與理由(ADR-style)
└── log.md             # 推進記錄(append-only)
```

## 命名

- 全小寫、hyphen 分隔
- 例:`projects/second-brain/`、`projects/pdf-pipeline/`

## README.md 範本

```markdown
# <專案名>

**狀態**:active / paused / shipped / archived
**開始**:YYYY-MM-DD
**Repo**:<連結>(如有)

## 目標
1-3 句話講清楚要解決什麼問題。

## 為什麼做
動機、約束。

## 現況
當下進度。

## 技術棧
...

## 里程碑
- [x] ...
- [ ] ...
```

## decisions.md 範本(每個決策一個區塊)

```markdown
## YYYY-MM-DD — <決策標題>

**Context**:背景
**Decision**:做了什麼選擇
**Why**:理由
**Alternatives**:考慮過但沒選的
**Consequences**:預期影響
```

## AI 行為

- 推進專案前,**先讀**該專案的 `README.md`(看狀態與目標)
- 重要決策(架構、技術選型、放棄某條路)寫進 `decisions.md`,不要只留在 commit message
- 每次 session 完成階段性任務後,append 到 `log.md`

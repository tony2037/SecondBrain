# books/ 使用說明

存放書籍 PDF 與轉換後的結構化讀書筆記。

## 工作流程

1. 把 PDF 放進 `books/inbox/`
2. 跟 Claude 說「整理這本書」/「這本 PDF 做成筆記」
3. Claude 會跑 `skills/pdf-to-notes/SKILL.md` 流程,輸出到 `books/<書名-slug>/`

## 輸出結構(每本書一個資料夾)

```
books/<book-slug>/
├── README.md          # metadata + 章節目錄 + 整體摘要
├── chapter-01.md      # 第 1 章重點 + 引用 + 我的思考
├── chapter-02.md
├── ...
├── highlights.md      # 跨章節的重要引用集中地
└── my-thoughts.md     # 我的反思(留白讓使用者自己填)
```

## 命名規則

- 書名資料夾:**全小寫、hyphen 分隔、移除標點**
  - `Die With Zero` → `die-with-zero/`
  - `原子習慣` → `atomic-habits/`(中文書建議用英文書名)
- 章節檔案:`chapter-01.md`、`chapter-02.md`(**兩位數**,確保排序正確)

## AI 注意事項

- **絕對不要** 一次把整本 PDF 讀進來
- 用 Read 工具的 `pages` 參數,**單次最多 20 頁**
- 一章一章來,寫完一章再讀下一章
- 保留原文頁碼,方便回查
- 詳細流程在 `skills/pdf-to-notes/SKILL.md`

## 原始 PDF

- 處理完可以留在 `books/inbox/` 當備份,或刪除
- 不要把 PDF 移到 `books/<book-slug>/` 裡(那裡只放 .md 筆記)

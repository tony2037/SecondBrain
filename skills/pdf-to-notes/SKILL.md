---
name: pdf-to-notes
description: 把 PDF 書籍轉換成結構化的 Markdown 讀書筆記,輸出到 books/<書名-slug>/
when_to_use: 使用者把 PDF 放進 books/inbox/ 並要求「整理這本書」/「做讀書筆記」/「轉成 .md」
---

# PDF → Markdown 讀書筆記流程

## 前置條件

Claude Code 的 Read 工具讀 PDF 需要 `poppler-utils`(macOS):

```bash
brew install poppler
```

驗證:`which pdftoppm` 應該回傳路徑。沒裝的話 Read PDF 會直接 error。

## 輸入

PDF 檔案,通常在 `books/inbox/<書名>.pdf`。

## 輸出結構

```
books/<book-slug>/
├── README.md          # metadata + 章節目錄 + 整體摘要
├── chapter-01.md      # 每章重點 + 引用 + 我的思考
├── chapter-02.md
├── ...
├── highlights.md      # 跨章節的重要引用集中地
└── my-thoughts.md     # 我的反思(留白讓使用者填)
```

## 步驟

### 1. 讀取 metadata(讀前 1-3 頁)

用 Read 工具的 `pages: "1-3"` 抓:
- 書名(title)
- 作者(author)
- 出版年(year)
- 原文語言

產生 slug:書名小寫、移除標點、空格換 hyphen。
- `Die With Zero` → `die-with-zero`
- `原子習慣 Atomic Habits` → `atomic-habits`(中文書優先用英文書名)

### 2. 讀取目錄(通常前 5-15 頁)

`pages: "4-15"` 抓目錄,記下每章的:
- 章節編號
- 章節標題
- 起始頁碼
- 結束頁碼(從下一章起始頁推算)

### 3. 建立 books/<slug>/README.md

```markdown
---
title: <書名>
author: <作者>
year: <年>
language: <en|zh>
source_pdf: books/inbox/<原檔名>.pdf
processed_date: <YYYY-MM-DD>
status: in-progress
---

# <書名>

## 簡介
(2-3 段,從前言/序提煉)

## 章節目錄
- [[chapter-01|第 1 章 - <標題>]] (p.X-Y)
- [[chapter-02|第 2 章 - <標題>]] (p.X-Y)
- ...

## 整體摘要
(全部章節讀完後回填)

## Key Takeaways
(全部章節讀完後回填,3-5 條)
```

把 status 設為 `in-progress`,全部章節寫完後改 `done`。

### 4. 逐章處理 — **這是最關鍵的一步**

**鐵律:一次只讀一章。不要一口氣讀完整本書。**

對每一章:

a. 計算頁數範圍。如果章節 ≤ 20 頁,一次讀完;> 20 頁,**分多次讀**(每次最多 20 頁)。

b. 寫入 `chapter-XX.md`(兩位數):

```markdown
---
chapter: <number>
title: <章節標題>
pages: <起始頁>-<結束頁>
---

# 第 X 章:<標題>

## 重點摘要
3-5 個要點,bullet 形式。

## 詳細筆記
按小節整理。保留原文小節標題作為 ## 或 ###。

## 重要引用
> "原文引用"
> — p.<頁碼>

> "另一段引用"
> — p.<頁碼>

## 我的思考
(留白讓使用者填,可以放一個 placeholder:`<!-- TODO: 使用者填寫 -->`)
```

c. 寫完一章 → 確認沒問題 → 才讀下一章。

### 5. 整理 highlights.md

所有章節寫完後,把各章的「重要引用」整合進 `highlights.md`:

```markdown
# Highlights — <書名>

## 第 1 章
> "..."
> — p.X

## 第 2 章
> "..."
> — p.X
```

### 6. 回填 README.md

- 整體摘要(從各章重點提煉,3-5 段)
- Key Takeaways(3-5 條)
- 把 status 改成 `done`

### 7. 建立空的 my-thoughts.md

```markdown
# 我的思考 — <書名>

<!-- 這裡留給使用者自己寫整本書讀完後的反思 -->
```

## Token 節省原則

- **永遠用 `pages` 參數讀 PDF**,不要不指定 pages 就 Read(會失敗或燒爆 token)
- 大書(>200 頁)建議**分多個 session 處理**:
  - Session 1:metadata + README 骨架 + 章節 1-3
  - Session 2:章節 4-7
  - 每個 session 結束時,在 daily-note 紀錄進度與下次接續點
- 不要把整章內容當成「給使用者看的回應」貼出來 — 寫進檔案就好,回應只摘要 + 給檔案路徑

## 邊界情況

- **PDF 有 OCR 雜訊**:標註後正常處理,在 README.md 的 frontmatter 加 `quality_note: OCR noise present`
- **PDF 沒有目錄頁**:跟使用者確認章節劃分方式,或用「每 20 頁一章」的粗略切法,檔名用 `part-01.md`
- **書名已存在**(`books/<slug>/` 已存在):跟使用者確認是要覆寫、加版本號(`<slug>-v2/`),還是中斷

# clippings/ 使用說明

Web Clipper 一鍵抓進來的**原始素材**:推文、文章、YouTube 字幕等。

## 特性

- 這裡是「**原始輸入區**」,內容未經整理
- 標題與 frontmatter 由 Web Clipper 自動產生
- 同名檔案會被覆寫(注意)

## AI 行為

- 整理時可以從這裡讀素材,**提煉**後寫到:
  - `reading/` — 如果是值得保留的閱讀筆記
  - `ideas/sparks/` — 如果觸發了新點子
  - `books/` — 如果是書摘類內容
- 整理完的 clipping,在 frontmatter 加 `processed: true` 標記
- 不要直接修改 clippings 的內容(那是原始素材),要編輯的話先複製到目標資料夾

## 命名

- 由 Web Clipper 決定,通常是文章/影片標題
- 不需要手動改名

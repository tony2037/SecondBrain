# canvas/ 使用說明

Obsidian Canvas 思維導圖(`.canvas` 檔,內部是 JSON)。

## 用途

- 思維導圖、概念關係圖
- 視覺化的專案規劃
- 需要空間排列的腦力激盪

## 為什麼放這裡(而不是用 milanote)

- `.canvas` 是本地 JSON,AI 可以直接讀寫
- 跟 vault 一起 sync,不需要額外服務

## AI 行為

- 修改前**先 Read 現有 canvas**,理解節點 ID、座標、連線
- 大改動建議:使用者先截圖給 Claude → Claude 操作 JSON → 使用者在 Obsidian 確認
- 新增節點時:給合理的 x/y 座標(別重疊),寬高用預設(250x60 文字節點 / 400x300 檔案節點)
- 連線(edges)需要 `fromNode` 和 `toNode` 對應到實際的節點 ID

## 範例 .canvas 結構

```json
{
  "nodes": [
    {"id": "abc1", "type": "text", "text": "節點內容", "x": 0, "y": 0, "width": 250, "height": 60}
  ],
  "edges": [
    {"id": "e1", "fromNode": "abc1", "toNode": "abc2"}
  ]
}
```

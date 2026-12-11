# CV — 線上履歷

> **About**：個人中英雙語線上履歷：純靜態單頁，中/英切換、WARM/TECH 雙主題、專案截圖燈箱，部署於 GitHub Pages。

網址：https://jzx0930.github.io/CV/

## 功能
- 右上角兩顆按鈕：**EN / 中文** 切換語言、**TECH / WARM** 切換主題，選擇會記在瀏覽器。
- 內容：個人資訊、自我介紹、學歷、技能、經歷、證照與專利、專案。
- 專案截圖可點開燈箱看大圖（左右切換、Esc 關閉）；Demo 影片預設收合，展開才載入。
- 支援手機版面與列印（列印時隱藏截圖、影片）。

## 檔案
| 檔案 | 說明 |
|---|---|
| `index.html` | 唯一頁面：中英兩版內容＋切換、燈箱、影片延遲載入的 JS |
| `index.css` | 全部樣式：兩套主題變數、版面、RWD、列印 |
| `avatar.jpg` | 大頭照 |
| `img/` | 專案截圖（每張有 `-thumb.jpg` 縮圖與 `.png` 大圖） |

## 本機預覽與部署
- 本機：直接用瀏覽器開 `index.html`，不需要伺服器。
- 部署：推上 `main` 後由 GitHub Pages 自動發布。

## 修改注意
- 每段文字都有 `zh-only` 和 `en-only` 兩份，改一邊要記得改另一邊。
- 新增截圖：圖放 `img/`，HTML 加 `<figure class="shot"><button data-i="N">`，並在 JS 的 `shots` 陣列同一個索引補上 `[大圖路徑, 中文圖說, 英文圖說]`。
- 新增影片：用 `<details class="demo">` 裡的 `iframe data-src=…`，不要直接寫 `src`。

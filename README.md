# 🎴 集卡遊戲產生器 使用說明

## 這是什麼？
原本的 `index.html` 把 3 張卡圖直接用 Base64 編碼塞進 HTML 裡，導致檔案高達 1.5MB、難以維護、也不方便換圖。

`card-game-generator.html` 是一個**離線工具**：開啟它、填入你的卡圖檔名、按下「產生遊戲檔」，
就會產生一個全新的、**不含內嵌圖片**的 `index.html`，遊戲改成用相對路徑讀取外部圖片檔，
檔案大小只剩約 60KB，方便上傳到 GitHub。

## 使用步驟

1. 開啟 `card-game-generator.html`（雙擊用瀏覽器打開即可，不需要網路或安裝任何東西）。
2. 在「設定卡圖檔名」區塊，填入 3 個圖檔的檔名（預設為 `normal.jpg` / `bikini.jpg` / `beach.jpg`）。
   - 每張圖必須是 **7 欄 × 3 列＝21 格** 的網格圖，對應卡片資料庫中的 `row` / `col`。
   - 三張圖分別對應 id 1–21、22–42、43–63 的卡片。
3. （選填）自訂遊戲標題與卡包副標題。
4. 按下「⚡ 產生遊戲檔 index.html」，瀏覽器會下載一份 `index.html`。
5. 把 `index.html` 連同你的 3 張卡圖（檔名要對應第 2 步）放在同一個資料夾。

## 上傳到 GitHub Pages 進行遊戲

1. 在 GitHub 建立一個新的 Repository。
2. 把 `index.html` 與 3 張卡圖（`normal.jpg` / `bikini.jpg` / `beach.jpg`，或你自訂的檔名）一起上傳到 Repository 根目錄。
3. 到 Repository 的 **Settings → Pages**，Source 選擇 `main` 分支、`/ (root)`，儲存。
4. 等 1～2 分鐘，打開 GitHub 給的網址即可開始遊戲。

## 內附的範例卡圖
本資料夾附上原版的 3 張卡圖（`normal.jpg`、`bikini.jpg`、`beach.jpg`），檔名剛好對應產生器的預設值，
可以直接拿來測試流程是否成功；之後再替換成你自己的卡圖即可（記得圖片仍要是 7×3 的網格）。

## 提醒：雲端存檔功能
遊戲內建的「雲端存檔（Google 帳號登入）」功能綁定了範本作者自己的 Google OAuth Client ID，
換到你自己的網址後通常**無法登入**，但不影響本機遊玩（進度仍會存在瀏覽器本機）。
若想啟用雲端存檔，需要自行到 Google Cloud Console 申請屬於你網域的 Client ID，
並替換產生出來的 `index.html` 中的 `CLIENT_ID` 常數。

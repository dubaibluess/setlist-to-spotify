# Setlist to Spotify

一個免後端伺服器（Serverless）、純前端運行的演唱會歌單轉換工具。支援從社群軟體貼上純文字 Setlist，或一次上傳／連續貼上多張演出歌單截圖進行高精度 OCR 辨識，智慧清洗雜訊並一鍵建立或匯入至 Spotify 播放清單，亦支援免登入一鍵輸出乾淨純文字歌單。

* **線上使用網址**：https://dubaibluess.github.io/setlist-to-spotify/
* **GitHub 專案儲存庫**：https://github.com/dubaibluess/setlist-to-spotify

---

## 主要功能

* **純前端安全授權（PKCE OAuth）**：無需架設後端伺服器，透過 Spotify 官方 Authorization Code with PKCE 流程安全登入並操作歌單，Token 僅儲存於使用者本機瀏覽器。
* **多張歌單截圖高精度批次 OCR 辨識**：
  * 支援切換辨識語言組合（預設「英 + 日文」避免字庫干擾，可切換「英 + 繁體中文」或「三語全開」）並可一鍵重新辨識。
  * 內建超解析放大、3x3 銳利化卷積濾鏡、深色背景自動反相、Otsu 自動黑白二值化與 `PSM 6` 單一文字區塊排版模式，大幅提升濁點與長音符號準確率。
  * 支援一次選取多張照片、多檔拖曳上傳，以及 `Ctrl+V` / `⌘V` 剪貼簿連續貼圖。
* **即時解析結構預覽（Live Parse Preview）**：在輸入文字、辨識截圖或切換過濾條件的當下，輸入框下方即刻顯示每一行被拆解出的「曲目名稱」與「對應樂團」標籤，方便在搜尋 Spotify 前預先確認與微調。
* **純文字 Setlist 智慧清洗與防誤判**：
  * 自動正規化零寬隱藏字元與全形空白，剝除同行安可前綴（如 `en1.`、`Encore:`）與曲號，同時保留如 `1979` 等數字歌名及 `(feat. XXX)`、`(Acoustic)` 等合法副標。
  * 單團模式下鎖定預設樂團名稱，避免含有 ` - ` 的歌曲副標題被誤判為多團分隔符。
  * 智慧雜訊過濾器（可手動切換開關），自動剔除手機狀態列時間、社群數字、日期、網址、`@帳號` 與長句心得。
* **免登入純文字整理與複製**：無需連結 Spotify 帳號，即可直接將截圖辨識結果或雜亂 Setlist 過濾雜訊並輸出乾淨清單（可切換是否保留 `01.` 編號），自動複製到剪貼簿方便分享至社群或備忘錄。
* **單團專場與音樂祭多團模式**：支援分段標題切換演出樂團（如 `【Hi-STANDARD】`、`[MONOEYES]`、`【落日飛車】`）及多團模式下單行指定格式（`歌名 - 樂團名`）。
* **精準搜尋與版本微調**：雙輪比對策略（精準欄位比對 + 寬鬆關鍵字補充），每首曲目提供最多 6 個候選版本下拉選單（含專輯名稱與年份），未匹配曲目支援就地修改關鍵字即時重搜。
* **彈性匯出目標與 PWA 主畫面支援**：支援建立新歌單或附加至現有可編輯歌單；內建動態音浪圖示與 Web App Manifest，iPhone Safari 可「加入主畫面」以全螢幕獨立視窗執行。

---

## 首次使用設定指南（非白名單使用者）

> **提示**：若僅需將歌單截圖轉文字並整理成純文字清單，無需進行以下設定，打開網頁即可直接使用「📋 僅整理並複製純文字」。

由於 Spotify Developer 新建應用程式預設處於 Development Mode（開發者模式），除專案白名單帳號外，其他使用者需綁定自己的免費 Spotify Client ID（約 30 秒完成，設定一次後瀏覽器會自動記憶）：

1. 前往線上網頁：https://dubaibluess.github.io/setlist-to-spotify/
2. 點擊網頁右上角 **「⚙️ 設定 Client ID」**。
3. 點擊步驟 1 的 **「🚀 複製網址並開啟建立頁面」**，系統會自動複製 Redirect URI（`https://dubaibluess.github.io/setlist-to-spotify/`）並開啟 Spotify Developer Dashboard。
4. 在 Spotify 表單中：
   * **App name / description**：隨意填寫（例如 `Setlist`）。
   * **Redirect URIs**：貼上剛複製的網址，務必點擊旁邊的 **Add**。
   * **Which API/SDKs are you planning to use?**：勾選 **Web API**，接著點擊 **Save**。
5. 進入該應用程式的 **Settings**，複製 32 碼 **Client ID**。
6. 回到本網頁的步驟 2 輸入框貼上，系統將自動儲存並跳轉至 Spotify 帳號授權畫面。
7. *(選用)* 設定完成後可點擊「複製個人專屬網址」，將帶有 `?cid=` 參數的連結存為書籤，跨裝置開啟免重新輸入。

---

## 手機桌面快捷（PWA 安裝方式）

* **iPhone / iPad (Safari)**：開啟網頁後點擊底部工具列「分享」圖示 $\rightarrow$ 滑動點選 **「加入主畫面」** $\rightarrow$ 點擊右上角「新增」，桌面即會出現專屬 `Setlist` 圖示，點開可享無網址列全螢幕介面。
* **Android (Chrome)**：開啟網頁後點擊右上角選單 `⋮` $\rightarrow$ 點選 **「加到主畫面」** 或 **「安裝應用程式」**。

---

## 技術架構

* **Frontend**: HTML5, Vanilla JavaScript (ES6+), Tailwind CSS (CDN)
* **Authentication**: Spotify Web API — Authorization Code Flow with PKCE
* **OCR Engine**: Tesseract.js v5 (`PSM 6` 單欄模式 + 可切換語言模型) + HTML5 Canvas 影像管線（超解析放大、3x3 銳利化卷積濾波、深色反相、Otsu 自動二值化）
* **PWA**: Dynamic Canvas-generated Apple Touch Icon & Blob Web App Manifest
* **Hosting**: GitHub Pages

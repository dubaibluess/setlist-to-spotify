# Setlist to Spotify

一個免後端伺服器（Serverless）、純前端運行的演唱會歌單轉換工具。支援從社群軟體貼上純文字 Setlist，或一次上傳／連續貼上多張演出歌單截圖進行英、日、繁體中文三語批次 OCR 辨識，智慧濾除截圖中的非曲目雜訊並一鍵建立或匯入至 Spotify 播放清單，亦支援免登入一鍵輸出乾淨純文字歌單。

* **線上使用網址**：https://dubaibluess.github.io/setlist-to-spotify/
* **GitHub 專案儲存庫**：https://github.com/dubaibluess/setlist-to-spotify

---

## 主要功能

* **純前端安全授權（PKCE OAuth）**：無需架設後端伺服器，透過 Spotify 官方 Authorization Code with PKCE 流程安全登入並操作歌單，Token 僅儲存於使用者本機瀏覽器。
* **多張歌單截圖批次三語 OCR 辨識**：內建 Tesseract.js（支援 `eng + jpn + chi_tra` 英文、日文、繁體中文三語模型），支援一次選取多張照片、多檔拖曳上傳，以及 `Ctrl+V` / `⌘V` 剪貼簿連續貼圖；多張圖片共用辨識引擎依序排隊處理並自動合併，針對深色模式（黑底白字）截圖自動進行反相與高對比前處理。
* **智慧濾除截圖雜訊**：內建雜訊過濾器（可手動切換開關），自動剔除手機頂部狀態列時間（如 `22:11`）、網路與電量標示、社群按讚與轉發數字、日期資訊、網址、`@帳號` 以及超過長度的推文心得長句。
* **免登入純文字整理與複製**：無需連結 Spotify 帳號，即可直接將截圖辨識結果或雜亂 Setlist 過濾雜訊並輸出乾淨清單（可切換是否保留 `01.` 編號），自動複製到剪貼簿方便分享至社群或備忘錄。
* **日搖／華語／現場 Setlist 智慧清洗**：
  * 自動過濾入場曲（`SE.`）、安可標記（`en.`、`en.2`、`Encore`）、`MC` 等非曲目行。
  * 自動剝除曲目編號（`01.`、`M1.`）及括號內的現場筆記（如 `(Bメロで間違えてやり直し)`）。
  * 支援一鍵去除重複演奏曲目。
* **單團專場與音樂祭多團模式**：
  * 支援分段標題切換演出樂團（如 `【Hi-STANDARD】`、`[MONOEYES]`、`【落日飛車】`）。
  * 支援單行指定樂團格式（如 `歌名 - 樂團名` 或 `樂團名 / 歌名`）。
* **精準搜尋與版本微調**：
  * 雙輪比對策略（精準欄位比對 + 寬鬆關鍵字補充），每首曲目提供最多 6 個候選版本下拉選單（含專輯名稱與年份），方便避開 Live 版或精選輯、鎖定原始錄音室專輯版本。
  * 未匹配曲目支援就地修改關鍵字（如改用羅馬拼音）即時重搜。
* **彈性匯出目標**：支援「建立新歌單（可選公開或私人）」與「附加至現有可編輯歌單」。
* **行動裝置 PWA 主畫面 App 支援**：內建動態生成的音浪 App 圖示與 Web App Manifest，iPhone Safari 可透過「加入主畫面」以全螢幕獨立視窗執行。
* **多人共用友善設計**：支援預設 Client ID、一鍵複製 Redirect URI 與直達 Spotify 建立應用程式頁面、貼滿 32 碼自動觸發登入，以及 `?cid=` 個人專屬書籤連結。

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
* **OCR Engine**: Tesseract.js v5 (`eng` + `jpn` + `chi_tra`) 佇列批次處理 + HTML5 Canvas 影像前處理（灰階化、深色背景自動反相、對比度增強）
* **PWA**: Dynamic Canvas-generated Apple Touch Icon & Blob Web App Manifest
* **Hosting**: GitHub Pages

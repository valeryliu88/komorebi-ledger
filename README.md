# 🌿 小森記帳｜Komorebi Ledger

**版本：1.0.0** · 繁體中文 · RWD · PWA · 本機優先

一款日式清新風格的個人記帳工具，可在手機、平板與電腦使用。純 HTML、CSS、JavaScript 製作，不依賴付費素材、付費 API、第三方程式庫或後端資料庫。

## 功能

- 收入／支出紀錄：日期、項目、類別、金額。
- 新增、編輯、刪除紀錄。
- 本月收入、支出、結餘統計。
- 所有紀錄的累計結餘（收入總和－支出總和）作為存款累計基礎。
- 自訂存款目標、達成率與進度條。
- 近 6 個月收入／支出長條圖。
- 選定月份的收入分類與支出分類圓餅圖。
- 關鍵字、收支類型、類別、起訖日期篩選。
- 完整 JSON 備份／還原，以及 CSV 明細匯出／匯入。
- PWA manifest、離線快取與手機主畫面安裝支援。
- 響應式版面，手機使用底部導覽列。

## 資料與隱私

- 所有帳本紀錄與目標金額存在目前瀏覽器的 `localStorage`。
- 不使用帳號、伺服器或資料庫；使用者的收支資料不會因為網站部署而上傳到 GitHub。
- 手機與電腦各自有獨立資料，不會自動同步；跨裝置搬移請使用「完整備份 JSON」匯出，再於另一裝置匯入。
- 匯入 JSON 會取代目前紀錄並還原目標金額；匯入 CSV 會取代目前紀錄，但保留原本目標金額。
- 累計存款是「目前帳本內所有收入－所有支出」，不含未輸入的期初存款。若想從既有存款數字開始累積，可以新增一筆收入並命名為「期初存款」。
- 本機儲存不是加密保險箱；請保護裝置並定期下載備份。清除瀏覽器網站資料可能導致帳本遺失。

## GitHub Pages 部署

本專案已附 GitHub Actions 工作流程：`.github/workflows/deploy-pages.yml`。

1. 將本專案所有檔案放在 GitHub 儲存庫根目錄，預設分支使用 `main`。
2. 在儲存庫 **Settings → Pages → Build and deployment → Source** 選擇 **GitHub Actions**（若尚未自動設定）。
3. 推送至 `main` 後，GitHub Actions 會自動部署；也可在 **Actions** 頁面手動執行 `Deploy 小森記帳 to GitHub Pages`。
4. 部署成功後，網址通常是 `https://<github-username>.github.io/<repository-name>/`。

不需要自訂網域、環境變數、API Key、資料庫或建置步驟。公開儲存庫只會公開網站程式碼，不會公開各使用者瀏覽器中的個人帳本資料。

## 本機預覽

直接以瀏覽器開啟 `index.html` 即可試用記帳、統計及匯入匯出。`file://` 模式不支援 Service Worker，因此不會出現 PWA 安裝功能。

若電腦已安裝 Python，可在此資料夾開啟終端機執行：

```bash
python -m http.server 8000
```

再以瀏覽器開啟 `http://localhost:8000`。localhost 可用於本機 PWA 測試。

## 手機安裝 PWA

部署完成後，以手機瀏覽器開啟 HTTPS 網址並加入主畫面：

- iPhone／iPad：Safari → 分享 → 加入主畫面。
- Android：Chrome → 選單 → 安裝應用程式／加到主畫面。
- 電腦：使用支援 PWA 的瀏覽器，從網址列安裝圖示或瀏覽器選單安裝。

首次開啟需連線以載入頁面與快取；完成快取後，主介面可離線開啟。離線新增的紀錄仍存在該裝置的瀏覽器本機空間。

## 版本管理

- 目前版本記錄於 `VERSION`。
- 版本變更記錄於 `CHANGELOG.md`。
- 採用語意化版本：重大不相容變更升 `MAJOR`、新增功能升 `MINOR`、相容性修正升 `PATCH`。
- 建議每次正式發布建立 Git tag，例如 `v1.0.0`。

## 專案檔案

- `index.html`：完整介面、樣式與記帳邏輯。
- `manifest.webmanifest`：PWA 設定。
- `sw.js`：離線快取 Service Worker。
- `icons/`：PWA 圖示。
- `.github/workflows/deploy-pages.yml`：GitHub Pages 自動部署。
- `CHANGELOG.md`、`VERSION`：版本管理。


## v1.1.0 介面導覽

- 電腦：左側固定功能選單。
- 手機：底部快速導覽，存款目標與帳本管理收在「更多」。
- 總覽：本月收入、支出、結餘與最近紀錄。
- 收支明細：搜尋、篩選、修改與刪除。
- 統計分析：近六個月收支趨勢與指定月份分類圖。
- 存款目標：累計金額、目標與達成進度。
- 帳本管理：JSON／CSV 匯入匯出與隱私說明。

此版本保留 `komorebi-ledger-data-v1` 儲存鍵與原始紀錄格式，不會清除既有帳本。

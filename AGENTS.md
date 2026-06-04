# AGENTS.md

本專案為**靜態 HTML**（祕魯 55 周年官網「行程特色」CMS 片段），無 `package.json`、無 Docker、無自動化測試框架。

## Cursor Cloud specific instructions

### 專案性質

- **上線檔**：`貼官網用/行程特色_貼上版.html`（全選貼入 tcawg.com 後台「行程特色」）。
- **日常編輯**：`貼官網用/行程特色_開發版.html` → 定稿後同步貼上版。
- **規則與基線**：`貼官網用/行程特色_安全版_RULES.md`；程式基線標籤 **`pe55-feature-baseline-202604201200`**。
- **現況／待辦**：根目錄 `專案最新備註.md`。
- **觸發語與離開同步**：`.cursor/rules/peru-55-continue.mdc`。

### 本機預覽（無 CMS）

在 repo 根目錄啟動靜態伺服器（建議 tmux 背景執行）：

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

- 瀏覽器開 `http://127.0.0.1:8080/`，從目錄點進 `貼官網用/` 再開預覽檔（**直接貼中文 URL 有時 404**，以目錄連結較穩）。
- 常用預覽：`行程特色_首屏_可讀性獨立預覽.html`、`行程特色_亮點_第一優先_預覽版.html`（**不**貼 CMS）。
- 外部字型／圖片需網路；Machu Picchu 等本機圖在 `貼官網用/`。

### 結構檢查（貼上版，無正式 linter）

```bash
PASTE="貼官網用/行程特色_貼上版.html"
grep -oi '<style' "$PASTE" | wc -l    # 應為 1
grep -oi '<script' "$PASTE" | wc -l   # 應為 1
wc -c < "$PASTE"                       # 注意 CMS 欄位長度
grep -c 'id="pe55-cms-safe-root"' "$PASTE"
```

### 選用工具（會改寫 HTML，執行前請確認）

- **Node.js 18+**（Cloud VM 已內建）：`node scripts/minify-pe55-style.mjs` — 透過 `npx clean-css-cli@5.3.3` 壓縮四支主檔的第一個 `<style>`；需網路下載 npx 套件；**會寫回檔案**。
- **Windows 每小時提醒**：`scripts/Register-BaselineReminderTask.ps1`（Linux Cloud 通常不需要）。

### Git

- 主線：`origin/main`；換機先 `git pull`。
- 還原基線：`git fetch origin` 後 `git checkout pe55-feature-baseline-202604201200 -- 貼官網用/行程特色_貼上版.html 貼官網用/行程特色_開發版.html`。
- 提交時**勿** `git add -A`（避免大圖／exe 進遠端）。

### 真實 E2E（本 repo 無法在 VM 內完成）

需 **tcawg.com 後台帳密** 貼上 `行程特色_貼上版.html` 並發布，再對照 LIM15D 官網頁（URL 見 `README.md`／`專案最新備註.md`），確認每日行程、地圖、頁尾仍正常。

### 無須啟動的服務

- 無 API、資料庫、docker compose。
- Cloud 啟動腳本僅做依賴刷新；本 repo **無** npm/pip 安裝步驟。

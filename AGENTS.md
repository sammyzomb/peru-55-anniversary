# AGENTS.md

## Cursor Cloud specific instructions

### 專案性質
本專案是**純靜態 HTML**（祕魯 55 周年「行程特色」CMS 區塊），**沒有套件管理器、沒有 lockfile、沒有 build／test／lint 管線**。VM 內已具備 Node.js 22 與 Python 3，無需安裝任何相依套件即可開發。檔案分工見 `README.md`；上線只貼 `貼官網用/行程特色_貼上版.html`，編輯以 `貼官網用/行程特色_開發版.html` 為主，CMS 禁忌與還原見 `貼官網用/行程特色_安全版_RULES.md`。

### 本機預覽／執行（最重要的非顯而易見點）
`貼官網用/行程特色_*.html` 是要貼進官網 CMS 的**片段**（根節點 `#pe55-cms-safe-root`），**本身不含 `<meta charset>`**。直接用一般靜態伺服器（例如 `python3 -m http.server`）開啟時，瀏覽器會**猜錯編碼而顯示亂碼（mojibake）**。

本機預覽請改用會送出 `text/html; charset=utf-8` 的伺服器，例如：

```python
# 存成 /tmp/serve.py 後執行 python3 /tmp/serve.py（從 /workspace 啟動）
import http.server, socketserver
class H(http.server.SimpleHTTPRequestHandler):
    def guess_type(self, p):
        t = super().guess_type(p)
        return t + "; charset=utf-8" if t.startswith("text/") and "charset" not in t else t
socketserver.TCPServer(("", 8000), H).serve_forever()
```

之後於瀏覽器開啟（檔名為中文需 URL encode），例如貼上版：
`http://localhost:8000/%E8%B2%BC%E5%AE%98%E7%B6%B2%E7%94%A8/%E8%A1%8C%E7%A8%8B%E7%89%B9%E8%89%B2_%E8%B2%BC%E4%B8%8A%E7%89%88.html`
這只是本機預覽的處置，**不要**為了預覽而修改片段檔（正式 CMS 頁面已宣告 UTF-8）。頁面內嵌的 YouTube 在自動化環境可能顯示「Sign in to confirm you're not a bot」，屬第三方限制，非頁面壞掉。

### 可選的「build」工具
`scripts/minify-pe55-style.mjs`（`node scripts/minify-pe55-style.mjs`）會壓縮各 HTML 內**第一個 `<style>`** 區塊。它透過 `npx clean-css-cli@5.3.3` 執行（**需要網路**首次下載），且會**就地改寫**目標 HTML 檔；非必要流程，純屬手動優化，跑完若不採用請 `git checkout -- 貼官網用/` 還原。

### 不適用於本環境者
`scripts/*.ps1` 為 Windows 工作排程器的提醒腳本，Linux/Cloud 環境無關。

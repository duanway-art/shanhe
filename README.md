# 一路山河 · Mahjong Puzzle: Scenic Journey

《一路山河》iPhone 遊戲的五語官網。公開網站原始碼在 `dist/`，不含 iOS 工程或安裝包。

- 支援繁體中文、简体中文、English、日本語、한국어。
- 官網包含遊戲介紹、玩法、五章地圖及聯絡支援。
- `/privacy/`、`/terms/`、`/purchase/` 分別為隱私政策、使用條款及 App 內購買條款。

## 預覽與部署

在儲存庫根目錄執行 `python3 -m http.server 8080 --directory dist` 預覽。Cloudflare Pages 的建置指令留空，輸出目錄為 `dist`，不需要安裝套件。修改條款時，同步更新 iOS App 內的對應版本。

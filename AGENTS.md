# classroom-tools — AGENTS.md

## 專案入口

專案名稱：classroom-tools
專案用途：班級互動工具工作模式與 Firebase / Obsidian / GitHub 連接練習
主要工作目錄：C:\Users\阿謀\OneDrive - 輔英科技大學 Fooyin University\文件\連接Github與Obsidian
GitHub repo：待建立
預設 branch：main

## Obsidian 對應筆記

Obsidian vault：C:\Users\阿謀\OneDrive - 輔英科技大學 Fooyin University\文件\連接Github與Obsidian\ObsidianVault
專案駕駛艙：classroom-tools/project-workflow.md
收工時優先更新：classroom-tools/project-workflow.md

> 注意：專案駕駛艙是 Obsidian vault 裡的一篇筆記，不是工作資料夾裡的 Markdown 檔。

## 工作桌 + 三個家

- 工作桌：C:\Users\阿謀\OneDrive - 輔英科技大學 Fooyin University\文件\連接Github與Obsidian
- GitHub：待建立正式專案 repo；目前保留測試 repo `w6591chu-hub/codex-github-test`
- Obsidian：C:\Users\阿謀\OneDrive - 輔英科技大學 Fooyin University\文件\連接Github與Obsidian\ObsidianVault + classroom-tools/project-workflow.md
- Firebase：my-teaching-tools-ccadf

## 同步規則

開工時：
- 使用 `startup-sync` 流程
- 讀本檔
- 讀 Obsidian 駕駛艙
- 檢查 Git 狀態
- 不自動 pull / commit / push

收工時：
- 使用 `shutdown-sync` 流程
- 更新 Obsidian 駕駛艙
- 如規則、路徑、專案邊界改變才更新本檔
- 需要時 commit + push GitHub

新專案初始化時：
- 使用 `project-init-sync` 流程
- 已存在專案只補缺口，不覆蓋 Firebase、Obsidian、GitHub 設定

## 主要檔案

入口檔：待建立第一個教學工具時補上
設定檔：firebase.json、firestore.rules、.firebaserc、AGENTS.md
部署位置：待確認；若使用 GitHub Pages，建議建立公開 repo

## 不要做

- 不要把每日進度寫進 AGENTS.md
- 不要自動納入無關 git 變更
- 不要把 API key、token、密碼寫進 repo
- 不要儲存學生姓名；正式資料只用座號與班級代號
- 不要把 `.codex/`、`.agents/`、`.env`、憑證或密碼提交到 GitHub

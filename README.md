# classroom-tools

班級互動工具工作模式專案，用來連接 Codex、GitHub、Obsidian 與 Firebase Firestore。

## 目前狀態

- GitHub CLI 已登入
- GitHub Pages 首頁：`index.html`
- Obsidian vault 已建立
- Firebase project 已設定：`my-teaching-tools-ccadf`
- Firestore rules 已部署
- Firebase MCP 與 Obsidian MCP 已設定

## 主要檔案

- `AGENTS.md`：Codex 專案規則與工作流程
- `index.html`：GitHub Pages 首頁
- `firestore.rules`：Firestore 安全規則
- `firebase.json`：Firebase 專案設定
- `.firebaserc`：Firebase project alias

## 工作節奏

- 開始工作時說：`開工`
- 結束工作時說：`收工`
- 初始化或補專案缺口時說：`新專案初始化`

## 安全原則

- 不提交 `.env`、API key、token、密碼或 Admin 憑證
- 學生資料只使用座號與班級代號，不存真名
- 測試用公開 Firestore 規則只限 demo，正式服務要改成登入、班級碼或教師管理條件

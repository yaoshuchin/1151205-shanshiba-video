# PROJECT_NOTES.md — 專案進度筆記

## 目前進度
- **2026-12-05**：
  - 安裝 `mathruffian-dot/claude-motion-explainer` 三項技能（`motion-explainer`、`motion-design`、`review-loop`）至 `C:\Users\Administrator\.agents\skills\`。
  - 安裝並驗證工具環境：`hyperframes` (`0.10.15`)、Python 套件（`pillow`、`fonttools`、`brotli`、`edge-tts`）、HyperFrames 官方核心技能（`hyperframes`、`hyperframes-cli`、`hyperframes-registry`、`media-use`、`reverse-any-video`、`style-sampling`）。
  - 針對 Windows 11 + HyperFrames 0.10.15 進行環境適配：新增純 Python 版 `fetch_fonts.py`，並於 `motion-explainer/SKILL.md` 補上 PowerShell 與新版 HyperFrames 對接說明。
  - 擷取並整理研習 Padlet 看板內容至 `docs/padlet-resources.md`。
  - 完成專案初始化（`ANTIGRAVITY.md`、`README.md`、`.gitignore`、`PROJECT_NOTES.md`、`FILE_INDEX.md`）與 Git / GitHub 儲存庫設定。
  - 將 GitHub 儲存庫轉為 Public，新增 `index.html` 並啟用 GitHub Pages。
  - 完整複刻「2026 晶盛科技線上研習｜AI Agent 教學影片」Padlet 看板（11 區段、31 則貼文）至 `index.html` 與 `assets/board.enc.json`，並以原生 Web Crypto API（PBKDF2 + AES-256-GCM）建置內部資源門禁保護，通過本機加解密驗證與資安檢查後推送部署。

## 下一步
- 等待使用者指示要製作的第一支教學影片主題（例如：英語迷思〈為什麼 Does she likes 多了一個 s 就錯了？〉、水循環、或自訂主題）。
- 確認未來 GitHub Pages 展示頁的呈現方式（單支影片展示或研習成果入口頁）。

## 踩坑與注意事項
- **HyperFrames 0.10.15 技能變更**：`faceless-explainer` 已被官方退役並整併進核心 `hyperframes` 技能；建案改用 `hyperframes init <dir> --skip-skills --skill=hyperframes`。
- **Windows 無 `bash` 在 PATH**：下載字型請使用 `python C:\Users\Administrator\.agents\skills\motion-explainer\scripts\fetch_fonts.py <project>`。
- **HyperFrames `skills update` 在 Windows 的 `npx` 偵測問題**：若 CLI 報 `npx not found`，可直接用 `npx --yes skills@1.5.13 add https://github.com/heygen-com/hyperframes ...` 更新。
- **GitHub Pages 與私有儲存庫**：私有儲存庫啟用 GitHub Pages 需視 GitHub 帳號方案而定，部署前可再確認是否改為公開或使用對應方案。

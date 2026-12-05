# ANTIGRAVITY.md — 1151205三師爸影片製作

## 專案資訊
- **專案名稱**：1151205三師爸影片製作
- **用途**：2026 晶盛科技線上研習｜AI Agent 教學影片製作與展示工作區
- **本機路徑**：`c:\antigravity\1151205三師爸影片製作`
- **GitHub 儲存庫**：`yaoshuchin/1151205-shanshiba-video`（Public）
- **部署目標**：GitHub Pages（`https://yaoshuchin.github.io/1151205-shanshiba-video/`）
- **參考看板**：[2026 晶盛科技線上研習｜AI Agent 教學影片](https://padlet.com/qianyikeji1/2026-ai-agent-s0263rsf99ftv7buw9wg)

## 資安與保密規則
- 嚴禁在任何檔案、註解、設定檔、README、筆記或 Git Commit Message 中寫入 API Key、Token、個人隱私資料或通行金鑰明文。
- 若需在展示網頁加入門禁保護，一律採用原生 Web Crypto API（SHA-256 雜湊或 PBKDF2 + AES-256-GCM 密文封裝），原始碼零明文儲存。

## 本機開發與影片製作環境（Windows 11）
- **HyperFrames CLI**：`0.10.15`（已整併原 `faceless-explainer` 至核心 `hyperframes` 技能）
- **已安裝技能（`C:\Users\Administrator\.agents\skills\`）**：
  - `motion-explainer`、`motion-design`、`review-loop`
  - `hyperframes`、`hyperframes-cli`、`hyperframes-registry`、`media-use`、`reverse-any-video`、`style-sampling`
- **Python 套件**：Python 3.12.6 + `pillow`、`fonttools`、`brotli`、`edge-tts`
- **硬體與旁白建議（`hw_check.py` 實測）**：
  - 12 核心 CPU / 63.5 GB RAM / Quadro P1000（4 GB VRAM）
  - 旁白引擎預設使用 `edge-tts`（台灣口音：`zh-TW-HsiaoChenNeural`、`zh-TW-HsiaoYuNeural`、`zh-TW-YunJheNeural`）
  - 渲染參數：`--workers auto`，審查一律用 `--quality draft`，定稿才用 `--quality high`
  - 字型下載（免 `bash`）：`python C:\Users\Administrator\.agents\skills\motion-explainer\scripts\fetch_fonts.py <project>`

## 每次對話工作規範
1. **開工**：讀取 `ANTIGRAVITY.md`、`PROJECT_NOTES.md`、`FILE_INDEX.md` 並檢查 `git status`。
2. **收工**：更新 `PROJECT_NOTES.md`（完成事項、下一步、踩坑）與 `FILE_INDEX.md`（若有新增或異動檔案），確認無敏感資料後再 commit + push。

# 1151205 三師爸 AI Agent 教學影片製作

2026/12/05「晶盛科技線上研習｜AI Agent 教學影片」專案工作區，整合 **HyperFrames** + `motion-explainer` / `motion-design` / `review-loop` 工作流，用於製作帶繁體中文旁白、逐句字幕與三色主題的教學解說動畫，並支援後續網頁展示與部署。

## 專案結構

請參閱 [FILE_INDEX.md](FILE_INDEX.md) 取得完整檔案索引。

- `ANTIGRAVITY.md` — 專案規則、環境設定與工作規範
- `PROJECT_NOTES.md` — 專案進度紀錄、下一步與踩坑筆記
- `FILE_INDEX.md` — 檔案索引總表
- `docs/padlet-resources.md` — 研習 Padlet 看板資源與提示詞整理
- `videos/` — 各支教學動畫專案目錄（預留）

## 環境需求（已於本機完成設定）

- Node.js 22+（實測 `v26.13.1`）與 `hyperframes`（`0.10.15`）
- Python 3.12+（`pillow`、`fonttools`、`brotli`、`edge-tts`）
- FFmpeg / FFprobe（`8.1.2`）
- Google Chrome（HyperFrames 渲染引擎）

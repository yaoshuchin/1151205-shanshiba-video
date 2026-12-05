# Padlet 研習資源整理

- **來源看板**：[複製自 2026 晶盛科技線上研習｜AI Agent 教學影片](https://padlet.com/qianyikeji1/2026-ai-agent-s0263rsf99ftv7buw9wg)
- **擷取日期**：2026-12-05

## 1. 提示詞區
1. **專案初始化與進度／索引提示詞**：請 AI 根據專案做初始化並建立初始化檔案，在每次對話後儲存重要資料，確保各對話掌握專案進度並建立檔案索引以利查找對應檔案。
2. **英語迷思原理解說動畫提示詞**：
   - 主題：〈為什麼 Does she likes 多了一個 s 就錯了？〉（國小 5–6 年級、約 75 秒、16:9）
   - 視覺比喻：第三人稱單數「發光徽章」與 Do / Does / Doesn't「吸星大法」吸走 `-s`，含 2 題快問快答。
   - 技術規格：`motion-explainer`、`edge-tts` 台灣口音（如 `zh-TW-HsiaoChenNeural`）、繁體中文逐句高亮字幕、高對比三色（`#121212` / `#F2F0EA` / `#FF7A1A`）、源石黑體粗體。

## 2. 課程導覽與三大主題
- **課程時程（180 分鐘）**：開場與課前投票 (15m) → 第一部分：純動畫教學影片 (45m) → 休息 (10m) → 第二部分：Google Flow 人物與故事影片 (40m) → Google Vids 整合剪輯 (40m) → 第三部分：影片結合教學與進階示範 (30m)。
- **第一部分｜純動畫教學影片**：
  - `motion-explainer`：https://github.com/mathruffian-dot/claude-motion-explainer
  - `motion-explainer-images`：https://github.com/mathruffian-dot/claude-motion-explainer-images
  - `SOIL Motion Deck`：https://github.com/mathruffian-dot/soil-motion-deck
  - `Teacher Video Workshop`：https://github.com/mathruffian-dot/teacher-video-workshop
  - 示範主題：水循環動畫（純圖形/箭頭/標籤，無人物）、高中地理〈等高線地形圖判讀〉55 秒（3D three.js）。
- **第二部分｜人物與故事影片**：
  - Google Flow（[說明](https://support.google.com/flow/answer/16353333?hl=zh-Hant)）與 Google Vids（[入門](https://support.google.com/docs/answer/15082958?hl=zh-Hant) / [方案資格](https://support.google.com/docs/answer/15609411?hl=zh-Hant)）
  - 三師爸短片工作流：`shanshiba-workflow-flow`（https://github.com/mathruffian-dot/shanshiba-workflow-flow）
  - 示範作品：〈竹藪中〉（4:34）、〈孔乙己〉（4:26）。
- **第三部分｜教學應用與進階示範**：
  - 翻轉教學（課前看、課中做、課後回饋）、影片搭配學習單（看前預測、看中記錄、看後比較）、影片搭配教學活動（情境引入 → 原理探索 → 小組任務 → 分享回饋）。

## 3. 進階工具與規格 Repo 參考
- **影片規格與工作包**：`codex-video-specs`、`claude-video-specs-lite`、`claude-video-specs`、`claude-code-video-kit`
- **字幕與後製**：`audio-to-srt`、`2026-YouTube`、`claude-code-youtube-workflow`、`chatgpt-codex-youtube-workflow`
- **進階影片素材**：`claude-motion-explainer-video`、`shanshiba-workflow-colab`

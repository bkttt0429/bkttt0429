![BK · unlimited. 黑白棋子落在橘色棋盤上。Research on State-of-the-Art Time Series Models](https://raw.githubusercontent.com/bkttt0429/bkttt0429/fc9e685cc1b8da6d8b25ea6ed1f35ee4c4b274af/board.svg)

# About me

I’m a member of [Orange Lab](https://github.com/NCHU-Orange-Lab) in the Department of Management Information Systems at National Chung Hsing University (NCHU). My research focuses on reducing the computational cost of state-of-the-art time series models.

## AI CUP 2026 · 圍棋

在[秋季賽「圍棋棋力與風格預測」](https://www.aicup.tw/ai-cup-2026-competition)中，我們用 **Python、PyTorch 和 KataGo** 回答了兩個問題。

| 任務與隊伍 | Private Leaderboard |
| :-- | :-- |
| [玩家辨識](https://github.com/bkttt0429/AI_CUP_2026-2)<br>TEAM_11820 | **第 1 名**<br>0.9341401 |
| [棋力預測](https://github.com/bkttt0429/AI_CUP_2026-1)<br>TEAM_11819 | **第 5 名**<br>0.7902471 |

**競賽一｜誰下的棋？** 在 [Go player identification](https://github.com/bkttt0429/AI_CUP_2026-2/blob/main/docs/PID_FINAL_NUMBERS.md) 中，我們把多局棋的落子習慣和候選玩家的棋譜比對，列出最可能的五位玩家。

**競賽二｜棋力有多強？** 在 [Go rank prediction](https://github.com/bkttt0429/AI_CUP_2026-1/blob/main/docs/FINAL_PIPELINE.md) 中，我們分析每位玩家的 5 到 20 局棋，結合雙方的落子資訊，從十個等級中預測這位玩家的棋力。

## Local-first AI

### [GemmaFit](https://github.com/bkttt0429/GemmaFit) · 運動回饋

這款 Android App 用 MediaPipe Pose 分析動作，讓使用者從摘要回到對應的影片畫面。即時提示由規則判斷，運動結束後才由手機上的 Gemma 4 整理摘要。鏡頭看不清楚時，App 會說明哪些動作無法判斷。

`Kotlin` `Jetpack Compose` `MediaPipe` `LiteRT-LM` · [介面截圖](https://github.com/bkttt0429/GemmaFit#demo-screenshots) · [測試紀錄](https://github.com/bkttt0429/GemmaFit/blob/main/docs/benchmark/README.md)

### [Verbeam](https://github.com/bkttt0429/Verbeam-) · 桌面翻譯

讀論文、看字幕或玩遊戲時，可以用同一份詞彙表統一譯名。Verbeam 整合螢幕 OCR、網頁和文件翻譯，可選擇在本機執行模型或呼叫外部 API。

`C#` `.NET` `Avalonia` `OCR` · [啟動桌面版](https://github.com/bkttt0429/Verbeam-#run) · [Ollama 設定](https://github.com/bkttt0429/Verbeam-/blob/main/docs/setup-ollama.md)

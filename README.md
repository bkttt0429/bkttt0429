![BK · unlimited. 黑白棋子落在橘色棋盤上。Research on State-of-the-Art Time Series Models](https://raw.githubusercontent.com/bkttt0429/bkttt0429/fc9e685cc1b8da6d8b25ea6ed1f35ee4c4b274af/board.svg)

# About me

I’m a member of [Orange Lab](https://github.com/NCHU-Orange-Lab) in the Department of Management Information Systems at National Chung Hsing University (NCHU). My research focuses on reducing the computational cost of state-of-the-art time series models.

## [AI CUP 2026](https://github.com/bkttt0429/AI_CUP_2026-2) · Go Player Identification

Our team, **TEAM_11820**, ranked **1st on the private leaderboard** with a score of **0.9341401**. We analyzed patterns in Go moves to identify the five most likely players for each set of games. For the first 800 cases, we combined gameplay statistics with learned representations of individual games. For the remaining 800, we combined predictions from 136 sequence models.

[Reproduction Guide](https://github.com/bkttt0429/AI_CUP_2026-2#5-重現) · [Model Ensemble & Results](https://github.com/bkttt0429/AI_CUP_2026-2/blob/main/docs/PID_FINAL_NUMBERS.md)

## [AI CUP 2026](https://github.com/bkttt0429/AI_CUP_2026-1) · Go Rank Prediction

Our team, **TEAM_11819**, ranked **5th on the private leaderboard** with a score of **0.7902471**. We predicted each player’s rank across 10 skill levels using 5 to 20 games per player. We used KataGo to analyze both players’ moves, combined estimates from 24 models, and refined the predictions using information about opponents.

[Reproduction Guide](https://github.com/bkttt0429/AI_CUP_2026-1#4-重現與核對) · [Prediction Pipeline](https://github.com/bkttt0429/AI_CUP_2026-1/blob/main/docs/FINAL_PIPELINE.md) · [Model Weights](https://github.com/bkttt0429/AI_CUP_2026-1#5-權重)

## Local-first AI

### [GemmaFit](https://github.com/bkttt0429/GemmaFit) · 運動回饋

這款 Android App 用 MediaPipe Pose 分析動作，讓使用者從摘要回到對應的影片畫面。即時提示由規則判斷，運動結束後才由手機上的 Gemma 4 整理摘要。鏡頭看不清楚時，App 會說明哪些動作無法判斷。

`Kotlin` `Jetpack Compose` `MediaPipe` `LiteRT-LM` · [介面截圖](https://github.com/bkttt0429/GemmaFit#demo-screenshots) · [測試紀錄](https://github.com/bkttt0429/GemmaFit/blob/main/docs/benchmark/README.md)

### [Verbeam](https://github.com/bkttt0429/Verbeam-) · 桌面翻譯

讀論文、看字幕或玩遊戲時，可以用同一份詞彙表統一譯名。Verbeam 整合螢幕 OCR、網頁和文件翻譯，可選擇在本機執行模型或呼叫外部 API。

`C#` `.NET` `Avalonia` `OCR` · [啟動桌面版](https://github.com/bkttt0429/Verbeam-#run) · [Ollama 設定](https://github.com/bkttt0429/Verbeam-/blob/main/docs/setup-ollama.md)

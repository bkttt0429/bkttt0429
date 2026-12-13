![BK · unlimited. 黑白棋子落在橘色棋盤上。Machine learning / Local-first AI](./board.svg)

# 嗨，我是 BK

我在國立中興大學資管系（NCHU MIS），也是 [Orange Lab](https://github.com/NCHU-Orange-Lab) 的一員。我喜歡從一連串動作裡找線索。看幾盤圍棋，能認出同一位棋手嗎？看一段運動影片，手機能指出哪個動作值得回看嗎？

## AI CUP 2026 · 圍棋棋力與風格預測

同樣是棋譜，我們用 **Python、PyTorch 和 KataGo** 回答了兩個不同的問題。

| [秋季賽](https://www.aicup.tw/ai-cup-2026-competition) | Private Leaderboard |
| :-- | :-- |
| [競賽一 · 玩家辨識](https://github.com/bkttt0429/AI_CUP_2026-2)<br>TEAM_11820 | **第 1 名**<br>0.9341401 |
| [競賽二 · 棋力預測](https://github.com/bkttt0429/AI_CUP_2026-1)<br>TEAM_11819 | **第 5 名**<br>0.7902471 |

**誰下的棋？** 在 [Go player identification](https://github.com/bkttt0429/AI_CUP_2026-2/blob/main/docs/PID_FINAL_NUMBERS.md) 中，我們把多局棋的落子習慣和候選玩家的棋譜比對，列出最可能的五位玩家。

**棋力有多強？** 在 [Go rank prediction](https://github.com/bkttt0429/AI_CUP_2026-1/blob/main/docs/FINAL_PIPELINE.md) 中，我們分析每位玩家的 5 到 20 局棋，結合雙方的落子資訊，從十個等級中預測這位玩家的棋力。

## Local-first AI · 手機與桌面工具

### [GemmaFit](https://github.com/bkttt0429/GemmaFit) · Android 運動回饋

用 MediaPipe Pose 分析動作，讓使用者從摘要回到對應的影片畫面。即時提示由規則判斷，運動結束後才由手機上的 Gemma 4 整理摘要。鏡頭看不清楚時，App 會說明哪些動作無法判斷。

`Kotlin` `Jetpack Compose` `MediaPipe` `LiteRT-LM` · [介面截圖](https://github.com/bkttt0429/GemmaFit#demo-screenshots) · [測試紀錄](https://github.com/bkttt0429/GemmaFit/blob/main/docs/benchmark/README.md)

### [Verbeam](https://github.com/bkttt0429/Verbeam-) · 桌面翻譯工作區

讀論文、看字幕或玩遊戲時，可以用同一份詞彙表統一譯名。Verbeam 整合螢幕 OCR、網頁和文件翻譯，可選擇在本機執行模型或呼叫外部 API。

`C#` `.NET` `Avalonia` `OCR` · [啟動桌面版](https://github.com/bkttt0429/Verbeam-#run) · [Ollama 設定](https://github.com/bkttt0429/Verbeam-/blob/main/docs/setup-ollama.md)

![BK · unlimited. 黑白棋子落在橘色棋盤上。Research on State-of-the-Art Time Series Models](https://raw.githubusercontent.com/bkttt0429/bkttt0429/fc9e685cc1b8da6d8b25ea6ed1f35ee4c4b274af/board.svg)

# About me

I’m a member of [Orange Lab](https://github.com/NCHU-Orange-Lab) in the Department of Management Information Systems at National Chung Hsing University (NCHU). My research focuses on reducing the computational cost of state-of-the-art time series models.

## [AI CUP 2026](https://github.com/bkttt0429/AI_CUP_2026-2) · Go Player Identification

<img align="right" width="20%" src="./art/player.svg" alt="A Go stone under a magnifying glass">

Our team, **TEAM_11820**, ranked **1st on the private leaderboard** with a score of **0.9341401**. We analyzed patterns in Go moves to identify the five most likely players for each set of games. For the first 800 cases, we combined gameplay statistics with learned representations of individual games. For the remaining 800, we combined predictions from 136 sequence models.

↗ [Reproduction Guide](https://github.com/bkttt0429/AI_CUP_2026-2#5-重現) · [Model Ensemble & Results](https://github.com/bkttt0429/AI_CUP_2026-2/blob/main/docs/PID_FINAL_NUMBERS.md)

## [AI CUP 2026](https://github.com/bkttt0429/AI_CUP_2026-1) · Go Rank Prediction

<img align="right" width="20%" src="./art/rank.svg" alt="Go stones on ascending steps">

Our team, **TEAM_11819**, ranked **5th on the private leaderboard** with a score of **0.7902471**. We predicted each player’s rank across 10 skill levels using 5 to 20 games per player. We used KataGo to analyze both players’ moves, combined estimates from 24 models, and refined the predictions using information about opponents.

↗ [Reproduction Guide](https://github.com/bkttt0429/AI_CUP_2026-1#4-重現與核對) · [Prediction Pipeline](https://github.com/bkttt0429/AI_CUP_2026-1/blob/main/docs/FINAL_PIPELINE.md) · [Model Weights](https://github.com/bkttt0429/AI_CUP_2026-1#5-權重)

## [GemmaFit](https://github.com/bkttt0429/GemmaFit) · On-Device Movement Coaching

<img align="right" width="20%" src="./art/gemmafit.svg" alt="A phone tracking a workout pose">

GemmaFit helps Android users review their workouts by linking feedback to specific moments in a video. Built with **Kotlin and Jetpack Compose**, the app uses **MediaPipe Pose** and a set of rules to give real-time feedback. When the camera view is unclear, it explains what it can’t assess. With the model installed, **Gemma 4** uses LiteRT-LM to summarize each session on the device.

↗ [Demo Screenshots](https://github.com/bkttt0429/GemmaFit#demo-screenshots) · [Benchmarks](https://github.com/bkttt0429/GemmaFit/blob/main/docs/benchmark/README.md)

## [Verbeam](https://github.com/bkttt0429/Verbeam-) · Local-First Desktop Translation

<img align="right" width="20%" src="./art/verbeam.svg" alt="A laptop translating between languages">

Verbeam keeps terminology consistent across research papers, subtitles, and games by letting users share a glossary across projects. Built with **C# and Avalonia on .NET**, it uses **optical character recognition (OCR)** to capture text from the screen and can also translate web pages and documents directly. Users can run translation models locally or connect to an external API.

↗ [Run the Desktop App](https://github.com/bkttt0429/Verbeam-#run) · [Ollama Setup](https://github.com/bkttt0429/Verbeam-/blob/main/docs/setup-ollama.md)

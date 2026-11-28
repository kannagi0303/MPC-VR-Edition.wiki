# Architecture and Design Overview / 架構與設計總覽

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

## Practical integration / 實用化整合

The purpose of Edition is to make useful existing technologies work together in everyday video playback. Research provides the basis for selecting a method; adapting its inputs, evaluating its behavior, and refining its resource and timing requirements make it usable. A method can be technically impressive and still be unsuitable for a particular video route.

Edition 的目的，是讓有用的既有技術能在日常影片播放中共同運作。研究提供方法選擇的依據；適配輸入、評估行為，並調整資源及時序需求，才使它具有實用價值。一項技術即使相當先進，也可能不適合特定影片路徑。

![System overview: analysis can inform several processing stages, while scheduling and ownership govern the complete route.](./assets/architecture-overview.png)

*System overview: analysis can inform several processing stages, while scheduling and ownership govern the complete route.*

*整體架構：分析資料可提供多個處理階段使用，而排程與所有權規則管理完整路徑。*

## Design choices at a glance / 主要設計取捨

| Need / 需求 | Approach / 方法 | Why / 理由 | Detail / 詳細章節 |
| --- | --- | --- | --- |
| Playback foundation / 播放基礎 | Extend MPC-VR / 擴充原版 | Retain existing player and processing paths / 沿用既有播放器及處理路徑 | [00–02](Edition-Architecture) |
| Motion / 運動 | DLSS MFG + optical flow / DLSS MFG 與光流 | Adapt game technology to decoded video and media timing / 適配影片來源及媒體時序 | [05](Frame-Generation) · [06](Optical-Flow-and-Motion) |
| Reconstruction / 重建 | DLSS SR / DLAA; retain VSR / 保留 VSR | Offer different quality and cost choices / 提供不同畫質與成本選擇 | [08](Super-Resolution-and-DLAA) |
| Scene information / 場景資訊 | Optional shared depth / 選用共用深度 | Provide additional information to compatible consumers / 供相容使用端取得額外資訊 | [09–10](Depth-Estimation) |
| Model runtime / 模型執行 | Native DirectML / 原生 DirectML | Keep deployment and runtime dependencies manageable / 控制部署及執行依賴 | [11](Native-DirectML-Integration) |
| Color / 色彩 | SVDLUT + temporal calibration + perceptual controls / 時序校正及感知強化 | Adapt learned image transforms to stable, adjustable video / 將學習式轉換適配至穩定可調的影片 | [12–19](Color-Science) |
| Timing / 時序 | PTS, lookahead, completed queue / 前瞻與成品佇列 | Reuse available media time and prioritize originals / 利用媒體時間並優先原幀 | [04](Frame-Timing-and-Presentation) · [20](Lookahead-and-Video-Buffer) |
| Responsiveness / 操作反應 | Bounded work and cancellation / 有界運算與取消 | Keep normal playback operations practical / 維持日常操作實用性 | [22](Performance-Optimization) · [23](Playback-Lifecycle) |

## Reading paths / 閱讀路徑

| Interested in / 想了解 | Read / 建議閱讀 |
| --- | --- |
| The renderer as a whole / 整體架構 | [00](Why-MPC-Video-Renderer) → [02](Edition-Architecture) → [03](Video-Processing-Pipeline) |
| Smooth motion / 流暢運動 | [04](Frame-Timing-and-Presentation) → [05](Frame-Generation) → [06](Optical-Flow-and-Motion) → [07](Repeat-Frame-Detection) |
| Image detail and depth / 細節與深度 | [08](Super-Resolution-and-DLAA) → [09](Depth-Estimation) → [10](Temporal-Depth-Processing) |
| Preferred color and tone / 偏好色彩及影調 | [12](Color-Science) → [14](SVDLUT) → [15](Temporal-Color-Calibration) → [16](Memory-Color) · [17](Skin-Tone) · [18](Adaptive-Tone) · [19](Depth-aware-Enhancement) |
| Maintaining or extending code / 維護或擴充程式 | [11](Native-DirectML-Integration) → [20](Lookahead-and-Video-Buffer) → [21](Temporal-Processing) → [22](Performance-Optimization) → [23](Playback-Lifecycle) → [26](Research-and-Validation) |
| Feature state / 功能狀態 | [25](Statistics-and-OSD) · [Current Boundaries](Current-Boundaries) |

## How to interpret this wiki / 如何閱讀本 Wiki

Each chapter starts with its design purpose, then develops the research context, integration choices and implementation details. Pinned source links allow the implementation to be checked. Historical experiments explain decisions; retained formulas and constants describe the implementation at the stated baseline. Conceptual figures and calculations are marked as illustrations. External research, engineering checks and playback observations have different evidential roles; [Chapter 26](Research-and-Validation) describes those roles.

每章先交代設計目的，再說明研究背景、整合取捨與實作細節。固定版本的原始碼連結可供查證。歷史實驗解釋決策理由；保留的公式及常數描述指定基準的實作。概念圖及計算範例會標示為示意。外部研究、工程檢查與實播觀察各有不同的證據用途，詳見 [第 26 章](Research-and-Validation)。

[Home / 首頁](Home) · [Technology Map / 技術索引](Technology-Map) · [Current Boundaries / 現行限制](Current-Boundaries)

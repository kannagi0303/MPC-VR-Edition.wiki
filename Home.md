# Technical Research & Practical Integration / 技術研究與實用化整合

MPC-VR-Edition focuses on the practical integration of existing technologies into real-time video playback. This wiki explains why each technology was selected, how it was adapted, and the trade-offs that shaped the implementation.

MPC-VR-Edition 著重將既有技術實用化整合至即時影片播放。本 Wiki 說明各項技術的選擇理由、適配方式，以及形成現行實作的取捨。

**Start here / 快速入口:** [Architecture and Design Overview / 架構與設計總覽](Architecture-and-Design-Overview) · [Technology Map / 技術索引](Technology-Map) · [Current Boundaries / 現行限制](Current-Boundaries)

## Reading the chapters / 閱讀方式

The chapters start from Edition 0.3.1. Chapters 04–06 cover 0.3.2 and link to the [original motion repair experiments](MFG-Motion-Repair). Passages marked **Development build** describe unpublished changes.

章節以 Edition 0.3.1 為基準，第 04–06 章涵蓋 0.3.2。[當時的修補實驗](MFG-Motion-Repair)保留完整比較。標示「開發版」的段落記錄尚未發布的變更。

- **Motion / 運動** — [MFG inputs / MFG 輸入](Frame-Generation) → [Vector correction / 向量校正](Optical-Flow-and-Motion) → [Full-frame interpolation / 全畫面光流補幀](Optical-Flow-Interpolation)
- **Color / 調色** — [Shot boundaries / 切鏡](Temporal-Color-Calibration) → [Lookahead / 預讀](Lookahead-and-Video-Buffer) → [Viewing and measurements / 觀感與量測](Research-and-Validation)

## Foundations / 基礎架構

- [00. Why MPC Video Renderer? / 為什麼選擇 MPC Video Renderer？](Why-MPC-Video-Renderer)
- [01. MPC Video Renderer Architecture / 原版架構](MPC-Video-Renderer-Architecture)
- [02. Edition Architecture / Edition 架構](Edition-Architecture)
- [03. Video Processing Pipeline / 影片處理管線](Video-Processing-Pipeline)
- [04. Frame Timing and Presentation / 畫格時序與呈現](Frame-Timing-and-Presentation)

## Image Reconstruction / 影像重建

- [05. Frame Generation / 補幀](Frame-Generation)
- [06. Optical Flow and Motion / 光流與運動](Optical-Flow-and-Motion)
- [06A. Optical Flow Interpolation / 全畫面光流補幀](Optical-Flow-Interpolation)
- [07. Repeat Frame Detection / 重複畫格辨識](Repeat-Frame-Detection)
- [08. Super Resolution and DLAA / 超解析度與 DLAA](Super-Resolution-and-DLAA)

## Depth / 深度研究

- [09. Depth Estimation / 深度估計](Depth-Estimation)
- [10. Temporal Depth Processing / 時序深度處理](Temporal-Depth-Processing)
- [11. Native DirectML Integration / 原生 DirectML 整合](Native-DirectML-Integration)

## Color Science / 色彩科學

- [12. Color Science / 色彩科學基礎](Color-Science)
- [13. Lookup Tables / 查找表](Lookup-Tables)
- [14. SVDLUT](SVDLUT)
- [15. Temporal Color Calibration / 時序色彩校正](Temporal-Color-Calibration)
- [16. Memory Color / 記憶色](Memory-Color)
- [17. Skin Tone / 膚色](Skin-Tone)
- [18. Adaptive Tone / 自適應影調](Adaptive-Tone)
- [19. Depth-aware Enhancement / 深度感知影像強化](Depth-aware-Enhancement)

## System Integration / 系統整合

- [20. Lookahead and Video Buffer / 前瞻處理與影片緩衝](Lookahead-and-Video-Buffer)
- [21. Temporal Processing / 時序處理](Temporal-Processing)
- [22. Performance Optimization / 效能最佳化](Performance-Optimization)
- [23. Playback Lifecycle / 播放生命週期](Playback-Lifecycle)
- [24. VR Projection / VR 投影](VR-Projection)
- [25. Statistics and OSD / 統計資訊與 OSD](Statistics-and-OSD)
- [26. Research and Validation / 研究與驗證](Research-and-Validation)

## Index / 索引

- [Technology Map / 技術索引](Technology-Map)
- [Project README / 安裝與使用說明](https://github.com/kannagi0303/MPC-VR-Edition)

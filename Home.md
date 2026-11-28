# MPC Video Renderer Edition

## Technical Documentation & Research / 技術文件與研究

This wiki explains the architecture, research, and implementation of MPC Video Renderer Edition. It starts with the original MPC Video Renderer and then describes the technologies added to Edition and how they work together during video playback.

The main subject is real-time video processing. The goal is to improve image quality and motion while keeping video timing correct and avoiding unnecessary GPU work. The project combines existing research and GPU technologies with its own playback, scheduling, and resource management methods.

For installation and settings, see the [project README](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/.github/README.md). This wiki focuses on how the renderer works, rather than how to use each setting.

本 Wiki 說明 MPC Video Renderer Edition 的架構、研究與實作。文件從原版 MPC Video Renderer 開始，再介紹 Edition 加入的各項技術，以及這些技術如何在影片播放過程中共同運作。

主要研究對象為即時影片處理。目標是在維持正確影片時序與避免不必要 GPU 運算的前提下，改善畫質與動態流暢度。專案結合既有研究、GPU 技術，以及自行設計的播放、排程與資源管理方式。

安裝與設定請參考 [專案 README](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/.github/README.md)。本 Wiki 著重渲染器的運作原理，而不是逐項說明設定方法。

## Architecture at a glance / 架構概覽

```mermaid
flowchart TD
    A[DirectShow video decoder] --> B[Original MPC-VR foundation]
    B --> C[Edition video processing]
    C --> D[Frame scheduling and presentation]
    D --> E[Display]
    F[Depth and motion analysis] -.-> C
    G[Color and tone analysis] -.-> C
    H[DLSS and RTX video technologies] -.-> C
```

The diagram shows the main areas of the renderer. It is not a fixed execution order. See the architecture and pipeline chapters for the conditions that select each path.

此圖呈現渲染器的主要技術領域，並非固定的執行順序。各路徑的選擇條件請參考架構與處理管線章節。

## Contents / 目錄

| Chapter / 章節 | Subject / 主題 |
| --- | --- |
| [01. MPC Video Renderer Architecture](MPC-Video-Renderer-Architecture) | DirectShow, D3D9, D3D11, video processors, shaders / 原版架構與基礎處理 |
| [02. Edition Architecture](Edition-Architecture) | Hybrid GPU processing, timing, buffering, resource ownership / 混合 GPU 架構、時序與資源管理 |
| [03. Video Processing Pipeline](Video-Processing-Pipeline) | Processing order, preparation and fallback / 處理順序、預先準備與回退路徑 |
| [04. Frame Timing and Presentation](Frame-Timing-and-Presentation) | PTS, display cadence and original-frame priority / 時間戳、顯示節奏與原始畫格優先 |
| [05. Frame Generation](Frame-Generation) | MFG, GPU interop / 補幀與跨 API 整合 |
| [06. Optical Flow and Motion](Optical-Flow-and-Motion) | NVOFA, validation and motion refinement / 光流、驗證與運動細化 |
| [07. Repeat Frame Detection](Repeat-Frame-Detection) | Difference metrics and cadence / 差異指標與節奏 |
| [08. Super Resolution and DLAA](Super-Resolution-and-DLAA) | Temporal reconstruction, SR and DLAA / 時序重建與超解析度 |
| [Technology Map](Technology-Map) | Research topics, technology origins and source files / 技術來源與原始碼索引 |

## Reading the documentation / 閱讀方式

- **Upstream / 原版:** behavior inherited from MPC Video Renderer.
- **External technology / 外部技術:** models, APIs, SDKs and published methods used by the project.
- **Edition implementation / Edition 實作:** integration, policies and algorithms found in Edition source code.
- **Research reference / 研究參考:** relevant literature; a reference is not automatically proof that its algorithm was implemented.
- **Limitations / 限制:** supported routes, fallback behavior and open questions.

Within each content block, English paragraphs appear first, followed by the corresponding Traditional Chinese paragraphs in the same order. A new heading, diagram, table, equation or code block starts a new reading block. Diagrams use English labels for both language versions. Code, equations and references are shared. Implementation claims refer to the source revision listed in each chapter; diagrams may simplify conditional routes.

同一內容區塊先完整排列英文段落，再依相同順序排列對應繁體中文段落。新標題、圖表、表格、公式或程式碼開啟新的閱讀區塊。兩種語言共用英文圖表、程式碼、公式及參考資料。實作說明以各章所列的原始碼版本為準；圖表可能簡化條件式處理路徑。

## Source baseline / 原始碼基準

| Project / 專案 | Version / 版本 | Source / 原始碼 |
| --- | --- | --- |
| MPC Video Renderer | 0.11.1 (2636) | [`6be828b`](https://github.com/Aleksoid1978/VideoRenderer/commit/6be828bfc415aa72286862e6e262eb652abd9a53) |
| MPC Video Renderer Edition | 0.3.1 | [`240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89) |

The Edition baseline is Windows x64. Its extended features use the D3D11 renderer path. Actual behavior depends on the video format, driver, hardware, settings, and playback state.

The optional Apple Depth Pro 2 resources are subject to the [Apple model license](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/licenses/LICENSE-Apple-DepthPro2.txt) and are disabled by default. See the [model documentation](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/models/README.md).

Edition 的基準環境為 Windows x64，擴充功能使用 D3D11 渲染路徑。實際行為取決於影片格式、驅動程式、硬體、設定及播放狀態。

選用的 Apple Depth Pro 2 資源受 [Apple 模型授權](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/licenses/LICENSE-Apple-DepthPro2.txt) 規範，預設停用。請參考 [模型文件](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/models/README.md)。

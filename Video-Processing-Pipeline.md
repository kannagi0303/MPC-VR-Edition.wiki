# 03. Video Processing Pipeline

影片處理管線

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

## 3.1 A conditional pipeline / 條件式管線

Edition does not have a single processing order for every video. `PrepareEditionRender()` prepares geometry, projection and the render target. `RenderEditionVideo()` selects native-size MFG or the regular processing route according to feature settings, source format, output format and current playback state. An optional processing stage may be bypassed if its conditions are not met.

Edition 並非對所有影片使用同一套處理順序。`PrepareEditionRender()` 準備幾何、投影與渲染目標；`RenderEditionVideo()` 依功能設定、來源格式、輸出格式與目前播放狀態，選擇原生尺寸 MFG 或一般處理路徑。不符合條件的選用處理階段可能被略過。

```mermaid
flowchart TD
    A[Decoded picture] --> B[Source preparation and optional projection]
    B --> C{Eligible native-size MFG?}
    C -->|Yes| D[Native RGB preparation]
    D --> E[MFG]
    E --> F[Post-MFG scaling / processing]
    C -->|No| G[Regular picture processing]
    G --> H{MFG ready and eligible?}
    H -->|Yes| I[MFG on processed picture]
    H -->|No| J[Original picture]
    F --> K[Composition and presentation]
    I --> K
    J --> K
```

This diagram describes route selection. Color enhancement, depth, overlays and post-processing are intentionally not shown as unconditional boxes. Their placement and reuse depend on the selected route.

此圖描述路徑選擇。色彩強化、深度、疊加層及後處理刻意不畫成必經階段；它們的處理位置與資源共用方式取決於選定路徑。

## 3.2 Source preparation / 來源準備

The video processor first needs a picture in a usable format. The original MPC-VR processing path provides color reconstruction, color-space conversion, cropping and other basic operations. For supported VR sources, `PrepareJvrFrame()` can produce a projected picture before the extended processing path. If projection fails, the decoded source remains available.

影片處理器首先需要可使用格式的影像。原版 MPC-VR 路徑提供色度重建、色彩空間轉換、裁切及其他基本操作。對支援的 VR 來源，`PrepareJvrFrame()` 可在擴充處理路徑前產生投影畫面。若投影失敗，解碼來源仍可使用。

Source resolution, processing resolution and presentation geometry are not always the same. The processing picture may be detached from the current window dimensions; presentation then applies the current window geometry. This is important during resizing because a window change should not automatically require all video analysis to restart.

來源解析度、處理解析度與呈現幾何不一定相同。處理影像可與目前視窗尺寸分離，再由呈現端套用目前的視窗幾何。這對視窗縮放十分重要，因為視窗改變不應自動要求所有影片分析重新開始。

## 3.3 Analysis paths / 分析路徑

The main video path and the analysis path serve different purposes. Depth estimates provide a scene structure signal, motion analysis describes changes between pictures, and color analysis prepares parameters used for picture enhancement. On supported paths, these results can be prepared before they are needed.

主要影片路徑與分析路徑具有不同目的。深度估計提供場景結構資訊，運動分析描述畫格間的變化，色彩分析則準備影像強化所需的參數。在支援的路徑中，這些結果可在使用前提前準備。

```mermaid
flowchart TD
    A[Original picture and PTS] --> B[Native RGB picture]
    A --> C[Decoded-frame analysis]
    B --> D[Depth analysis]
    B --> E[SVDLUT and luma analysis]
    B --> F[SR input preparation]
    D -.-> G[Compatible depth consumers]
    E -.-> H[Video enhancement]
    F -.-> I[DLSS SR / DLAA]
    C -.-> J[Cadence / motion decisions]
```

The analysis picture may be smaller than the video. The current optional Depth Pro 2-S resource uses a 352 × 192 W4 configuration, while the SVDLUT model interface uses a 256 × 256 input. Neither number describes the final picture resolution.

分析影像可以小於原影片。目前選用的 Depth Pro 2-S 資源使用 352 × 192 W4 設定；SVDLUT 模型介面使用 256 × 256 輸入。這些數字皆不是最終影片的畫面解析度。

## 3.4 Video enhancement / 影片強化

The SDR enhancement layer contains SVDLUT color grading, Adaptive Tone, Memory Color and Skin Tone. The perceptual color shader can use a fused path; its raw-B branch applies the calibrated grade, then Adaptive Tone, followed by the joint memory-color and skin-tone operation. A separate optional far-dimming mask can affect the final color when valid depth is available.

SDR 強化層包含 SVDLUT 色彩映射、Adaptive Tone、Memory Color 與 Skin Tone。感知色彩 Shader 可使用融合路徑；其 Raw B 分支先套用校正後的色彩映射，再處理 Adaptive Tone，之後執行聯合記憶色及膚色運算。在具有有效深度時，另外的選用遠景微暗化遮罩可作用於最終色彩。

```mermaid
flowchart LR
    A[Original RGB] --> B[Calibrated SVDLUT grade]
    B --> C[Adaptive Tone]
    C --> D[Memory Color / Skin Tone]
    D --> E[Optional far dimming]
    E --> F[Enhanced RGB]
    A -.-> D
    G[Depth-derived mask] -.-> E
```

This is the logical composition inside the supported enhancement shader, not a list of separate full-resolution GPU passes. Individual controls can be bypassed. The original-frame SR path can apply supported source tone work before SR, while other routes can place enhancement later. Do not assume that all enhancement work is always executed before MFG.

這是支援的強化 Shader 內部邏輯組合，而非多次獨立全解析度 GPU Pass。個別控制可以略過。原始畫格 SR 路徑可以在 SR 前套用支援的來源影調處理，而其他路徑則可能在較後階段進行強化。不能假設所有強化工作都固定在 MFG 前執行。

## 3.5 Upscale first or MFG first / 先放大或先補幀

The two processing orders trade spatial resolution against the number of pictures that need upscaling. In an upscale-first route, original pictures can be reconstructed at a larger size before frame generation. In an MFG-first route, interpolation can run at native picture dimensions when the route supports it, followed by scaling of the original and generated pictures.

兩種處理順序在空間解析度與需要放大的影像數量之間形成取捨。先放大路徑可在生成中間畫格之前重建較大尺寸的原始影像；先補幀路徑在符合條件時，可於原生影像尺寸執行插幀，再放大原始與生成影像。

```mermaid
flowchart LR
    subgraph A[Upscale then MFG]
        A1[Original frames] --> A2[Upscale]
        A2 --> A3[MFG]
        A3 --> A4[Output frames]
    end
    subgraph B[MFG then upscale]
        B1[Original frames] --> B2[MFG]
        B2 --> B3[Upscale]
        B3 --> B4[Output frames]
    end
```

For a simplified comparison, let $f_s$ be the source frame rate, $f_o$ the output frame rate, and $W,H$ the source dimensions. If both dimensions increase by a factor $s$, the pixel area increases by $s^2$. The approximate MFG input-pixel rate is proportional to $f_sWHs^2$ when scaling first, or $f_sWH$ when generating at the original size. The corresponding upscale stage may process approximately $f_s$ or $f_o$ pictures per second, respectively.

簡化比較中，令 $f_s$ 為來源幀率、$f_o$ 為輸出幀率，$W,H$ 為來源寬高。如果寬高均放大 $s$ 倍，像素面積增加 $s^2$ 倍。先放大時 MFG 輸入像素率約與 $f_sWHs^2$ 成比例；原生尺寸補幀時則約與 $f_sWH$ 成比例。對應的放大階段則可能分別處理每秒約 $f_s$ 或 $f_o$ 張影像。

| Example / 範例 | Upscale first / 先放大 | MFG first / 先補幀 |
| --- | ---: | ---: |
| Source / 來源 | 1920 × 1080, 30 fps | 1920 × 1080, 30 fps |
| Target / 目標 | 3840 × 2160, 60 fps | 3840 × 2160, 60 fps |
| MFG input pixels per source frame / MFG 每來源畫格輸入像素 | 8,294,400 | 2,073,600 |
| Approx. pictures passed to scaling per second / 約每秒放大畫格數 | 30 | 60 |

This is a workload illustration, not a GPU benchmark. Actual costs depend on model execution, output phases, memory transfers, drivers and the chosen scaling algorithm. DLSS SR and RTX VSR have different execution paths. The renderer may fall back to a pre-MFG or regular scaling route when the requested native-size path is not supported.

這是運算量概念範例，不是 GPU 效能測試。實際成本取決於模型執行、輸出相位、記憶體傳輸、驅動程式及選用的放大演算法。DLSS SR 與 RTX VSR 的執行路徑不同；要求的原生尺寸路徑不受支援時，渲染器可能回退至 MFG 前處理或一般縮放路徑。

## 3.6 Route checks and fallbacks / 路徑檢查與回退

The native-size MFG route is conservative. `RenderEditionVideo()` checks source dimensions, output geometry, rotation, flip, interlacing, HDR, post-scale steps and format compatibility. Post-MFG VSR requires a separate compatible video processor; if it cannot be initialized, the normal VSR-before-MFG route remains available.

原生尺寸 MFG 路徑採保守設計。`RenderEditionVideo()` 檢查來源尺寸、輸出幾何、旋轉、翻轉、交錯掃描、HDR、縮放後處理階段及格式相容性。MFG 後 VSR 需要獨立且相容的 Video Processor；若無法初始化，仍可使用正常的 VSR-before-MFG 路徑。

DLSS SR/DLAA has its own conditions in `CanDlssSRUpscale()`, including the source size limit, NVIDIA device, supported format and geometry, SDR, and a supported enlargement or 1:1 DLAA request. When the source already meets the display rate, MFG is bypassed without necessarily disabling SR, VSR or completed buffering.

DLSS SR/DLAA 在 `CanDlssSRUpscale()` 中具有獨立條件，包括來源尺寸上限、NVIDIA 裝置、支援格式與幾何、SDR，以及符合條件的放大或 1:1 DLAA 要求。片源已達顯示刷新率時，MFG 會被略過，但不一定停用 SR、VSR 或完成畫格緩衝。

## 3.7 Integration rules / 整合原則

Prepared data should be reused only in the matching source domain. For example, the native original-frame SR path can reuse a prepared RGB input, but post-MFG SR has a different input picture and history. Reusing an incompatible texture simply to reduce GPU work could change image content or temporal behavior.

已準備的資料只應在相符的來源領域中共用。例如原始畫格 SR 路徑可以共用提前準備的 RGB 輸入，但 MFG 後 SR 具有不同輸入影像及歷史資訊。僅為減少 GPU 運算而共用不相容 Texture，可能改變畫面內容或時序行為。

The project also avoids a redundant full-picture copy in one restricted completed-color route: `TryAdoptCompletedColorOutput()` exchanges two private texture wrappers only when the full descriptors and ownership conditions match, and no published or fenced surface is involved. This is an example of removing work while preserving the processing result, not a general zero-copy guarantee.

專案也在特定完成畫格色彩路徑中避免一次多餘的全畫面複製：`TryAdoptCompletedColorOutput()` 只在兩個私有 Texture Wrapper 的完整描述與所有權條件均相符、且不涉及已發布或受 Fence 保護表面時交換兩者。這是保留處理結果並減少運算的實例，而不是全面零複製的保證。

## Source code / 原始碼

- [DX11VideoPipeline.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11VideoPipeline.cpp#L28-L350) — route selection, native MFG, fallback and texture adoption / 路徑選擇、原生 MFG、回退與 Texture 轉移。
- [DX11ProcessingSource.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11ProcessingSource.cpp) — source processing and SR routing / 來源處理與 SR 路徑。
- [DX11SuperResolution.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11SuperResolution.cpp#L26-L120) — DLSS eligibility, native input and history / DLSS 條件、原生輸入與歷史資訊。
- [PerceptualColorShader.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/PerceptualColorShader.h) — fused color processing / 融合色彩處理。
- [SvdLutModel.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/SvdLutModel.h) — model input dimensions / 模型輸入尺寸。
- [DX11DepthPrefetch.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11DepthPrefetch.cpp#L317-L453) — reusable early input / 提前輸入共用。
- [Model resources](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/models/README.md) — depth model configuration / 深度模型設定。

Next / 下一章: [04. Frame Timing and Presentation](Frame-Timing-and-Presentation)

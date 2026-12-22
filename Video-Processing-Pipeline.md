# 03. Video Processing Pipeline

影片處理管線

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

Choose the processing order according to the video and available GPU resources. Applying supported enhancement to originals before generation avoids repeated work; native-size generation and reconstruction-first routes offer different cost and quality trade-offs.

依影片與可用 GPU 資源選擇處理順序。支援的強化先作用於原幀再生成，可避免重複運算；原尺寸補幀與先重建的路徑各有畫質及成本取捨。

## 3.1 A conditional pipeline / 條件式管線

Edition does not have a single processing order for every video. `PrepareEditionRender()` prepares geometry, projection and the render target. `RenderEditionVideo()` selects native-size MFG or the regular processing route according to feature settings, source format, output format and current playback state. An optional processing stage may be bypassed if its conditions are not met.

My goal is to extend the playback experience, not to change the way I use the player. The order of processing is therefore a design choice, not a fixed rule. I prefer to keep the original playback behavior and select the most suitable processing route within the available computing budget.

Edition 並非對所有影片使用同一套處理順序。`PrepareEditionRender()` 準備幾何、投影與渲染目標；`RenderEditionVideo()` 依功能設定、來源格式、輸出格式與目前播放狀態，選擇原生尺寸 MFG 或一般處理路徑。不符合條件的選用處理階段可能被略過。

我的目標是在既有播放體驗上加入強化，而不是改變平時使用播放器的方式。因此，處理順序是一項設計選擇，而非固定規則。我希望保留原本的播放行為，並在可用的運算預算內選擇合適的處理路徑。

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

Source resolution, processing resolution and presentation geometry are not always the same. The processing picture may be detached from the current window dimensions; presentation then applies the current window geometry. This is important during resizing because a window change should not automatically require all video analysis to restart.

影片處理器首先需要可使用格式的影像。原版 MPC-VR 路徑提供色度重建、色彩空間轉換、裁切及其他基本操作。對支援的 VR 來源，`PrepareJvrFrame()` 可在擴充處理路徑前產生投影畫面。若投影失敗，解碼來源仍可使用。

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

I do not require every analysis to run at the source resolution. The useful resolution depends on what the analysis needs to measure. My priority is that the analysis should not interfere with normal viewing.

分析影像可以小於原影片。目前選用的 Depth Pro 2-S 資源使用 352 × 192 W4 設定；SVDLUT 模型介面使用 256 × 256 輸入。這些數字皆不是最終影片的畫面解析度。

我不要求所有分析都在來源解析度執行。適合的解析度取決於分析需要量測的資訊。我的優先考量，是分析不應妨礙正常觀看。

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

My preference is to apply color enhancement to the original pictures before frame generation whenever the route supports it. The generated pictures can then inherit the color appearance of their source pictures. This avoids repeating the same color work on every generated picture. In my judgment, the visual difference between the two orders is small enough that the lower workload is more valuable in ordinary viewing. The two orders can produce different pixels; this is a viewing-oriented trade-off.

這是支援的強化 Shader 內部邏輯組合，而非多次獨立全解析度 GPU Pass。個別控制可以略過。原始畫格 SR 路徑可以在 SR 前套用支援的來源影調處理，而其他路徑則可能在較後階段進行強化。不能假設所有強化工作都固定在 MFG 前執行。

我傾向在路徑支援時，先對原始畫格進行色彩強化，再執行補幀。生成畫格便能繼承來源畫格的色彩表現，不必對每個生成畫格重複執行相同的色彩運算。依我的判斷，兩種順序的視覺差異很小，因此日常觀看時，較低的運算量更有價值。兩種順序可能產生不同像素；這是以觀看體驗為重的取捨。

Let $C$ denote a color transform, $G$ a frame generation operation, and $I_0,I_1$ two original pictures. The two orders can be expressed as follows.

令 $C$ 代表色彩轉換、$G$ 代表畫格生成運算，$I_0,I_1$ 代表兩個原始畫格。兩種順序可表示如下。

$$
G(C(I_0),C(I_1)) \quad \text{vs.} \quad C(G(I_0,I_1))
$$

These operations need not commute. Nonlinear color transforms, changing tone parameters, motion estimation, and neural inference may produce different results. For an illustrative fixed-cost full-picture color pass at the same resolution, applying it only to originals reduces the number of executions from approximately the output frame rate $f_o$ to the source frame rate $f_s$. At 30 fps to 60 fps, that is half as many executions of that pass, not half of the total GPU workload. Analysis, resource preparation, and fallback routes may still require additional work.

這兩種運算不一定具有交換性。非線性色彩轉換、變動的影調參數、運動估計及神經網路推論可能使結果不同。以同一解析度、固定成本的全畫面色彩 Pass 為概念範例，只對原始畫格套用時，執行次數約由輸出幀率 $f_o$ 降為來源幀率 $f_s$。30 fps 補至 60 fps 時，該 Pass 的執行次數約減半，而非整體 GPU 運算量減半。分析、資源準備及回退路徑仍可能需要額外工作。

**Development build · 2026-12-22 / 開發版，尚未發布**

```text
Original A, B ──→ thumbnails, cut evidence, tone curves, LUT candidates
      │                                │
      └──→ SR / frame generation ──→ completed queue ──→ grade ──→ display
                                       ↑
                           shot data + depth snapshots
```

Previously, color was already baked into the queued pictures. Only one extra original could wait at the default input stage. Moving the final draw lets later originals inform the first picture of a shot while it is still queued. A generated picture between A and B follows A. This keeps B’s new color out of the last part of A’s shot.

過去畫格進入成品佇列前已調色，預設輸入端只能多留一張原始畫格。現在讓未調色的畫面在佇列裡等待，後續原始畫格就有機會參與第一張的決策。A 與 B 之間的生成畫格沿用 A 的場景和深度快照，避免 B 的新色調提早出現。

[Shot boundaries / 場景邊界](Temporal-Color-Calibration) · [Queue timing / 佇列時序](Lookahead-and-Video-Buffer)

## 3.5 Upscale first or MFG first / 先放大或先補幀

The two processing orders trade spatial resolution against the number of pictures that need upscaling. In an upscale-first route, original pictures can be reconstructed at a larger size before frame generation. In an MFG-first route, interpolation can run at native picture dimensions when the route supports it, followed by scaling of the original and generated pictures.

My reason for keeping both orders is mainly computational cost. When computing resources are sufficient, I prefer super resolution first: the frame generator can use a reconstructed picture with more spatial samples. When the available GPU budget is limited, native-size generation can be a more practical option. More samples do not guarantee a better generated picture, because reconstruction artifacts and motion errors can also affect the result.

兩種處理順序在空間解析度與需要放大的影像數量之間形成取捨。先放大路徑可在生成中間畫格之前重建較大尺寸的原始影像；先補幀路徑在符合條件時，可於原生影像尺寸執行插幀，再放大原始與生成影像。

我保留兩種順序的主要原因是運算量。當運算資源足夠時，我偏好先進行超解析度：畫格生成器可以使用具有更多空間取樣點的重建影像。當 GPU 預算有限時，原生尺寸補幀可能是更實際的選擇。更多取樣點並不保證生成畫格更好，因為重建瑕疵與運動誤差也可能影響結果。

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

DLSS SR/DLAA has its own conditions in `CanDlssSRUpscale()`, including the source size limit, NVIDIA device, supported format and geometry, SDR, and a supported enlargement or 1:1 DLAA request. When the source already meets the display rate, MFG is bypassed without necessarily disabling SR, VSR or completed buffering.

原生尺寸 MFG 路徑採保守設計。`RenderEditionVideo()` 檢查來源尺寸、輸出幾何、旋轉、翻轉、交錯掃描、HDR、縮放後處理階段及格式相容性。MFG 後 VSR 需要獨立且相容的 Video Processor；若無法初始化，仍可使用正常的 VSR-before-MFG 路徑。

DLSS SR/DLAA 在 `CanDlssSRUpscale()` 中具有獨立條件，包括來源尺寸上限、NVIDIA 裝置、支援格式與幾何、SDR，以及符合條件的放大或 1:1 DLAA 要求。片源已達顯示刷新率時，MFG 會被略過，但不一定停用 SR、VSR 或完成畫格緩衝。

## 3.7 Integration rules / 整合原則

Prepared data should be reused only in the matching source domain. For example, the native original-frame SR path can reuse a prepared RGB input, but post-MFG SR has a different input picture and history. Reusing an incompatible texture simply to reduce GPU work could change image content or temporal behavior.

The project also avoids a redundant full-picture copy in one restricted completed-color route: `TryAdoptCompletedColorOutput()` exchanges two private texture wrappers only when the full descriptors and ownership conditions match, and no published or fenced surface is involved. This is an example of removing work while preserving the processing result, not a general zero-copy guarantee.

I consider an analysis result an investment. If a useful result has already been calculated, I want other compatible features to benefit from it rather than pay the full cost of a separate analysis. Depth is a good example: the estimate prepared for DLSS can also support depth-aware color processing. Each consumer still needs sampling or shading; reusing a valid result avoids another expensive inference.

`PrepareSourceTone()` requests depth from the ungraded original on eligible paths and can poll the existing producer. The producer deduplicates requests by PTS within its valid timeline and source domain. Early color input is also checked against the actual source texture and timestamp before reuse. A mismatched speculative result must not influence the final picture merely because it is already available.

已準備的資料只應在相符的來源領域中共用。例如原始畫格 SR 路徑可以共用提前準備的 RGB 輸入，但 MFG 後 SR 具有不同輸入影像及歷史資訊。僅為減少 GPU 運算而共用不相容 Texture，可能改變畫面內容或時序行為。

專案也在特定完成畫格色彩路徑中避免一次多餘的全畫面複製：`TryAdoptCompletedColorOutput()` 只在兩個私有 Texture Wrapper 的完整描述與所有權條件均相符、且不涉及已發布或受 Fence 保護表面時交換兩者。這是保留處理結果並減少運算的實例，而不是全面零複製的保證。

我將分析結果視為一項運算投資。如果已經算出有用的資訊，我希望其他相容的功能也能利用它，而不是再次支付獨立分析的完整成本。深度資訊就是一個例子：為 DLSS 準備的估計結果，也可輔助深度感知色彩處理。各使用端仍需取樣或 Shader 運算；重用有效結果則可避免另一次昂貴推論。

`PrepareSourceTone()` 在符合條件的路徑中，以未調色的原始畫格請求深度，並可查詢既有生產端的完成結果。生產端在有效時間軸及來源領域內依 PTS 避免重複請求。提前取得的色彩輸入，也需核對實際來源 Texture 與時間戳後才可共用。推測性結果若不相符，不能只因已經算好就影響最終影像。

## 3.8 Playback experience as a constraint / 以播放體驗為設計限制

I want enhancements to remain part of normal video playback. When I open a video for a short preview, switch to another video, or close the player, I should not have to wait unnecessarily just because an optional model is loading or processing. A feature that improves the picture but makes normal player operations less convenient has a real cost to the viewing experience.

Edition therefore provides a Play first mode, which is the default, and a Wait for Extended mode. In Play first, the renderer can present a picture before supported extended features become ready. In Wait for Extended, supported enabled features are prepared during startup; MFG still needs a suitable pair of original pictures before it can generate intermediate frames.

我希望強化功能仍然是日常影片播放的一部分。當我開啟影片進行短時間預覽、更換影片或關閉播放器時，不應只是因為選用模型正在載入或運算，就必須承受不必要的等待。即使某個功能能改善影像，若讓正常播放器操作變得不方便，也會對觀看體驗造成實際成本。

因此，Edition 提供預設的 Play first 模式，以及 Wait for Extended 模式。在 Play first 中，渲染器可以先呈現影像，再於支援的擴充功能就緒後啟用；Wait for Extended 則在啟動時準備已啟用且受支援的功能。MFG 仍需要一對適合的原始畫格，才能生成中間畫格。

```mermaid
flowchart TD
    A[Open video] --> B{Startup policy}
    B -->|Play first| C[Present available picture]
    C --> D[Prepare optional features]
    B -->|Wait for Extended| E[Prepare supported features at startup]
    D --> F[Enable when eligible and ready]
    E --> F
    F --> G[Normal playback]
    G --> H[Switch video or stop]
    H --> I[Cancel delivery and invalidate old timeline]
    I --> J[Release or safely retire resources]
```

Cancellation is a separate part of the processing pipeline. `CancelEditionDelivery()` signals cancellation before the delivery or renderer lock is acquired at the relevant call sites. A new segment invalidates old timeline data. On terminal stop, the renderer uses fast shutdown paths for optional work where supported. For example, `Session::FastShutdown()` can retire unfinished MFG resources rather than destroy resources still in GPU use. It retains a conservative wait if safe background retirement cannot be established.

The goal is responsive startup and exit, not a guaranteed zero-millisecond shutdown. Actual latency still depends on the driver, outstanding GPU work, and the player. Playback timing, resource ownership, and safe cancellation are engineering constraints, not optional quality settings.

取消機制是處理管線中獨立的一部分。`CancelEditionDelivery()` 在相關呼叫位置，先於資料交付或渲染器鎖定發出取消訊號。新片段會使舊時間軸資料失效。終止播放時，渲染器在支援的情況下對選用工作採用快速退出路徑。例如 `Session::FastShutdown()` 可將尚未完成的 MFG 資源延後安全回收，而不是直接銷毀仍由 GPU 使用的資源。如果無法確保背景回收安全，則仍採用保守等待。

目標是讓啟動及退出保持靈敏，而不是保證零毫秒退出。實際延遲仍受驅動程式、未完成的 GPU 工作及播放器影響。播放時序、資源所有權與安全取消都是工程限制，而不是可任意犧牲的畫質設定。

## Source code / 原始碼

- [DX11VideoPipeline.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11VideoPipeline.cpp#L28-L350) — route selection, native MFG, fallback and texture adoption / 路徑選擇、原生 MFG、回退與 Texture 轉移。
- [DX11ProcessingSource.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11ProcessingSource.cpp) — source processing and SR routing / 來源處理與 SR 路徑。
- [DX11SuperResolution.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11SuperResolution.cpp#L26-L120) — DLSS eligibility, native input and history / DLSS 條件、原生輸入與歷史資訊。
- [PerceptualColorShader.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/PerceptualColorShader.h) — fused color processing / 融合色彩處理。
- [SvdLutModel.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/SvdLutModel.h) — model input dimensions / 模型輸入尺寸。
- [DX11DepthPrefetch.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11DepthPrefetch.cpp#L317-L453) — reusable early input / 提前輸入共用。
- [Model resources](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/models/README.md) — depth model configuration / 深度模型設定。
- [DX11AdaptiveTone.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11AdaptiveTone.cpp#L255-L320) — source color eligibility, depth reuse and source identity / 來源色彩條件、深度共用與來源識別。
- [VideoRendererLifecycle.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/VideoRendererLifecycle.cpp#L25-L85) — cancellation and segment invalidation / 取消與片段失效。
- [DX11Lifecycle.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11Lifecycle.cpp#L159-L212) — terminal device shutdown and flush / 裝置終止及清除。
- [Mfg/Session.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/Session.cpp#L780-L800) — safe MFG retirement / MFG 安全回收。
- [Project README](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/.github/README.md) — startup policies and processing order / 啟動模式與處理順序。

Previous / 上一章: [02. Edition Architecture](Edition-Architecture)

Next / 下一章: [04. Frame Timing and Presentation](Frame-Timing-and-Presentation)

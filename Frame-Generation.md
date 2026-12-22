# 05. Frame Generation

畫格生成與補幀

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

> **[Edition 0.3.2](https://github.com/kannagi0303/MPC-VR-Edition/blob/92f51eeb8f132bcdd82092e809db809fa2a5ed17/Source/Edition/PropPageExtended.cpp#L441-L444)** — Edition updates DLSS-G to 310.9.16 and adds a preset selector. Leave it at **Default (NVIDIA)** or request **A - General** for full blending or **C - Performance** for lighter blending. Changing the preset restarts MFG. Video playback lacks the separate scene and UI inputs needed for B. See [MFG Motion Repair](MFG-Motion-Repair) for automatic corrections.
>
> **0.3.2 更新** — Edition 將 DLSS-G 更新至 310.9.16。預設由 NVIDIA 選擇，也可指定 A（完整混合）或 C（輕量混合）。切換預設會重新啟動 MFG。影片沒有 B 所需的獨立場景與介面輸入。自動修正方式見 [MFG 光流校正與畫格修復](MFG-Motion-Repair)。

DLSS MFG is adapted from game graphics to decoded video. The integration supplies video-derived motion and optional estimated depth, then schedules the generated phases around original pictures.

將遊戲圖形的 DLSS MFG 適配至已解碼影片。整合影片推估運動與選用估計深度，再圍繞原幀安排生成畫格的呈現時序。

## 5.1 Why DLSS MFG? / 為什麼選擇 DLSS MFG？

Before starting Edition, I tried SmoothVideo Project (SVP). I consider it a good project. However, its desktop version later became a paid product, and the configurations I tried placed a considerable load on my system. I wanted a different balance between the viewing experience and the cost of real-time processing.

DLSS Multi Frame Generation was designed for real-time game rendering. Its focus on producing intermediate frames within a practical rendering budget made it an attractive starting point for my video playback research. The goal was not to prove that it is the best interpolation method in every situation, but to see how effectively the technology could be adapted to video.

在開始 Edition 之前，我曾經使用 SmoothVideo Project（SVP）。我認為它是個很棒的專案。不過，其桌面版本後來採用付費授權，而我使用過的設定也對系統造成相當大的負擔。我希望在觀看體驗與即時處理成本之間取得不同的平衡。

DLSS Multi Frame Generation 原本就是為即時遊戲渲染所設計。它著重於在實際可負擔的渲染成本內產生中間畫格，因此成為我研究影片播放的一個有吸引力的起點。目標不是證明它在所有情況下都是最好的插幀方法，而是探索這項技術能多有效地應用於影片。

SVP supports conventional motion interpolation and RIFE-based AI interpolation. Its [documentation](https://www.svp-team.com/wiki/SVP:User_manual) and [RIFE guide](https://www.svp-team.com/docs/rife-ai/) describe the available approaches. The [desktop license page](https://www.svp-team.com/get/) documents its paid licensing. NVIDIA's [DLSS 4 research overview](https://research.nvidia.com/labs/adlr/DLSS4/) explains why real-time game interpolation can benefit from additional rendering inputs.

The performance of these methods depends on the model, source resolution, multiplier, hardware and processing route. My experience with SVP is a personal observation, not a controlled benchmark against the current version of SVP or RIFE. Edition does not claim a universal performance advantage.

SVP 支援傳統運動插幀及基於 RIFE 的 AI 插幀。其[使用文件](https://www.svp-team.com/wiki/SVP:User_manual)及 [RIFE 指南](https://www.svp-team.com/docs/rife-ai/)說明可用方法，[桌面版授權頁面](https://www.svp-team.com/get/)則說明付費授權方式。NVIDIA 的 [DLSS 4 研究介紹](https://research.nvidia.com/labs/adlr/DLSS4/)說明即時遊戲插幀為什麼能受益於額外的渲染輸入。

各方法的效能取決於模型、來源解析度、倍率、硬體及處理路徑。我對 SVP 的經驗屬於個人觀察，而不是與現行 SVP 或 RIFE 版本進行的控制變因效能測試。Edition 不宣稱普遍的效能優勢。

## 5.2 Perceived quality and computational cost / 感知品質與運算成本

A mathematically imperfect picture is not always an unacceptable picture. Human sensitivity to motion artifacts depends on the content and viewing conditions. Mackin, Noland and Bull (2017) found that viewers in their experiments could accept a degree of temporal aliasing even below the frame rate at which its artifacts became visible. This is a useful distinction between detecting an impairment and judging the overall viewing experience.

Their study concerns temporal sampling and motion portrayal, not the specific artifacts of DLSS MFG. It does not establish a universal acceptable error threshold for generated frames. Still, it provides a perceptual basis for considering the practical benefit of additional processing rather than assuming every detectable error must be removed at any cost.

數學上不完美的畫面，不一定是無法接受的畫面。人類對運動瑕疵的敏感度受到影片內容及觀看條件影響。Mackin、Noland 與 Bull（2017）的實驗發現，即使幀率低於運動瑕疵開始可見的臨界幀率，受試者仍可接受一定程度的時序混疊。這說明察覺瑕疵與判斷整體觀看體驗是不同的問題。

該研究探討的是時序取樣與運動表現，而非 DLSS MFG 特有的失真。它沒有建立生成畫格的通用可接受誤差門檻。不過，它提供了感知層面的理論背景，讓我們可以評估額外運算所帶來的實際效益，而不必假設每個可察覺的誤差都需要不計成本地消除。

I do not think video playback needs to pursue a perfect result by continually increasing computational load. The goal is a comfortable viewing experience, with a reasonable cost that leaves room for other processing and normal playback operations. A method that is visually acceptable and efficient can be more suitable for this purpose than a more expensive method.

Frame interpolation is also a viewing preference. Some viewers prefer the motion cadence of 24 fps, while others prefer smoother motion. Edition is intended to serve viewers who want smoother playback; it does not decide which presentation is more faithful to a director's or distributor's intention. The original playback route remains available. A [2015 viewer preference study](https://doi.org/10.1145/2810039) compared different film frame rates across motion smoothness, realism and other attributes; it provides context for this choice, not a verdict on interpolation or artistic intent.

我不認為影片播放需要透過不斷增加運算負載來追求完美無缺的結果。目標是以合理的成本取得舒適的觀看體驗，並保留其他處理及正常播放操作所需的資源。對這個用途而言，視覺上可以接受且有效率的方法，可能比成本更高的方法更適合。

補幀也是一種觀看偏好。有些觀眾喜歡 24 FPS 的運動節奏，有些則偏好更流暢的運動。Edition 是為希望流暢觀看的觀眾提供選擇，不判定哪種呈現方式更忠於導演或發行商的意圖。原本的播放路徑仍然保留。[2015 年的觀看偏好研究](https://doi.org/10.1145/2810039)比較了不同電影幀率在運動流暢度、真實感等方面的表現；它為這項選擇提供研究背景，而非對插幀或藝術意圖作出定論。

## 5.3 From game rendering to video / 從遊戲渲染到影片

Frame generation creates intermediate pictures between source frames. Unlike a spatial resizer, it must estimate how objects move over time. A video renderer receives decoded pictures, not a game engine's geometry, camera matrices or object motion vectors. Edition therefore prepares image-derived motion and optional estimated depth as inputs for DLSS Multi Frame Generation (MFG).

The NVIDIA model performs the generation. Edition does not train or replace the model; it adapts the inputs, manages resources, and schedules the output. The interpolation example below describes the timing, not the internal neural network.

補幀在來源畫格之間產生中間畫面。與空間縮放不同，它必須估計物體隨時間的移動。影片渲染器接收的是已解碼畫面，而非遊戲引擎的幾何、攝影機矩陣或物體運動向量。因此 Edition 從影像估計運動，並可選擇加入估計深度，作為 DLSS Multi Frame Generation（MFG）的輸入。

生成工作由 NVIDIA 模型執行。Edition 不訓練或取代模型，而是負責輸入適配、資源管理及輸出排程。下列插幀範例描述的是時序，並非神經網路的內部結構。

```mermaid
flowchart LR
    A[Original N] --> G[DLSS MFG]
    B[Original N+1] --> G
    A --> M[Optical Flow]
    B --> M
    M -.-> G
    D[Optional depth] -.-> G
    G --> C[Intermediate pictures]
```

![An intermediate image uses the two source pictures as temporal anchors.](./assets/frame-generation-anchors.png)

*An intermediate image uses the two source pictures as temporal anchors.*

*中間畫格以兩張來源畫面作為時間錨點。*

## 5.4 Why provide depth? / 為什麼補上深度資訊？

My initial goal was MFG itself. When I saw that the NVIDIA interface accepts depth, I wanted to investigate how to supply that input rather than use only part of the available information. A decoded video does not contain the exact depth buffer available to a game engine, so depth estimation is an experimental way to approximate that information.

In my own viewing tests, estimated depth generally helped make the result more stable. This viewing observation guided the integration. Incorrect depth can also introduce incorrect boundaries or temporal changes. The neutral depth fallback remains useful, and depth is not required to enable MFG.

我最初的目標只有 MFG。當我發現 NVIDIA 的介面可以接收深度資訊時，我希望研究如何補上這項輸入，而不是只利用其中一部分可用資訊。已解碼影片並沒有遊戲引擎可提供的精確深度緩衝，因此深度估計是一種實驗性的近似方式。

在我自己的觀看測試中，估計深度在大多數情況下有助於提高結果的穩定性。這項觀看觀察引導了整合方向。錯誤的深度也可能帶來錯誤邊界或時序變動。中性深度回退仍然具有用途，MFG 不必啟用深度估計才能運作。

Depth also became a reusable analysis result. Once the renderer had obtained it for reconstruction, I wanted to investigate whether the same information could support perceptual image enhancement. This led to depth-aware enhancement, discussed separately in the color science part of the wiki. Additional consumers reuse the inference result but still perform their own processing.

The current optional Depth Pro 2 resources are restricted to the permitted research uses described in the model agreement. Estimation is disabled by default. See the [model resource documentation](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/models/README.md) for the model and licensing details.

深度後來也成為可重複利用的分析結果。當渲染器已經為影像重建取得深度資訊，我希望進一步研究同一份資訊能否支援感知導向的影像強化。這延伸出深度感知強化，將在色彩科學部分獨立討論。其他使用端可共用推論結果，但仍須執行各自的處理。

現行選用的 Depth Pro 2 資源受到模型協議所規範的研究用途限制，深度估計預設關閉。模型與授權細節請參閱[模型資源文件](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/models/README.md)。

## 5.5 Input preparation and GPU interop / 輸入準備與跨 API 整合

The D3D11 side prepares a color surface, an 8-bit grayscale input for NVIDIA Optical Flow, a motion texture and a depth texture. The MFG session requests forward-only optical flow without matching cost. A first frame or a reset has no valid motion history; the runtime receives a reset flag instead of treating the first evaluation as a valid interpolation.

The D3D12 NGX runtime accepts color, depth, motion, output surfaces and per-output status buffers. `Session.cpp` signals a D3D11 input fence before the D3D12 queue reads the inputs. Output resources are kept alive until GPU work and presentation reads have finished. A bank is a group of resources, not an extra source frame.

D3D11 端準備彩色表面、NVIDIA Optical Flow 的 8 位元灰階輸入、運動 Texture 與深度 Texture。MFG Session 請求單向光流，不要求匹配成本。第一幀或歷史重置後沒有有效運動歷史；Runtime 會接收重置旗標，而非將第一次推論當作有效插幀。

D3D12 NGX Runtime 接收色彩、深度、運動、輸出表面及各輸出的狀態緩衝。`Session.cpp` 在 D3D12 Queue 讀取輸入之前，先發出 D3D11 輸入 Fence 訊號。輸出資源保留至 GPU 工作及呈現讀取完成。Bank 是一組資源，而不是額外的來源畫格。

```mermaid
sequenceDiagram
    participant P as D3D11 producer
    participant F as Shared input fence
    participant G as D3D12 NGX
    participant R as Presenter
    P->>P: Color / flow / depth
    P->>F: Signal input ready
    F-->>G: Wait satisfied
    G->>G: Evaluate and signal completion
    G-->>R: Valid generated outputs
    R-->>P: Retire resources after read completion
```

**Development build · 2026-12-22 / 開發版，尚未發布**

The renderer supplies B→A motion in working-image pixels. For direct NGX frame generation it now sets Motion Vector Scale to (1/W, 1/H) using the dimensions of that image. A 40 px horizontal displacement at width 3840 represents 40/3840 of the image. The 4×4 grid spacing does not enter this calculation. [SR](Super-Resolution-and-DLAA) uses a different scale.

輸入向量表示從 B 回到 A 的工作畫面像素位移。直接呼叫 NGX 補幀時，分別以工作畫面寬高的倒數設定比例。以寬 3840 為例，水平 40 像素就是畫寬的 40/3840。此處採用實際送入的畫面尺寸，不能再除以光流格距。這是本專案在所測版本的設定。

With this change, viewers reported much less tearing. We kept automatic motion correction and removed the second stage, including AB blending, local flow patches and their settings. [Full-frame optical flow](Optical-Flow-Interpolation) remains a separate engine.

修正比例後，實播回饋指出撕裂明顯減少。開發版保留第一層自動校正，移除第二層 AB 疊算、局部光流修補及相關設定。[全畫面光流補幀](Optical-Flow-Interpolation)仍可獨立選用。

## 5.6 Generation count and media time / 生成數量與媒體時間

For an ideal interval from source time $t_a$ to $t_b$, a multiplier $m$ divides the interval into $m$ slots. Up to $m-1$ intermediate pictures can be placed in that interval. The runtime supports at most five generated outputs per evaluation in this revision; availability and validity also depend on the runtime and selected route.

對來源時間 $t_a$ 至 $t_b$ 的理想區間，倍率 $m$ 將區間分為 $m$ 個時槽，最多在其中放入 $m-1$ 張中間畫面。本版本 Runtime 每次推論最多支援五個生成輸出，實際可用數量及有效性亦取決於 Runtime 與選定路徑。

$$t_k=t_a+\frac{k}{m}(t_b-t_a),\qquad k=1,\ldots,m-1$$

This equation is an ideal illustration. Actual playback uses the retained source PTS, the display refresh rate, the accumulated slot budget and the runtime's output validity. See [Frame Timing and Presentation](Frame-Timing-and-Presentation) for the exact automatic slot calculation. Source rates at or above display rate bypass MFG.

此公式為理想示意。實際播放依保留來源 PTS、顯示刷新率、累積時槽預算及 Runtime 輸出有效性決定。精確的自動時槽計算請參閱 [畫格時序與呈現](Frame-Timing-and-Presentation)。片源幀率達到或超過顯示刷新率時，會略過 MFG。

## 5.7 History, scene changes and fallback / 歷史資訊、場景切換與回退

`QueueMfg()` checks route changes, repeat runs, motion analysis and source timing. A detected cut or incompatible history can require a reset. The session accepts optional depth; when usable depth is absent, it uses a neutral depth surface rather than inventing geometry. Generated output is not considered valid merely because evaluation returned successfully; the session also checks history and output status.

`QueueMfg()` 檢查路徑變更、連續重複畫格、運動分析及來源時序。偵測到切鏡或歷史資訊不相容時可能需要重置。Session 接受選用深度；缺少可用深度時使用中性深度表面，而非虛構場景幾何。推論成功並不代表生成輸出必然有效，Session 還會檢查歷史資訊與輸出狀態。

## 5.8 Limits and validation / 限制與驗證

Video-derived flow cannot recover all hidden surfaces, and a depth estimate is not an exact game-engine depth buffer. Occlusion, text, thin edges and fast camera motion remain difficult. A planned target FPS is not a measurement of generated frames actually presented. Validate timing, missed generation deadlines, original-frame handling and visual artifacts separately. No universal performance or image-quality gain is claimed here.

影片推估的光流無法還原所有被遮擋的表面，估計深度也不是精確的遊戲引擎深度緩衝。遮擋、文字、細邊緣及快速攝影機移動仍然具有挑戰。預定目標 FPS 並非實際呈現生成畫格的量測結果。應分別驗證時序、生成逾期、原始畫格處理與視覺瑕疵。本章不宣稱普遍的效能或畫質提升。

**Scale and preset comparison / 比例與預設比較 · 2026-12-22**

On an RTX 4060 Ti with DLSS-G 310.9.16, the [rotating panel sequence](Optical-Flow-Interpolation) produced 764 intermediate frames without second-stage repair. Before the scale change, Preset B with transparent R8 UI alpha and an identical HUD-free image matched A byte for byte in RGBA8 on all 764. Default matched their RGB. This cannot establish which internal path B used.

使用同一支旋轉測試片，在調整比例前，B 提供全透明 UI Alpha 與相同的無介面影像，764 張結果均與 A 逐像素相同。Default 的 RGB 也一致。這組結果無法證明 B 內部是否回退到 A。

| Measure / 指標 | Earlier / 原比例 | Revised / 新比例 |
|---|---:|---:|
| Default Y MAE / 全片亮度平均絕對誤差 | 2.41156 | 4.03134 |
| C Y MAE | 2.45908 | 8.82014 |
| Default #683 crop, absolute Y error > 32 / 局部大誤差比例 | 26.31% | 50.99% |
| C #683 crop, same threshold / 同門檻 | 29.18% | — |

Default had higher mean error in 763 of 764 frames. In the same crop across 72 intermediate pictures from frames 631–720, isolated 1–16 pixel error regions fell from 21,087 to 8,726. Pixels in regions larger than 1,024 grew from 1,890,211 to 3,477,126. Smaller fragments can merge into a larger double image.

Default 有 763 張平均誤差增加。取第 631–720 張中的 72 張生成圖，在同一範圍以亮度絕對誤差超過 32、八連通統計，排除碰邊的小碎塊後，1–16 像素的區塊數減少，但超過 1,024 像素的區域總面積增加（含碰邊）。實播較能接受連續疊影，碎塊減少也可能來自合併，不能據此宣稱更接近真值。

## 5.9 What still matters in everyday viewing / 日常觀看中仍在意的問題

Many interpolation artifacts can be anticipated: occlusions, incorrect motion estimates, warped edges and regions with missing information. In my current viewing experience, most such artifacts are within a range I can accept. However, I am especially concerned when apparently simple or nearly static pictures are incorrectly interpreted, producing visible patches, broken regions or jitter.

A scene with little motion is not necessarily easy for an estimator. Flat regions may offer few matching features, repeated patterns can be ambiguous, and compression noise or unstable estimated depth can affect the inputs. These are possible causes, not a diagnosis of every artifact seen in Edition. Investigating them requires matching the affected original frames, motion, depth, generated output and presentation timing.

許多插幀瑕疵是可以預期的，例如遮擋、錯誤的運動估計、扭曲的邊緣及缺少資訊的區域。以我目前的觀看經驗而言，多數這類瑕疵仍在我可以接受的範圍內。然而，我特別在意看似簡單或接近靜止的畫面被誤判，產生明顯的塊狀瑕疵、局部破損或抖動。

運動較少的場景不一定容易估計。平坦區域可能缺少可供匹配的特徵，重複圖案可能具有歧義，而壓縮雜訊或不穩定的估計深度也可能影響輸入。這些是可能的原因，而不是對 Edition 每一處瑕疵的診斷。調查時需要對照發生問題的原始畫格、運動、深度、生成輸出及呈現時序。

The goal is not to suppress every change by smoothing it indiscriminately. It is to preserve valid motion and original pictures while reducing unnecessary instability. The next chapter describes how Edition estimates motion and prepares it for the DLSS features.

目標不是透過無差別的平滑處理壓制所有變化，而是保留有效的運動與原始畫格，同時降低不必要的不穩定。下一章將介紹 Edition 如何估計運動並為 DLSS 功能準備運動資訊。

## Source code / 原始碼

- [Session.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/Session.cpp) — GPU banks, fences, input and output validity / GPU 資源組、Fence 與輸入輸出有效性。
- [Runtime.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/Runtime.cpp) — NGX execution / NGX 執行。
- [Runtime.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/Runtime.h) — Output and multiplier limits / 輸出與倍率上限。
- [DX11VideoProcessorMfg.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DX11VideoProcessorMfg.cpp) — QueueMfg, cadence, history and routing / 排程、節奏、歷史與路徑。
- [DX11VideoPipeline.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11VideoPipeline.cpp) — Native-size and fallback routes / 原尺寸與回退路徑。

## References / 參考資料

- [Mackin, A., Noland, K. C., & Bull, D. R. (2017). High Frame Rates and the Visibility of Motion Artifacts. SMPTE Motion Imaging Journal, 126(5).](https://journal.smpte.org/periodicals/SMPTE%20Motion%20Imaging%20Journal/126/5/15/) — Perceptual tolerance of temporal sampling artifacts / 時序取樣瑕疵的感知容忍度。
- [Evidence that Viewers Prefer Higher Frame-Rate Film (2015).](https://doi.org/10.1145/2810039) — Viewer preference under studied conditions; not a test of MFG / 特定實驗條件下的觀看偏好，非 MFG 測試。
- [SVP — User Manual](https://www.svp-team.com/wiki/SVP:User_manual)
- [SVP — RIFE AI interpolation](https://www.svp-team.com/docs/rife-ai/)
- [SVP — Desktop licensing](https://www.svp-team.com/get/)
- [NVIDIA — DLSS 4: Transforming Real-Time Graphics with AI](https://research.nvidia.com/labs/adlr/DLSS4/)
- [NVIDIA — DLSS](https://developer.nvidia.com/rtx/dlss)
- [NVIDIA — DLSS SDK](https://github.com/NVIDIA/DLSS)
- [NVIDIA — Optical Flow SDK](https://developer.nvidia.com/optical-flow-sdk)

Previous / 上一章: [04. Frame Timing and Presentation](Frame-Timing-and-Presentation)

Next / 下一章: [06. Optical Flow and Motion](Optical-Flow-and-Motion)

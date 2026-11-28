# 02. Edition Architecture

Edition 整體架構

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

Separate source analysis, picture processing and presentation. This lets different features reuse compatible information without making every model or every GPU operation part of the critical presentation path.

分離來源分析、畫面處理與呈現，使各功能能共用相容資訊，而不必讓每個模型或 GPU 運算都進入關鍵呈現路徑。

## 2.1 Extending the existing renderer / 延伸既有渲染器

Edition extends MPC Video Renderer with DLSS, optional depth estimation, video enhancement and additional frame scheduling. It keeps the DirectShow renderer interface and the D3D11 playback foundation. The main difference is that the renderer can prepare and retain information for several frames instead of treating every operation as an independent picture-processing task.

My original goal was to add MFG to the renderer I already used. DLSS SR was a further research direction because it belongs to the same technology stack. I wanted to explore whether estimated depth and motion could make these technologies useful for video, while keeping the original renderer's capabilities.

The design gives priority to original pictures and their timing. Optional work should not delay a picture unnecessarily, and prepared resources should be reused only when they belong to the correct frame and processing domain. Intentional repeat detection, timeline cancellation and playback errors are separate cases; original-frame priority is not a promise that no frame can ever be lost.

Edition 在 MPC Video Renderer 基礎上加入 DLSS、選用深度估計、影片強化及額外畫格排程。它保留 DirectShow 渲染器介面與 D3D11 播放基礎。主要差異在於渲染器可以準備並保留多個畫格的資訊，而不是將所有處理視為彼此獨立的單張影像運算。

我最初的目標，是在原本就使用的渲染器中加入 MFG。由於 DLSS SR 屬於相同的技術棧，因此成為進一步的研究方向。我想探索估計得到的深度與運動資訊，是否能讓這些技術有效應用於影片，同時保留原版渲染器的能力。

設計上優先維護原始畫格與其時序。選用運算不應造成不必要的呈現延遲，已準備的資源也只應在其對應正確畫格與處理領域時共用。主動重複幀辨識、時間軸取消與播放錯誤則屬不同情況；原始畫格優先並不等於任何情況下都絕不丟幀。

## 2.2 Layers / 技術分層

The architecture separates three kinds of work: understanding the source picture, processing or generating pictures, and presenting them at the correct time. These tasks have different inputs, costs and lifetimes. Separating them makes it possible to reuse analysis and prepare work in advance without requiring every feature to run on every displayed frame.

架構將工作分為三類：分析來源影像、處理或生成影像，以及在正確時間呈現畫格。這些工作的輸入、運算成本及生命週期並不相同。將其分開，可以共用分析結果並提前準備工作，而不必要求所有功能都對每個顯示畫格執行。

```mermaid
flowchart TD
    A[DirectShow sample delivery] --> B[Source and timing domain]
    B --> C[Video processing]
    B --> D[Optional lookahead]
    subgraph Analysis[Analysis resources]
        D --> E[Depth estimation]
        D --> F[Color and tone analysis]
        D --> G[SR input preparation]
    end
    E -.-> C
    F -.-> C
    G -.-> C
    C --> H[Completed frames or direct output]
    H --> I[Presentation]
    I --> J[Display]
```

The solid arrows show the main video path or the start of optional preparation. Dashed arrows show analysis results or reusable inputs. Each layer has eligibility checks, and the diagram does not imply that all three lookahead resources are always available.

實線代表主要影片路徑或選用準備工作的起點；虛線代表分析結果或可共用的輸入。每層都有適用條件，並非所有三種前瞻資源都一定可用。

| Layer / 層 | Technologies / 技術 |
| --- | --- |
| Source / 來源 | DirectShow, media timestamps, D3D11 decoder textures, format and color metadata |
| Analysis / 分析 | Decoded-frame difference, optical flow, Depth Pro 2-S, SVDLUT, luma histogram |
| Picture processing / 影像處理 | Video Processor, HLSL, DLSS SR/DLAA, RTX VSR, perceptual color methods |
| Frame generation / 補幀 | NGX DLSS MFG, motion/depth inputs, interpolation cadence |
| Resource management / 資源管理 | Lookahead, frame identity, bounded pools, GPU fences, cancellation |
| Presentation / 呈現 | Completed frame queue, presenter, DXGI, overlays |

## 2.3 D3D11 and D3D12 / D3D11 與 D3D12

Edition uses a hybrid graphics architecture. The source and display side remain based on D3D11. The MFG runtime accepts D3D12 command lists and resources for color, depth, motion and generated outputs. The purpose of the hybrid path is to integrate DLSS frame generation without replacing the entire renderer or its player-facing interface.

`Session.cpp` creates the D3D12 device on the adapter used by the D3D11 device. It opens shared input and presentation fences on both API sides. D3D11 signals that the input is ready, and the D3D12 queue waits for that signal before reading it. The reverse direction also needs synchronization before resources can be reused.

Edition 採用混合圖形架構。來源及顯示端仍以 D3D11 為基礎。MFG Runtime 使用 D3D12 Command List 與資源，傳入色彩、深度、運動及生成畫格輸出。混合路徑的目的，是在不取代整個渲染器及其播放器介面的情況下整合 DLSS 補幀。

`Session.cpp` 在 D3D11 裝置使用的同一個顯示卡 Adapter 上建立 D3D12 裝置，並在兩個 API 端開啟共用的輸入及呈現 Fence。D3D11 發出輸入就緒訊號，D3D12 Queue 等待該訊號後才讀取資源。反向傳遞也需要同步，才能安全地再次使用資源。

```mermaid
flowchart LR
    A[D3D11 video processing] --> B[Resource interop and synchronization]
    B -->|Input fence| C[D3D12 MFG runtime]
    C --> D[Generated outputs]
    D -->|Output ready| E[D3D11 composition and presentation]
    E -.->|Presentation fence| B
```

The diagram is an API-boundary view, not a statement that every texture transfer is zero-copy. Resource sharing, copying, transitions and lifetime rules must be checked separately for each path.

Keeping D3D11 at the playback boundaries preserves access to the existing video processor and presentation paths. The trade-off is that the hybrid route requires shared resources, synchronization and additional resource management. The API boundary is chosen for the needs of each processing stage.

此圖從 API 邊界描述架構，並不代表所有 Texture 傳遞都不需複製。資源共用、複製、狀態轉換及生命週期規則須依各路徑分別檢查。

在播放管線的兩端保留 D3D11，可以沿用既有的 Video Processor 與呈現路徑。代價是混合路徑需要共用資源、同步機制及額外的資源管理。API 邊界依各處理階段的需求選擇。

## 2.4 Shared analysis and frame identity / 共用分析與畫格識別

Depth, motion and color information have different purposes. On supported paths, SR and MFG can use depth estimated from an original frame. Color analysis can also be prepared before the picture is processed. Reusing a valid result avoids repeating the same work, but each consumer still needs the correct format and frame association.

A picture prepared for model analysis is not necessarily the picture that should be presented. Depth and color analysis use source data so that results can be associated with the original frame. On an eligible early-original route, a native-size RGB conversion can be retained and reused for later processing. `PrepareEarlyOriginal()` records its sample, texture slice, PTS, epoch, rectangle and format key.

A matching timestamp alone is not sufficient after seeking or a format change. Early resource reuse checks the playback generation and source domain; GPU completion and ownership must also be valid. This prevents old textures or results from being treated as current data merely because timestamps match.

深度、運動及色彩資訊各有不同用途。在支援的路徑中，SR 與 MFG 可以使用從原始畫格估計的深度，色彩分析也可以在影像處理之前提前準備。共用有效的結果可以避免重複運算，但各個使用端仍需要正確的格式與畫格對應關係。

模型分析所用影像不一定就是最後要呈現的影像。深度與色彩分析使用來源資料，以便將結果與原始畫格對應。在符合條件的 Early Original 路徑中，原生尺寸 RGB 轉換結果可保留供後續處理使用。`PrepareEarlyOriginal()` 記錄其樣本、Texture Slice、PTS、Epoch、矩形及格式識別鍵。

Seek 或格式變更之後，單靠相同時間戳並不足以確認資源。提前資源共用會檢查播放世代與來源領域，GPU 完成狀態及所有權也必須有效，避免只因時間戳相同而將舊 Texture 或結果當成目前資料。

## 2.5 Producer and presenter / 生產端與呈現端

When completed-frame buffering is available, Edition can prepare video work before presentation and retain completed pictures in a managed queue. The presenter selects and presents pictures according to their deadlines. `CanBufferCompletedSample()` explicitly separates buffering eligibility from MFG eligibility: a source that already matches the display refresh rate may still benefit from buffering SR or VSR work.

當完成畫格緩衝可用時，Edition 可在畫格呈現之前執行影片處理，並將完成影像保留於受管理的佇列。Presenter 依畫格的呈現期限選擇並顯示影像。`CanBufferCompletedSample()` 明確區分緩衝與 MFG 的適用條件：即使片源已達顯示刷新率，仍可能利用緩衝準備 SR 或 VSR 工作。

```mermaid
sequenceDiagram
    participant S as Sample delivery
    participant P as Video producer
    participant Q as Completed queue
    participant R as Presenter
    S->>P: Source frame and PTS
    P->>P: Process eligible frame
    P->>Q: Publish completed picture and deadline
    R->>Q: Select ready picture
    Q-->>R: Picture and metadata
    R->>R: Compose and present
```

Completed pictures need valid resources and synchronization. A queued picture is not automatically ready just because it has a timestamp. The implementation tracks fences and retains textures until they are safe to recycle. A synchronous or legacy route remains necessary when completed buffering is not eligible.

完成畫格必須具有有效資源及同步狀態。具有時間戳的佇列畫格不一定已可使用。實作追蹤 Fence，並保留 Texture 直到可安全回收。在不符合完成畫格緩衝條件時，仍需使用同步或既有路徑。

## 2.6 Bounded lookahead / 有界前瞻處理

Future-frame analysis can improve preparation and temporal processing, but retaining future frames increases memory use and can add latency. Edition restricts this work according to source format, GPU completion, available resources, queue state and presentation deadlines. The early-original path, for example, requires progressive NV12, a compatible D3D11 device, supported RGB output, and other route checks.

`PrepareEarlyOriginal()` checks the ready queue and existing deadline before borrowing work time. If a resource is not available, the normal processing path remains responsible. This approach avoids making a speculative optimization a required stage for every source frame.

未來畫格分析有助於提前準備與時序處理，但保留未來畫格會增加記憶體使用量，也可能增加延遲。Edition 根據來源格式、GPU 完成狀態、可用資源、佇列狀態與呈現期限限制此類工作。例如 Early Original 路徑要求漸進式 NV12、相容的 D3D11 裝置、支援的 RGB 輸出，以及其他路徑條件。

`PrepareEarlyOriginal()` 在使用既有時間預算之前，會檢查就緒佇列及呈現期限。若資源不可用，正常處理路徑仍負責該畫格。這種方式避免將推測性的最佳化變成每個來源畫格都必須通過的階段。

## 2.7 Optional features and recovery / 選用功能與復原

Edition supports two startup policies: Play first and Wait for Extended. The first allows ordinary playback while compatible extended features prepare; the second prepares enabled DLSS features during opening. MFG still requires a source-frame pair before it can generate intermediate pictures.

Cancellation and epoch checks prevent outdated work from continuing after an incompatible playback transition. Optional depth estimation is disabled by default, and SR/MFG can use neutral depth when the research resource is unavailable. A failed optional feature should not be confused with a successful output; the renderer retains fallback routes.

Edition 支援兩種啟動策略：Play first 與 Wait for Extended。前者允許相容的擴充功能在一般播放期間準備；後者在開啟影片時準備已啟用的 DLSS 功能。MFG 仍需取得一對來源畫格才能生成中間影像。

取消機制與 Epoch 檢查用於防止不相容播放切換後的過期工作繼續執行。選用深度估計預設停用；研究資源不可用時，SR/MFG 可使用中性深度。選用功能執行失敗不能被誤認為成功輸出，因此渲染器保留回退路徑。

## 2.8 Architecture trade-offs / 架構取捨

Edition is not a single fixed chain of models. The renderer chooses a compatible route for the current video, settings and playback state. For example, MFG can be bypassed when the source rate meets the display rate, while completed-frame buffering can still be useful for other processing. DLSS SR and RTX VSR remain separate scaling options, with different requirements.

The architecture therefore distinguishes an available feature from an eligible route, a prepared resource from a ready resource, and an original picture from a generated picture. This distinction is important for both playback quality and performance. The following chapters explain these decisions in the actual processing pipeline, then examine each technology separately.

Edition 並不是一條固定的模型串接管線。渲染器會根據目前影片、設定及播放狀態選擇相容路徑。例如，片源幀率達到顯示刷新率時，可以略過 MFG，但完成畫格緩衝仍可能有助於其他處理。DLSS SR 與 RTX VSR 仍是各自獨立的縮放選項，具有不同的適用條件。

因此，架構需要區分功能可用與路徑適用、資源已準備與資源已就緒，以及原始畫格與生成畫格。這些區別對播放品質及效能都很重要。後續章節會在實際處理管線中說明這些決策，再分別研究各項技術。

## Source code / 原始碼

| Source / 原始碼 | Main area / 主要內容 |
| --- | --- |
| [VideoRendererScheduling.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/VideoRendererScheduling.cpp) | DirectShow timing, cancellation and lookahead admission / 時序、取消與前瞻准入 |
| [DX11VideoPipeline.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11VideoPipeline.cpp) | Rendering routes / 渲染路徑 |
| [DX11DepthPrefetch.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11DepthPrefetch.cpp#L162-L215) | Early-original domain and eligibility / 提前處理領域與條件 |
| [DX11DepthPrefetch.cpp: PrepareEarlyOriginal](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11DepthPrefetch.cpp#L317-L453) | Source identity and resource reuse / 來源識別與資源共用 |
| [DX11VideoProcessorCompletedFrames.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DX11VideoProcessorCompletedFrames.cpp) | Completed buffer and presentation / 完成緩衝與呈現 |
| [Mfg/Session.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/Session.cpp#L286-L323) | Same-adapter interop and shared fences / 同一顯示卡的互通與共用 Fence |
| [Mfg/Session.cpp: input synchronization](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/Session.cpp#L531-L545) | D3D11 to D3D12 input synchronization / D3D11 至 D3D12 的輸入同步 |
| [DX11SuperResolution.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11SuperResolution.cpp#L54-L120) | Source depth and SR preparation / 來源深度與 SR 準備 |
| [Mfg/Runtime.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/Runtime.h) | D3D12 runtime interface / D3D12 Runtime 介面 |
| [Mfg/PresentationThread.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/PresentationThread.cpp) | Deadline-driven thread / 期限驅動執行緒 |
| [PlaybackCancellation.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/PlaybackCancellation.h) | Cancellation / 取消機制 |

## References / 參考資料

- [Original MPC Video Renderer](MPC-Video-Renderer-Architecture)
- [NVIDIA DLSS SDK](https://github.com/NVIDIA/DLSS)
- [Edition README](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/.github/README.md)

---

Previous / 上一章: [01. MPC Video Renderer Architecture](MPC-Video-Renderer-Architecture) · [Home / 首頁](Home) · Next / 下一章: [03. Video Processing Pipeline](Video-Processing-Pipeline)

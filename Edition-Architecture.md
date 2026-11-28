# 02. Edition Architecture

Edition 整體架構

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

## 2.1 Design goals / 設計目標

Edition extends MPC Video Renderer with DLSS, optional depth estimation, video enhancement and additional frame scheduling. It keeps the DirectShow renderer interface and the D3D11 playback foundation. The main difference is that the renderer can prepare and retain information for several frames instead of treating every operation as an independent picture-processing task.

The design gives priority to original pictures and their timing. Optional work should not delay a picture unnecessarily, and prepared resources should be reused only when they belong to the correct frame and processing domain. Intentional repeat detection, timeline cancellation and playback errors are separate cases; original-frame priority is not a promise that no frame can ever be lost.

Edition 在 MPC Video Renderer 基礎上加入 DLSS、選用深度估計、影片強化及額外畫格排程。它保留 DirectShow 渲染器介面與 D3D11 播放基礎。主要差異在於渲染器可以準備並保留多個畫格的資訊，而不是將所有處理視為彼此獨立的單張影像運算。

設計上優先維護原始畫格與其時序。選用運算不應造成不必要的呈現延遲，已準備的資源也只應在其對應正確畫格與處理領域時共用。主動重複幀辨識、時間軸取消與播放錯誤則屬不同情況；原始畫格優先並不等於任何情況下都絕不丟幀。

## 2.2 Layers / 技術分層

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

Edition 採用混合圖形架構。來源及顯示端仍以 D3D11 為基礎。MFG Runtime 使用 D3D12 Command List 與資源，傳入色彩、深度、運動及生成畫格輸出。混合路徑的目的，是在不取代整個渲染器及其播放器介面的情況下整合 DLSS 補幀。

```mermaid
flowchart LR
    A[D3D11 video processing] --> B[Resource interop and synchronization]
    B --> C[D3D12 MFG runtime]
    C --> D[Generated outputs]
    D --> E[D3D11 composition and presentation]
```

The diagram is an API-boundary view, not a statement that every texture transfer is zero-copy. Resource sharing, copying, transitions and lifetime rules must be checked separately for each path.

此圖從 API 邊界描述架構，並不代表所有 Texture 傳遞都不需複製。資源共用、複製、狀態轉換及生命週期規則須依各路徑分別檢查。

## 2.4 Analysis is separate from output / 分析與輸出分離

A picture prepared for model analysis is not necessarily the picture that should be presented. Depth and color analysis use source data so that results can be associated with the original frame. On an eligible early-original route, a native-size RGB conversion can be retained and reused for later processing. `PrepareEarlyOriginal()` records its sample, texture slice, PTS, epoch, rectangle and format key.

A matching timestamp alone is not sufficient after seeking or a format change. Early resource reuse checks the playback generation and source domain; GPU completion and ownership must also be valid. This prevents old textures or results from being treated as current data merely because timestamps match.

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

## Source code / 原始碼

| Source / 原始碼 | Main area / 主要內容 |
| --- | --- |
| [VideoRendererScheduling.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/VideoRendererScheduling.cpp) | DirectShow timing, cancellation and lookahead admission / 時序、取消與前瞻准入 |
| [DX11VideoPipeline.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11VideoPipeline.cpp) | Rendering routes / 渲染路徑 |
| [DX11DepthPrefetch.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11DepthPrefetch.cpp#L162-L215) | Early-original domain and eligibility / 提前處理領域與條件 |
| [DX11DepthPrefetch.cpp: PrepareEarlyOriginal](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11DepthPrefetch.cpp#L317-L453) | Source identity and resource reuse / 來源識別與資源共用 |
| [DX11VideoProcessorCompletedFrames.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DX11VideoProcessorCompletedFrames.cpp) | Completed buffer and presentation / 完成緩衝與呈現 |
| [Mfg/Runtime.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/Runtime.h) | D3D12 runtime interface / D3D12 Runtime 介面 |
| [Mfg/PresentationThread.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/PresentationThread.cpp) | Deadline-driven thread / 期限驅動執行緒 |
| [PlaybackCancellation.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/PlaybackCancellation.h) | Cancellation / 取消機制 |

## References / 參考資料

- [Original MPC Video Renderer](MPC-Video-Renderer-Architecture)
- [NVIDIA DLSS SDK](https://github.com/NVIDIA/DLSS)
- [Edition README](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/.github/README.md)

Next / 下一章: [03. Video Processing Pipeline](Video-Processing-Pipeline)

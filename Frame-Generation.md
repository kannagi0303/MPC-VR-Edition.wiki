# 05. Frame Generation

畫格生成與補幀

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

## 5.1 From game rendering to video / 從遊戲渲染到影片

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

## 5.2 Input preparation and GPU interop / 輸入準備與跨 API 整合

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

## 5.3 Generation count and media time / 生成數量與媒體時間

For an ideal interval from source time $t_a$ to $t_b$, a multiplier $m$ divides the interval into $m$ slots. Up to $m-1$ intermediate pictures can be placed in that interval. The runtime supports at most five generated outputs per evaluation in this revision; availability and validity also depend on the runtime and selected route.

對來源時間 $t_a$ 至 $t_b$ 的理想區間，倍率 $m$ 將區間分為 $m$ 個時槽，最多在其中放入 $m-1$ 張中間畫面。本版本 Runtime 每次推論最多支援五個生成輸出，實際可用數量及有效性亦取決於 Runtime 與選定路徑。

$$t_k=t_a+\frac{k}{m}(t_b-t_a),\qquad k=1,\ldots,m-1$$

This equation is an ideal illustration. Actual playback uses the retained source PTS, the display refresh rate, the accumulated slot budget and the runtime's output validity. See [Frame Timing and Presentation](Frame-Timing-and-Presentation) for the exact automatic slot calculation. Source rates at or above display rate bypass MFG.

此公式為理想示意。實際播放依保留來源 PTS、顯示刷新率、累積時槽預算及 Runtime 輸出有效性決定。精確的自動時槽計算請參閱 [畫格時序與呈現](Frame-Timing-and-Presentation)。片源幀率達到或超過顯示刷新率時，會略過 MFG。

## 5.4 History, scene changes and fallback / 歷史資訊、場景切換與回退

`QueueMfg()` checks route changes, repeat runs, motion analysis and source timing. A detected cut or incompatible history can require a reset. The session accepts optional depth; when usable depth is absent, it uses a neutral depth surface rather than inventing geometry. Generated output is not considered valid merely because evaluation returned successfully; the session also checks history and output status.

`QueueMfg()` 檢查路徑變更、連續重複畫格、運動分析及來源時序。偵測到切鏡或歷史資訊不相容時可能需要重置。Session 接受選用深度；缺少可用深度時使用中性深度表面，而非虛構場景幾何。推論成功並不代表生成輸出必然有效，Session 還會檢查歷史資訊與輸出狀態。

## 5.5 Limits and validation / 限制與驗證

Video-derived flow cannot recover all hidden surfaces, and a depth estimate is not an exact game-engine depth buffer. Occlusion, text, thin edges and fast camera motion remain difficult. A planned target FPS is not a measurement of generated frames actually presented. Validate timing, missed generation deadlines, original-frame handling and visual artifacts separately. No universal performance or image-quality gain is claimed here.

影片推估的光流無法還原所有被遮擋的表面，估計深度也不是精確的遊戲引擎深度緩衝。遮擋、文字、細邊緣及快速攝影機移動仍然具有挑戰。預定目標 FPS 並非實際呈現生成畫格的量測結果。應分別驗證時序、生成逾期、原始畫格處理與視覺瑕疵。本章不宣稱普遍的效能或畫質提升。

## Source code / 原始碼

- [Session.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/Session.cpp) — GPU banks, fences, input and output validity / GPU 資源組、Fence 與輸入輸出有效性。
- [Runtime.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/Runtime.cpp) — NGX execution / NGX 執行。
- [Runtime.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/Runtime.h) — Output and multiplier limits / 輸出與倍率上限。
- [DX11VideoProcessorMfg.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DX11VideoProcessorMfg.cpp) — QueueMfg, cadence, history and routing / 排程、節奏、歷史與路徑。
- [DX11VideoPipeline.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11VideoPipeline.cpp) — Native-size and fallback routes / 原尺寸與回退路徑。

## References / 參考資料

- [NVIDIA — DLSS](https://developer.nvidia.com/rtx/dlss)
- [NVIDIA — DLSS SDK](https://github.com/NVIDIA/DLSS)
- [NVIDIA — Optical Flow SDK](https://developer.nvidia.com/optical-flow-sdk)

Previous / 上一章: [04. Frame Timing and Presentation](Frame-Timing-and-Presentation)

Next / 下一章: [06. Optical Flow and Motion](Optical-Flow-and-Motion)

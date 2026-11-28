# 08. Super Resolution and DLAA

超解析度與 DLAA

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

## 8.1 Spatial and temporal reconstruction / 空間與時序重建

The upstream renderer already provides shader-based resizing and vendor video-processor extensions. A conventional spatial scaler reconstructs a larger image from the current frame using a sampling kernel. DLSS Super Resolution instead uses a learned reconstruction model with motion and history. DLAA uses the DLSS reconstruction technology at native output size for anti-aliasing rather than enlargement.

Edition integrates NVIDIA DLSS SR and DLAA into the video renderer. It does not replace the upstream RTX Video Super Resolution extension with DLSS; the two are different routes. NVIDIA's model architecture is external technology, while preparation of video-specific inputs is Edition's implementation.

原版渲染器已提供 Shader 縮放與廠商 Video Processor 擴充。傳統空間縮放器以取樣核從當前畫格重建更大影像。DLSS Super Resolution 則使用含運動與歷史資訊的學習式重建模型。DLAA 在原尺寸輸出使用 DLSS 重建技術進行反鋸齒，而不是放大。

Edition 將 NVIDIA DLSS SR 與 DLAA 整合至影片渲染器。它不是以 DLSS 取代原版 RTX Video Super Resolution 擴充；兩者為不同路徑。NVIDIA 模型架構屬於外部技術，影片專用輸入的準備則是 Edition 的實作。

| Method / 方法 | Input and output / 輸入與輸出 | Integration / 整合 |
| --- | --- | --- |
| Spatial scaler / 空間縮放 | Current picture / 當前畫面 | Upstream shaders or VP / 原版 Shader 或 VP |
| RTX VSR | Video super-resolution / 影片超解析度 | Upstream vendor VP extension / 原版廠商 VP 擴充 |
| DLSS SR | Temporal reconstruction with enlargement / 時序重建與放大 | Edition NGX integration / Edition NGX 整合 |
| DLAA | Same-size reconstruction / 同尺寸重建 | Edition NGX integration / Edition NGX 整合 |

## 8.2 Source eligibility and dimensions / 來源條件與尺寸

`CanDlssSRUpscale()` checks the selected feature, NVIDIA vendor, source size limit, color format, picture geometry and other route conditions. The ordinary decoded-source path requires an 8-bit ready D3D11 VP; compatible prepared RGB has a separate condition. HDR, RTX Video HDR, rotation and flip are excluded. DLAA is eligible at equal source and destination dimensions when enabled. SR requires enlargement in both dimensions.

`CanDlssSRUpscale()` 檢查選定功能、NVIDIA 廠牌、來源尺寸上限、色彩格式、畫面幾何及其他路徑條件。一般解碼來源路徑需要已就緒的 8 位元 D3D11 VP；相容的預先準備 RGB 另有條件。HDR、RTX Video HDR、旋轉與翻轉被排除。DLAA 啟用且來源與目標尺寸相同時符合條件；SR 要求寬高均放大。

| Source limit / 來源上限 | Long side / 長邊 | Short side / 短邊 |
| --- | ---: | ---: |
| SD | 1024 | 576 |
| 720p | 1280 | 720 |
| 1080p | 2048 | 1088 |
| 1440p | 2560 | 1440 |

These values are eligibility thresholds in `DlssSRSourceAllowed()`, not fixed output sizes. The target is the display-fit processing size.

這些值為 `DlssSRSourceAllowed()` 的適用門檻，而非固定輸出尺寸。目標是配合顯示範圍的處理尺寸。

## 8.3 Video-specific inputs / 影片專用輸入

The renderer prepares a native-size FP16 RGBA input for the original-frame SR route. A supported source-tone pass can write into this existing surface; otherwise the renderer copies the source into it. Source depth can be submitted before this conversion. The clean source is retained as a separate analysis reference where required, rather than analyzing already graded color as though it were the original.

The SR session supplies color, depth and motion to D3D11 NGX. Motion is estimated with NVOFA, with the optional validation described in [Optical Flow and Motion](Optical-Flow-and-Motion). Jitter offsets are set to zero because decoded video does not provide a game renderer's subpixel jitter sequence. If usable depth is absent, a flat depth value of 0.5 is used.

原始畫格 SR 路徑準備原尺寸 FP16 RGBA 輸入。符合條件的來源影調處理可寫入此既有表面，否則渲染器將來源複製至該表面。來源深度可在轉換前提交。必要時保留乾淨來源作為獨立分析參考，而不是將已調色影像當作原始來源分析。

SR Session 將色彩、深度及運動傳入 D3D11 NGX。運動由 NVOFA 估計，選用驗證方法見 [光流與運動](Optical-Flow-and-Motion)。由於解碼影片沒有遊戲渲染器的次像素抖動序列，Jitter Offset 設為零。缺少可用深度時使用 0.5 的平坦深度值。

```mermaid
flowchart TD
    A[Source RGB] --> B[FP16 input]
    A -.-> D[Optional depth analysis]
    B --> M[NVOFA and motion validation]
    B --> N[D3D11 NGX SR / DLAA]
    M -.-> N
    D -.-> N
    H[Prior SR history] -.-> N
    N --> O[Reconstructed picture]
```

## 8.4 Temporal continuity / 時序連續性

`DlssSR.cpp` can reuse a valid output for the same PTS within the same session. A changed session, invalid or reversed timestamp, long gap or detected scene cut requires history handling. The continuous-gap limit is three expected intervals, clamped to 100–250 ms. Scene detection results are polled asynchronously; the code does not block waiting for a result. NGX receives a reset flag when motion history is invalid.

The history comes from prior SR evaluations. Bidirectional optical flow is a motion validation method; it does not by itself prove the SR neural model consumes future video frames. Lookahead elsewhere in Edition can prepare inputs, which is a separate mechanism.

`DlssSR.cpp` 可在同一 Session 中共用相同 PTS 的有效輸出。Session 變更、無效或倒退的時間戳、過長間隔或偵測到切鏡時，需要處理歷史資訊。連續區間上限為三個預期畫格間隔，限制於 100–250 ms。切鏡結果以非同步輪詢取得，程式不阻塞等待結果。運動歷史無效時向 NGX 傳入重置旗標。

歷史來自先前 SR 推論。雙向光流是一種運動驗證方法，本身不能證明 SR 神經模型使用未來影片畫格。Edition 其他部分的前瞻處理可提前準備輸入，屬於另一種機制。

## 8.5 Processing order and cost / 處理順序與成本

Upscale first gives MFG a larger picture; MFG first can reduce generation resolution on supported native-size routes, but the resizer must process both original and generated pictures. For post-MFG SR, the original-frame source-tone route is not automatically applied to generated inputs. The normal route or fallback remains responsible when an optimization is ineligible.

先放大使 MFG 處理較大畫面；先補幀在支援的原尺寸路徑可降低生成解析度，但縮放器必須處理原始與生成畫面。對補幀後 SR，不會自動將原始畫格專用來源影調路徑套用至生成輸入。最佳化不符合條件時，由正常路徑或回退路徑負責處理。

```mermaid
flowchart TD
    A[Source picture] --> C{Selected order and eligibility}
    C -->|Upscale first| S[SR or VSR]
    S --> G[MFG at larger size]
    C -->|MFG first| F[MFG at source size when eligible]
    F --> U[Upscale original and generated]
    G --> P[Presentation]
    U --> P
```

As an illustration, 1920×1080 to 3840×2160 increases pixel count by four. It does not imply exactly four times the GPU execution time. The best order depends on model cost, motion artifacts, memory transfers and available presentation time. Compare the same clip and settings to measure both paths.

例如 1920×1080 放大至 3840×2160 時，像素數量增加為四倍。這並不代表 GPU 執行時間必然為四倍。最佳順序取決於模型成本、運動瑕疵、記憶體傳輸及可用呈現時間。應以相同影片及設定量測兩種路徑。

## Source code / 原始碼

- [DX11SuperResolution.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11SuperResolution.cpp) — Eligibility and source preparation / 適用條件與來源準備。
- [DlssSR.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/DlssSR.cpp) — NGX evaluation, motion and history / NGX 推論、運動與歷史。
- [DX11VideoPipeline.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11VideoPipeline.cpp) — Pre/post-MFG routing / 補幀前後路徑。
- [Session.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/Session.cpp) — Generation-side inputs / 生成端輸入。

## References / 參考資料

- [NVIDIA — DLSS](https://developer.nvidia.com/rtx/dlss)
- [NVIDIA — DLSS SDK](https://github.com/NVIDIA/DLSS)
- [NVIDIA — Optical Flow SDK](https://developer.nvidia.com/optical-flow-sdk)
- [NVIDIA — How to Successfully Integrate DLSS 3](https://developer.nvidia.com/blog/how-to-successfully-integrate-dlss-3/)

Previous / 上一章: [07. Repeat Frame Detection](Repeat-Frame-Detection)

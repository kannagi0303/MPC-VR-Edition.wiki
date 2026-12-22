# Technology Map

技術與研究索引

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

Use this map to move from a technology to its research basis, design chapter and source code. For the system-level reading path, see [Architecture and Design Overview](Architecture-and-Design-Overview).

使用本頁由技術查找研究依據、設計章節與原始碼。整體系統閱讀路徑見 [架構與設計總覽](Architecture-and-Design-Overview)。

## A. Upstream foundation / 原版基礎

| Technology / 技術 | Origin and role / 來源與用途 | Source / 原始碼 |
| --- | --- | --- |
| DirectShow | Filter graph and sample timing / Filter Graph 與樣本時序 | [VideoRenderer.cpp](https://github.com/Aleksoid1978/VideoRenderer/blob/6be828bfc415aa72286862e6e262eb652abd9a53/Source/VideoRenderer.cpp) |
| DXVA2 / D3D11 VP | Hardware-assisted video processing / 硬體輔助影片處理 | [DXVA2VP.cpp](https://github.com/Aleksoid1978/VideoRenderer/blob/6be828bfc415aa72286862e6e262eb652abd9a53/Source/DXVA2VP.cpp), [D3D11VP.cpp](https://github.com/Aleksoid1978/VideoRenderer/blob/6be828bfc415aa72286862e6e262eb652abd9a53/Source/D3D11VP.cpp) |
| Chroma reconstruction, scaling, HDR | Upstream shaders and video processors / 原版 Shader 與影片處理器 | [Upstream shaders](https://github.com/Aleksoid1978/VideoRenderer/tree/6be828bfc415aa72286862e6e262eb652abd9a53/Shaders) |
| RTX VSR / HDR | Existing NVIDIA VP extensions / 原有 NVIDIA VP 擴充 | [D3D11VP.cpp](https://github.com/Aleksoid1978/VideoRenderer/blob/6be828bfc415aa72286862e6e262eb652abd9a53/Source/D3D11VP.cpp#L712-L891) |

See / 另見: [MPC Video Renderer Architecture](MPC-Video-Renderer-Architecture).

## B. Reconstruction and motion / 影像重建與運動

### Super Resolution / 超解析度

[08. Super Resolution and DLAA](Super-Resolution-and-DLAA)

External technology: NVIDIA DLSS SR, DLAA and RTX Video Super Resolution. Edition adapts the DLSS integration to decoded video, including source resolution eligibility, input preparation, history, optional depth, and processing order. RTX VSR already exists in the original renderer; Edition adds integration with its expanded processing routes.

外部技術為 NVIDIA DLSS SR、DLAA 與 RTX Video Super Resolution。Edition 將 DLSS 整合至已解碼影片，包含來源解析度條件、輸入準備、歷史資訊、選用深度及處理順序。RTX VSR 已存在於原版，Edition 增加其與擴充處理路徑的整合。

- Research / 技術參考: [NVIDIA DLSS SDK](https://github.com/NVIDIA/DLSS).
- Source / 原始碼: [DlssSR.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/DlssSR.cpp), [DX11SuperResolution.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11SuperResolution.cpp).
- Detailed chapter topics / 詳細章節主題: temporal reconstruction, motion input, DLAA, input precision, pre/post-MFG order / 時序重建、運動輸入、DLAA、輸入精度及補幀前後順序。

### Frame Generation and Optical Flow / 補幀與光流

[05. Frame Generation](Frame-Generation) · [06. Optical Flow and Motion](Optical-Flow-and-Motion) · [06A. Optical Flow Interpolation](Optical-Flow-Interpolation) · [07. Repeat Frame Detection](Repeat-Frame-Detection)

Edition 0.3.2 — [MFG Motion Repair / MFG 光流校正與畫格修復](MFG-Motion-Repair)

External technology: NVIDIA DLSS MFG. Edition integrates the generation runtime with video-derived motion and depth inputs, timestamp-based cadence, and a presentation policy. Optical flow describes apparent motion between images; it is not the same as game-engine motion vectors with access to scene geometry.

外部技術為 NVIDIA DLSS MFG。Edition 整合生成 Runtime、影片衍生運動與深度輸入、時間戳補幀節奏及呈現策略。光流描述影像之間的表觀運動，與可直接取得場景幾何的遊戲引擎運動向量不同。

- Research / 技術參考: [NVIDIA DLSS SDK](https://github.com/NVIDIA/DLSS), [NVIDIA Optical Flow SDK](https://developer.nvidia.com/optical-flow-sdk).
- Source / 原始碼: [DlssOpticalFlow.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/DlssOpticalFlow.cpp), [Mfg/Runtime.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/Runtime.h), [AutoCadence.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/AutoCadence.h).
- Detailed chapter topics / 詳細章節主題: motion estimation, interpolation, frame banks, D3D11/D3D12 interop, cadence, repeat detection / 運動估計、插幀、畫格資源組、跨 API 整合、節奏與重複幀辨識。

See / 另見: [Frame Timing and Presentation](Frame-Timing-and-Presentation).

## C. Scene understanding / 場景資訊

### Depth Estimation / 深度估計

External research: Apple's Depth Pro 2. The optional Edition resource uses Depth Pro 2-S, 352 × 192, W4 and upstream mixed FP16 precision. Edition connects the model output to supported consumers and manages its streaming state and frame identity. Model accuracy and the renderer's mapped depth values must be discussed separately.

The depth resource is research-only under its model license and is disabled by default. W4 is a streaming window configuration, not a claim that the model sees four future frames. Renderer lookahead is a separate system.

外部研究為 Apple Depth Pro 2。Edition 選用資源使用 Depth Pro 2-S、352 × 192、W4 與上游混合 FP16 精度。Edition 將模型輸出連接至支援的使用端，並管理串流狀態及畫格識別。模型精度與渲染器映射後的深度值必須分開討論。

深度資源依模型授權僅供允許的研究用途，預設停用。W4 是串流視窗設定，不代表模型會看到四個未來畫格。渲染器前瞻處理屬於獨立系統。

- Research / 研究參考: [Depth Pro 2: Sharp and Temporally Consistent Metric Monocular Depth](https://arxiv.org/abs/2611.26603), [Official repository](https://github.com/apple-aiml-research/ml-depth-pro-2).
- Source / 原始碼: [Model resources](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/models/README.md), [DepthStreamContract.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Depth/DepthStreamContract.h), [DepthNative.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Depth/DepthNative.cpp).
- Detailed chapter topics / 詳細章節主題: monocular depth, temporal state, streaming reset, depth representation and consumer mapping / 單目深度、時序狀態、串流重置、深度表示與使用端映射。

### Native DirectML / 原生 DirectML

External technology: Microsoft's DirectML. Edition uses native graph resources for its models. The native CPU converter prepares the pinned depth checkpoint resources; it is a build-time tool, not the playback inference engine.

外部技術為 Microsoft DirectML。Edition 使用原生模型圖資源。原生 CPU 轉換器準備固定版本深度 Checkpoint 的資源；它屬於建置階段工具，而非播放期間的推論引擎。

- Research / 技術參考: [Microsoft DirectML](https://learn.microsoft.com/en-us/windows/ai/directml/dml).
- Source / 原始碼: [DepthNative.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Depth/DepthNative.cpp), [Depth converter guide](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/build-support/depth/README.md).
- Detailed chapter topics / 詳細章節主題: operator graphs, weight packing, state buffers, graph execution, conversion and verification / 運算子圖、權重封裝、狀態緩衝、圖執行、轉換與驗證。

## D. Color and tone / 色彩與影調

### SVDLUT and Temporal Color Calibration / SVDLUT 與時序色彩校正

External research: Lightweight and Fast Real-time Image Enhancement via Decomposition of the Spatial-aware Lookup Tables (ICCV 2025). Edition integrates a pretrained FiveK sRGB graph and adds calibration and temporal processing for video. The model interface defines a 256 × 256 input, 33-entry LUT dimension and 17-entry grid dimension. These dimensions describe the implementation resources, not the final video size.

外部研究為 ICCV 2025 的 Lightweight and Fast Real-time Image Enhancement via Decomposition of the Spatial-aware Lookup Tables。Edition 整合 FiveK sRGB 預訓練模型圖，並加入影片校正與時序處理。模型介面定義 256 × 256 輸入、33 點 LUT 維度與 17 點 Grid 維度。這些是實作資源尺寸，而非最終影片尺寸。

- Research / 研究參考: [SVDLUT paper](https://arxiv.org/abs/2508.16121), [Official implementation](https://github.com/WontaeaeKim/SVDLUT).
- Source / 原始碼: [SvdLutModel.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/SvdLutModel.h), [SvdLutB2Refined.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/SvdLutB2Refined.h), [SvdLutTemporalStatistics.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/SvdLutTemporalStatistics.h).
- Detailed chapter topics / 詳細章節主題: 3D LUT, decomposition, spatial parameters, calibrated luminance, gradient protection, temporal stabilization / 3D LUT、分解、空間參數、輝度校正、漸層保護與時序穩定。

### Memory Color and Skin Tone / 記憶色與膚色

Edition uses a color-family heuristic, not semantic object segmentation. The shader measures source color direction, luma and chroma, computes soft weights for skin, foliage and sky, adjusts hue/chroma and limits the result to the output RGB gamut. A similar color may belong to a different object. These methods require a separate discussion of perceptual color research and Edition's own chosen coefficients.

Edition 使用色彩族群啟發式方法，而非語意物體分割。Shader 測量來源色彩方向、亮度訊號及彩度，計算膚色、植物與天空的柔性權重，調整色相與彩度，再將結果限制在輸出 RGB 色域內。相似色彩可能屬於不同物體。這些方法需要分開討論感知色彩研究及 Edition 自行選擇的係數。

- Source / 原始碼: [PerceptualColorShader.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/PerceptualColorShader.h).
- Detailed chapter topics / 詳細章節主題: memory and preferred colors, color-family weighting, skin-tone diversity, brightness preservation, gamut fitting / 記憶色與偏好色、色彩族群權重、膚色多樣性、亮度保留與色域限制。
- Literature / 文獻: see [Memory Color](Memory-Color) and [Skin Tone](Skin-Tone); no direct paper-to-code attribution is made here / 見記憶色與膚色專章，本頁不宣稱程式直接採用某篇論文。

### Adaptive Tone / 自適應影調

Edition's `AdaptiveToneCurve.h` uses a 256-bin histogram, robust percentile estimates and a constrained cubic Hermite curve. It is a conservative hand-designed heuristic, not a trained scene classifier. Its conditions limit contrast expansion for nearly flat, already broad-range or strongly high/low-key scenes.

Edition 的 `AdaptiveToneCurve.h` 使用 256-bin 直方圖、百分位數估計及受限制的三次 Hermite 曲線。此方法是保守的人工啟發式設計，而非經訓練的場景分類器。其條件限制近乎平坦、已有廣泛亮度範圍，或明顯高調／低調場景的對比擴張。

- Source / 原始碼: [AdaptiveToneCurve.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/AdaptiveToneCurve.h), [DX11AdaptiveTone.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11AdaptiveTone.cpp).
- Detailed chapter topics / 詳細章節主題: histogram percentiles, contrast range, monotone curve design, temporal and shot behavior / 直方圖百分位數、對比範圍、單調曲線設計及時序與鏡頭行為。

### Depth-aware Enhancement / 深度輔助強化

The perceptual shader can use valid depth to adjust enhancement weighting. A separate far-dimming mask uses spatial and temporal stabilization. This color-specific mask is not the raw depth map used by NGX. The current README describes a maximum 7.5% linear-light dimming at full Color Enhancement strength, subject to the depth mask and highlight protection.

感知 Shader 可使用有效深度調整強化權重。獨立遠景微暗化遮罩使用空間與時序穩定處理。這個色彩專用遮罩不是 NGX 所用的原始深度圖。目前 README 說明 Color Enhancement 全強度時，線性光微暗化最大為 7.5%，並受深度遮罩及高光保護限制。

- Source / 原始碼: [PerceptualColorShader.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/PerceptualColorShader.h), [Edition README](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/.github/README.md).
- Detailed chapter topics / 詳細章節主題: depth confidence, spatial weighting, temporal mask alignment, linear-light exposure / 深度可信度、空間權重、時序遮罩對齊及線性光曝光。

## E. System integration / 系統整合

| Topic / 主題 | Technical focus / 技術重點 | Source / 原始碼 |
| --- | --- | --- |
| Temporal processing / 時序處理 | Separate histories, PTS and scene boundaries / 獨立歷史資訊、PTS 與場景邊界 | [DepthStreamContract.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Depth/DepthStreamContract.h), [SvdLutTemporalStatistics.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/SvdLutTemporalStatistics.h) |
| Lookahead and buffering / 前瞻與緩衝 | Ready resources, deadlines, early analysis / 就緒資源、期限與提前分析 | [DX11DepthPrefetch.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11DepthPrefetch.cpp), [CompletedFrames.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DX11VideoProcessorCompletedFrames.cpp) |
| Resource optimization / 資源最佳化 | Texture reuse, shader caching and ownership / Texture 共用、Shader 快取與所有權 | [DX11VideoPipeline.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11VideoPipeline.cpp), [FixedShaderBytecode.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/FixedShaderBytecode.h) |
| Playback lifecycle / 播放生命週期 | Startup, seek, cancellation and resize / 啟動、定位、取消與縮放 | [VideoRendererLifecycle.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/VideoRendererLifecycle.cpp), [DX11Presentation.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11Presentation.cpp) |
| VR Projection / VR 投影 | Projection, view geometry, profile routing / 投影、視野幾何及設定檔路徑 | [DX11VideoProcessorJvr.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DX11VideoProcessorJvr.cpp) |
| Statistics and OSD / 統計與 OSD | Buffer timeline, target vs measured rate / 緩衝時間軸、目標與實測頻率 | [DX11Statistics.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11Statistics.cpp), [FeatureOsd.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/FeatureOsd.h) |

The detailed chapters separate external research, actual implementation, limitations and validation. An algorithm name in a source file is not enough to establish a research attribution or a measured quality improvement.

詳細章節分開呈現外部研究、實際實作、限制及驗證。單靠原始碼中的演算法名稱，不足以建立研究歸屬或證明實測畫質提升。

## Detailed system chapters / 系統整合專章

- [20. Lookahead and Video Buffer / 前瞻處理與影片緩衝](Lookahead-and-Video-Buffer)
- [21. Temporal Processing / 時序處理](Temporal-Processing)
- [22. Performance Optimization / 效能最佳化](Performance-Optimization)
- [23. Playback Lifecycle / 播放生命週期](Playback-Lifecycle)
- [24. VR Projection / VR 投影](VR-Projection)
- [25. Statistics and OSD / 統計資訊與 OSD](Statistics-and-OSD)
- [26. Research and Validation / 研究與驗證](Research-and-Validation)

[Return to Home / 返回首頁](Home)

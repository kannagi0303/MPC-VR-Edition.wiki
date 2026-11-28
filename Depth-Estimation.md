# 09. Depth Estimation

深度估計

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

Estimate a useful additional scene signal from the decoded image. The optional depth model is selected for its practical contribution to reconstruction and other compatible consumers, with a resolution that fits the playback budget.

從解碼影像估計有用的額外場景訊號。選用深度模型著重對重建及其他相容使用端的實用貢獻，解析度則配合播放運算預算。

## 9.1 Beyond a flat image / 超越平面影像

A decoded video provides color samples on a two-dimensional plane. It does not normally provide the scene geometry that a game renderer can access. Depth estimation adds another kind of information: an estimate of how surfaces are arranged in space. It allows a renderer to treat two regions differently even when their colors are similar.

I consider depth important supporting information. Its value is not limited to DLSS. With an estimate of depth, image enhancement can take the spatial structure of a scene into account rather than only its two-dimensional appearance. I am also interested in depth as a fundamental part of environmental perception in applications such as autonomous driving. The accuracy requirements of those applications are very different from those of video playback.

已解碼的影片提供二維平面上的色彩取樣，通常不包含遊戲渲染器可取得的場景幾何資訊。深度估計增加另一種資訊：場景中各個表面在空間中的排列估計。即使兩個區域的色彩相近，渲染器也有可能依據空間位置採取不同的處理方式。

我認為深度是很重要的輔助資訊，價值並不侷限於 DLSS。有了深度估計，影像強化就能考慮場景的空間結構，而不只是二維平面的表現。我也關注深度作為自駕車等應用感知環境的重要資訊。不過，那些應用與影片播放的準確度要求有很大的差別。

## 9.2 Depth and human visual perception / 深度與人類視覺感知

Human vision uses several kinds of information to perceive spatial relationships. Even a flat photograph contains pictorial cues, including occlusion, relative size, perspective, texture gradients, shading and blur. Motion parallax can provide additional depth cues across time. Binocular disparity is another cue when the two eyes receive different views of the scene.

Research on the contributions of pictorial, motion and binocular cues to perceived distance shows why depth is not simply a property of a single pixel. Depth perception combines evidence from the image and its surroundings. Research on luminance contrast and pictorial depth also indicates that contrast can contribute to the perception of spatial structure.

This provides a research direction for video enhancement: adjustments can depend on estimated spatial relationships instead of applying the same transformation everywhere. It does not establish that distant objects should always be darker, sharper or less saturated. Those are separate hypotheses requiring their own tests. A normal flat display also does not become a stereoscopic display merely because the renderer has estimated a depth map.

人類視覺利用多種資訊感知空間關係。即使是平面照片，也包含遮擋、相對大小、透視、紋理梯度、明暗及模糊等圖像深度線索。運動視差可在時間上提供額外的深度線索。當雙眼接收到不同的場景視角時，雙眼視差也是另一項線索。

關於圖像、運動及雙眼線索對距離感知的研究，說明深度並不是單一像素本身的屬性。深度知覺結合影像及其周圍的資訊。亮度對比與圖像深度的相關研究也指出，對比可以參與空間結構的感知。

這提供了影片強化的研究方向：依照估計的空間關係調整影像，而非對所有區域套用相同轉換。但這並不能證明遠景永遠應該更暗、更銳利或更低飽和度。這些是需要分別驗證的假設。渲染器取得深度圖也不代表一般平面顯示器會因此成為立體顯示器。

| Cue / 線索 | Information / 資訊 |
| --- | --- |
| Occlusion / 遮擋 | Relative ordering of surfaces / 表面的相對前後關係 |
| Perspective and texture / 透視與紋理 | Spatial layout and scale relationships / 空間排列與尺度關係 |
| Shading and contrast / 明暗與對比 | Possible shape and spatial relationships / 可能的形狀與空間關係 |
| Motion parallax / 運動視差 | Relative motion associated with distance / 與距離有關的相對運動 |

These are examples of perceptual cues, not a list of the internal operations of Depth Pro 2 or Edition.

這些是視覺感知線索的例子，而非 Depth Pro 2 或 Edition 的內部演算法清單。

## 9.3 From monocular estimation to model selection / 從單目深度估計到模型選擇

Monocular depth estimation predicts scene depth from an ordinary camera image. The projection from three-dimensional space to a two-dimensional image loses information. Different arrangements of objects can produce similar images, so the inverse problem is not uniquely determined. Learned models use statistical regularities from training data to estimate plausible depth.

Apple's Depth Pro 2 is designed for metric monocular depth estimation in images and videos. Its official implementation supports streaming inference with state carried across frames. Edition uses a specific exported configuration of the smaller Depth Pro 2-S model, not the full-resolution configuration described in the research demonstrations.

The project previously used ZipDepth. My reason for changing models was practical: I wanted better results without increasing the computational burden. This is a pipeline-level selection criterion. A model should be evaluated together with the rest of the playback pipeline.

單目深度估計從一般攝影機影像預測場景深度。三維空間投影到二維影像時會損失資訊。不同的物體排列可能產生相近的影像，因此這個反問題並沒有唯一解。學習式模型利用訓練資料中的統計規律，估計合理的深度。

Apple 的 Depth Pro 2 為圖片與影片的公制單目深度估計設計。其官方實作支援跨畫格保留狀態的串流推論。Edition 採用較小的 Depth Pro 2-S 模型的特定匯出配置，而非研究展示中的完整解析度配置。

專案先前使用 ZipDepth。我更換模型的理由很實際：希望在不增加運算負擔的情況下得到更好的結果。這是以整體管線為考量的選擇標準。模型必須與其餘播放管線一起評估。

| Resource / 資源 | Edition configuration / Edition 配置 |
| --- | --- |
| Model / 模型 | Depth Pro 2-S |
| Input / 輸入 | 352 × 192 |
| Streaming window / 串流視窗 | W4 |
| Precision / 精度 | Upstream mixed FP16 / 上游混合 FP16 |
| Execution / 執行 | Native DirectML |
| Availability / 可用性 | Optional research resources, disabled by default / 選用研究資源，預設停用 |

The model files are `dp2-s-w4-352x192-fp16.dmlgraph` and `depthpro2-s-fp16.dmlweights`. The official checkpoint is pinned at revision `903a1c1ade918831d138adcc4aedbcc8f4da0078`. W4 describes a streaming window, not four future frames. The temporal state and DirectML execution are discussed in their respective chapters.

模型檔案為 `dp2-s-w4-352x192-fp16.dmlgraph` 與 `depthpro2-s-fp16.dmlweights`。官方 Checkpoint 固定於 revision `903a1c1ade918831d138adcc4aedbcc8f4da0078`。W4 描述串流視窗，並不表示四個未來畫格。時序狀態及 DirectML 執行將在各自的專章中說明。

## 9.4 Resolution and useful information / 解析度與有效資訊

Edition does not need to run depth inference at the full video resolution. Its current model input is 352 × 192. Compared with a 3840 × 2160 picture, this is a much smaller spatial grid. The depth map can still represent the broad arrangement of foreground and background surfaces, although it can lose thin objects and boundary details. Upsampling the map does not recover information that the model never estimated.

I question whether increasing depth resolution to the full picture size would provide enough additional viewing benefit to justify the cost. Higher resolution may give better spatial detail, but if the benefit in the actual picture is very small, a much larger inference workload is not necessarily worthwhile. The choice depends on the result, not just the resolution.

Edition 不需要以完整影片解析度執行深度推論。目前模型輸入為 352 × 192。與 3840 × 2160 的畫面相比，這是小得多的空間網格。深度圖仍可表示前景與背景表面的基本排列，但可能失去細小物體及邊界細節。將深度圖放大並不能恢復模型原本沒有估計到的資訊。

我質疑將深度解析度提高至完整畫面大小，是否能帶來足以回收運算成本的觀看效益。較高解析度可能提供更好的空間細節，但如果最終畫面改善非常小，大幅增加推論負擔不見得值得。選擇取決於結果，而非單純的解析度數字。

| Grid / 網格 | Samples / 樣本數 |
| --- | ---: |
| 352 × 192 | 67,584 |
| 1920 × 1080 | 2,073,600 |
| 3840 × 2160 | 8,294,400 |

$$
\frac{352\cdot192}{3840\cdot2160}\times100\%\approx0.815\%
$$

The 352 × 192 grid contains about 1/123 as many samples as a 4K UHD picture. This compares spatial sample counts only. Actual inference cost depends on the model architecture, tokenization, memory, operators and GPU utilization; it is not a 123-fold measured speedup. The exported graph has a fixed input shape, so these larger grids are illustrative alternatives, not selectable settings in this baseline.

352 × 192 網格的樣本數約為 4K UHD 畫面的 1/123。這僅比較空間取樣數量。實際推論成本取決於模型架構、Token 化、記憶體、算子與 GPU 利用率，並非實測快了 123 倍。匯出圖具有固定輸入形狀，因此較大網格僅供說明，而非此基準版本可選擇的設定。

## 9.5 Depth representation in Edition / Edition 的深度表示

The model's estimated depth and the renderer's consumer depth values have different meanings. Depth Pro 2 is a metric estimation model, but Edition maps its prediction into a narrow normalized range for its own consumers. The GPU normalization path uses the current prediction range and, where valid, a stabilized reference range. The resulting values are not meters and must not be interpreted as calibrated real-world distances.

The common storage convention is 0.44 for near, 0.50 for neutral and 0.56 for far. For a valid inverse-depth prediction without reference-range blending, the simplified mapping is:

模型估計的深度與渲染器提供給使用端的深度值，具有不同意義。Depth Pro 2 是公制深度估計模型，但 Edition 將預測結果映射至供自身使用端使用的狹窄正規化範圍。GPU 正規化路徑利用當前預測範圍，並在有效時使用穩定化的參考範圍。結果並非公尺，不能解讀為經校準的真實世界距離。

共用儲存慣例為近處 0.44、中性 0.50、遠處 0.56。對有效的逆深度預測，在不混合參考範圍的情況下，簡化映射為：

$$
r=\operatorname{clamp}\left(\frac{q-q_{\min}}{q_{\max}-q_{\min}},0,1\right),\qquad d=0.56-0.12r
$$

Here $q$ is an inverse-depth sample in the normalization stage. A larger inverse-depth value corresponds to a nearer surface. The shader uses neutral 0.50 for invalid predictions or an invalid range. Actual range stabilization is covered in the temporal depth chapter. The consumer expansion shader can also reverse depth or adjust its span, and returns neutral outside valid picture bounds.

其中 $q$ 為正規化階段的逆深度樣本。較大的逆深度值對應較近的表面。預測值或範圍無效時，Shader 使用中性值 0.50。實際的範圍穩定化將於時序深度章節說明。使用端的展開 Shader 也能反轉深度或調整跨度，並在有效畫面範圍之外回傳中性值。

```mermaid
flowchart LR
    A[Decoded original] --> B[Capture and resize]
    B --> C[Depth Pro 2-S W4]
    C --> D[Normalize and validate]
    D --> E[Frame-associated depth map]
    E --> F[Consumer mapping]
    D --> G[Neutral depth if invalid]
```

![The same image can be accompanied by an estimated spatial ordering signal.](./assets/depth-scene-representation.png)

*The same image can be accompanied by an estimated spatial ordering signal.*

*同一張影像可搭配估計的空間遠近資訊。*

## 9.6 Shared depth and depth-aware enhancement / 共用深度與深度感知強化

Depth was initially introduced to provide information expected by DLSS. Edition can route the same depth estimation system to SR/DLAA, MFG, or both. The color enhancement shader can also use available depth to modulate preferred color and skin tone adjustments, and to dim distant regions using a separate mask. These operations have different goals and may need different mappings of the shared depth estimate.

I see depth as an opportunity to extend image enhancement beyond flat color processing. Which techniques are worth adding depends on whether research in visual perception can be translated into a practical implementation and whether the resulting benefit is sufficient. I do not want to add an effect only because depth makes it possible.

深度最初用於提供 DLSS 所需的資訊。Edition 可以將相同的深度估計系統用於 SR/DLAA、MFG，或同時提供給兩者。色彩強化 Shader 也可利用有效深度調節偏好色與膚色的強化程度，並透過獨立遮罩微暗化遠處區域。這些操作的目的不同，因此可能需要以不同方式映射共用的深度估計結果。

我將深度視為影像強化超越平面色彩處理的機會。哪些技術值得加入，取決於視覺心理研究是否能轉化為實用的程式，以及最後的效益是否足夠。我不希望只因為有了深度就加入某種效果。

```mermaid
flowchart TD
    A[Shared depth estimation] --> B[DLSS SR or DLAA]
    A --> C[MFG]
    A --> D[Depth-aware color weighting]
    A --> E[Separate far-dimming mask]
    A --> F[Depth overlay]
    D --> G[Video enhancement]
    E --> G
```

Sharing the estimate can avoid repeated model inference for the same eligible original. It is not free: each consumer still needs appropriate sampling, validation and any additional processing. The far-dimming mask is a separate representation, not the raw map used by NGX or the preview. The detailed visual design and formulas belong in the Depth-aware Enhancement chapter.

共用估計結果可以避免為同一個符合條件的原始畫格重複執行模型推論。但這並非完全沒有成本：各使用端仍需適當取樣、驗證與必要的額外處理。遠景微暗化遮罩為獨立表示，並非 NGX 或預覽所使用的 RAW 深度圖。詳細視覺設計與公式將在深度感知影像強化章節說明。

## 9.7 Visualization and predictable limitations / 視覺化與可預期的限制

The depth overlay serves two purposes, similar to the optical-flow display: it helps me inspect the analysis during development, and it lets users see that the system is actually working. A visually plausible depth map does not by itself prove that the estimate is correct or improves the output.

Monocular estimation has predictable limitations. Reflections, transparent objects, flat graphics, unusual compositions and small details can be ambiguous. Low-resolution inference adds further spatial limits, and temporal inconsistency may affect video even when each individual map looks reasonable. I regard these as foreseeable limitations of the technology and available hardware, rather than reasons to demand perfect reconstruction at any cost.

深度疊圖與光流顯示具有相似的兩個用途：協助我在開發時檢查分析結果，以及讓使用者看到實際運作的系統。視覺上合理的深度圖，本身並不能證明估計正確或最終畫面一定有所改善。

單目估計存在可預期的限制。反射、透明物體、平面圖形、特殊構圖與細小細節可能具有歧義。低解析度推論進一步限制空間細節，即使每張深度圖個別看起來合理，時序不一致也可能影響影片。我將這些視為技術及可用硬體的可預期限制，而不是不計成本追求完美重建的理由。

Edition checks availability, frame identity and applicable validity conditions. When the depth resource is disabled or unavailable, DLSS consumers use neutral depth. This does not mean neutral depth produces the same result as a correct estimate; it provides a usable fallback without requiring the optional model. The model is not a safety-grade sensor or a measurement instrument.

Edition 檢查資源可用性、畫格識別及適用的有效條件。深度資源停用或不可用時，DLSS 使用端使用中性深度。這不代表中性深度與正確估計的結果相同，而是提供不依賴選用模型的可用回退方式。此模型並非安全等級感測器或測量儀器。

## 9.8 Research resources and evaluation / 研究資源與驗證

The Apple checkpoint and its derived graph and weights are subject to the Apple Machine Learning Research Model License Agreement. Edition disables depth by default and documents its permitted research purposes (non-commercial scientific research and academic development). The renderer's open-source license does not replace the model's separate license. Consult the agreement and research notice before using or redistributing model resources.

A meaningful evaluation should compare the same scenes with depth disabled and enabled, keep the other settings unchanged, and consider temporal stability, boundary artifacts, visual benefit and playback cost. The model selection and expected return described above are design judgments. This chapter does not contain a controlled benchmark establishing the improvement of Depth Pro 2-S over ZipDepth or a universal optimal resolution.

Apple Checkpoint 及其衍生圖資源與權重受 Apple Machine Learning Research Model License Agreement 約束。Edition 預設停用深度，並記錄其允許的研究用途（非商業科學研究與學術開發）。渲染器的開源授權不能取代模型的獨立授權。使用或散布模型資源之前，請參閱授權協議及研究用途說明。

有意義的驗證應以相同場景比較停用與啟用深度，保持其他設定不變，並考慮時序穩定、邊界瑕疵、視覺效益與播放成本。前述模型選擇及預期報酬屬於設計判斷。本章沒有提供證明 Depth Pro 2-S 相對 ZipDepth 提升幅度或通用最佳解析度的控制變因測試。

## Source code / 原始碼

- [Model resources](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/models/README.md) — Configuration, checkpoint and license / 配置、Checkpoint 與授權。
- [Depth.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Depth/Depth.cpp) — Source capture and scheduling / 來源擷取與排程。
- [DepthGpuShaders.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Depth/DepthGpuShaders.h) — Prediction normalization / 預測正規化。
- [DepthDrawShader.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Depth/DepthDrawShader.h) — Consumer expansion / 使用端展開。
- [DepthStreamContract.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Depth/DepthStreamContract.h) — Streaming state / 串流狀態。
- [PerceptualColorShader.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/PerceptualColorShader.h) — Depth-aware color and separate dimming mask / 深度感知色彩與獨立微暗化遮罩。

## References / 參考資料

- [Apple — Depth Pro 2: Sharp and Temporally Consistent Metric Monocular Depth](https://machinelearning.apple.com/research/depth-pro-2-monocular) — Model research / 模型研究。
- [Apple — Official Depth Pro 2 repository](https://github.com/apple-aiml-research/ml-depth-pro-2) — Streaming implementation / 串流實作。
- [Apple — Depth Pro 2-S model card](https://huggingface.co/apple/DepthPro2-S) — Model resource / 模型資源。
- [Apple — Core ML streaming exports](https://huggingface.co/apple/DepthPro2-coreml/blob/main/README.md) — W4 configuration and license context / W4 配置與授權背景。
- [Monocular Depth Estimation: A Thorough Review](https://pubmed.ncbi.nlm.nih.gov/37938941/) — Ill-posed estimation and depth perception / 欠定深度估計及深度知覺。
- [The contributions of pictorial, motion, and binocular cues to the perception of depth and distance (Vision Research, 2025)](https://pubmed.ncbi.nlm.nih.gov/40609305/) — Perceptual cues / 知覺線索。
- [The neural basis of depth perception from motion parallax](https://pmc.ncbi.nlm.nih.gov/articles/PMC4901450/) — Motion and pictorial depth cues / 運動及圖像深度線索。
- [Luminance contrast provides metric depth information](https://pubmed.ncbi.nlm.nih.gov/36816842/) — Contrast as a depth cue / 對比作為深度線索。
- [A systematic review of monocular depth estimation for autonomous driving: Methods and dataset benchmarking](https://www.sciencedirect.com/science/article/pii/S259012302501429X) — Related spatial perception applications and limitations / 相關空間感知應用與限制。

Previous / 上一章: [08. Super Resolution and DLAA](Super-Resolution-and-DLAA)

Next / 下一章: [10. Temporal Depth Processing](Temporal-Depth-Processing)

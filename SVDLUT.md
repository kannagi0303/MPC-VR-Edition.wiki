# 14. SVDLUT

分解式空間感知查找表

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

The research offers a compact image-dependent color transform and a public implementation. Edition adapts its inference and parameter packing to DirectML and D3D11, then treats video consistency as a separate integration problem.

此研究提供精簡、依影像而變化的色彩轉換及公開實作。Edition 將推論與參數封裝適配至 DirectML、D3D11，並將影片一致性視為獨立的整合問題。

## 14.1 Research selection / 研究選擇

The purpose of using SVDLUT follows the color enhancement goals described in [12. Color Science](Color-Science). Edition aims to offer a pleasing, adjustable image rather than claim to recover a single correct color appearance. SVDLUT is one part of that system, not a replacement for all other color processing.

I selected SVDLUT because it was a recent and advanced method with both a published paper and an available implementation. It gave me a concrete research result to experiment with in a video renderer.

使用 SVDLUT 的目的延續 [12. Color Science](Color-Science) 的色彩強化方向。Edition 希望提供討喜且可調整的畫面，而不是宣稱還原唯一正確的色彩表現。SVDLUT 是這套系統的一部分，而非取代所有其他色彩處理。

我選擇 SVDLUT，是因為它是較新且先進的技術，同時具有已發表的論文與可取得的實作。這讓我能在影片渲染器中實驗具體的研究成果。

The research was published by Wontae Kim, Keuntek Lee and Nam Ik Cho at ICCV 2025. Its main ideas are compact image-dependent color tables, low-rank representation, and efficient local feature processing. The authors evaluate photo enhancement using FiveK and PPR10K. The published photo results provide a basis for evaluating the method; video integration adds timing and resource constraints.

這項研究由 Wontae Kim、Keuntek Lee 與 Nam Ik Cho 發表於 ICCV 2025。核心為精簡的影像自適應色彩表、低秩表示及有效率的局部特徵處理。研究使用 FiveK 與 PPR10K 評估照片強化效果。這些照片強化成果提供方法評估的基礎；影片整合則另有時序及資源限制。

## 14.2 Low-dimensional color representation / 低維色彩表示

For a general RGB transformation, a dense three-dimensional table can represent interactions among all three input channels. SVDLUT instead approximates the transformation for each output channel using three pairwise planes. Let $c$ denote an output channel and $p=(r,g,b)$ the input color supplied to this stage. The conceptual representation is:

一般 RGB 轉換可以利用稠密三維表表示三個輸入分量之間的交互作用。SVDLUT 則以三組成對平面近似各個輸出分量的轉換。令 $c$ 表示輸出分量，$p=(r,g,b)$ 表示此階段接收的輸入色彩。其概念表示為：

$$
T_c(p)\approx w_{rg,c}L_{rg,c}(r,g)+w_{rb,c}L_{rb,c}(r,b)+w_{gb,c}L_{gb,c}(g,b)+b_c
$$

Here $L$ denotes a bilinearly sampled plane, $w$ a mixing weight and $b_c$ a bias. The pairwise representation is not equivalent to every possible 3D transformation; it is a restricted approximation. At $N$ nodes per axis, three scalar planes contain $3N^2$ entries instead of $N^3$ for one dense scalar output table, before additional weights and spatial information.

其中 $L$ 表示以雙線性插值取樣的平面，$w$ 是混合權重，$b_c$ 是偏移量。成對表示並不等同於所有可能的三維轉換，而是一種受限的近似。每軸具有 $N$ 個節點時，單一輸出分量的三組平面共有 $3N^2$ 個項目，稠密表則有 $N^3$ 個項目；尚未計入額外權重與空間資訊。

![Each color pair contributes to the output grade; Edition samples the packed planes bilinearly.](./assets/svdlut-pairwise-planes.png)

*Each color pair contributes to the output grade; Edition samples the packed planes bilinearly.*

*各色彩分量組合提供輸出調色的貢獻；Edition 對封裝平面使用雙線性取樣。*

## 14.3 Singular value decomposition / 奇異值分解

A matrix $L$ can be written using singular value decomposition. Keeping only its leading $k$ components gives a low-rank representation:

矩陣 $L$ 可以透過奇異值分解表示。只保留前 $k$ 個分量時，可形成低秩表示：

$$
L=U\Sigma V^{\mathsf T},\qquad L_k=\sum_{i=1}^{k}\sigma_i u_i v_i^{\mathsf T}
$$

For an $N\times N$ plane, the factors in this illustrative representation require $2Nk+k$ scalars, rather than $N^2$. This explains why a generator can predict compact factors instead of each entry. The error depends on the omitted components. The paper uses SVD-inspired learned factors for its LUT generator; the formula above explains the mathematical idea, not a claim that Edition performs a new matrix decomposition on every frame.

對 $N\times N$ 平面而言，此示意表示的因子需要 $2Nk+k$ 個純量，而非 $N^2$。這解釋了生成器如何預測精簡因子，而不必逐一預測表格項目。誤差取決於省略的分量。論文使用受 SVD 啟發的學習式因子生成 LUT；上述公式說明數學概念，並不表示 Edition 每張畫格都會重新進行矩陣分解。

## 14.4 Spatial features and bilateral grids / 空間特徵與雙邊網格

A conventional LUT applies the same transformation to equal input colors, regardless of their location. A bilateral grid can add local information by representing a function of spatial coordinates and an intensity or color coordinate. For a scalar example, let $s$ be an intensity coordinate and $(x,y)$ a normalized picture position. A decomposed grid can be represented as:

一般 LUT 對相同輸入色彩套用相同轉換，不考慮其位置。雙邊網格可利用空間座標及強度或色彩座標表示函數，加入局部資訊。以純量為例，令 $s$ 為強度座標，$(x,y)$ 為正規化畫面位置。分解式網格可以表示為：

$$
G(x,y,s)\approx aG_{xy}(x,y)+bG_{xs}(x,s)+cG_{ys}(y,s)+d
$$

Slicing evaluates this representation at the coordinates of a pixel. The research combines slicing and color lookup in a fused operation to reduce intermediate memory traffic. The spatial coordinates in the mathematical model should be distinguished from the actual coordinates evaluated by a particular implementation, as discussed in section 14.6.

切片（slicing）是在像素的座標上求取此表示的數值。原始研究將切片與色彩查表融合，以減少中間資料的記憶體傳輸。數學模型中的空間座標應與特定實作實際使用的座標區分，如 14.6 所述。

## 14.5 Native model and parameter flow / 原生模型與參數流程

Edition uses the FiveK sRGB model in `edition/svdlut-fivek-srgb.dmlgraph`. The native model is a parameter predictor rather than a full-resolution video-to-video network. The input is an RGB thumbnail of the selected picture, resized to 256 × 256 by explicit bilinear sampling with half-pixel centers. Sampling is clamped to the picture rectangle rather than the whole containing texture.

Edition 使用 `edition/svdlut-fivek-srgb.dmlgraph` 中的 FiveK sRGB 模型。原生模型是參數預測器，而非直接將完整解析度影片轉換為另一段影片的網路。輸入為所選畫面縮放至 256 × 256 的 RGB 縮圖，使用明確的半像素中心雙線性取樣，並限制在畫面矩形內，而非整張包含畫面的材質。

The native graph validates its input and output names, tensor shapes, strides and sizes. It provides four FP32 outputs. The low-rank reconstruction is already represented in the exported graph; the renderer receives the reconstructed planes and mixing coefficients.

原生圖會驗證輸入與輸出的名稱、張量形狀、步幅及大小，並提供四組 FP32 輸出。低秩重建已包含在匯出的圖內；渲染器接收重建後的平面及混合係數。

| Tensor / 張量 | Storage shape / 儲存形狀 | Purpose / 用途 |
| --- | --- | --- |
| `image` | 1 × 3 × 256 × 256 | RGB input / RGB 輸入 |
| `lut_planes` | 1 × 9 × 33 × 33 | Three color-pair planes per output channel / 每個輸出分量的三組色彩平面 |
| `lut_mix` | 1 × 1 × 1 × 12 | LUT weights and biases / LUT 權重及偏移 |
| `grid_planes` | 1 × 1 × 1 × 5202 | 18 flattened 17 × 17 planes / 18 組展平的 17 × 17 平面 |
| `grid_mix` | 1 × 1 × 1 × 24 | Grid mixing coefficients / 網格混合係數 |

```mermaid
flowchart TD
    A[Original Picture] --> B[256 x 256 RGB Thumbnail]
    B --> C[Native DirectML Graph]
    C --> D[LUT Planes and Weights]
    C --> E[Grid Planes and Weights]
    D --> F[Parameter Packing]
    E --> F
    F --> G[D3D11 LUT Texture Array]
    A --> H[Pixel Shader]
    G --> H
    H --> I[Calibration and Enhancement]
```

The model runs through the shared native graph helper described in [11. Native DirectML Integration](Native-DirectML-Integration). The current SVDLUT worker uploads the thumbnail to a D3D12 buffer, dispatches DirectML, and reads back the compact output parameters. It rejects non-finite values before packing. The packed parameters become an immutable D3D11 shader-resource texture array. The source frame itself does not pass through this model at full resolution. This is not a completely GPU-resident parameter path: upload, readback and CPU packing remain part of the implementation.

模型透過 [11. Native DirectML Integration](Native-DirectML-Integration) 說明的共用原生圖工具執行。目前 SVDLUT worker 將縮圖上傳至 D3D12 緩衝區，執行 DirectML 並讀回精簡的輸出參數。封裝前會拒絕非有限數值，封裝結果形成不可變的 D3D11 Shader Resource 材質陣列。片源畫格不會以完整解析度通過此模型。這並非完全駐留於 GPU 的參數路徑：上傳、讀回及 CPU 封裝仍是實作的一部分。

## 14.6 Folding the published FiveK kernel / 折疊公開 FiveK 核心程式

A particular detail matters when comparing the paper and the released implementation. In the inspected official fused CPU and CUDA kernels, `x_`, `y_`, `width` and `height` are integer variables, and expressions such as `x_ / (width - 1)` are assigned to a floating-point variable only after integer division. For a picture with both dimensions greater than one, the resulting normalized coordinates are zero except at the last column or row, where they become one.

比較論文與公開實作時，有一項細節需要注意。所檢查的官方融合 CPU 與 CUDA kernel 中，`x_`、`y_`、`width` 與 `height` 為整數變數，類似 `x_ / (width - 1)` 的運算會先執行整數除法，再賦值給浮點變數。當畫面兩個維度都大於一時，除了最後一欄或最後一列為一，其餘正規化座標均為零。

Edition explicitly follows this released kernel behavior when packing the FiveK parameters. It does not silently substitute continuously varying floating-point spatial coordinates. Four edge combinations cover the positions used by that implementation. For each combination, the grid contribution becomes a bias and color-dependent curves, which can be folded into the weighted color planes. The 17-node curves align with every second node of the 33-node LUT, allowing their intermediate values to be linearly interpolated.

Edition 封裝 FiveK 參數時，明確依照此公開 kernel 的行為，而未自行改用連續變化的浮點空間座標。四種邊界組合涵蓋該實作使用的位置。每種組合中的網格貢獻可化為偏移及隨色彩改變的曲線，折疊進加權色彩平面。17 點曲線與 33 點 LUT 的每隔一個節點對齊，中間數值可透過線性插值取得。

```mermaid
flowchart LR
    A[Grid Planes and Mix] --> B[Four Edge Cases]
    B --> C[Bias and Color Curves]
    D[Color Planes and Mix] --> E[Weighted Planes]
    C --> F[Fold into RGB Pair Planes]
    E --> F
    F --> G[12 Texture Layers]
```

The resulting texture has four groups of three 33 × 33 RGBA32F layers. RGB holds the three output components; alpha is padding. The group index is:

最終材質具有四組、每組三層的 33 × 33 RGBA32F 平面。RGB 儲存三個輸出分量，Alpha 為填充。群組索引為：

$$
e=\mathbf{1}_{x=W-1}+2\mathbf{1}_{y=H-1}
$$

This preserves the implemented edge cases of the inspected kernel, rather than demonstrating full spatial variation across the image. It is a compatibility choice visible in `PackParameters`. Correcting the coordinate arithmetic would change the evaluated transformation and would require a new reference comparison. The observed code does not establish why the original authors used integer arithmetic or whether the learned model would perform better with different coordinates.

此方式保留所檢查 kernel 的邊界行為，而不是證明畫面各處皆具有完整的空間變化能力。這是 `PackParameters` 中可見的相容性選擇。若修正座標運算，將改變所求取的轉換，需要重新進行參考結果比較。從程式碼無法確定原作者使用整數運算的理由，也無法確定採用不同座標時學習模型是否會有較佳表現。

## 14.7 Pixel shader and color domain / 像素 Shader 與色彩域

The shader selects group $e$, then samples the RG, RB and GB planes. Let $P$ be the packed RGB vector at a sampled point. The raw grade is:

Shader 選擇群組 $e$，再取樣 RG、RB 與 GB 平面。令 $P$ 表示取樣位置的封裝 RGB 向量。原始調色結果為：

$$
q(v)=\frac{32v+0.5}{33},\qquad
\mathbf g=\operatorname{clamp}_{[0,1]}\left(P_{3e}(q(r),q(g))+P_{3e+1}(q(r),q(b))+P_{3e+2}(q(g),q(b))\right)
$$

The half-texel offset maps normalized endpoints onto the centers of the first and last texels. The packed planes already include mixing and grid contributions, so the shader does not multiply the original network coefficients again. This requires three bilinear texture samples per graded pixel before additional enhancement operations. The allocated texture stores $12\times33^2\times16=209088$ bytes of texel payload, excluding driver alignment, other resources and model memory.

半材質像素偏移將正規化端點映射至第一及最後一個 texel 的中心。封裝平面已包含混合及網格貢獻，因此 Shader 不會再次乘上原始網路係數。額外強化前，每個調色像素需要三次雙線性材質取樣。此材質的 texel 資料量為 209,088 bytes（約 204.2 KiB），未計入驅動程式對齊、其他資源及模型記憶體。

The graph originates from the FiveK sRGB model. The production enhancement route is restricted to supported SDR processing, including the renderer's full-range RGB G22/P709 output path. sRGB and gamma 2.2 are not identical transfer curves; this integration should not be interpreted as a general colorimetric conversion or as validation for HDR, wide-gamut sources or every SDR transfer function. The raw grade then passes through Edition's calibration and independent enhancement stages. Strength and bypass controls preserve the option not to use the grade.

原生圖源自 FiveK sRGB 模型。正式強化路徑限於支援的 SDR 處理，包括渲染器的全範圍 RGB G22/P709 輸出路徑。sRGB 與 gamma 2.2 並不是完全相同的轉移曲線；這項整合不應被解讀為一般色度轉換，或對 HDR、廣色域片源及所有 SDR 轉移函數的驗證。原始調色接著進入 Edition 的校正與獨立強化階段。強度與旁路控制保留不使用調色的選擇。

## 14.8 From image enhancement to video / 從影像強化到影片

The published model predicts a transformation from an individual image. For playback, two neighboring frames may have very similar content but receive different transformations. A photo benchmark does not measure the resulting flicker, temporal consistency or impact on the renderer's deadlines. Edition therefore treats the model result as a proposal to be used with video-specific calibration, rather than a final grade that must always be applied unchanged.

公開模型依據個別影像預測轉換。播放時，兩張相鄰畫格的內容可能非常相似，卻取得不同的轉換。照片基準測試不會量測因此產生的閃爍、時序一致性或對渲染器截止時間的影響。Edition 因此將模型結果視為需要配合影片專用校正使用的建議，而非必須原封不動套用的最終調色。

Useful validation cases include neutral ramps and gradients, title cards, black borders, low-texture regions, transitions and successive frames within a shot. Reference comparisons should separate model inference, parameter packing, sampling and calibration. Playback testing must also account for analysis cost and the availability of parameters at the actual presentation deadline. These are engineering validation targets, not a claim that a controlled benchmark has already established the superiority of the current implementation.

值得驗證的案例包括中性漸層、字卡、黑邊、低紋理區域、轉場及同一鏡頭內的連續畫格。參考比對應區分模型推論、參數封裝、取樣與校正。播放測試也必須考慮分析成本，以及參數能否在實際呈現截止時間前取得。這些是工程驗證目標，並非宣稱已有受控制的測試證明目前實作具有優勢。

The next chapter examines the temporal color calibration developed around the model, including the B2 luma and chroma corrections. SVDLUT supplies the learned color proposal; the additional video processing is Edition's own integration work and must be evaluated separately.

下一章將探討圍繞此模型開發的時序色彩校正，包括 B2 的類亮度與色度校正。SVDLUT 提供學習式色彩建議，額外的影片處理則屬於 Edition 自身的整合工作，必須獨立評估。

**Development build · 2026-12-22 / 開發版，尚未發布**

**SVDLUT** — Keep up to five eligible 256×256 model results at least 160 ms apart. Choose the candidate with the smallest sum of absolute distances to the others in color-probe space. Use the lowest safe B2 luma participation across the samples for that LUT. / 最多收五組模型結果。用固定測試色比較各 LUT，選出與其餘候選總差距最小的一組，再取這組 LUT 對所有樣本都安全的 B2 亮度參與上限。

The offline scan evaluated all 639 originals. It selected 109 candidates across 23 segments, including excerpt boundaries. Eighteen segments used five, four used four and one used three. The 83% reduction is a possible reduction in selected work. Actual live inference counts were not recorded. / 離線掃描對 639 張都做了推論，23 段共選入 109 張。約 83% 是選樣數與逐張推論的差距，實播可能有非同步工作已經送出，尚未證實節省比例。

## Source code / 原始碼

- [SvdLutModel.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/SvdLutModel.h) — Model dimensions / 模型維度。
- [SvdLutModel.inc — tensor contract](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/SvdLutModel.inc#L21-L55) — Graph input and outputs / 圖輸入與輸出。
- [SvdLutModel.inc — parameter packing](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/SvdLutModel.inc#L195-L260) — Grid folding and texture creation / 網格折疊與材質建立。
- [SvdLutModel.inc — native inference](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/SvdLutModel.inc#L275-L365) — DirectML and parameter readback / DirectML 及參數讀回。
- [SvdLutShader.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/SvdLutShader.h) — Thumbnail preparation and sampling / 縮圖準備與取樣。
- [PerceptualColorShader.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/PerceptualColorShader.h#L109-L144) — Fused grade / 融合調色。
- [SvdLutRawMode.inc](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/SvdLutRawMode.inc) — Production temporal path / 正式時序路徑。

## References / 參考資料

1. Kim, W., Lee, K., Cho, N. I. (2025). [Lightweight and Fast Real-time Image Enhancement via Decomposition of the Spatial-aware Lookup Tables](https://arxiv.org/abs/2508.16121). ICCV 2025. [Full text](https://arxiv.org/html/2508.16121v1).
2. [SVDLUT — official implementation](https://github.com/WontaeaeKim/SVDLUT) — Reference model and implementation / 參考模型及實作。
3. [Official fused CPU kernel](https://github.com/WontaeaeKim/SVDLUT/blob/main/kernel_code/bilateral_slicing_LUTTransform/src/trilinear2D_slice_LUTTransform_cpu.cpp#L37-L40) and [CUDA kernel](https://github.com/WontaeaeKim/SVDLUT/blob/main/kernel_code/bilateral_slicing_LUTTransform/src/trilinear2D_slice_LUTTransform_cuda.cu#L57-L60) — Coordinate arithmetic inspected on 2026-11-28; upstream links follow `main` / 2026-11-28 核對座標運算，連結指向上游 `main` 分支。

Previous / 上一章: [13. Lookup Tables](Lookup-Tables)

Next / 下一章: [15. Temporal Color Calibration](Temporal-Color-Calibration)

# 13. Lookup Tables

查找表

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

Separate the calculation of a color transform from its application to the full picture. Lookup tables are useful for this division of work; the following chapter explains why Edition uses SVDLUT’s decomposed representation rather than a conventional dense 3D cube.

將色彩轉換的計算與完整畫面上的套用分離。查找表適合這種分工；下一章說明 Edition 採用 SVDLUT 的分解式表示，而非傳統稠密 3D 色彩立方體。

## 13.1 Why study lookup tables? / 為什麼研究查找表？

A lookup table (LUT) represents a transformation through stored samples. Instead of evaluating the complete original function for every input, a program reads nearby samples and interpolates between them. In image processing, LUTs can represent tone curves, color conversions and creative grades. A LUT is a representation of a transformation, not a particular color style or an AI model.

The reason I selected SVDLUT was straightforward. It was a recent, advanced research method with a published paper and an available implementation. This gave me a concrete method to study and integrate, rather than only a theoretical proposal. Its technical properties are discussed below and in the following SVDLUT chapter.

查找表（LUT）透過儲存取樣值來表示轉換。程式不必對每個輸入重新計算完整的原始函數，而是讀取鄰近取樣值並在其間插值。在影像處理中，LUT 可以表示影調曲線、色彩轉換及創意調色。LUT 是一種轉換的表示方式，而非特定的色彩風格或 AI 模型。

我選擇 SVDLUT 的理由很單純。它是較新且先進的研究方法，具有已發表的論文以及可取得的實作。這讓我有具體的方法可以研究與整合，而不只是理論構想。其技術特性會在以下內容及後續 SVDLUT 專章中探討。

## 13.2 One-dimensional lookup tables / 一維查找表

A one-dimensional LUT maps a scalar input to a scalar output. Three independent 1D LUTs can adjust RGB channels separately. This is useful for transfer curves or independent channel corrections, but cannot express a general transformation in which the red output depends on the green or blue input. A tone curve can also map a single brightness-related coordinate rather than individual RGB channels.

一維 LUT 將單一數值輸入映射至單一數值輸出。三組獨立的一維 LUT 可以分別調整 RGB 分量，適合表示轉移曲線或各分量的校正，但無法表示紅色輸出取決於綠色或藍色輸入的一般轉換。影調曲線也可以映射單一亮度相關座標，而非各 RGB 分量。

For a table with $N$ evenly spaced samples over the normalized interval $[0,1]$, let $x$ be the clamped input, $i$ the lower sample index and $a$ the fractional position. Linear interpolation is:

對於在正規化區間 $[0,1]$ 均勻取樣的 $N$ 點查找表，令 $x$ 為限制在區間內的輸入、$i$ 為較低的取樣索引、$a$ 為小數位置。線性插值為：

$$
q=x(N-1),\quad i=\lfloor q\rfloor,\quad j=\min(i+1,N-1),\quad a=q-i
$$

$$
f(x)\approx(1-a)T_i+aT_j
$$

For example, an identity LUT has $T_i=i/(N-1)$. Interpolation reproduces the input. A nonlinear LUT instead changes the response. Table resolution controls how finely that response is sampled; it does not by itself determine the quality of the transformation.

例如恆等 LUT 的 $T_i=i/(N-1)$，插值後會重現輸入。非線性 LUT 則改變響應。查找表解析度決定響應的取樣精細程度，但本身並不能決定轉換的品質。

## 13.3 Three-dimensional lookup tables / 三維查找表

A 3D color LUT takes the three input components together. Each grid point stores an output RGB vector, allowing cross-channel transformations such as hue changes or selective saturation. The RGB axes describe a color domain, not the spatial coordinates of the image. With a fixed LUT, equal input colors map to equal output colors even at different picture locations.

三維色彩 LUT 同時取得三個輸入分量。每個網格點儲存一組輸出 RGB 向量，因此可以表示色相變化、選擇性飽和度等跨分量轉換。RGB 軸表示色彩域，而非影像的空間座標。使用固定 LUT 時，即使位於影像不同位置，相同輸入色彩仍映射至相同輸出。

Trilinear interpolation selects the eight corners of the enclosing color cube. Let $\mathbf{i}$ be its lower grid index and $\mathbf{a}=(a_r,a_g,a_b)$ the fractional coordinates. Define $w_0(a)=1-a$ and $w_1(a)=a$. At the outer boundary, upper indices are clamped to $N-1$.

三線性插值選擇包圍輸入色彩的立方格八個角點。令 $\mathbf{i}$ 為其較低網格索引，$\mathbf{a}=(a_r,a_g,a_b)$ 為小數座標。定義 $w_0(a)=1-a$、$w_1(a)=a$。位於外側邊界時，較高索引限制在 $N-1$。

$$
F(\mathbf{c})\approx\sum_{u,v,w\in\{0,1\}}
w_u(a_r)w_v(a_g)w_w(a_b)
T_{i_r+u,i_g+v,i_b+w}
$$

Here the indices are understood to be clamped as described above. This is interpolation along three color axes, not interpolation between mipmap levels. Other methods, such as tetrahedral interpolation, can also be used for 3D color LUTs. The formula explains a conventional representation; it is not Edition's SVDLUT shader.

此式的索引依上述方式限制在有效範圍內。這裡是在三個色彩軸上插值，而非在 mipmap 層級之間插值。三維色彩 LUT 亦可使用四面體插值等其他方法。此公式說明一般表示方式，並非 Edition 的 SVDLUT Shader。

## 13.4 Fixed and adaptive transformations / 固定與自適應轉換

A fixed LUT can encode a selected color conversion or look. An image-adaptive LUT instead derives its mapping from the image. Zeng et al. [1] learn basis 3D LUTs and use an image-dependent predictor to combine them. The high-resolution image is then transformed using interpolation. This separates image analysis from the repeated per-pixel application of the color transform.

Spatial-aware methods add another distinction: the output may depend on location or local image information, not only on the input color. Wang et al. [2] address both global scene information and local spatial information. SVDLUT [3] continues this research direction by investigating more compact representations of spatial-aware transformations. These papers trace the progression from image-adaptive to spatially aware and decomposed lookup tables.

固定 LUT 可以編碼指定的色彩轉換或外觀。影像自適應 LUT 則從影像本身推導映射。Zeng 等人 [1] 學習基礎三維 LUT，並使用與影像相關的預測器將它們組合，再透過插值轉換高解析度影像。這使影像分析與反覆執行的逐像素色彩轉換分離。

空間感知方法增加了另一項區別：輸出不只取決於輸入色彩，也可能取決於位置或局部影像資訊。Wang 等人 [2] 同時考慮全域場景及局部空間資訊。SVDLUT [3] 延續這項研究方向，探索更精簡的空間感知轉換表示方式。這些論文呈現影像自適應、空間感知及分解式查找表的技術演進。

```mermaid
flowchart TD
    A[Source picture] --> B[Low-resolution analysis]
    B --> C[Predicted transform parameters]
    C --> D[Lookup and interpolation]
    A --> D
    D --> E[Enhanced picture]
```

This diagram describes the broad separation of analysis and application. Different adaptive LUT methods use different predictors, representations and spatial mechanisms.

此圖說明分析與套用的基本分工。不同自適應 LUT 方法具有不同的預測器、表示方式及空間機制。

## 13.5 Representation and computational cost / 表示方式與運算成本

For a conventional dense 3D RGB LUT with $N$ samples on each axis, storage grows cubically. Three RGB-output 2D planes grow quadratically. A separable representation using fewer dimensions is not automatically equivalent to an arbitrary dense LUT; its approximation ability depends on its structure and learned parameters.

一般稠密三維 RGB LUT 在每個軸具有 $N$ 個取樣點時，儲存量呈立方成長。三組 RGB 輸出的二維平面則呈平方成長。使用較低維度的分解表示並不自動等價於任意稠密 LUT，其近似能力取決於結構與學習到的參數。

| Representation / 表示方式 | RGB grid entries / RGB 網格項目 | At N = 33 / N = 33 時 |
| --- | ---: | ---: |
| Dense 3D LUT / 稠密三維 LUT | $N^3$ | 35,937 |
| Three 2D planes / 三組二維平面 | $3N^2$ | 3,267 |

This comparison counts RGB entries only. It excludes the predictor, additional grid parameters, GPU padding, spatial variants, temporary resources and memory traffic. It is not a comparison of complete models or a benchmark. For example, Edition's four packed edge variants use twelve planes, not just three.

此比較只計算 RGB 項目，不包含預測器、額外網格參數、GPU 填充、空間變體、暫存資源及記憶體傳輸量。這不是完整模型比較或效能測試。例如 Edition 的四組邊界變體共使用十二個平面，而非只有三個。

Applying a LUT still requires processing each output pixel. At 4K, memory access, interpolation and subsequent shader operations remain important. A cheaper representation or a smaller analysis input does not guarantee a proportional reduction in total GPU time.

套用 LUT 仍需要處理每個輸出像素。在 4K 下，記憶體存取、插值及後續 Shader 運算仍然重要。較便宜的表示方式或較小的分析輸入，不保證 GPU 總時間會按比例下降。

![The decomposed representation grows quadratically rather than cubically in its base grid dimension.](./assets/lut-representation-cost.png)

*The decomposed representation grows quadratically rather than cubically in its base grid dimension.*

*分解式表示的基礎網格項目數呈平方成長，而非立方成長。*

## 13.6 How Edition uses lookup tables / Edition 如何使用查找表

The adopted SVDLUT model analyzes a 256 × 256 picture thumbnail. The native model and packing code prepare 33 × 33 color-pair planes, with a 17 × 17 grid involved in parameter construction. The packed shader resource has four edge variants, each containing RG, RB and GB planes. The packing follows the published FiveK implementation's coordinate behavior; it should not be confused with a general full-resolution spatial grid evaluated at every pixel. The next chapter will explain this implementation detail and its relationship to the published method.

採用的 SVDLUT 模型分析 256 × 256 的影像縮圖。原生模型與參數封裝程式準備 33 × 33 的色彩分量配對平面，參數建構亦涉及 17 × 17 網格。封裝後的 Shader 資源具有四組邊界變體，每組包含 RG、RB 及 GB 平面。封裝遵循已公開 FiveK 實作的座標行為，不應將它與每個像素皆評估完整空間網格的一般方法混為一談。下一章將深入說明此實作細節及其與論文方法的關係。

For normalized input RGB $\mathbf{c}=(r,g,b)$, the shader addresses texel centers using $U(x)$ and sums the sampled RGB vectors from the three selected planes. Let $e$ denote the edge variant and $P$ a bilinearly sampled 2D plane:

對於正規化 RGB 輸入 $\mathbf{c}=(r,g,b)$，Shader 使用 $U(x)$ 對齊 texel 中心，並將選定的三個平面取樣得到的 RGB 向量相加。令 $e$ 表示邊界變體，$P$ 表示經雙線性取樣的二維平面：

$$
U(x)=\frac{32x+0.5}{33}
$$

$$
\mathbf{g}=\operatorname{clamp}_{[0,1]}\left(
P^e_{RG}(U(r),U(g))+P^e_{RB}(U(r),U(b))+P^e_{GB}(U(g),U(b))\right)
$$

```mermaid
flowchart LR
    A[RGB input] --> B[RG plane]
    A --> C[RB plane]
    A --> D[GB plane]
    B --> E[Sum and clamp]
    C --> E
    D --> E
    E --> F[Color calibration and composition]
```

The equation represents the raw grade before the subsequent calibration and composition. The actual renderer can blend the grade, constrain luma and chroma changes, and combine the result with other enhancement stages. A conventional dense 3D LUT is not reconstructed for each video pixel.

此公式表示後續校正及合成前的原始調色結果。實際渲染器可以混合調色、限制類亮度與色度變化，並與其他強化階段合成。它不會為每個影片像素重新建構一般稠密三維 LUT。

## 13.7 Correctness and limits / 正確性與限制

Lookup-based processing depends on more than table size. The input and output color domain, channel order, interpolation, texture addressing, precision and gamut handling must agree with the intended transformation. A model trained for one domain cannot be assumed to behave correctly in HDR or another transfer function. The supported Edition enhancement paths are SDR; this chapter does not extend their eligibility.

For video, a further concern is time: an adaptive mapping can vary even when the source changes very little. Better still-image results alone do not establish stable playback. Flat gradients, neutral ramps, title cards, scene changes and consecutive frames are useful validation cases. Temporal calibration is covered separately after the SVDLUT chapter.

查表處理不只取決於表格大小。輸入與輸出色彩域、分量順序、插值、材質取樣座標、精度及色域處理，都必須符合預定轉換。不能假定為特定色彩域訓練的模型在 HDR 或其他轉移函數下也能正確運作。Edition 支援的影像強化路徑是 SDR；本章並未擴大其適用條件。

對影片而言，另一項重要問題是時間：即使片源只有細微變化，自適應映射仍可能波動。僅有較好的靜態影像結果，無法證明播放表現穩定。平滑漸層、中性漸層、字卡、切鏡及連續畫格都是值得使用的驗證案例。時序校正將在 SVDLUT 專章之後獨立說明。

## Source code / 原始碼

- [SvdLutModel.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/SvdLutModel.h) — Input size and packed LUT dimensions / 輸入尺寸及封裝 LUT 維度。
- [SvdLutModel.inc](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/SvdLutModel.inc#L195-L260) — Parameter packing and GPU texture format / 參數封裝及 GPU 材質格式。
- [SvdLutShader.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/SvdLutShader.h) — Thumbnail preparation and LUT sampling / 縮圖準備及 LUT 取樣。
- [PerceptualColorShader.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/PerceptualColorShader.h#L109-L144) — Raw grade and calibration / 原始調色與校正。

## References / 參考資料

1. [Zeng et al. — Learning Image-Adaptive 3D Lookup Tables for High Performance Photo Enhancement in Real-Time](https://arxiv.org/abs/2009.14468) (2020 preprint; journal issue 2022) — Image-dependent LUTs and interpolation / 影像自適應 LUT 與插值。
2. [Wang et al. — Real-Time Image Enhancer via Learnable Spatial-Aware 3D Lookup Tables](https://openaccess.thecvf.com/content/ICCV2021/html/Wang_Real-Time_Image_Enhancer_via_Learnable_Spatial-Aware_3D_Lookup_Tables_ICCV_2021_paper.html) (ICCV 2021) — Global and local spatial information / 全域與局部空間資訊。
3. [Kim, Lee and Cho — Lightweight and Fast Real-time Image Enhancement via Decomposition of the Spatial-aware Lookup Tables](https://arxiv.org/abs/2508.16121) (ICCV 2025); [official implementation](https://github.com/WontaeaeKim/SVDLUT) — The research selected for Edition / Edition 選擇的研究方法。

Previous / 上一章: [12. Color Science](Color-Science) · Next / 下一章: [14. SVDLUT](SVDLUT)

# 15. Temporal Color Calibration

時序色彩校正

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89). Historical experiments are distinguished from the production path / 歷史實驗與正式路徑分開描述。

A useful still-image grade can flicker in video. Edition combines compatible neighboring transforms, limits unwanted luma change and controls excessive chroma displacement while preserving the original picture as the reference.

有用的單張影像調色在影片中可能產生閃爍。Edition 整合相容的相鄰轉換、限制非預期類亮度變化及過大色度偏移，並保留來源畫面作為參考。

## 15.1 From an image proposal to a video transform / 從單張影像建議到影片轉換

SVDLUT predicts a color transform from an individual image. Even a useful transform can become distracting when neighboring frames receive inconsistent adjustments. A change in the model's output is not necessarily a change in the photographed scene. The renderer must distinguish these two sources of variation while retaining genuine changes in illumination and color.

During development, I observed brightness changes within the same shot. The problem was not simply whether a single image looked better. The complete video had to remain comfortable to watch. I proposed using information from both earlier and later pictures, rejecting extreme results before combining the remaining evidence.

SVDLUT 依據個別影像預測色彩轉換。即使單一轉換有其價值，相鄰畫格獲得不一致的調整時，仍可能干擾觀看。模型輸出的變化不一定代表攝影場景有所改變。渲染器必須區分兩種變動來源，同時保留真正的光線與色彩變化。

開發期間，我觀察到同一鏡頭內的亮度變動。問題不只是單張畫面是否更好看，而是整段影片是否仍適合舒適觀看。我提出利用前後畫面的資訊，排除極端結果，再整合其餘證據。

Research on blind video temporal consistency demonstrates that independently applying image filters to consecutive frames can produce temporal artifacts. Edition addresses this general problem in the domain of color transformations, rather than implementing Bonneel et al.'s gradient-domain video optimization.

盲式影片時序一致性研究指出，對連續畫格獨立套用影像濾鏡可能產生時序瑕疵。Edition 在色彩轉換域處理這項共通問題，而非移植 Bonneel 等人的梯度域影片最佳化方法。

## 15.2 Experimental history / 實驗演進

The following stages reconstruct the development direction from the November 2026 implementation discussions and engineering notes. They are not separate modes offered by the current release.

以下階段依 2026 年 11 月的實作討論與工程筆記整理，並非目前版本提供的各個獨立模式。

| Stage / 階段 | Purpose / 目的 | Result / 結果 |
| --- | --- | --- |
| Normal A | Source-referenced brightness and background color analysis / 來源亮度參考與背景色彩分析 | Retained as an experimental comparison baseline / 作為實驗對照基準 |
| RAW B | Direct per-picture SVDLUT proposal / 逐畫格直接使用 SVDLUT 建議 | Revealed the model's uncorrected response / 觀察未校正的模型反應 |
| Temporal B1 | Combine valid neighboring LUTs / 整合有效的相鄰 LUT | Foundation of the production temporal transform / 正式時序轉換的基礎 |
| Early B2.1 | Source-referenced zonal exposure compensation / 來源參考分區曝光補償 | Improved stability in playback, but tonal boundaries remained a concern / 實播穩定性改善，但影調邊界仍有疑慮 |
| Reference pipeline review | Verify input sampling, tensor layout, output quantization / 核對輸入取樣、張量排列及輸出量化 | Correct implementation boundaries rather than hide artifacts / 修正實作邊界而非掩蓋瑕疵 |
| Final B2.1 | Bounded source-referenced code-luma participation / 有界的來源參考類亮度參與 | Replaced the earlier zonal method / 取代早期分區方法 |
| Final B2.2 | Soft-limit chroma displacement relative to source / 柔性限制相對來源的色度位移 | Retained as part of the calibrated color grade / 保留於校正調色中 |

```mermaid
flowchart TD
    A[Normal A baseline] --> B[RAW B]
    B --> C[Temporal B1]
    C --> D[Zonal B2.1 experiments]
    D --> E[Reference pipeline review]
    E --> F[Adaptive luma B2.1]
    F --> G[Adaptive chroma B2.2]
    G --> H[Production color enhancement]
```

RAW B made the model easier to study because its output was not hidden behind the existing A correction. The initial experiment requested one inference per picture, with reuse on redraw. The production implementation is budgeted and asynchronous; it does not promise one completed inference for every delivered picture. Historical experiments with wider gamut mapping, memory-color preferences and skin protection were also evaluated. The current independent Memory Color and Skin Tone controls should not be confused with those earlier combined experiments.

RAW B 讓模型較容易研究，因為其輸出不再被既有 A 校正遮蔽。初期實驗要求每張畫格執行一次推論，重繪時重用結果。正式實作採有預算限制的非同步方式，並不保證每張交付畫格都完成一次推論。過程中也曾評估較廣泛的色域映射、記憶色偏好及膚色保護。目前獨立的 Memory Color 與 Skin Tone 控制不應與早期合併式實驗混為一談。

## 15.3 Temporal B1: more evidence, not blended pictures / 更多證據，而非混合影像

B1 operates on packed LUT parameters, not the image pixels of adjacent pictures. The current implementation considers up to five neighbors on each side of the target, with a maximum distance of 250 ms. Duplicate PTS values do not receive extra statistical weight. Only available, compatible samples are eligible; a cut or discontinuity limits the window. Future samples are useful when ready, not mandatory.

B1 對封裝後的 LUT 參數運作，而非混合相鄰畫格的像素。目前實作在目標前後各取最多五個鄰居，距離上限為 250 ms。重複 PTS 不增加統計權重。只有已取得且相容的樣本才可參與，切鏡或不連續時間限制視窗。已就緒的未來樣本有價值，但不是必要條件。

```mermaid
flowchart LR
    A[Past LUTs] --> D[Scene and PTS checks]
    B[Current LUT] --> D
    C[Ready future LUTs] --> D
    D --> E[Robust feature weights]
    E --> F[Regularized local regression]
    F --> G[One packed LUT synthesis]
    G --> H[Apply to current original]
```

The algorithm measures transform differences using 16 color probes and four edge variants, with lower weight on edge variants. It also uses an 8 by 8 RGB picture signature. A medoid provides a robust initial anchor. Median absolute deviation (MAD) helps identify sparse outlying transforms, while curvature and regression residual checks reduce the influence of suspicious isolated changes. These are engineering heuristics, not a trained scene classifier. Source-picture change prevents the filter from treating all genuine illumination changes as noise.

演算法利用 16 個色彩探針及四種邊界變體量測轉換差異，邊界變體的權重較低，並使用 8×8 RGB 畫面特徵。Medoid（中心代表樣本）提供穩健的初始基準。中位數絕對偏差（MAD）協助辨識少數離群轉換，曲率與迴歸殘差檢查則降低可疑孤立變化的影響。這些是工程啟發式方法，而非訓練式場景分類器。來源畫面變化可避免濾波器將真實光線變化全部視為雜訊。

Let $d_i$ be the transform-feature distance from the medoid, $m$ its median, and $s$ its MAD. The initial outlier boundary is:

令 $d_i$ 為相對中心代表樣本的轉換特徵距離，$m$ 為其中位數，$s$ 為其 MAD。初始離群邊界為：

$$
D=m+\max(0.012,2.5\times1.4826s)
$$

This boundary is only used with the sparse-outlier checks. It does not discard every sample above the boundary unconditionally. The basic temporal and picture weight, before the additional robust refinements, is:

此邊界須配合稀疏離群檢查使用，並非無條件刪除所有超過邊界的樣本。進一步穩健修正前的基本時間與畫面權重為：

$$
w_i=\frac{1}{(1+4(\tau_i/R)^2)(1+3P_i)}
$$

Here $\tau_i$ is the PTS offset in seconds, $P_i$ the picture distance, and $R$ the adaptive time radius (0.25–0.35 s). This radius shapes weights within the fixed 250 ms eligibility boundary; it does not extend that boundary.

其中 $\tau_i$ 為以秒表示的 PTS 偏移，$P_i$ 為畫面差異，$R$ 為自適應時間半徑（0.25–0.35 秒）。此半徑調整固定 250 ms 有效範圍內的權重，並不延伸該範圍。

## 15.4 Regularized local regression / 正則化局部迴歸

The final B1 method is more than an arithmetic mean. For each LUT coefficient, it estimates a local linear trend with a shared set of weights. Let $L_i$ be the packed LUT vectors, $S_j=\sum_i w_i\tau_i^j$ for $j=0,1,2$, and $\lambda$ the source-change-dependent slope penalty. The local estimate at the target time uses:

最終 B1 方法不只是算術平均。它以共用權重對各 LUT 係數估計局部線性趨勢。令 $L_i$ 為封裝 LUT 向量，$S_j=\sum_i w_i\tau_i^j$（$j=0,1,2$），$\lambda$ 為依來源變動調整的斜率懲罰。目標時間的局部估計使用：

$$
 a_i=\frac{w_i(S_2+\lambda-S_1\tau_i)}{S_0(S_2+\lambda)-S_1^2}
$$

A nearly unchanged scene receives stronger slope regularization. When one-sided evidence would produce negative coefficients, the implementation moves the coefficients toward their nonnegative weighted mean just enough to avoid extrapolation. Degenerate systems use normalized weights. The final transform is synthesized once:

幾乎不變的場景使用較強的斜率正則化。若單側證據產生負係數，實作會將係數朝非負的加權平均方向調整，直到避免外推。退化系統則使用正規化權重。最後只合成一次轉換：

$$
L_t=\sum_i a_i^{\prime} L_i,\qquad a_i^{\prime}\ge0,\qquad\sum_i a_i^{\prime}=1
$$

This constrains the packed coefficients to the convex hull of the contributing LUTs. It does not guarantee that every possible output color is monotonic or that a scene change is always detected correctly. A missing or unsuitable temporal estimate can use the raw transform or an eligible recent same-scene transform, according to the consumer's validity rules.

這使封裝係數位於參與 LUT 的凸包內，但不保證所有可能的輸出色彩皆具單調性，也不保證場景切換一定正確辨識。時序估計缺失或不適用時，可依使用端有效性規則使用原始轉換或近期相容的同場景轉換。

![Nearby, similar observations receive more weight; other checks limit the effect of isolated transforms.](./assets/temporal-lut-weights.png)

*Nearby, similar observations receive more weight; other checks limit the effect of isolated transforms.*

*時間接近且畫面相似的觀察取得較高權重；其他檢查再限制孤立轉換的影響。*

## 15.5 B2.1: from exposure compensation to code-luma participation / 從曝光補償到類亮度參與

Early B2.1 used original-frame samples to estimate brightness shifts in shadow, middle and highlight zones. The development versions included robust exposure estimates, cross-zone limits and neutral-ramp checks. Playback observations showed improved brightness stability and generally stable buffering. However, gradients, title cards and tonal accuracy remained concerns. A useful tone correction also needs to preserve smooth gradients.

早期 B2.1 使用原始畫格樣本估計暗部、中間調與亮部的亮度偏移。開發版本包含穩健曝光估計、跨區限制與中性漸層檢查。實際播放曾觀察到亮度穩定性改善且緩衝大致穩定，但漸層、字卡與影調準確性仍有疑慮。有用的影調校正也必須保留漸層平順。

The November 24 design replaced zonal multiplicative correction with one adaptive code-luma participation value, preserving B1 and its model parameters. It uses a SetLum/ClipColor-style construction, inspired by W3C's nonseparable blending mathematics, with Edition's own Rec.709 coefficients and limits. Code luma is not linear-light luminance or perceptual lightness.

11 月 24 日的設計以單一自適應類亮度參與值取代分區乘法校正，保留 B1 與模型參數。其採用受 W3C 非分離混合數學啟發的 SetLum/ClipColor 類方法，使用 Edition 自己的 Rec.709 係數與限制。類亮度不等於線性光亮度或知覺明度。

For source RGB $S$ and B1 grade $G$, define $Y(X)=0.2126X_r+0.7152X_g+0.0722X_b$. The target code luma and output are:

對來源 RGB $S$ 與 B1 調色 $G$，定義 $Y(X)=0.2126X_r+0.7152X_g+0.0722X_b$。目標類亮度及輸出為：

$$
Y_t=\operatorname{clamp}_{[0,1]}\left(Y(S)+\operatorname{clamp}_{[-4/255,4/255]}(\alpha(Y(G)-Y(S)))\right)
$$

$$
C=G-Y(G),\qquad O=Y_t+kC
$$

The common chroma scale $k$ is the largest value in [0,1] that keeps the output inside the RGB cube. It preserves the chosen code-luma anchor without independent channel clipping. The participation $\alpha$ is bounded by 0.25 and the measured safety envelope: 512 source samples and 256 neutral steps for each of the four edge variants. The probe-based contrast envelope is 0.5–1.5 times the original slope. The per-pixel limit of four 8-bit code values also applies to colors not covered by the samples. Reductions take effect immediately; relaxation is smoothed and reset across shots. These values are Edition's engineering parameters, not standardized perceptual thresholds.

共同色度尺度 $k$ 為使輸出留在 RGB 立方體內的最大 [0,1] 值，保留選定的類亮度基準而不對各分量獨立裁切。參與值 $\alpha$ 受 0.25 與量測安全範圍限制：512 個來源樣本，以及四種邊界變體各 256 個中性階差。探針對比斜率範圍為來源的 0.5–1.5 倍。每像素四個 8-bit 色階的限制也適用於未取樣的色彩。限制收緊立即生效，放寬則平滑處理，切鏡時重置。這些是 Edition 的工程參數，並非標準化感知門檻。

## 15.6 B2.2: source-adaptive chroma / 來源自適應色度

The next problem was that a useful model grade could introduce unwanted tint into nearly neutral regions or excessively alter saturated colors. Stage lighting and colored gradients were useful stress cases. The production B2.2 is not a second independent LUT model: it limits the proposed chroma displacement at B2.1's output code luma.

下一個問題是有用的模型調色仍可能在近中性區域引入不必要的染色，或過度改變飽和色彩。舞台燈光與彩色漸層是有用的壓力測試案例。正式 B2.2 並非第二套獨立 LUT 模型，而是在 B2.1 的輸出類亮度上限制色度位移建議。

At calibrated luma $y$, first construct a gamut-fitting source-chroma anchor $A$. Let $G_c$ be the B2.1 output, $\Delta=G_c-A$, $r=\|\Delta\|_\infty$, and $r_s=\|S-Y(S)\|_\infty$. The source-adaptive limit and knee are:

在校正類亮度 $y$ 下，先建立符合色域的來源色度基準 $A$。令 $G_c$ 為 B2.1 輸出，$\Delta=G_c-A$、$r=\|\Delta\|_\infty$、$r_s=\|S-Y(S)\|_\infty$。來源自適應上限及轉折點為：

$$
L=2/255+1.5r_s,\qquad K=0.65L
$$

$$
f(r)=\begin{cases}r,&r\le K\\ K+\frac{(L-K)(r-K)}{L-K+r-K},&r>K\end{cases}
$$

For $r>K$, the output is $A+\Delta f(r)/r$; otherwise the calibrated grade passes through. The two endpoints already share the same code luma and fit the RGB cube. The compression therefore retains the anchor, leaves small changes intact and gradually reduces excessive displacement. The rational soft knee is related in mathematical form to gamut-compression techniques, but it is not the ACES Reference Gamut Compression algorithm and does not operate in AP1. The numerical limits are engineering screening choices, not a JND measurement.

當 $r>K$ 時，輸出為 $A+\Delta f(r)/r$；否則直接通過校正調色。兩個端點已具有相同類亮度且位於 RGB 立方體內，因此壓縮保留類亮度基準、不改變小幅調整，並逐漸降低過度位移。此有理函數柔性轉折與色域壓縮技術的數學形式相關，但並非 ACES Reference Gamut Compression 演算法，也不在 AP1 中運作。數值限制屬工程篩選選擇，並非最小可覺差量測。

## 15.7 Banding as evidence of a pipeline problem / 色帶作為管線問題的證據

During testing I did not regard banding as merely an artifact to conceal. If a simple title card or gradient became worse, the input and transformation had to be checked again. A later attempted correction also caused black text to spread into surrounding regions. Such observations motivated a return to the reference SVDLUT pipeline rather than indiscriminate extra filtering.

測試期間，我並未將色帶只視為需要掩蓋的瑕疵。如果單純字卡或漸層反而變差，就必須重新檢查輸入及轉換。後續某次修正也造成黑色文字向周圍暈開。這些觀察促使研究回到 SVDLUT 參考管線，而不是無差別增加濾波。

The reference pipeline review on November 24 identified concrete issues: the shared native sampler used point minification, the earlier thumbnail format introduced quantization, and the grade could write new fractional code values to an integer target after upstream dithering. The corrected thumbnail uses explicit FP32 bilinear interpolation with half-pixel centers and picture-boundary clamping. Tensor shapes and strides are validated. The historical reference correction also reused the native ordered dither at the grade's applicable UNORM output boundary. That does not recover lost source precision or repair model clipping; later scaling or format conversion may introduce another quantization boundary.

11 月 24 日的參考管線檢查發現具體問題：共用原生取樣器的縮小使用點取樣，早期縮圖格式引入量化，而調色可能在上游抖色後將新的小數色階寫入整數目標。修正後的縮圖採明確 FP32 雙線性插值、半像素中心與畫面邊界限制。張量形狀及步幅也會驗證。當時的參考修正亦在適用的 UNORM 調色輸出邊界重用原生有序抖色。這不能恢復已遺失的來源精度或修復模型裁切；後續縮放或格式轉換仍可能引入另一量化邊界。

A mathematical neutral ramp and a real title card answer different questions. Both are useful: the former can expose reversals or unexpectedly large steps; the latter can reveal route-specific errors, text halos and perceptual flicker. None of these tests alone proves that every video path is correct.

數學中性漸層與真實字卡回答不同問題，兩者皆有價值：前者可揭露反轉或非預期大階差，後者可顯示特定路徑錯誤、文字暈邊與感知閃爍。任一測試皆無法獨自證明所有影片路徑正確。

![Visible steps can expose a precision or transformation problem; filtering the symptom alone may hide the cause.](./assets/gradient-quantization.png)

*Visible steps can expose a precision or transformation problem; filtering the symptom alone may hide the cause.*

*可見階差可能揭露精度或轉換問題；單純濾除現象可能掩蓋成因。*

## 15.8 Production scheduling and composition / 正式排程與合成

```mermaid
flowchart TD
    A[Original picture] --> B[Bounded thumbnail analysis]
    B --> C[Raw SVDLUT parameters]
    C --> D[B1 temporal selection]
    A --> E[B2.1 code-luma]
    D --> E
    E --> F[B2.2 chroma]
    A --> F
    F --> G[Color enhancement strength and activation]
    G --> H[Adaptive tone]
    H --> I[Independent memory and skin adjustments]
    I --> J[Optional depth-aware dimming]
```

The production route uses original-frame identity and ready parameters. Repeated render attempts must not start duplicate inference for the same accepted frame. The original-picture signature, source PTS, route compatibility and depth cut information constrain temporal reuse. A bounded lookahead may initiate analysis ahead of presentation, while ready future results can contribute without waiting for nonexistent frames. A new segment invalidates the old evidence. The actual source-to-output route is conditional; the figure describes the fused color composition, not an invariant full renderer pipeline.

正式路徑使用原始畫格識別與已就緒參數。同一已受理畫格的重複繪製不得啟動重複推論。原始畫面特徵、來源 PTS、路徑相容性與深度切鏡資訊限制時序重用。有界前瞻可在呈現前開始分析，已就緒的未來結果可參與而不等待不存在的畫格。新播放區段會使舊證據失效。實際來源至輸出路徑具有條件性；圖中描述的是融合色彩合成，而非不變的完整渲染管線。

Color Enhancement blends the calibrated grade with the original using its strength and startup activation. Adaptive Tone, Memory Color, Skin Tone and optional far dimming have their own purposes and controls; their details belong to subsequent chapters. In particular, the B2.1 limit is not a bound on the final image after all other features. The goal is to use the learned color proposal without requiring extra full-resolution correction passes for each calibration stage.

Color Enhancement 依強度及啟動參與程度將校正調色與原始影像混合。Adaptive Tone、Memory Color、Skin Tone 與選用遠景暗化具有各自的用途與控制，細節留到後續章節。尤其 B2.1 限制並非所有其他功能完成後的最終影像上限。目標是利用學習式色彩建議，而不為每個校正階段增加完整解析度處理通道。

**Development build · 2026-12-22 / 開發版，尚未發布**

**Cuts / 切鏡** — Confirmed originals contribute 8×8 RGB signatures, tone observations and depth boundaries. Speculative frames cannot advance the shot. / 共用已確認原始畫格的 RGB 特徵、影調觀察與深度場景邊界。預取但尚未採用的畫格不能推進場景。

**Long takes / 長鏡頭** — With RGB signatures available, after 5 s a mean absolute change of at least 0.10 across the three channel means, sustained for 1 s, starts a new analysis segment. / 有 RGB 特徵時，五秒後若三個通道平均值相對場景起點的絕對變化平均達 0.10，並持續一秒，就另開分析段。這組門檻仍待更多素材驗證。

> **Correction / 更正** — At 43.919 s, blue changed to green. The first estimate used a smaller proxy. With the actual 256×256 LUT input, both the LUT and depth detectors flagged the cut. Adaptive Tone carried over the previous curve.
> 43.919 秒藍轉綠時，初查用較小的替代縮圖。重用正式的 256×256 LUT 輸入後，確認 LUT 與深度均有偵測到切鏡，沿用舊曲線的是 Adaptive Tone。

## 15.9 Validation and remaining limits / 驗證與剩餘限制

Historical validation combined portable synthetic tests, reference CPU reconstruction, source photographs, difficult gradients and real playback. The reference input note reports a maximum absolute difference of $1.78814\times10^{-7}$ between the implemented half-pixel formula and a PyTorch interpolation reference across seven tested sizes. This was a CPU comparison, not measured GPU shader accuracy. The B2.1 and B2.2 notes document screening tests for neutral ramps, luma and chroma behavior; they do not establish a population-wide preference or a guaranteed improvement for every clip.

歷史驗證結合可攜式合成測試、CPU 參考重建、來源照片、困難漸層及實際播放。參考輸入筆記記載，在七種測試尺寸中，實作的半像素公式與 PyTorch 插值參考的最大絕對差為 $1.78814\times10^{-7}$。這是 CPU 比對，不是 GPU Shader 精度量測。B2.1 與 B2.2 筆記記錄中性漸層、類亮度與色度行為的篩選測試，並不建立普遍觀看者偏好或保證每部影片皆改善。

Reported playback observations and portable tests are kept separate. This chapter does not repeat unverified performance percentages or claim that all banding, flicker or halos were eliminated. A complete validation still requires controlled GPU output comparisons, route-specific precision checks, scene transitions, saturated lighting and real-time playback under varied load. The current implementation remains a research-based, source-referenced calibration rather than a guarantee of colorimetric accuracy.

實際播放回報與可攜式測試分開記錄。本章不重述未驗證的效能百分比，也不宣稱所有色帶、閃爍或暈邊皆已消除。完整驗證仍需要受控制的 GPU 輸出比對、特定路徑精度檢查、場景切換、飽和燈光及不同負載下的即時播放。目前實作仍是具研究背景的來源參考校正，而非色度準確性的保證。

**Offline comparison / 離線對照** — RTX 4060 Ti, 3840×2160, 23.976 fps, VP9, BT.709 SDR. Color Enhancement 50%, Memory Color 100%, Skin Tone 100%, Adaptive Tone 100%. Four excerpts contained 639 originals. Eight shots with solid backgrounds were scored. The comparison used the DirectML models and color shaders, with model results available before scoring. Playback scheduling and generated frames were outside the measurement.

四段素材共有 639 張原始畫格，選出八個純色背景鏡頭評分。逐項比較使用實際 DirectML 模型與色彩著色器，等推論完成後才計分。即時排程與生成畫格未納入這次量測。

| Effect / 單項效果 | Largest absolute shot mean ΔY / 鏡頭平均亮度影響最大值 | Largest mean color shift / 最大平均偏色 | Largest drift / 最大鏡內色漂 |
|---|---:|---:|---:|
| SVDLUT | 1.67 | 25.50 | 4.08 |
| Memory Color | 0.00 | 4.00 | 0.14 |
| Far-depth dimming / 遠景調光 | 2.11 | 1.24 | 0.47 |

A large shift can stay constant. On the purple background at 70.82 s, the LUT contribution to R−G increased from about +24 to +28 while the source stayed nearly constant. Memory Color was stable. A missing depth map at a cut could cause a smaller step when the next map arrived. With all other effects enabled, Adaptive Tone alone contributed up to 19.94 luma levels on one frame.

偏色幅度和時間穩定性要分開看。約 70.82 秒的紫色背景，原片幾乎固定，LUT 對 R−G 的增量卻從約 +24 逐步變成 +28。記憶色相對穩定。切鏡首張缺深度時，下一張深度恢復也會造成較小的階差。保留其他效果後，Adaptive Tone 在單張畫格上的亮度貢獻最高達 19.94 階。

[Shared cuts and locked grades / 共用切鏡與鎖定調色的結果](Research-and-Validation)

## Source code / 原始碼

- [SvdLutTemporalStatistics.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/SvdLutTemporalStatistics.h) — B1 robust statistics and regression / B1 穩健統計與迴歸。
- [SvdLutRawMode.inc](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/SvdLutRawMode.inc) — Production selection and scheduling / 正式選擇及排程。
- [SvdLutB2Refined.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/SvdLutB2Refined.h) — Earlier zonal research / 早期分區研究。
- [SvdLutB2AdaptiveLuma.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/SvdLutB2AdaptiveLuma.h) — Current luma participation / 現行類亮度參與。
- [SvdLutShader.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/SvdLutShader.h#L1-L72) — Thumbnail, luma and chroma math / 縮圖、類亮度與色度數學。
- [PerceptualColorShader.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/PerceptualColorShader.h) — Fused composition / 融合合成。

## References / 參考資料

1. Bonneel, N. et al. (2015). [Blind Video Temporal Consistency](https://doi.org/10.1145/2816795.2818107). ACM Transactions on Graphics. Related research, not an algorithm port / 相關研究，非演算法移植。
2. W3C. [Compositing and Blending Level 1 — Non-separable blend modes](https://www.w3.org/TR/compositing-1/#blendingnonseparable). Mathematical reference for B2.1 / B2.1 數學參考。
3. Academy Color Encoding System. [Reference Gamut Compression Specification](https://docs.acescentral.com/rgc/specification/). Related compression principles, not Edition's exact operator / 相關壓縮原理，非 Edition 的實際運算子。
4. Kim, W., Lee, K., Cho, N. I. (2025). [Lightweight and Fast Real-time Image Enhancement via Decomposition of the Spatial-aware Lookup Tables](https://arxiv.org/abs/2508.16121). ICCV 2025.
5. Edition development notes, 2026-11-24: `svdlut-reference-pipeline.md`, `svdlut-b21-adaptive-luma.md`, `svdlut-b22-adaptive-chroma.md`; historical implementation and validation records / 歷史實作與驗證紀錄。

Previous / 上一章: [14. SVDLUT](SVDLUT)

Next / 下一章: [16. Memory Color](Memory-Color)

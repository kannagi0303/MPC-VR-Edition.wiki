# 18. Adaptive Tone

自適應影調

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

Analyze the original picture’s tonal distribution and build a restrained monotone curve. A shot anchor keeps the curve stable so everyday composition changes do not continually trigger new exposure-like adjustments.

分析來源影像的影調分布並建立節制的單調曲線。以鏡頭錨點維持曲線穩定，避免一般構圖變化反覆觸發類似自動曝光的調整。

## 18.1 Perceived contrast and preferred tone / 對比感知與偏好影調

Adaptive Tone follows the preference-oriented design described in [Color Science](Color-Science). It changes the distribution of dark, middle and bright tones when the source provides suitable evidence. The goal is a more pleasing image, not to reconstruct the actual scene illumination or to force every picture to the same brightness.

Peli (1990) showed why contrast in a complex image cannot be adequately described by one global contrast number. Local luminance and spatial frequency are important to perceived contrast [1]. Haun and Peli (2013) found that darker low-luminance regions influenced the judged contrast of photographic images [2]. Delahunt et al. (2005) examined preference as a function of photographic tone characteristics, including the influence of face content [3]. More recent work on individual contrast preferences also shows why one fixed adjustment should not be assumed to suit everyone [4].

These studies motivate content-dependent tone processing and adjustable strength. Edition translates that direction into a low-cost global, shot-dependent curve. Its numeric thresholds are engineering choices; spatial-frequency modeling, face recognition and full visual adaptation are outside this implementation.

自適應影調延續 [色彩科學](Color-Science) 中以偏好為目標的設計。當來源提供適合的證據時，調整暗部、中間調與亮部的分布。目的在於使影像更加討喜，而不是重建真實場景照明，或強制每張影像具有相同亮度。

Peli（1990）說明複雜影像中的對比無法由單一全域數值充分描述，局部亮度及空間頻率對對比感知相當重要 [1]。Haun 與 Peli（2013）發現較暗的低亮度區域會影響人們對照片整體對比的判斷 [2]。Delahunt 等人（2005）研究照片影調特徵與觀看偏好之間的關係，包括臉部內容的影響 [3]。較近期的個人對比偏好研究也說明，不應假設單一固定調整適合所有觀看者 [4]。

這些研究支持依內容調整影調及提供強度控制的方向。Edition 將此方向轉化為低成本的鏡頭全域曲線；數值門檻為工程選擇，空間頻率模型、臉部辨識與完整視覺適應不在此實作範圍。

## 18.2 A separate operation from color grading / 與色彩調色分離的處理

The calibrated SVDLUT grade primarily provides a color transform while B2.1 limits unwanted changes to source code luma. Adaptive Tone intentionally adjusts code luma where its own analysis supports doing so. They are not competing corrections: one constrains the model's incidental tone changes, and the other makes a deliberate and independently controllable tone adjustment.

Unlike histogram equalization, which redistributes intensities according to their cumulative distribution, Edition does not aim to make the histogram uniform. Adaptive histogram equalization research has identified the risk of excessive noise contrast in homogeneous regions [5]. Edition instead uses guarded percentile statistics and a bounded monotone curve. It does not implement AHE or CLAHE.

校正後的 SVDLUT 主要提供色彩轉換，而 B2.1 限制來源類亮度受到非預期改變。Adaptive Tone 則在自身分析支持的情況下主動調整類亮度。兩者不是互相競爭的校正：前者限制模型附帶的明暗變化，後者進行刻意且可獨立控制的影調調整。

有別於依累積分布重新配置強度的直方圖均衡化，Edition 並不追求均勻直方圖。自適應直方圖均衡化的研究曾指出均質區域可能出現雜訊對比過度強化的問題 [5]。Edition 採用具保護條件的百分位統計與有界單調曲線，並非實作 AHE 或 CLAHE。

```mermaid
flowchart TD
    A[Ungraded SDR original] --> B[Thumbnail and histogram]
    B --> C[Guarded tone proposal]
    C --> D[Bounded midtone curve]
    D --> E[Shot anchor]
    A --> F[Optional calibrated SVDLUT]
    F --> G[Adaptive Tone]
    E --> G
    G --> H[Optional memory and skin color]
    H --> I[Optional far dimming]
```

## 18.3 Source observations / 來源觀察資料

`AdaptiveToneThumbnail` samples the active picture at 256 × 144 with explicit FP32 bilinear interpolation and half-pixel centers. The capture uses a floating-point RGBA surface. `ReadObservation` builds a 256-bin histogram and 8 × 8 tile-average RGB signature. Each full observation contains 36,864 sample positions; each tile contains 32 × 18 positions. The nominal capture interval is at least 80 ms of source media time, not an obligation to sample every frame.

The histogram uses full-range SDR Rec.709-weighted nonlinear RGB. This is code luma, not physical luminance in cd/m² or perceptual lightness L*. The tile signature supplies composition evidence for detecting changes, not local tone curves.

`AdaptiveToneThumbnail` 以 256 × 144 的尺寸取樣有效畫面，採用明確的 FP32 雙線性插值及半像素中心。擷取使用浮點 RGBA 材質。`ReadObservation` 建立 256 格直方圖及 8 × 8 區塊 RGB 平均值特徵。每次完整觀察包含 36,864 個取樣位置，每個區塊包含 32 × 18 個位置。名義擷取間隔至少為 80 ms 的來源媒體時間，並不要求每個畫格都取樣。

直方圖使用全範圍 SDR Rec.709 權重的非線性 RGB。這是類亮度，而非 cd/m² 的物理亮度或感知明度 L*。區塊特徵提供構圖變動的判斷證據，不用來產生局部影調曲線。

$$
Y'=0.2126R'+0.7152G'+0.0722B',\qquad h_{\min(255,\lfloor256Y'\rfloor)}\mathrel{+}=1
$$

The percentile estimator interpolates within histogram bins. Let $N_s=\sum_i h_i$, $Q(p)$ denote its quantile function, and $S(a,b,x)$ denote smoothstep (the clamped cubic $t^2(3-2t)$ with $t=\operatorname{clamp}((x-a)/(b-a),0,1)$).

百分位估計在直方圖各格內插值。令 $N_s=\sum_i h_i$，$Q(p)$ 為其分位數函數，$S(a,b,x)$ 為 smoothstep（將 $t=\operatorname{clamp}((x-a)/(b-a),0,1)$ 代入三次函數 $t^2(3-2t)$）。

$$
b=Q(0.01),\quad w=Q(0.99),\quad m=Q(0.5),\quad I=Q(0.9)-Q(0.1),\quad P=\max_j\frac{\sum_{i=\max(0,j-3)}^j h_i}{N_s}
$$

Here $P$ is the largest mass within four neighboring bins. It helps detect near-flat imagery even with small noise.

其中 $P$ 是四個相鄰直方圖格內的最大質量，有助於辨識帶有少量雜訊的近乎平坦影像。

## 18.4 Guarded percentile proposal / 具保護條件的百分位曲線提案

`Analyze` starts with an identity map. It avoids aggressively stretching already broad-range scenes, near-flat graphics, low-key and high-key scenes. The following continuous eligibility weight is an engineering heuristic, not a trained or published classifier.

`Analyze` 從恆等映射開始，避免過度拉伸已具有寬廣影調範圍的場景、近乎平坦的圖像，以及低調或高調場景。以下連續准入權重是工程啟發式，而非經訓練或已發表的分類器。

$$
\begin{aligned}
s={}&0.65[1-S(0.52,0.70,w-b)]S(0.08,0.14,I)\\
&\times[1-S(0.35,0.65,P)]S(0.12,0.27,m)\\
&\times[1-S(0.78,0.91,m)]
\end{aligned}
$$

| Condition / 條件 | Effect / 作用 |
| --- | --- |
| Wide percentile range / 寬百分位範圍 | Reduce the proposed adjustment / 降低提案強度 |
| Small inner range or concentrated histogram / 內部範圍小或直方圖集中 | Suppress adjustment of nearly flat material / 抑制近乎平坦素材的調整 |
| Very dark or very bright median / 過暗或過亮的中位數 | Reduce pressure to change low-key or high-key appearance / 降低改變低調或高調外觀的傾向 |
| Fewer than 256 samples; $w-b<0.08$, $b<0.001$, $w>0.999$ or $s\le0$ / 樣本不足、範圍或強度不符 | Identity proposal / 恆等提案 |

The two inner control points move toward black and white, with maximum displacements. The end points stay fixed.

兩個內部控制點在最大位移限制下向黑白端移動，端點維持不變。

$$
b_2=b-\min(0.16,bs),\qquad w_2=w+\min(0.12,(1-w)s)
$$

The initial curve passes through $(0,0),(b,b_2),(w,w_2),(1,1)$ using piecewise cubic Hermite interpolation. Let $d_j$ be the secant slopes and $v_j$ the knot tangents; internal tangents take the smaller adjacent secant, while the outer tangents use the endpoint secants. For interval $j$ of width $\Delta x$, with normalized position $t$, the proposal is:

初始曲線以分段三次 Hermite 插值通過 $(0,0),(b,b_2),(w,w_2),(1,1)$。令 $d_j$ 為割線斜率、$v_j$ 為節點切線斜率；內部切線取相鄰割線中較小者，外側使用端點割線。對寬度為 $\Delta x$ 的第 $j$ 區間及正規化位置 $t$，提案為：

$$
H(t)=(2t^3-3t^2+1)y_j+(t^3-2t^2+t)\Delta x v_j+(-2t^3+3t^2)y_{j+1}+(t^3-t^2)\Delta x v_{j+1}
$$

The resulting 257 samples are clamped to [0,1]. This is an intermediate proposal, not the final production curve.

得到的 257 個取樣值限制在 [0,1]，這只是中間提案，而非正式最終曲線。

## 18.5 Bounded midtone contrast / 有界中間調對比

The production AT-B path (`GuardedToneProposal`, `MidtoneCurve`) adds a further eligibility envelope based on the black percentile and median. For input code luma $x$, let $H(x)$ be the preceding sampled curve. The guarded base is:

正式 AT-B 路徑（`GuardedToneProposal`、`MidtoneCurve`）依黑位百分位及中位數加入另一層准入保護。對輸入類亮度 $x$，令 $H(x)$ 為前述取樣曲線，受保護的基礎曲線為：

$$
\begin{aligned}
T={}&S(0.055,0.15,b)[1-S(0.48,0.60,b)]\\
&\times S(0.22,0.35,m)[1-S(0.73,0.84,m)]\\
B(x)={}&x+T[H(x)-x]
\end{aligned}
$$

When maximum base displacement $D$ is at most $1/255$, the curve remains identity. Otherwise the median determines a bounded pivot. The quartic window makes the added midtone response vanish at the endpoints; it is combined equally with the guarded base.

當基礎曲線最大位移 $D$ 不超過 $1/255$ 時，曲線保持恆等。否則以中位數決定有界支點。四次窗口使額外中間調反應在兩端消失，再與受保護的基礎曲線等量合成。

$$
\begin{aligned}
D&=\max_i|B(i/256)-i/256|,\quad p=\operatorname{clamp}(m,0.35,0.72)\\
g&=\min(0.50,2.5D),\quad \ell=0.45[B(p)-p]\\
M(x)&=x+16x^2(1-x)^2[g(x-p)+\ell]\\
C(x)&=x+0.5[B(x)-x]+0.5[M(x)-x]
\end{aligned}
$$

Finally, all deviations from identity are scaled by the same factor $a$. For $C_i=C(i/256)$ and $e_i=256(C_i-C_{i-1})-1$, the implementation chooses the most restrictive bound:

最後將所有相對恆等曲線的位移乘上相同係數 $a$。令 $C_i=C(i/256)$、$e_i=256(C_i-C_{i-1})-1$，實作選擇最嚴格的限制：

$$
a=\min\left(1,\min_{e_i>0}\frac{0.60}{e_i},\min_{e_i<0}\frac{0.35}{-e_i}\right),\qquad F_i=i/256+a(C_i-i/256)
$$

An empty set adds no constraint. Every piecewise-linear segment then has a slope between 0.65 and 1.60. This limits local *code-value* contrast compression and expansion along the tone axis; it is not a spatially local contrast filter and does not guarantee the same perceived contrast change. The curve preserves endpoints and ordering without a hard black/white stretch.

空集合不增加限制。每個分段線性區間的斜率因此限制在 0.65 至 1.60 之間。這限制影調軸上局部*編碼數值*的對比壓縮及擴張，並非空間局部對比濾波器，也不保證相同的感知對比變化。曲線保留端點與順序，不進行硬性的黑白拉伸。

![The sample calculation shows a continuous adjustment that retains both endpoints and the prescribed slope bounds.](./assets/adaptive-tone-curve.png)

*The sample calculation shows a continuous adjustment that retains both endpoints and the prescribed slope bounds.*

*計算範例顯示連續調整如何保留兩個端點及指定斜率限制。*

## 18.6 Shot anchor and temporal continuity / 鏡頭錨點與時序連續性

A frame-by-frame automatic gain control can respond to framing changes or a deliberate fade as though they were errors. Edition instead learns an anchor from a sequence of observations and then locks the curve. Ten candidates and at least 700 ms of source time are required; at exactly 80 ms intervals, ten samples span 720 ms. At every knot the final curve is the average of the fifth and sixth sorted candidate values (the pointwise median of ten values). Since each candidate obeys the same segment slope limits, the median and its blend with identity also retain those limits.

逐幀自動增益控制可能將構圖改變或刻意的淡入淡出誤判為需要修正的問題。Edition 改為透過連續觀察建立鏡頭錨點，再鎖定曲線。需要十個候選曲線及至少 700 ms 來源時間；若恰好以 80 ms 間隔取樣，十次取樣橫跨 720 ms。每個節點的最終曲線為排序後第五、第六個候選值的平均（十個數值的逐點中位數）。各候選曲線均遵循相同分段斜率限制，因此中位數曲線及其與恆等曲線的混合也保有此限制。

`Compare` fits a global affine approximation $v\approx gu+o$ across the 192 tile RGB means. It also measures average absolute RGB difference and normalized cumulative histogram distance. A sufficiently small affine residual (below 0.035), gain in [0,3], and gain or offset change (greater than 0.07 or 0.035 respectively) indicate likely illumination change. Otherwise a mean RGB change above 0.24, or above 0.12 with histogram distance above 0.10, is a cut candidate. These are heuristic tests, not semantic shot recognition.

During learning, illumination changes clear candidate evidence. After locking, ordinary fades and framing changes do not update the established curve; detected cuts reset it. Non-increasing PTS are ignored. An observation gap exceeding 1.2 s resets an unfinished anchor or a normal sequence. An established anchor may survive a known pressure-induced sampling gap if no cut is detected. Explicit timeline resets remain authoritative.

`Compare` 以 192 個區塊 RGB 平均值擬合全域仿射近似 $v\approx gu+o$，同時測量平均絕對 RGB 差異及正規化累積直方圖距離。仿射殘差低於 0.035、增益在 [0,3] 且增益或偏移變化分別大於 0.07 或 0.035 時，判定可能為照明變化。否則，平均 RGB 變化超過 0.24，或超過 0.12 且直方圖距離超過 0.10 時，判定為場景切換候選。這些是啟發式測試，並非語意鏡頭辨識。

學習期間照明變化會清除候選證據。鎖定後，一般淡入淡出及構圖改變不再更新既有曲線；辨識到場景切換則重置。不遞增的 PTS 會被忽略。超過 1.2 秒的觀察間隔會重置尚未完成的錨點或正常序列；若是已知資源壓力造成的取樣間隔，且未辨識到場景切換，已建立的錨點可以保留。明確的時間軸重置仍具有最高效力。

```mermaid
flowchart TD
    A[Original observation] --> B{Cut or invalid continuity?}
    B -->|Yes| C[Reset anchor]
    B -->|No| D{Locked?}
    C --> D
    D -->|Yes| E[Retain shot curve]
    D -->|No| F{Illumination change?}
    F -->|Yes| G[Clear learning evidence]
    F -->|No| H[Add bounded proposal]
    H --> I{10 samples and at least 700 ms?}
    I -->|No| J[Remain neutral]
    I -->|Yes| K[Pointwise median and lock]
```

**Development build · 2026-12-22 / 開發版，尚未發布**

The test video alternates between ordinary scenes and performers against solid colors. At 38.54 s the green background stayed near 156.5 on a 0–255 luma scale. About 0.75 s later, Adaptive Tone alone added about 13 levels. The next cut arrived at 39.96 s. The original curve switched on in one step after learning. A separate, slower color drift remained when Adaptive Tone was off.

測試影片在一般畫面與人物純色背景之間切換。38.54 秒的綠色背景，原片亮度約為 156.5。約 0.75 秒後，單獨啟用 Adaptive Tone 會增加約 13 階，39.96 秒就換鏡。舊流程等待分析完成才一次啟用曲線。關掉 Adaptive Tone 後，仍能量到另一種較慢的偏色。

**Adaptive Tone** — Sample 256×144 at intervals of at least 80 ms. Take the pointwise median of 10 eligible curves over at least 700 ms. Illumination changes may restart collection. / 每隔至少 80 ms 取樣，累積至少 700 ms 的十條有效曲線，逐點取中位數。照明改變可能重新收集。

Tone locked in 16 segments, including 10 neutral curves. Seven did not lock. Of six active curves, five took 0.751 s and one took 1.418 s. / 16 段完成影調判定，其中 10 段保持中性，另有 7 段未鎖定。六段有效調整中，五段耗時 0.751 秒，一段 1.418 秒。

[Color drift / 色漂來源](Temporal-Color-Calibration) · [Eight-shot comparison / 八鏡對照](Research-and-Validation)

## 18.7 Shader composition and scheduling / Shader 合成與排程

The curve is stored in 257 entries, uploaded as a 65-float4 constant buffer (1,040 bytes, including padding). The shader interpolates linearly between neighboring entries. A user weight $u$ from 0 to 1 blends the mapped luma with the input luma when the anchor is active. Before activation or at zero strength, the output is unchanged. The historical function name `Fade` is not a gradual ramp in this baseline: activation is binary, with PTS guards.

曲線具有 257 個取樣值，以 65 個 float4 的常數緩衝上傳（含填補共 1,040 bytes）。Shader 在相鄰取樣值之間進行線性插值。錨點啟用時，以 0 至 1 的使用者權重 $u$ 混合映射後與輸入類亮度。啟用前或強度為零時，輸出保持不變。本基準版本中歷史函式名稱 `Fade` 並非漸變，而是具有 PTS 保護的二元啟用。

For the RGB value entering the tone operation, let $y$ be code luma, $z$ the blended new luma, and $\mathbf c=\mathbf{rgb}-y\mathbf 1$ the chromatic residual. The shader fits this residual into the RGB cube without independently clipping each channel.

對進入影調運算的 RGB 值，令 $y$ 為類亮度、$z$ 為混合後的類亮度、$\mathbf c=\mathbf{rgb}-y\mathbf 1$ 為色度殘差。Shader 將殘差限制在 RGB 立方體內，避免各色彩分量獨立截斷。

$$
\begin{aligned}
z&=(1-u)y+uF(y)\\
k&=\min\left(1,\frac{1-z}{\max(10^{-6},c_r,c_g,c_b)},\frac{z}{\max(10^{-6},-c_r,-c_g,-c_b)}\right)\\
\mathbf{rgb}_{out}&=z\mathbf 1+k\mathbf c
\end{aligned}
$$

This preserves the chromatic residual direction in code RGB unless it vanishes, while compression can reduce saturation near gamut boundaries. It is not a perceptually uniform color-space operation. In the fused path, analysis uses ungraded originals, but tone mapping is applied to the calibrated grade before memory/skin enhancement and far dimming. Adaptive Tone can also run independently without SVDLUT. It is restricted to supported SDR paths, not HDR tone mapping or RTX Video HDR.

GPU thumbnail capture and nonblocking staging readback are separated. Optional observations yield to playback pressure, pending readbacks and geometry changes. On eligible completed-frame routes, initial anchor priming can use ready original observations up to one second ahead, with at least 250 ms of ready buffer and more than 5 ms before the head deadline. It does not cross unready fences, changed picture domains, or already finalized source color. Activation is no earlier than the first anchor observation and presentation head. After locking, future priming stops. Source-route processing avoids regrading generated descendants where the original color is already finalized; legacy fallback remains available. The analysis is CPU statistics over a small thumbnail, not an additional neural network.

此方法在編碼 RGB 中保留色度殘差方向（殘差消失時除外），但接近色域邊界時壓縮可能降低飽和度。這不是感知均勻色彩空間運算。在融合路徑中，分析使用未調色原幀，但影調映射套用於校正後色彩，再進行記憶色、膚色及遠景暗化。Adaptive Tone 也能在不使用 SVDLUT 時獨立運作。它限於支援的 SDR 路徑，並非 HDR tone mapping 或 RTX Video HDR。

GPU 縮圖擷取與非阻塞暫存讀回彼此分離。選用觀察工作會讓位於播放壓力、未完成的讀回及幾何變動。在符合條件的完成幀路徑中，初始錨點預備可使用最多一秒內已完成的未來原幀觀察，需要至少 250 ms 就緒緩衝，距佇列首幀期限超過 5 ms。不跨越未完成 fence、變動的畫面域或已完成來源色彩的畫格。啟用不得早於錨點首個觀察及當前呈現首幀。鎖定後停止未來預備。已完成原幀色彩的來源路徑避免再次對其生成後代調色，仍保留傳統退化路徑。分析是對小縮圖執行 CPU 統計，並非額外神經網路。

## 18.8 Evaluation and limits / 驗證與限制

The source includes native tests for the identity cases, curve ordering, slope limits, fade continuity, cut/reset behavior, pressure gaps, and future activation boundaries. `AdaptiveToneShot.cpp` includes 10,000 randomized histograms for the slope contract, and a separate set of 1,000 randomized anchors. The integration tests also exercise priming and composition guards. These are engineering checks, not human preference experiments. They do not establish the best curve for all film grades, displays or viewing conditions.

An appropriate visual evaluation should include intentional high-key/low-key photography, letterboxed and dark scenes, flat title cards, near-black gradients, saturated highlights, changes in framing, fades, rapid cuts and seeks. Measure unintended black crush, highlight clipping, code-luma slope, visible activation transitions, temporal stability and actual GPU/CPU cost. Compare with Adaptive Tone disabled and other enhancement settings fixed. A global curve cannot distinguish all local objects or restore information already lost in the source. Short shots or unavailable observations may remain neutral; abrupt activation or undetected cuts may still be visible. No universal preference improvement is claimed.

原始碼包含恆等情況、曲線順序、斜率限制、淡入淡出連續性、場景切換／重置、壓力間隔及未來啟用界線的原生測試。`AdaptiveToneShot.cpp` 包含 10,000 組隨機直方圖斜率測試及另一組 1,000 個隨機錨點。整合測試亦涵蓋預備及合成保護條件。這些是工程檢查，並非人類偏好實驗，無法確立適合所有電影調色、顯示器及觀看條件的最佳曲線。

適合的視覺驗證應涵蓋刻意的高調／低調攝影、黑邊及暗場景、平坦字卡、近黑漸層、高飽和亮部、構圖變動、淡入淡出、快速剪接及 seek。評估非預期暗部壓縮、亮部截斷、類亮度斜率、可見的啟用變化、時序穩定性及實際 GPU／CPU 成本。比較時關閉 Adaptive Tone 並固定其他強化設定。全域曲線無法區分所有局部物體，也無法恢復來源已遺失的資訊。短鏡頭或缺乏觀察資料時可能維持中性；突然啟用或未辨識到的場景切換仍可能被察覺。本章不宣稱具有普遍的偏好改善。

## Source code / 原始碼

- [AdaptiveToneCurve.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/AdaptiveToneCurve.h) — Histogram, percentiles and Hermite proposal / 直方圖、百分位及 Hermite 提案。
- [AdaptiveToneShot.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/AdaptiveToneShot.h) — Bounded midtone, shot anchor and change tests / 有界中間調、鏡頭錨點及變動判斷。
- [AdaptiveToneShader.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/AdaptiveToneShader.h) — Thumbnail, mapping and RGB gamut fit / 縮圖、映射及 RGB 色域限制。
- [DX11AdaptiveTone.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11AdaptiveTone.cpp) — Capture, scheduling and source composition / 擷取、排程及來源合成。
- [PerceptualColorShader.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/PerceptualColorShader.h) — Fused composition / 融合合成。
- [AdaptiveToneShot.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/build-support/edition/tests/AdaptiveToneShot.cpp) · [AdaptiveToneContinuity.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/build-support/edition/tests/AdaptiveToneContinuity.cpp) · [AdaptiveToneComposition.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/build-support/edition/tests/AdaptiveToneComposition.cpp) — Tests / 測試。

## References / 參考資料

1. Peli, E. (1990). [Contrast in complex images](https://doi.org/10.1364/JOSAA.7.002032). JOSA A, 7(10), 2032–2040. — Local band-limited contrast / 局部頻帶限制對比。
2. Haun, A. M., Peli, E. (2013). [Perceived contrast in complex images](https://pmc.ncbi.nlm.nih.gov/articles/PMC3817960/). Journal of Vision. — Dark regions and perceived contrast / 暗部與對比感知。
3. Delahunt et al. (2005). [Perceptual image quality: Effects of tone characteristics](https://pmc.ncbi.nlm.nih.gov/articles/PMC1773023/). Journal of Electronic Imaging, 14(2), 023003. — Photographic tone and preference / 照片影調與偏好。
4. [Individual Contrast Preferences in Natural Images (2024)](https://www.mdpi.com/2313-433X/10/1/25). Journal of Imaging, 10(1), 25. — Individual contrast preferences / 個人對比偏好。
5. Pizer et al. (1987). [Adaptive histogram equalization and its variations](https://doi.org/10.1016/S0734-189X(87)80186-X). Computer Vision, Graphics, and Image Processing, 39(3), 355–368. — Related contrast enhancement method and limitations / 相關對比強化方法及限制。

Previous / 上一章: [17. Skin Tone](Skin-Tone)

Next / 下一章: [19. Depth-aware Enhancement](Depth-aware-Enhancement)

# 16. Memory Color

記憶色

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

Visual psychology motivates selective enhancement of familiar color families. Edition uses source-color direction and soft confidence weights instead of adding an object recognition model, then adjusts chroma within the available gamut.

視覺心理學提供選擇性強化熟悉色系的依據。Edition 採用來源色彩方向與柔性權重，取代額外物件辨識模型，再於可用色域內調整色度。

## 16.1 Starting from visual psychology / 從視覺心理學出發

My starting point for Memory Color is visual psychology. As described in [Color Science](Color-Science), the aim is preferred reproduction rather than absolute colorimetric reproduction. I want the adjustments to have a basis in research on how people perceive images.

我研究記憶色的出發點是視覺心理學。如同[色彩科學](Color-Science)一章所述，目標是偏好再現，而不是絕對的色度再現。我希望調整方式能以人們如何感知影像的研究為依據。

Memory colors are colors associated with familiar objects through experience. A clear sky, vegetation and human skin are common examples in imaging research. Familiarity can influence the expected appearance of an object, even when its measured color is different. This is one reason that reproducing colors accurately and reproducing colors pleasingly need not produce the same result.

記憶色是人們透過經驗，與熟悉物體建立關聯的色彩。晴朗天空、植被與人類膚色是影像研究中的常見例子。即使物體的實測色彩有所不同，熟悉程度仍可能影響人們期待的外觀。因此，準確再現色彩與討喜地再現色彩不一定會得到相同結果。

## 16.2 Evidence from psychophysical studies / 心理物理實驗的研究依據

Hansen et al. (2006) asked observers to adjust familiar fruit images until they appeared achromatic. The adjustment depended on the object's characteristic color, showing that familiar object knowledge can affect judgments of color appearance [1]. This is evidence of a memory-color effect, not a direct measurement of preferred saturation.

Bodrogi and Tarczali (2001) studied remembered sky, skin and plant colors using photographs and uniform patches. They found systematic memory shifts in hue, chroma and lightness, with clearer trends in photographic context [2]. This suggests that a familiar color is better understood as a region of appearances than as one fixed RGB triplet.

Hansen 等人（2006）請觀察者調整熟悉的水果影像，直到看起來沒有色彩。調整結果受到物體典型色彩的影響，顯示熟悉物體的知識會影響色彩外觀判斷 [1]。這是記憶色效應的證據，而非直接測量偏好的飽和度。

Bodrogi 與 Tarczali（2001）使用照片及均勻色塊研究天空、膚色與植物的記憶色。他們發現色相、色度及明度存在有系統的記憶偏移，而且在照片脈絡中更明顯 [2]。因此，熟悉色彩更適合被理解為一個外觀範圍，而非固定的單一 RGB 三元組。

A separate research direction studies which reproductions observers actually prefer. A 1974 photographic study measured preferred and acceptable chromaticities for sky, grass and skin [3]. Quan and Jin (2008) investigated memory-color-based image adjustments through preference experiments [4]. Recent work on preferred memory color charts also treats preferred reproduction as an evaluation target [5]. These studies motivate selective enhancement, but their results cannot be transferred directly into Edition's RGB shader constants without calibration.

另一個研究方向則是測量觀察者實際偏好哪些再現結果。1974 年的攝影研究測量了天空、草地及膚色的偏好與可接受色度 [3]。Quan 與 Jin（2008）透過偏好實驗研究基於記憶色的影像調整 [4]。較近期的偏好記憶色圖表研究也將偏好再現作為評估目標 [5]。這些研究支持選擇性強化的研究方向，但不能在未經校準的情況下直接轉換成 Edition 的 RGB Shader 常數。

| Concept / 概念 | Meaning / 意義 |
| --- | --- |
| Memory color / 記憶色 | A familiar color recalled or associated with an object / 回憶或聯想到的熟悉物體色彩 |
| Memory-color effect / 記憶色效應 | Object knowledge influences perceived appearance / 物體知識影響感知外觀 |
| Preferred color / 偏好色 | A reproduction selected as pleasing by an observer / 觀察者認為討喜的再現 |
| Naturalness / 自然度 | How plausible an image appears in its context / 影像在其脈絡中看起來合理的程度 |

These concepts are related, but none is identical to the others. A vivid reproduction may be preferred without being the most natural one. Preferences also vary with lighting, content, viewing conditions and the observer.

這些概念彼此相關，但並不相同。鮮明的再現可能比較討喜，卻不一定最自然。偏好也會隨照明、內容、觀看條件及觀察者而改變。

## 16.3 Selective enhancement instead of global saturation / 選擇性強化而非全域飽和度

Edition currently targets sky-like blue and foliage-like green color families. Skin is controlled separately, as discussed in the next chapter. The objective is to gently enhance selected colors, not merely protect them from a preceding grade. A global saturation adjustment would also affect unrelated objects, neutral regions and intentionally saturated lighting.

The renderer uses a lightweight color-family heuristic rather than a semantic segmentation model. A blue painted surface may receive a sky-family weight, and a green garment may receive a foliage-family weight. This is a deliberate limitation of the current real-time implementation. The shader does not know what the object actually is.

Edition 目前針對類天空藍及類植被綠色系進行調整。膚色則獨立控制，下一章會詳細說明。目的在於輕度主動強化選定色彩，而非僅保護它們不受前段調色影響。全域飽和度調整也會影響其他物體、中性色及刻意使用的高飽和照明。

渲染器使用輕量的色系啟發式判斷，而非語意分割模型。藍色油漆表面可能取得天空色系權重，綠色衣物也可能取得植被色系權重。這是現行即時實作的限制；Shader 並不知道物體實際上是什麼。

```mermaid
flowchart TD
    A[Original RGB] --> B[Color-family weights]
    A --> C[Calibrated grade and adaptive tone]
    B --> D[Source-grade agreement]
    C --> D
    E[Optional depth confidence] --> F[Weighted enhancement]
    D --> F
    F --> G[Gamut-safe output]
```

![A color-family method selectively adjusts likely familiar hues rather than increasing every color equally.](./assets/memory-color-selectivity.png)

*A color-family method selectively adjusts likely familiar hues rather than increasing every color equally.*

*色系方法選擇性調整可能的熟悉色相，而非等量提高所有色彩。*

## 16.4 Source-based color-family weights / 依來源建立色系權重

The following equations describe `Enhance` in `PerceptualColorShader.h`. The variables are encoded full-range SDR Rec.709 RGB values, not CIELAB or physical luminance. Let the original source pixel be $s$, the incoming graded pixel be $g$, and let $a$ be the normalized Memory Color control. Define the code-luma proxy, residual and residual magnitude:

下列公式描述 `PerceptualColorShader.h` 中的 `Enhance`。變數為經編碼的全範圍 SDR Rec.709 RGB 值，而非 CIELAB 或物理輝度。令原始像素為 $s$、進入此階段的調色像素為 $g$、正規化的記憶色控制強度為 $a$，定義訊號域類亮度、殘差及殘差大小：

$$
q=(0.2126,0.7152,0.0722),\quad Y(x)=q\cdot x,\quad c(x)=x-Y(x)\mathbf{1},\quad m=\|c(s)\|_2
$$

When source luma is at or below 0.10 or at or above 0.96, or residual magnitude is at or below 0.06 or at or above 0.48, the original enhancement function returns the incoming grade unchanged. For other pixels it computes the normalized source direction $u=c(s)/m$. Smooth transitions are implemented with the cubic function $S(l,h,x)$:

當來源類亮度小於等於 0.10 或大於等於 0.96，或者殘差大小小於等於 0.06 或大於等於 0.48 時，強化函式直接保留進入此階段的調色結果。其他像素則計算正規化來源方向 $u=c(s)/m$。柔性轉換使用三次函數 $S(l,h,x)$：

$$
t=\operatorname{clamp}\left(\frac{x-l}{h-l},0,1\right),\qquad S(l,h,x)=t^2(3-2t)
$$

| Parameter / 參數 | Value / 數值 |
| --- | --- |
| Foliage axis / 植被色方向 $f$ | $(-0.6971,0.2741,-0.6625)$ |
| Sky axis / 天空色方向 $b$ | $(-0.5990,0.0978,0.7947)$ |
| Foliage weight / 植被權重 $p_f$ | $aS(0.86,0.985,u\cdot f)$ |
| Sky weight / 天空權重 $p_b$ | $aS(0.87,0.985,u\cdot b)$ |

A separate brightness and moderate-color envelope suppresses adjustment near neutral, dark, bright and strongly colored regions. These ranges and axes are implementation parameters, not measured psychophysical optima.

另以亮度及適中色度的權重包絡限制接近中性、過暗、過亮及高色度區域的調整。這些範圍與色系方向是實作參數，而非心理物理實驗測得的最佳值。

$$
E=S(0.11,0.27,Y(s))[1-S(0.83,0.96,Y(s))]S(0.055,0.13,m)[1-S(0.34,0.48,m)]
$$

## 16.5 Grade agreement, hue bias and chroma gain / 調色一致性、色相偏移及色度增益

The grade may intentionally change a source color. Edition checks that the incoming grade still points in a compatible color direction before enhancing it. The following equations isolate Memory Color with Skin Tone disabled. When both controls are enabled, the shader adds the skin-family weight and direction to the same selection.

前段調色可能有意識地改變來源色彩。Edition 在強化之前檢查調色結果是否仍具有相容的色彩方向。以下公式單獨描述膚色控制關閉時的記憶色；若兩者都開啟，Shader 會在同一選擇機制中加入膚色權重及方向。

$$
T=S\left(0.45,0.87,\frac{c(g)\cdot u}{\|c(g)\|_2}\right),\qquad w=\operatorname{clamp}((p_f+p_b)ETd,0,1)
$$

Here $d$ is the optional depth weight. The code skips negligible selected weights (below 0.002), grade residuals at or below 0.04, and final weights at or below 0.001. The trust term reduces the risk of reinterpreting intentionally different theatrical colors as familiar daylight colors.

其中 $d$ 為選用深度權重。程式會略過極小的選擇權重（低於 0.002）、調色殘差小於等於 0.04，以及最終權重小於等於 0.001 的情況。一致性權重能降低將有意改變的戲劇性光色重新解讀為熟悉日光色彩的風險。

The preferred direction $v$ is formed from $p_ff+p_bb$, projected to the zero-code-luma plane using $c(\cdot)$ and normalized with a squared-length floor of 0.0001. The shader applies a small directional bias and a moderate gain:

偏好方向 $v$ 由 $p_ff+p_bb$ 組成，使用 $c(\cdot)$ 投影至零類亮度平面，並使用平方長度下限 0.0001 正規化。Shader 施加少量的方向偏移及適度增益：

$$
\beta=0.045w,\quad k=1+0.15w,\quad r=c\left(k[(1-\beta)c(g)+\beta v\|c(g)\|_2]\right)
$$

The 4.5% maximum interpolation weight is not a hue-angle change of 4.5 degrees. The maximum gain coefficient is 1.15 before gamut fitting; this is not a guaranteed 15% increase in perceptual saturation. These are the chosen engineering limits for this transform.

最高 4.5% 的插值權重並不代表色相偏移 4.5 度。色域限制前的最高增益係數為 1.15，也不保證感知飽和度增加 15%。兩者是本轉換所選定的工程限制。

## 16.6 Preserving luma and fitting the RGB gamut / 保留類亮度與限制 RGB 色域

The enhancement changes the chroma-like residual while retaining the incoming grade's code luma. It uses a common scale for the three residual components rather than clipping each component independently. Let $y=Y(g)$ and $\epsilon=10^{-6}$:

強化操作改變類色度殘差，同時保留進入此階段的調色類亮度。它對三個殘差分量使用共同縮放係數，而非各自截斷分量。令 $y=Y(g)$ 及 $\epsilon=10^{-6}$：

$$
\lambda=\operatorname{clamp}\left(\min\left(1,\min_i\frac{1-y}{\max(r_i,\epsilon)},\min_i\frac{y}{\max(-r_i,\epsilon)}\right),0,1\right)
$$

$$
o=\operatorname{clamp}(y\mathbf{1}+\lambda r,0,1)
$$

Because $q\cdot r=0$ in exact arithmetic, the common scale preserves $Y(o)=Y(g)$ apart from numerical rounding and final clamping. This preserves the signal-domain luma at this stage, not perceived brightness or physical luminance. A subsequent far-dimming operation may intentionally change brightness.

在精確算術中，由於 $q\cdot r=0$，共同縮放可保留 $Y(o)=Y(g)$，數值捨入及最終截斷除外。這保留的是此階段的訊號域類亮度，並非感知亮度或物理輝度。後續遠景暗化仍可能刻意改變明暗。

## 16.7 Optional depth, composition and efficiency / 選用深度、合成及效率

With valid cached depth, the existing depth value can slightly modify the memory-color and skin weights. For stored depth $z$ and confidence $h$, the shader uses:

具有有效快取深度時，既有深度值可小幅調整記憶色與膚色權重。令儲存深度為 $z$、信心值為 $h$，Shader 使用：

$$
d=1+0.12h\operatorname{clamp}\left(\frac{z-0.5}{0.06},-1,1\right)
$$

With no valid depth, $d=1$. At unit confidence, the stored near, neutral and far values 0.44, 0.50 and 0.56 produce multipliers of 0.88, 1.00 and 1.12. The final weight is still capped at one. This optional modulation is an engineering choice and not a measured psychophysical law linking preferred saturation to distance.

沒有有效深度時，$d=1$。信心值為一時，儲存的近、中性及遠深度值 0.44、0.50、0.56 分別產生 0.88、1.00、1.12 的倍率。最終權重仍限制在一以內。此選用調節屬於工程選擇，而非經心理物理實驗證實的距離與偏好飽和度定律。

On supported SDR paths the shader can combine calibrated SVDLUT, Adaptive Tone, Memory Color, Skin Tone and far dimming. Family weights are based on the original source, while chroma adjustment is applied to the incoming grade after adaptive tone. Memory Color does not require another neural model or a separate full-resolution pass when fused with the existing grade. It still requires shader arithmetic and, if enabled and valid, depth sampling.

在支援的 SDR 路徑上，Shader 可合成經校正的 SVDLUT、自適應影調、記憶色、膚色及遠景暗化。色系權重依據原始來源，而色度調整作用於經自適應影調處理後的調色結果。與既有調色融合時，記憶色不需要另一個神經網路模型或獨立的完整解析度繪製流程，但仍需要 Shader 運算，以及啟用且有效時的深度取樣。

For the pinned production route, the host sets valid depth confidence to 0.50. The resulting modulation is therefore 0.94–1.06 before the final weight clamp. See [Depth-aware Enhancement, section 19.4](Depth-aware-Enhancement) for the host-side coefficient and the separate dimming mask.

固定基準的正式路徑中，有效深度的信心係數由主程式設為 0.50，因此最終權重限幅前的調節範圍為 0.94–1.06。主程式係數與獨立暗化遮罩請參考 [深度感知影像強化第 19.4 節](Depth-aware-Enhancement)。

## 16.8 Evaluation and limits / 驗證與限制

The visual-psychology literature supplies the rationale for investigating selective preferred colors. Edition's RGB axes, thresholds and gains are its own inexpensive implementation; they have not been fitted to the cited observers' data. Memory Color is independently adjustable from 0% to 100% on supported SDR routes, and zero disables its contribution even if other enhancements remain active.

A useful evaluation would compare Memory Color alone against the same processing path with Memory Color disabled, keeping the display, source and other controls fixed. Include sky under different illumination, varied vegetation, stylized footage, similarly colored non-target objects and moving scenes. Assess preference and naturalness separately, alongside luma stability, gamut behavior and GPU cost. No controlled observer study or measured preference improvement is claimed here.

視覺心理學文獻提供研究選擇性偏好色彩的理由。Edition 的 RGB 色系方向、門檻及增益則是自身的低成本實作，並未使用引述研究中的觀察者資料擬合。在支援的 SDR 路徑中，記憶色可獨立設定 0% 至 100%；即使其他強化仍啟用，零強度也會停用記憶色的貢獻。

合適的驗證方式，是在顯示器、來源及其他控制不變時，比較記憶色單獨啟用與停用的相同處理路徑。測試應包含不同照明下的天空、多樣植被、風格化影像、色彩相近但非目標的物體，以及運動畫面。分別評估偏好與自然度，並檢查類亮度穩定、色域行為及 GPU 成本。本章不宣稱已完成受控制的觀察者實驗或測得偏好改善幅度。

## Source code / 原始碼

- [PerceptualColorShader.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/PerceptualColorShader.h) — Family selection, enhancement, depth weighting and composition / 色系選擇、強化、深度權重及合成。
- [DX11AdaptiveTone.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11AdaptiveTone.cpp) — Supported source composition / 支援的來源合成。
- [Edition README](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/.github/README.md) — Independent strength controls / 獨立強度控制。

## References / 參考資料

1. Hansen, T., Olkkonen, M., Walter, S., Gegenfurtner, K. R. (2006). [Memory modulates color appearance](https://doi.org/10.1038/nn1794). Nature Neuroscience. — Familiar object knowledge and color appearance / 熟悉物體知識與色彩外觀。
2. Bodrogi, P., Tarczali, T. (2001). [Colour memory for various sky, skin, and plant colours: Effect of the image context](https://doi.org/10.1002/col.1034). Color Research & Application, 26, 278–289. — Memory shifts and context / 記憶偏移與影像脈絡。
3. [The Preferred Reproduction of Blue Sky, Green Grass and Caucasian Skin in Colour Photography (1974)](https://doi.org/10.1080/00223638.1974.11737768). — Preferred and acceptable photographic colors / 攝影色彩的偏好與容忍範圍；膚色樣本範圍依原研究。
4. Quan, S., Jin, E. (2008). [Memory Color Based Preferred Color Reproduction with Psychophysical Evaluation](https://doi.org/10.2352/CIC.2008.16.1.art00058). IS&T Color and Imaging Conference, 304–308. — Preference-oriented image adjustment / 偏好導向的影像調整。
5. [The new preferred memory color (PMC) chart](https://doi.org/10.1002/col.22940). — A target for preferred reproduction / 偏好色彩再現的評估目標。

Previous / 上一章: [15. Temporal Color Calibration](Temporal-Color-Calibration)

Next / 下一章: [17. Skin Tone](Skin-Tone)

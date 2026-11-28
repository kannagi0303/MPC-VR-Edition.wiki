# 17. Skin Tone

膚色

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

Skin color deserves an independent viewing preference control. The shared shader strengthens plausible skin-color regions while preserving variation in the source, rather than mapping every complexion to a single target.

膚色值得擁有獨立的觀看偏好控制。共用 Shader 強化可能屬於膚色的色彩區域，保留來源差異，而非將所有膚色映射到單一目標。

## 17.1 Why skin deserves separate attention / 為什麼膚色值得獨立處理

I often see skin tone treated as an important part of picture quality in television products from different brands. To me, this reflects the importance of skin color in visual psychology. As with Memory Color, the starting point is how people perceive an image, not merely how accurately a color value is reproduced.

我經常看到不同品牌的電視產品將膚色列為重要的畫質項目。對我而言，這反映出膚色在視覺心理學中的重要性。與記憶色相同，研究的出發點是人們如何感知影像，而不只是色彩數值再現得有多準確。

Consumer televisions provide practical examples of this design concern. Samsung documents a separate Flesh Tone adjustment on supported sets [1]. LG lists skin, grass and sky under Preferred Colour [2]. Panasonic describes its HCX Pro AI processor as preserving familiar colors, including skin, to support natural pictures [3]. Sony's BRAVIA picture adjustment guide uses natural-looking skin as one criterion for judging color settings [4].

These are examples of product design and manufacturer-described objectives, not evidence that every television has a separate skin control, that the manufacturers use the same algorithm, or that a particular adjustment is scientifically optimal. They help explain why Edition exposes Skin Tone independently of Memory Color.

消費型電視提供了這項設計考量的實際例子。Samsung 在支援的機型上提供獨立 Flesh Tone 調整 [1]；LG 的 Preferred Colour 包含膚色、草地及天空 [2]；Panasonic 說明 HCX Pro AI 處理器會保留包含膚色在內的熟悉色彩，以呈現自然影像 [3]；Sony 的 BRAVIA 畫質調整指南則將自然的膚色列為判斷色彩設定的依據之一 [4]。

這些是產品設計及製造商所描述的目標，並非證明所有電視都有獨立膚色控制、各品牌使用相同演算法，或某項調整已達到科學上的最佳值。它們有助於說明 Edition 為什麼將 Skin Tone 與 Memory Color 分開控制。

## 17.2 Psychophysical evidence and preference regions / 心理物理證據與偏好範圍

As discussed in [Memory Color](Memory-Color), familiar color knowledge and preferred reproduction are related but distinct. Skin is particularly relevant to portrait and face-image reproduction because viewers have extensive everyday experience of its appearance. Color preferences can be studied by changing the reproduction of a photograph and measuring observer choices instead of assuming a fixed ideal.

Chen et al. (2013) investigated chromatic and lightness components of preferred skin reproduction on an sRGB display [5]. Their study population and image selection define the scope of those results. Cao et al. (2022) studied four skin types under five illuminants, using calibrated mobile displays and forced-choice judgments from 28 observers. They estimated preference centers and tolerance ellipses [6]. Peng et al. (2023) used ten facial images, 49 color variants per image and 90 observers from three backgrounds to model preferred regions in CIELAB [7].

如同[記憶色](Memory-Color)一章所述，熟悉色彩的知識與偏好再現相關，但兩者不同。由於觀看者在日常生活中對膚色外觀有大量經驗，膚色對人像及臉部影像再現尤其重要。可以透過改變照片的再現色彩並測量觀察者選擇，研究色彩偏好，而不是先假定一種固定的理想色彩。

Chen 等人（2013）在 sRGB 顯示器上研究偏好膚色的色度及明度分量 [5]，其研究對象與影像選擇界定了結果的適用範圍。Cao 等人（2022）使用經校準的行動裝置顯示器，讓 28 位觀察者進行強迫選擇，研究四種膚色在五種照明下的表現，估計偏好中心與容忍橢圓 [6]。Peng 等人（2023）使用十張臉部影像，每張產生 49 種色彩變體，由三種背景共 90 位觀察者評估，建立 CIELAB 偏好範圍模型 [7]。

| Research question / 研究問題 | Implication for design / 設計意義 |
| --- | --- |
| Chromatic and lightness preference / 色度與明度偏好 | Separate chroma adjustment from unwanted brightness changes / 區分色度調整與非預期明暗變化 |
| Illumination and appearance / 照明與外觀 | Consider the existing scene color rather than assume daylight / 考量既有場景色彩，而非假設日光照明 |
| Preference centers and regions / 偏好中心與範圍 | Do not treat one RGB value as the target for all skin / 不把單一 RGB 值當作所有膚色的目標 |

A preference region can be illustrated mathematically by an ellipsoid in a perceptual color space. For a color vector $x=(L^*,a^*,b^*)$, a center $\mu$ and a positive-definite shape matrix $A$, a generic region is:

在感知色彩空間中，偏好範圍可用橢球作為數學示意。令色彩向量為 $x=(L^*,a^*,b^*)$、中心為 $\mu$、正定形狀矩陣為 $A$，一般範圍可表示為：

$$
(x-\mu)^T A(x-\mu)\le 1
$$

This is a conceptual description of a preference region, not the fitted parameters of any cited study and not the algorithm used by Edition. Edition uses encoded RGB and a direction-based heuristic, not a CIELAB preference model. Its constants have not been fitted to the experimental observer data.

這是偏好範圍的概念表示，並非任何引述研究所擬合的參數，也不是 Edition 使用的演算法。Edition 使用經編碼的 RGB 及色彩方向啟發式，而非 CIELAB 偏好模型；其常數並未使用實驗觀察者資料擬合。

## 17.3 Independent control, shared implementation / 獨立控制、共用實作

Skin Tone and Memory Color share the `Enhance` function in `PerceptualColorShader.h`. Skin Tone has its own strength control (0–100%), while Memory Color controls the sky and foliage families. A zero Skin Tone setting removes the skin-family contribution; it does not necessarily prevent a skin-colored pixel from being affected by another enabled color operation. The common enhancement switch bypasses all four Video Enhancement controls without discarding their saved strengths.

The skin route is proactive enhancement, rather than the earlier experimental skin-hue guard. It changes chroma gently in a compatible source color family. It does not recognize a face, segment a person, classify ethnicity, or impose a fixed lightness target. Skin and similarly colored objects may both receive a weight, and actual skin outside the selected range may receive none.

Skin Tone 與 Memory Color 共用 `PerceptualColorShader.h` 的 `Enhance` 函式。膚色具有獨立的 0–100% 強度控制，而記憶色控制天空及植被色系。膚色強度為零時會移除膚色色系的貢獻，但不代表膚色像素必然不受其他啟用的色彩操作影響。共用的影片強化開關可略過四項控制，同時保留各自儲存的強度。

膚色路徑是主動強化，而非早期實驗中的膚色色相保護機制。它在相容的來源色系內輕度改變色度，不會辨識臉部、分割人物、分類族群或設定固定的明度目標。膚色及相近色彩的物品都可能取得權重，而範圍外的實際膚色可能不受此功能影響。

```mermaid
flowchart TD
    A[Original RGB] --> B[Skin-family weight]
    A --> C[Sky and foliage weights]
    D[Skin Tone control] --> B
    E[Memory Color control] --> C
    A --> F[Calibrated grade and adaptive tone]
    B --> G[Joint selection and grade agreement]
    C --> G
    F --> G
    H[Optional depth weight] --> G
    G --> I[Chroma adjustment and gamut fit]
```

## 17.4 A soft skin-color family / 柔性膚色色系

This section specifies the skin-specific part of the shared equations in [Memory Color, section 16.4](Memory-Color). For source RGB $s$, define $Y(s)$ as Rec.709 code luma, $c(s)=s-Y(s)\mathbf{1}$, $m=\|c(s)\|_2$ and $u=c(s)/m$ for a nonzero residual. The values are in the encoded full-range SDR RGB domain, not physical luminance or a perceptually uniform chroma space.

本節說明[記憶色第 16.4 節](Memory-Color)共用公式中的膚色專屬部分。令來源 RGB 為 $s$、$Y(s)$ 為 Rec.709 訊號域類亮度、$c(s)=s-Y(s)\mathbf{1}$、$m=\|c(s)\|_2$，非零殘差的方向為 $u=c(s)/m$。數值位於經編碼的全範圍 SDR RGB 域，而非物理輝度或感知均勻色度空間。

$$
a_s=\operatorname{clamp}(\text{Skin strength}/100,0,1),\quad k_s=(0.8153,-0.1871,-0.5479)
$$

$$
p_s=a_s S(0.87,0.985,u\cdot k_s)
$$

Here $S(l,h,x)$ is the cubic smoothstep defined in section 16.4. The directional response is zero at or below 0.87 and reaches the selected strength at or above 0.985. A gradual response avoids a hard hue classification boundary. The axis expresses a color-family direction, not a target RGB triplet or a biological skin model.

其中 $S(l,h,x)$ 是第 16.4 節定義的三次 smoothstep 函式。方向響應在 0.87 以下（含）為零，在 0.985 以上（含）達到所選強度。漸進響應避免生硬的色相分類邊界。此向量表示色系方向，而非目標 RGB 三元組或生物學膚色模型。

| Source test / 來源條件 | Current response / 目前響應 |
| --- | --- |
| Code luma ≤ 0.10 or ≥ 0.96 / 類亮度極端 | Bypass shared enhancement / 略過共用強化 |
| Residual magnitude ≤ 0.06 or ≥ 0.48 / 殘差大小極端 | Bypass shared enhancement / 略過共用強化 |
| Midtone envelope / 中間調包絡 | Smooth rise over 0.11–0.27; fall over 0.83–0.96 / 柔性上升與下降 |
| Moderate-color envelope / 適中色彩包絡 | Smooth rise over 0.055–0.13; fall over 0.34–0.48 / 柔性上升與下降 |
| Source-grade direction agreement / 來源與調色方向一致性 | Smooth response over 0.45–0.87 / 柔性響應 |

The envelope suppresses nearly neutral, extreme and highly saturated colors. Grade agreement can reduce enhancement if an earlier grade has substantially changed the color direction. These are inexpensive risk controls, not reliable semantic distinctions between skin and other objects.

包絡會抑制接近中性、極端明暗及高色度色彩的調整。如果前段調色已大幅改變色彩方向，一致性權重可以降低強化。這些是低成本風險控制，而非可靠區分膚色與其他物體的語意判斷。

![Soft weighting avoids a hard transition at ordinary hue-family boundaries; additional tests constrain the final selection.](./assets/skin-soft-envelopes.png)

*Soft weighting avoids a hard transition at ordinary hue-family boundaries; additional tests constrain the final selection.*

*柔性加權避免一般色系邊界的突變；其他條件再約束最終選擇。*

## 17.5 Chroma enhancement without a fixed complexion / 不設定固定膚色的色度強化

With both controls active, the shader adds skin, foliage and sky weights before applying the envelope, grade agreement and optional depth factor. Let $p_f,p_b$ be the two Memory Color weights, $E$ the shared envelope, $T$ the grade agreement and $d$ the depth factor. The resulting enhancement weight is:

兩項控制同時啟用時，Shader 先合計膚色、植被與天空權重，再套用包絡、調色一致性及選用深度倍率。令 $p_f,p_b$ 為兩項記憶色權重、$E$ 為共用包絡、$T$ 為調色一致性、$d$ 為深度倍率，得到強化權重：

$$
w=\operatorname{clamp}((p_s+p_f+p_b)ETd,0,1)
$$

The preferred direction is the weighted combination $p_s k_s+p_f k_f+p_b k_b$, projected onto the zero-code-luma plane and normalized with the same squared-length floor as in section 16.5. The shader interpolates the incoming grade's chroma residual toward this direction and increases its magnitude using the shared coefficients $\beta=0.045w$ and $g=1+0.15w$. The former is a vector interpolation weight, not an angle in degrees; the latter is a pre-gamut-fit gain, not a guaranteed perceptual saturation increase.

The common gamut fit in section 16.6 scales the zero-luma residual to fit the RGB cube while retaining the incoming grade's code luma, up to floating-point rounding and final clipping. Skin Tone therefore does not deliberately brighten, whiten or equalize different complexions. It also does not undo earlier changes to brightness made by other enabled processing stages. This design leaves the existing source and grade as the basis of the adjustment.

偏好方向由加權組合 $p_s k_s+p_f k_f+p_b k_b$ 構成，再投影到零類亮度平面，並使用第 16.5 節相同的平方長度下限正規化。Shader 將進入此階段的色度殘差朝該方向插值，並使用共用係數 $\beta=0.045w$ 及 $g=1+0.15w$ 增加其大小。前者為向量插值權重而非角度；後者是色域限制前的增益，而非保證的感知飽和度增加量。

第 16.6 節的共用色域限制會縮放零類亮度殘差使其符合 RGB 立方體，並保留進入此階段的調色類亮度，浮點捨入及最終截斷除外。因此 Skin Tone 不會刻意提亮、美白或統一不同的膚色，也不會撤銷其他已啟用處理階段先前造成的明暗變化。此設計以既有來源及調色結果為調整基礎。

## 17.6 Depth, scheduling and cost / 深度、排程及成本

The optional depth factor is shared with Memory Color (section 16.7). It can modulate the selection weight by up to ±12% at full depth confidence, before the final weight clamp. This is an engineering heuristic rather than a measured distance-dependent skin preference. With the pinned host confidence of 0.50, the active modulation is at most ±6%; see [Depth-aware Enhancement](Depth-aware-Enhancement). A valid depth map is not required for Skin Tone.

In the supported SDR fused route, the original RGB determines the color family, calibrated SVDLUT and Adaptive Tone provide the incoming grade, and the shared perceptual function performs skin and memory-color enhancement. Far dimming may follow when enabled and valid. Skin Tone can also operate without SVDLUT through the standalone shader route. There is no separate skin-estimation neural network or independent full-resolution skin pass in the fused route; arithmetic and optional depth sampling still have a cost.

選用深度倍率與記憶色共用（第 16.7 節）。在完整深度信心值下，它可在最終權重截斷前將選擇權重調節最多 ±12%。這是工程啟發式，而非經測量的距離相關膚色偏好。固定基準的有效深度係數為 0.50，因此現行調節幅度最多 ±6%，詳見 [深度感知影像強化](Depth-aware-Enhancement)。膚色強化不需要有效深度圖才能運作。

在支援的 SDR 融合路徑上，原始 RGB 決定色系，經校正的 SVDLUT 與自適應影調提供進入此階段的調色結果，共用感知函式則執行膚色及記憶色強化。啟用且有效時，後續還可能執行遠景暗化。膚色也可透過獨立 Shader 路徑在沒有 SVDLUT 時運作。融合路徑沒有額外的膚色估計神經網路或獨立完整解析度膚色繪製流程，但算術運算及選用深度取樣仍有成本。

## 17.7 Evaluation and limitations / 驗證與限制

The research supports taking skin reproduction seriously, but does not establish the optimal RGB direction or gain for Edition. A useful controlled comparison would keep all other enhancement settings and viewing conditions fixed, then compare Skin Tone at zero and at several nonzero strengths. Preference and naturalness should be judged separately from source fidelity.

Test material should cover a broad range of actual skin colors, different exposure and illumination, colored stage lights, makeup, animation, shadows, moving faces, and similarly colored wood or fabric. Check for unintended tint, loss of chromatic variation, changes to code luma, gamut compression, temporal changes and GPU cost. A smooth heuristic is not a guarantee of temporal consistency when the input changes near a threshold. Neither a controlled observer preference study nor a measured universal improvement is claimed here.

研究支持認真處理膚色再現，但並未確立 Edition 最佳的 RGB 方向或增益。合適的受控制比較應維持其他強化設定及觀看條件不變，再比較膚色強度為零及多個非零值的結果。偏好與自然度應和來源忠實度分開評估。

測試素材應涵蓋多樣的實際膚色、不同曝光及照明、彩色舞台燈光、妝容、動畫、陰影、運動中的臉部及相近色彩的木材或布料。檢查非預期染色、色度變化損失、類亮度變化、色域壓縮、時序變化及 GPU 成本。輸入在門檻附近改變時，柔性啟發式並不保證時序一致性。本章不宣稱已完成受控制的觀察者偏好實驗或測得普遍的改善。

## Source code / 原始碼

- [PerceptualColorShader.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/PerceptualColorShader.h) — Skin-family selection, shared chroma enhancement and composition / 膚色色系選擇、共用色度強化及合成。
- [DX11AdaptiveTone.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11AdaptiveTone.cpp) — Supported SDR composition / 支援的 SDR 合成。
- [Edition README](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/.github/README.md) — Independent controls / 獨立控制。

## References / 參考資料

1. Samsung. [What is Flesh Tone option in Samsung TV?](https://www.samsung.com/in/support/tv-audio-video/what-is-flesh-tone-option-in-samsung-tv/) — Separate flesh-color adjustment / 獨立膚色調整。
2. LG. [webOS TV – Adjusting Picture Quality](https://www.lg.com/ca_en/support/product-support/troubleshoot/help-library/cs-CT20098005-1436490923929/) — Preferred Colour controls / 偏好色彩控制。
3. Panasonic (2022). [Panasonic Introduces LZ2000 OLED TV for 2022](https://na.panasonic.com/news/panasonic-introduces-lz2000-oled-tv-for-2022) — Familiar colors and natural picture objectives / 熟悉色彩與自然影像目標。
4. Sony. [Our definitive guide to the perfect TV picture settings](https://www.sony.co.uk/electronics/support/televisions-projectors-lcd-tvs-android-/k-55xr5/articles/00126919) — Natural-looking skin as a picture adjustment criterion / 自然膚色作為畫質調整依據。
5. Chen, S.-H., Chen, H.-S., Ohta, N., Luo, M. R. (2013). [The Effect of Chromatic and Lightness Components for Preferred Skin Color Reproduction on a Display](https://doi.org/10.2352/J.ImagingSci.Technol.2013.57.3.030501). Journal of Imaging Science and Technology, 57(3). — Chromatic and lightness preference / 色度與明度偏好。
6. Cao, M., et al. (2022). [Preferred skin tones on mobile displays under illuminants having different correlated colour temperatures](https://doi.org/10.1016/j.visres.2022.108060). Vision Research. — Illumination and tolerance regions / 照明與容忍範圍。
7. Peng, R., Luo, M. R., Zhu, Y., Liu, X., Pointer, M. (2023). [Preferred skin reproduction of different skin groups](https://doi.org/10.1016/j.visres.2023.108210). Vision Research, 207, 108210. — Preferred regions for different images and observers / 不同影像及觀察者的偏好範圍。

Previous / 上一章: [16. Memory Color](Memory-Color)

Next / 下一章: [18. Adaptive Tone](Adaptive-Tone)

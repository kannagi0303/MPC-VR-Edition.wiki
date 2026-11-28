# 12. Color Science

色彩科學基礎

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

Color enhancement aims at preferred viewing appearance, alongside the renderer’s existing color reproduction. Research on perception motivates each adjustment; practical implementation turns it into independent, controllable and affordable operations.

色彩強化在渲染器既有色彩再現之外，著重偏好的觀看外觀。視覺感知研究提供各項調整的方向，工程實作則將其轉化為獨立、可控制且成本合理的運算。

## 12.1 From accurate reproduction to preferred reproduction / 從準確再現到偏好再現

Color reproduction does not always have the same objective. Colorimetric reproduction aims to reproduce specified colors accurately within the capabilities of a display. Preferred color reproduction instead considers how observers prefer an image to appear. An image may be preferred even when its colors differ from the reference. These are different evaluation objectives, not different definitions of physical accuracy. Psychophysical studies of preferred color reproduction explicitly distinguish the two [2].

I think of this part of Edition in much the same way as picture processing in a television such as Sony BRAVIA XR, or sound tuning in headphones from different manufacturers. The purpose is not necessarily to reproduce the input without alteration, but to make the experience more pleasing. I want each adjustment to have a reason and a reference in visual perception research, rather than simply changing colors until they look more vivid.

色彩再現並不總是具有相同的目標。色度再現著重於在顯示器能力範圍內準確重現指定的色彩；偏好色彩再現則考慮觀察者希望影像呈現的樣子。即使影像色彩與參考影像有所差異，也可能更受觀看者喜愛。兩者是不同的評估目標，並非對物理準確度有不同的定義。偏好色彩再現的心理物理研究亦明確區分了兩者 [2]。

我對 Edition 這部分的想法，類似 Sony BRAVIA XR 等電視產品的畫質處理，或者不同品牌耳機的調音。目的不一定是毫無改變地重現輸入，而是讓觀看體驗更加討喜。我希望每項調整都有理由與視覺感知研究作為參考，而非只是調整色彩，直到畫面看起來更鮮豔。

Sony describes its XR picture processing as using human perception and scene analysis to improve picture appearance [1]. The example illustrates a shared design objective: preference-oriented processing can coexist with reference-oriented reproduction. Edition has its own implementation.

Headphone research provides a useful analogy: controlled listening tests have measured preferences for different frequency responses, and later studies have identified groups of listeners with different preferred profiles [3, 4]. Preference can be investigated systematically without assuming that all listeners want the same sound. The analogy concerns the design objective, not a shared mechanism between hearing and vision.

Sony 將 XR 畫質處理描述為利用人類感知及場景分析來改善影像表現 [1]。此實例說明共通的設計目標：偏好導向處理可以與參考再現並存。Edition 採用自身的實作。

耳機研究則提供了另一個有用的類比：受控制的聆聽實驗曾測量不同頻率響應的偏好，後續研究也辨識出具有不同調音偏好的聆聽者群體 [3, 4]。偏好可以用有系統的方法研究，而不必假定所有人都希望聽到相同的聲音。這個類比著重於設計目標，而不是認為聽覺和視覺具有相同機制。

```mermaid
flowchart TD
    A[Decoded source] --> B[Color-managed reproduction]
    B --> C[Reference-oriented output]
    B --> D[Optional perceptual enhancement]
    D --> E[Preference-oriented output]
```

## 12.2 Color science and visual perception / 色彩科學與視覺感知

A video signal describes encoded color values, not a complete description of the observer's visual experience. Color appearance depends on the display, adaptation, surrounding colors and viewing conditions. Color management and appearance modeling account for these differences in order to reproduce an intended appearance [5]. Preferred reproduction introduces a further objective: an appearance that observers find pleasing.

The distinction matters in engineering. A renderer should interpret source color information correctly before applying optional enhancements. An incorrect matrix, range conversion or transfer function is an error, not a preferred look. Conversely, a deliberate, adjustable grade can be a valid preference-oriented operation even when it is not colorimetrically identical to the source.

影片訊號描述的是經編碼的色彩值，並非觀察者完整的視覺體驗。色彩外觀受到顯示器、視覺適應、周圍色彩與觀看條件的影響。色彩管理與色彩外觀模型考慮這些差異，以重現預期的外觀 [5]。偏好再現則加入另一項目標：讓觀察者覺得討喜的外觀。

這項區分在工程上很重要。渲染器應先正確解讀片源色彩資訊，再施加選用的強化處理。錯誤的轉換矩陣、訊號範圍或轉移函數是程式錯誤，並非偏好的外觀。反過來說，有意識且可調整的調色即使不與片源色度完全相同，也可以是一項合理的偏好導向處理。

For the supported SDR composition path, Edition works with full-range Rec.709 RGB and a gamma-2.2 output convention. The luma-like quantity used by the shader for color selection is a weighted sum of signal-domain components, rather than a direct measurement of emitted light:

在支援的 SDR 合成路徑中，Edition 使用全範圍 Rec.709 RGB 與 gamma 2.2 輸出慣例。Shader 用來選擇色彩的類亮度量，是訊號域分量的加權和，而不是直接測量顯示器發出的光：

$$
Y'=0.2126R'+0.7152G'+0.0722B'
$$

The prime marks encoded components. Physical luminance, perceived lightness and this signal-domain luma proxy are not interchangeable. A color preference study may use a perceptual color space, while the implementation uses inexpensive shader calculations. Edition does not claim to implement a complete CIE color appearance model.

撇號表示經編碼的分量。物理輝度、感知明度與此訊號域類亮度量不能互換。色彩偏好研究可以使用感知色彩空間，實作則可以採用成本較低的 Shader 計算。Edition 並不宣稱實作完整的 CIE 色彩外觀模型。

## 12.3 Evidence for each adjustment / 各項調整的研究依據

The enhancement system combines different types of evidence. Some techniques come from image enhancement research; others are engineering translations of psychophysical observations. A study that establishes a perceptual effect does not, by itself, establish the best algorithm or strength for video. The following map separates these roles.

強化系統結合不同種類的研究依據。有些技術來自影像強化研究，另一些則是將心理物理觀察轉化成工程方法。證實某種感知現象的研究，本身不代表已找出適合影片的最佳演算法或強度。以下對照區分這些角色。

| Adjustment / 調整 | Research basis / 研究依據 | Edition implementation / Edition 實作 |
| --- | --- | --- |
| Color Enhancement / 色彩強化 | Image-adaptive spatial-aware LUTs; SVDLUT [6] / 影像自適應的空間感知查找表 | Calibrated SVDLUT grade / 經校正的 SVDLUT 調色 |
| Memory Color / 記憶色 | Preferred reproduction, object familiarity and image context [2, 7, 8] / 偏好再現、物體熟悉度與影像脈絡 | Selective sky and foliage color adjustment / 選擇性調整天空與植被色系 |
| Skin Tone / 膚色 | Skin-color preference and observer tolerance [8, 9] / 膚色偏好與觀察者容忍範圍 | Independent soft color-family weighting / 獨立的柔性色系權重 |
| Adaptive Tone / 自適應影調 | Perceived contrast in complex images [10, 11] / 複雜影像中的對比感知 | Shot-dependent histogram-based curve / 依鏡頭統計建立影調曲線 |
| Depth-aware enhancement / 深度感知強化 | Luminance, color and figure-ground relationships in depth perception [12, 13] / 深度知覺中的亮度、色彩及圖地關係 | Optional depth weighting and far dimming / 選用深度權重與遠景微暗化 |

SVDLUT is a published computational method actually used by Edition. The preference and depth-perception papers are scientific context for understanding the other adjustments, not claims that their experimental models were directly implemented. Numerical parameters in Edition remain engineering choices until separately validated.

SVDLUT 是 Edition 實際採用的已發表運算方法。偏好與深度知覺的論文則是理解其他調整的科學背景，並不表示直接實作了這些論文的實驗模型。Edition 內的數值參數在經過獨立驗證之前，仍屬工程選擇。

## 12.4 Color grading, memory colors and skin / 調色、記憶色與膚色

A global saturation or contrast control applies broadly, regardless of which colors or objects are affected. Image-adaptive grading can use the input image to choose a more suitable transformation. SVDLUT [6] provides a lightweight learned spatial-aware lookup-table approach. Edition applies its grade with additional calibration intended for video, where abrupt changes between consecutive frames are undesirable. Chapters on LUTs, SVDLUT and temporal color calibration explain the implementation separately.

全域飽和度或對比控制會廣泛套用於影像，而不考慮受到影響的是哪種色彩或物體。影像自適應調色則可以依輸入影像選擇較合適的轉換。SVDLUT [6] 提供輕量化的學習式空間感知查找表方法。Edition 在套用其調色時增加針對影片的校正，避免相鄰畫格之間出現不必要的突變。後續 LUT、SVDLUT 與時序色彩校正章節會分別介紹實作。

Memory colors describe familiar object colors associated with prior experience. Studies of sky, grass and skin have found that image context, perceived naturalness and colorfulness influence preferred reproduction [2, 7, 8]. This provides a reason to adjust selected color families rather than increase saturation everywhere. Memory color is not a universal fixed RGB value: illumination, context and individual preference still matter.

Skin colors are particularly important in familiar visual content. Psychophysical experiments have investigated ranges of preferred skin color and differences between observers [9]. Edition therefore provides a separate Skin Tone adjustment, rather than treating skin as merely another part of global saturation. It uses color-family weighting, not face recognition or semantic segmentation. Colors belonging to a non-skin object can still receive a similar adjustment.

記憶色是指與過往經驗相關的熟悉物體色彩。針對天空、草地與膚色的研究發現，影像脈絡、感知自然度與色彩豐富度都會影響偏好再現 [2, 7, 8]。這提供了選擇性調整色系，而非全面提高飽和度的理由。記憶色並非普遍固定的 RGB 數值：光照、情境與個人偏好仍然重要。

膚色在熟悉的視覺內容中尤其重要。心理物理實驗曾研究偏好膚色的範圍，以及觀察者之間的差異 [9]。因此 Edition 提供獨立的 Skin Tone 調整，而不將膚色視為全域飽和度的一部分。實作使用色系權重，而非人臉辨識或語意分割；非皮膚物體若具有相似色彩，也可能受到相似調整。

## 12.5 Tone and perceived spatial depth / 影調與空間深度感知

Contrast perception in a complex image depends on spatial structure; a single global contrast value does not describe every region's appearance [10, 11]. This is a reason to consider image content rather than apply the same fixed contrast setting to every shot. Edition's Adaptive Tone uses luminance statistics to propose a conservative shot-dependent curve. It is a practical approximation, not a direct implementation of a spatial-frequency vision model or a guarantee of improved contrast perception.

複雜影像中的對比感知與空間結構有關；單一全域對比數值無法描述所有區域的外觀 [10, 11]。這提供了考慮影像內容，而不是對每個鏡頭套用相同固定對比設定的理由。Edition 的 Adaptive Tone 利用亮度統計提出保守的鏡頭相關曲線。它是實用的近似方法，而非直接實作空間頻率視覺模型，也不保證一定改善對比感知。

Depth adds another source of information. Psychophysical studies show that luminance, saturation and surrounding contrast can affect perceived depth and figure-ground organization [12, 13]. This supports investigating spatially selective enhancement. It does not establish a universal rule that more distant objects should be darker. In real scenes, haze, lighting and background composition can produce very different relationships.

Edition can use estimated depth as an auxiliary weight for selected colors and for subtle far dimming. In the documented release, the latter is tied to Color Enhancement and is limited to up to 7.5% linear-light attenuation at full strength with valid depth, with additional highlight protection. It is an optional visual treatment, not an attempt to reconstruct physical lighting or true scene distance. The detailed mask, weighting and temporal behavior belong to Depth-aware Enhancement.

深度提供另一種資訊來源。心理物理研究顯示，輝度、飽和度與周圍對比能影響深度知覺及圖地組織 [12, 13]。這支持研究空間選擇性強化，但不代表存在「越遠的物體就應越暗」的普遍法則。在真實場景中，霧霾、光照及背景構成可能形成不同的關係。

Edition 可以利用估計深度作為選擇性色彩與遠景微暗化的輔助權重。在本文記錄的版本中，後者隨 Color Enhancement 使用，在有效深度及全強度下最多衰減 7.5% 線性光，並有額外的高光保護。這是選用的視覺處理，而非試圖重建物理光照或真實場景距離。詳細遮罩、權重及時序行為會在深度感知影像強化章節說明。

## 12.6 Composition and viewer control / 合成與觀看者控制

These operations should not be understood as five unrelated global filters. The supported SDR composition evaluates a calibrated grade and adaptive tone, then uses original color information to guide selective enhancement. A valid depth map can modulate the color-family weight, and far dimming is applied after the color enhancement stage. The actual routing also depends on playback eligibility, enabled features and resource readiness.

這些處理不應被理解為五個互不相關的全域濾鏡。支援的 SDR 合成路徑會計算經校正的調色及自適應影調，再利用原始色彩資訊引導選擇性強化。有效的深度圖可以調節色系權重，遠景微暗化則在色彩強化階段之後施加。實際路徑仍取決於播放條件、已啟用的功能及資源是否就緒。

```mermaid
flowchart TD
    A[Original SDR image] --> B[Calibrated SVDLUT grade]
    B --> C[Adaptive tone]
    C --> D[Memory color and skin tone]
    A -. Original color families .-> D
    E[Optional depth] -. Weight .-> D
    D --> F[Optional far dimming]
    E -. Far mask .-> F
    F --> G[Processed picture]
```

The release provides four independently adjustable enhancement controls (0–100%), with a master enable switch. Far dimming is not an additional independent control in this baseline. A value of zero bypasses the corresponding adjustment; disabling enhancement retains the selected strengths. These controls apply only to supported SDR paths. The upstream renderer's ordinary processing remains available. Turning off enhancement does not imply that all other renderer operations become an identity transform.

該版本提供四個可獨立調整的強化控制（0–100%），以及總啟用開關。在此基準版本中，遠景微暗化並非額外的獨立控制。數值為零時略過相應的調整；關閉強化則保留各項設定強度。這些控制僅適用於支援的 SDR 路徑，原版渲染器的正常處理仍然可用。停用強化不代表其他所有渲染器操作都成為恆等轉換。

## 12.7 Evaluation: a pleasing image with accountable changes / 驗證：有依據的討喜影像

A preference-oriented system needs a different evaluation from a reference-oriented reproduction system. Reference measurements remain useful for checking correct signal interpretation, clipping, gamut handling and unintended color changes. But a small color difference from a reference does not establish preference, and a larger one does not necessarily establish failure. Controlled preference experiments are needed to make claims about populations of viewers.

以偏好為導向的系統，需要與參考再現不同的評估方式。參考量測仍適合檢查訊號解讀、截斷、色域處理及非預期的色彩變化。但是，與參考影像的色差很小並不代表更受喜愛，色差較大也不一定代表失敗。若要宣稱某種調整受到廣泛觀看者偏好，仍需要受控制的偏好實驗。

For Edition, a useful evaluation plan is to separate the questions below. These are proposed tests, not completed results.

對 Edition 而言，一個可行的驗證計畫是區分下列問題。這些是建議的測試，並非已完成的結果。

| Evaluation / 驗證 | What to examine / 檢查內容 |
| --- | --- |
| Signal correctness / 訊號正確性 | Neutral ramps, range, gamut and clipping / 中性漸層、範圍、色域與截斷 |
| Perceptual preference / 感知偏好 | Randomized comparison of enabled and disabled images; distinguish naturalness from preference / 隨機比較啟用及停用的影像，區分自然度與偏好 |
| Temporal quality / 時序品質 | Flicker, pumping, banding, shot transitions and subtitles / 閃爍、亮度波動、色帶、切鏡及字幕 |
| Practical cost / 實際成本 | GPU time, playback continuity and interaction latency / GPU 時間、播放連續性與操作延遲 |

A scientific reference can explain why an effect is worth investigating. The implementation must still show how that effect is produced, and validation must determine whether the result is useful in a real playback system. Preference is the objective here; evidence and repeatable evaluation are the means of keeping the adjustments accountable.

科學參考可以解釋某項效果為什麼值得研究。實作仍需說明如何產生該效果，驗證則必須判斷結果在真實播放系統中是否有用。偏好是此處的目標；研究依據及可重複的驗證，則讓每項調整有所依循。

## Source code / 原始碼

- [Edition README](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/.github/README.md) — Controls, SDR restrictions and far dimming strength / 控制項、SDR 限制與遠景微暗化強度。
- [PerceptualColorShader.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/PerceptualColorShader.h) — Color-family weights, composition and depth modulation / 色系權重、合成及深度調節。
- [AdaptiveToneCurve.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/AdaptiveToneCurve.h) — Histogram-based tone proposal / 依直方圖提出影調曲線。
- [DX11AdaptiveTone.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11AdaptiveTone.cpp) — Eligibility and source composition / 適用條件及來源合成。

## References / 參考資料

1. [Sony — BRAVIA XR](https://electronics.sony.com/bravia-xr?rid=1) — Manufacturer description of perception-oriented picture processing / 廠商對感知導向畫質處理的說明。
2. [Memory Color Based Preferred Color Reproduction with Psychophysical Evaluation (2008)](https://library.imaging.org/cic/articles/16/1/art00058) — Preferred versus colorimetric reproduction / 偏好與色度再現。
3. [Olive, Welti and McMullin — Listener Preferences for Different Headphone Target Response Curves (2013)](https://aes.org/publications/elibrary/elibrary-page/?id=16768) — Controlled headphone preference tests / 受控制的耳機偏好實驗。
4. [Olive, Welti and Khonsaripour — Segmentation of Listeners Based on Their Preferred Headphone Sound Quality Profiles (2019)](https://aes.org/publications/elibrary/elibrary-page/?id=20289) — Variation in preference / 偏好差異。
5. [International Color Consortium — Profile](https://www.color.org/profile/) — Color appearance, viewing conditions and rendering intents / 色彩外觀、觀看條件及渲染意圖。
6. [Lightweight and Fast Real-time Image Enhancement via Decomposition of the Spatial-aware Lookup Tables (2025)](https://arxiv.org/abs/2508.16121) — SVDLUT, the adopted computational method / 採用的運算方法。
7. [Colour memory for various sky, skin, and plant colours: Effect of the image context (2001)](https://doi.org/10.1002/col.1034) — Context dependence of memory colors / 記憶色與影像脈絡。
8. [Image naturalness model based on prototypical memory colors (sky, grass, and skin)](https://doi.org/10.1002/col.22781) — Naturalness and preference / 自然度與偏好。
9. [Colour and tolerance of preferred skin colours on digital photographic images](https://doi.org/10.1002/col.20696) — Skin-color preference and observer variation / 膚色偏好及觀察者差異。
10. [Peli — Contrast in complex images (1990)](https://doi.org/10.1364/JOSAA.7.002032) — Spatial structure and perceived contrast / 空間結構與對比感知。
11. [Haun and Peli — Perceived contrast in complex images (2013)](https://pubmed.ncbi.nlm.nih.gov/24190908/) — Contrast in natural images / 自然影像中的對比。
12. [Egusa — Effects of brightness, hue, and saturation on perceived depth between adjacent regions in the visual field (1983)](https://doi.org/10.1068/p120167) — Color and perceived depth / 色彩與深度知覺。
13. [Perceived Depth in Natural Images Reflects Encoding of Low-Level Luminance Statistics (2014)](https://pmc.ncbi.nlm.nih.gov/articles/PMC4145177/) — Luminance cues in natural-image depth perception / 自然影像深度知覺的輝度線索。

Previous / 上一章: [11. Native DirectML Integration](Native-DirectML-Integration)

Next / 下一章: [13. Lookup Tables](Lookup-Tables)

# 19. Depth-aware Enhancement

深度感知影像強化

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

Reuse estimated depth to modulate preferred colors and gently reduce distant-region exposure. A separate stabilized exposure mask protects reconstruction inputs; the viewing experiments determined the final restrained strength.

重用估計深度以調節偏好色並微幅降低遠處曝光。獨立的穩定化曝光遮罩保護重建輸入；觀感實驗則協助決定最終節制的強度。

## 19.1 From a flat image to spatial enhancement / 從平面影像到空間強化

The purpose of depth estimation is not limited to supplying DLSS inputs. A depth map provides an additional dimension of information that can be reused when choosing how to enhance a picture. The underlying design follows [Color Science](Color-Science): the goal is a more pleasing viewing experience, rather than a claim to reconstruct the true illumination of the recorded scene.

Edition currently uses depth in two separate ways for color processing: to modulate the strength of selected memory and skin colors, and to apply restrained attenuation to distant regions (Far Dimming). Both reuse the optional research depth producer described in [Depth Estimation](Depth-Estimation). They do not require another neural network or semantic segmentation. The scope of future enhancements depends on whether perceptual research can be translated into useful and affordable processing.

深度估計的目的不限於供應 DLSS 輸入。深度圖提供額外維度的資訊，可在決定如何強化影像時重複利用。設計延續 [色彩科學](Color-Science) 的理念：目標是更加討喜的觀看體驗，而非聲稱重建拍攝場景的真實照明。

目前 Edition 在色彩處理中有兩種獨立的深度應用：調節選定記憶色與膚色的強化權重，以及對遠處區域進行節制的亮度衰減（Far Dimming）。兩者共用 [深度估計](Depth-Estimation) 中的選用研究模型，不需要額外神經網路或語意分割。未來的強化方向取決於感知研究能否轉化為有用且成本合理的實作。

## 19.2 Perceptual evidence, not a universal depth rule / 感知依據，而非普遍深度定律

O'Shea, Blackburn and Ono (1994) demonstrated that contrast can act as a pictorial depth cue [1]. Research on luminance statistics in natural images (2014) found that human judgments of depth reflect statistical relationships between local luminance and depth [2]. Hibbard et al. (2023) studied the local association of darker points with greater distance, and how this information contributes to depth judgments [3]. Figure–ground research also shows that convexity and other contextual cues contribute to perceived relative depth [4]. These observations motivate testing spatially dependent enhancement.

There is no general rule that distant objects must be darker. A bright sky, haze, backlit objects and reflective surfaces may reverse a simple luminance relationship. Atmospheric perspective often reduces contrast and can make distant dark objects appear lighter because of scattered light [1,5]. A depth-dependent exposure change is therefore not a physical atmospheric scattering model, a dehazing algorithm or a reconstruction of scene lighting. Its effect depends on the existing composition. The literature provides a reason to investigate it, not evidence that Edition's attenuation or its final strength is optimal.

O'Shea、Blackburn 與 Ono（1994）證實對比可以成為圖像深度線索 [1]。2014 年的自然影像輝度統計研究發現，人類深度判斷反映局部輝度與深度的統計關係 [2]。Hibbard 等人（2023）研究局部較暗點與較遠距離之間的關聯，以及這些資訊如何參與深度判斷 [3]。圖地知覺研究亦說明凸性及其他脈絡線索對相對深度感知的影響 [4]。這些觀察提供試驗空間感知強化的理由。

不存在遠處物體必然較暗的普遍規則。明亮天空、霧霾、逆光物體與反射表面可能反轉簡單的輝度關係。空氣透視通常降低對比，且散射光可能使遠處較暗的物體看起來更亮 [1,5]。因此，依深度調整曝光不是物理大氣散射模型、去霧演算法或場景照明重建；效果取決於既有構圖。文獻提供值得研究的理由，而不是證明 Edition 的暗化方法或最終強度為最佳。

## 19.3 Experimental development / 實驗演進

The initial D1 proposal was a small distant-region attenuation. The November 26 research task requested a separate 0–50% exploratory control to make the effect visible enough to judge and to correct the mismatch between the old depth thresholds and the new Depth Pro 2 range. The earlier threshold `Smooth(.50,.68,d)` reached only about 0.259 at the actual far endpoint `.56`, before other strength limits. The task specified a linear-light interpretation; the first VE01 implementation instead used a code-value attenuation, an important distinction later corrected.

The November 27 FIX04 iteration introduced a separate stabilized exposure field, a gamma-2.2 linear-light gain, spatial feathering, bounded temporal calibration and highlight protection. Its exploratory range was 0–95%, not a recommended everyday strength. The development handoff records that the author found 5–10% useful in viewing and agreed to integrate the effect into Color Enhancement. FIX05 removed the independent experimental control and mapped the existing 0–100% Color Enhancement control to a maximum 0–7.5% linear-light reduction. The four enhancement controls were retained. This is a developer viewing observation, not a controlled observer study or evidence of a universal optimum.

初期 D1 提案是對遠處區域進行微幅暗化。11 月 26 日的研究任務要求獨立 0–50% 觀感實驗控制，使效果足夠明顯以供判斷，並修正舊深度門檻與 Depth Pro 2 新範圍不符的問題。原本 `Smooth(.50,.68,d)` 在實際最遠端 `.56` 僅達約 0.259，尚未計入其他強度限制。任務要求以線性光定義強度；初版 VE01 卻採用編碼訊號衰減，兩者的重要差異在後續修正。

11 月 27 日 FIX04 引入獨立穩定化曝光場、gamma 2.2 線性光增益、空間羽化、有界時序校正及亮部保護。其 0–95% 範圍供探索使用，不代表日常建議強度。開發交接紀錄顯示，作者認為 5–10% 具有實際觀看價值，同意合併至 Color Enhancement。FIX05 移除獨立實驗控制，將既有 Color Enhancement 的 0–100% 對應到最多 0–7.5% 的線性光衰減，保留四個強化控制項。這是開發者的觀看觀察，並非受控制的觀察者實驗或普遍最佳值的證明。

| Stage / 階段 | Purpose and outcome / 目的與結果 |
| --- | --- |
| D1 | Small depth-dependent attenuation / 遠景微暗化構想 |
| VE01 / FIX01–03 | Exploratory control, source routing and depth selection / 探索控制、來源路徑與深度選擇 |
| FIX04 | Separate stabilized field; linear-light gain; 0–95% experiment / 獨立穩定化場、線性光增益、0–95% 實驗 |
| FIX05 | Integrated 7.5% maximum; remove test slider / 整合 7.5% 上限、移除實驗拉桿 |

## 19.4 Shared depth, separate consumers / 共用深度、獨立使用端

The normalized depth texture uses `0.44` for near, `0.50` for neutral and `0.56` for far. These are relative scene values, not metres. The raw depth is kept intact for reconstruction and preview. Memory Color and Skin Tone sample the raw map in matching picture coordinates. Far Dimming produces its own calibrated mask, which is never fed back to NGX or shown as raw depth in the preview. This prevents the appearance-oriented smoothing from changing the reconstruction inputs.

The weight formula in the fused color shader uses a confidence coefficient q. For valid color depth the current host sets q to 0.50; otherwise q is zero. Its theoretical ±12% modulation at q=1 therefore becomes ±6% in this actual route. The coefficient is a fixed availability weight, not a calibrated probability of correct depth. The selected color-family weight is still saturated to [0,1], so this does not imply a 6% change in output RGB or luminance.

正規化深度材質使用 `0.44` 表示近、`0.50` 表示中性、`0.56` 表示遠。這是場景相對值，而非公尺。供影像重建與預覽的 RAW 深度保持不變。Memory Color 與 Skin Tone 在相符的畫面座標取樣 RAW 深度；Far Dimming 建立自身校正遮罩，不會回饋至 NGX，也不會在預覽中冒充 RAW 深度。這避免針對觀感的平滑改變重建輸入。

融合色彩 Shader 的權重公式包含信心係數 q。現行主程式將有效色彩深度的 q 設為 0.50，無效時為零。因此公式在 q=1 的理論 ±12% 調節，在實際此路徑為 ±6%。該係數是固定的可用性權重，不是經校準的深度正確機率。最終選定色系權重仍限制在 [0,1]，故不表示輸出 RGB 或輝度必定改變 6%。

$$
W_d=1+0.12q\,\operatorname{clamp}\left(\frac{d-0.50}{0.06},-1,1\right)
$$

```mermaid
flowchart TD
    A[Original RGB] --> D[Shared Depth Producer]
    D --> R[Normalized Raw Depth]
    R --> N[SR and MFG]
    R --> P[Depth Preview]
    R --> C[Memory and Skin Weight]
    R --> F[Far Dimming Field]
    A --> F
    A --> S[Calibrated Color and Tone]
    S --> E[Memory and Skin Enhancement]
    C --> E
    E --> O[Exposure Gain]
    F --> O
    O --> G[Original Color Output]
```

## 19.5 Spatial mask and affine alignment / 空間遮罩與仿射對齊

The dim-only field uses two RGBA16F textures at the model resolution. Each texel stores the dim mask, calibrated depth, original code luma and red-minus-blue chroma. A separate 1×1 alignment texture stores a bounded scale, bias and trust. The alignment pass uses 64 distributed samples on an 8×8 grid; each RGB feature is the mean of four bilinear samples around its position. Let S denote cubic smoothstep. The local similarity between current and historical features is based on luma difference and red-blue difference. Samples with disagreeing depth residuals vote less in the affine fit. This is static-region evidence, not tracked object correspondence.

微暗化專用場使用兩張模型解析度的 RGBA16F 材質，每個 texel 儲存暗化遮罩、校正深度、原始編碼類亮度及紅減藍色度。另有 1×1 對齊材質儲存有界尺度、偏移與信任權重。對齊 pass 使用 8×8 網格的 64 個分布式樣本；每組 RGB 特徵取該位置周圍四個雙線性取樣的平均。令 S 代表三次 smoothstep。當前與歷史特徵的局部相似度依類亮度差及紅藍差計算；深度殘差不一致的樣本在仿射擬合中權重較低。這是靜態區域證據，不是追蹤物體的對應關係。

$$
\begin{aligned}
S(a,b,x)&=t^2(3-2t),\quad t=\operatorname{clamp}((x-a)/(b-a),0,1)\\
s&=1-S(.012,.09,\max(|\Delta Y'|,.6|\Delta(R'-B')|))\\
a_i&=d_i-.5,\quad b_i=d_{i,\mathrm{hist}}-.5\\
w_i&=s_i[1-S(.018,.045,|a_i-b_i|)]
\end{aligned}
$$

For weighted means and covariance, the fit proposes scale α = cov(a,b)/var(a) and bias β = mean(b) − α mean(a), using the bounded scale when calculating bias. The scale is limited to 0.85–1.15 and bias to ±0.012. If total weight is below 18 or scene trust is zero, alignment is identity. The scene trust is S(22,43,sum of local similarities), and fit trust multiplies this by S(18,38,sum of sample weights). If weighted variance is below 0.000045, scale and bias stay at identity and zero. Otherwise scale is blended toward identity and bias toward zero by fit trust. These guards avoid forcing a flat depth map to acquire a global offset.

在加權平均與共變異數下，擬合提出尺度 α = cov(a,b)/var(a) 與偏移 β = mean(b) − α mean(a)，偏移以限幅後尺度計算。尺度限制於 0.85–1.15，偏移限制於 ±0.012。總權重低於 18 或場景信任值為零時使用恆等對齊。場景信任值是 S(22,43,局部相似度總和)，擬合信任值再乘 S(18,38,樣本權重總和)。加權變異數低於 0.000045 時維持恆等尺度與零偏移。其餘情況依擬合信任度將尺度混向恆等、偏移混向零。這些限制避免平坦深度圖被強行加入全域偏移。

$$
\begin{aligned}
\tilde d&=\operatorname{clamp}(.5+\alpha(d-.5)+\beta,.44,.56)\\
M_0(u)&=\frac{1}{16}\sum_{i,j=-1}^{1} g_i g_j S(.50,.56,\tilde d(u+4(i/W,j/H)))\\
g_{-1}&=g_1=1,\quad g_0=2
\end{aligned}
$$

Here α and β denote the final trust-adjusted coefficients, and W,H are the model texture dimensions. The 3×3 weighted filter evaluates nine depth samples with offsets of four model texels. The same kernel computes a softened depth for the history-release rule. The smoothstep and spatial filter feather boundaries rather than imposing a hard depth threshold. A uniform uncalibrated near or neutral region has zero mask; a nearby far region may contribute through the feather. The output is bilinearly expanded by the existing color shader. This is not semantic matting or an edge-preserving full-resolution depth refinement.

此處 α、β 指經信任度調節後的最終係數，W、H 為模型材質尺寸。3×3 加權濾波以四個模型 texel 為取樣偏移，共取九個深度樣本。相同核也計算供歷史釋放規則使用的柔化深度。Smoothstep 與空間濾波使邊界羽化，而非使用生硬深度門檻。均勻且未校正的近處或中性區域遮罩為零；鄰近遠景仍可能透過羽化產生影響。現有色彩 Shader 以雙線性方式展開輸出。這不是語意遮罩，也不是完整解析度的保邊深度精修。

## 19.6 Temporal mask, original identity and fallback / 時序遮罩、原幀身分與退化

The history is used only with matching depth generation, source dimensions, rotation, projection state and uploaded VR projection constants (if used), matching model dimensions, and same-scene evidence. Time must advance by no more than 150 ms; a repeated draw with the same exact PTS and compatible geometry reuses its completed field. When an exact current depth is available, the candidate mask is blended with the preceding accepted mask using temporal retention, scene trust, local RGB similarity and mask agreement.

歷史僅於深度 generation、來源尺寸、旋轉、投影狀態、已上傳 VR 投影常數（若使用）、模型尺寸及同場景證據均相符時使用。時間必須向前且不超過 150 ms；相同精確 PTS 與相容幾何的重繪沿用已完成的曝光場。有精確當前深度時，候選遮罩依時序保留、場景信任、局部 RGB 相似度與遮罩一致性混合上一張已接受遮罩。

$$
\begin{aligned}
\Delta &= |M_0-M_h|\\
k&=\exp(-\Delta t/450\,\mathrm{ms})\,q_{\rm scene}\,s\,[1-S(.15,.55,\Delta)]\\
M&=(1-k)M_0+kM_h
\end{aligned}
$$

At 24 FPS the temporal factor alone is approximately 0.912, before other weights. If the mask difference is below .007 and k exceeds .85, the history value is retained directly to avoid tiny static fluctuations. In softened depth at or below .50, the result is limited to the candidate plus at most .035 of its remaining headroom, weighted by S(.495,.50,softened depth). This releases old far mattes in newly near or neutral regions. The method is not optical-flow warping: similar-looking moving objects may evade its local similarity test.

`CDepth::ForFrame` prefers exact original PTS; the only accepted fallback is the immediately preceding original (or one source interval for delayed consumers), subject to scene and cache age checks. When a preceding map matches compatible history exactly, the previous mask is attenuated by local RGB similarity. Otherwise an eligible fallback may use spatial-only masking. Fallback never advances history or becomes a new exact depth result. Missing/ineligible depth or mask failure disables dimming and invalidates the original-producer history. An already selected source map cannot silently be replaced by a different map. No future depth map is substituted for the current picture.

24 FPS 時，單獨的時序因子約為 0.912，尚未乘其他權重。若遮罩差小於 .007 且 k 超過 .85，直接保留歷史值以減少細微靜態波動。柔化深度小於等於 .50 時，將結果限制在候選值加上最多剩餘空間的 .035，並依 S(.495,.50,柔化深度) 加權。這可釋放新近處或中性區域殘留的遠景遮罩。此方法不是光流重投影：色彩相似的移動物體可能逃過局部相似度檢查。

`CDepth::ForFrame` 優先選擇精確原幀 PTS；僅允許緊鄰上一原幀作為退化（延後使用端則為一個來源間隔），並受場景及快取年齡檢查限制。上一張深度精確符合相容歷史時，上一張遮罩依局部 RGB 相似度衰減；其他合格退化可能僅使用空間遮罩。退化不會推進歷史，也不會變成新的精確深度結果。缺少／不適用深度或遮罩失敗時停止暗化，原幀生產端歷史失效。已選定的來源深度不能默默換成另一張；也不以未來深度圖取代當前畫格。

```mermaid
flowchart TD
    A[Original PTS and geometry] --> B{Valid matching depth?}
    B -->|No| N[No dimming; invalidate producer history]
    B -->|Yes| C{Exact PTS?}
    C -->|Yes| D{Compatible history?}
    D -->|Yes| E[Bounded alignment and mask history]
    D -->|No| F[Spatial mask only]
    E --> G[Publish exact mask history]
    F --> G
    C -->|Preceding only| H[Spatial mask or compatible prior matte]
    H --> I[Do not advance history]
    G --> J[Apply bounded exposure]
    I --> J
```

## 19.7 Exposure gain and production composition / 曝光增益與正式合成

The host maps the effective Color Enhancement setting C (0–100) to an attenuation coefficient A. The master switch is already reflected in the effective setting. Only the original source composition path can request Far Dimming. The fused shader samples the final field, applies Adaptive Tone and memory/skin enhancement first, then performs the dimming as a uniform RGB gain in the full-range Rec.709 gamma-2.2 SDR route. A highlight protection factor based on code luma reduces the maximum reduction by up to 65% for bright pixels. The mask is not an independent control in the pinned release.

主程式將有效 Color Enhancement 設定 C（0–100）映射為衰減係數 A，總開關已反映在有效設定內。只有原幀來源合成路徑可要求 Far Dimming。融合 Shader 取樣最終曝光場，先進行 Adaptive Tone 與記憶色／膚色強化，再於 full-range Rec.709 gamma 2.2 SDR 路徑進行一致 RGB 增益暗化。依編碼類亮度計算的亮部保護，可將明亮像素的最大衰減降低最多 65%。固定版本中遮罩不是獨立控制項。

$$
\begin{aligned}
A&=.075\,C/100\\
Y'&=.2126R'+.7152G'+.0722B'\\
p&=1-.65S(.80,.98,Y')\\
\ell&=A\,M\,p\\
\mathbf{RGB}'_{out}&=\mathbf{RGB}'_{in}(1-\ell)^{1/2.2}
\end{aligned}
$$

The scalar gain makes the corresponding linear RGB multiplier 1−ℓ under the assumed power-law transfer, preserving relative channel ratios before quantization. Multiplying gamma-coded RGB directly by 1−ℓ would not produce the intended linear attenuation. This is not the exact piecewise sRGB transfer or HDR tone mapping. The following values describe full mask and no highlight protection, not measured scene outputs.

在假設的冪次傳遞曲線下，純量增益使對應線性 RGB 乘以 1−ℓ，量化前保留各色彩通道相對比例。直接將 gamma 編碼 RGB 乘以 1−ℓ 並非預期線性衰減。此處不是精確分段 sRGB 傳遞函數，也不是 HDR tone mapping。下表假設完整遮罩且無亮部保護，不是實際場景量測。

| Color Enhancement | Maximum linear-light loss / 最大線性光衰減 | Gamma-coded gain / 編碼訊號增益 |
| ---: | ---: | ---: |
| 0% | 0% | 1.0000 |
| 25% | 1.875% | 0.9914 |
| 50% | 3.75% | 0.9828 |
| 100% | 7.5% | 0.9652 |

At 100% strength, a full mask in the brightest range (Y′ ≥ .98) is reduced by highlight protection to 2.625% linear-light loss. The actual effect can be lower due to the mask and spatial/temporal weighting. For an uncalibrated uniform depth .53, the mask is .5, so at 100% and no highlight protection the loss is 3.75%.

The route requires usable research depth, compatible source geometry, valid SDR composition and the appropriate original timing. Unsupported picture mappings are not guessed. A matching producer scale can be accepted, but the dim-mask preparation requires a source covering the full texture. Existing color composition applies the effect before reconstruction where eligible; generated descendants must not acquire another independent mask or additional dimming. The field is independent of LUT readiness and can be used in a standalone perceptual fallback. No additional depth inference is requested for dimming, and missing depth leaves other valid color operations available.

100% 強度下，最亮區域（Y′ ≥ .98）的完整遮罩經亮部保護後為 2.625% 線性光衰減。實際效果可因遮罩及空間／時序權重而更低。未校正的均勻深度 .53，其遮罩為 .5，因此在 100% 且無亮部保護時衰減為 3.75%。

路徑要求研究深度可用、來源幾何相容、有效 SDR 合成及正確原幀時序。不猜測未支援的畫面映射。可接受相符的生產端縮放，但暗化遮罩準備要求來源覆蓋完整材質。在符合條件時現有色彩合成於影像重建之前套用；生成後代不可再取得另一個獨立遮罩或重複暗化。曝光場不依賴 LUT 是否就緒，可用於獨立感知退化路徑。微暗化不要求額外深度推論；缺乏深度時其他有效色彩處理仍可使用。

![At full Color Enhancement, the mask limits the effect to distant regions and reduces it for highlights.](./assets/far-dimming-curve.png)

*At full Color Enhancement, the mask limits the effect to distant regions and reduces it for highlights.*

*Color Enhancement 全強度時，遮罩將效果限制在遠景區域，並降低亮部暗化。*

## 19.8 Cost, evaluation and limits / 成本、驗證與限制

At 352×192, two RGBA16F mask textures occupy 1,081,344 bytes (about 1.03 MiB of texel payload), plus the 1×1 alignment texture and 32-byte constants. Actual allocation and driver overhead may be larger. The field adds a low-resolution mask pass and, when appropriate, a 1×1 alignment pass. The fused full-resolution shader adds a mask lookup and gain; it does not introduce a separate full-resolution dimming scratch, CPU readback or second inference. The remaining cost is the low-resolution mask work and the fused lookup.

The FIX04 handoff records 42,219 CPU scalar cases and 768 numerical alignment reference tests; FIX05 records 968 mapping cases. These historical checks address numerical bounds, mask continuity and control mapping, not GPU shader execution, Windows playback or the psychophysical benefit. The author's useful 5–10% observation is the reason for the chosen 7.5% cap, not a measured optimum. Evaluation should compare the same source, display and other control values using dimming enabled/disabled in a controlled test build, with moving foregrounds, static backgrounds, backlit scenes, fog, sky, bright highlights, cuts, seeks, VR framing and missing maps. Assess naturalness, perceived separation, halos, flicker, highlight loss, latency and actual GPU time. Reusing low-resolution depth is a cost choice; boundaries can be inaccurate and the conservative history can lag or suppress a desired effect. No claim of universal improvement or perfect depth is made.

352×192 時，兩張 RGBA16F 遮罩材質含 1,081,344 bytes 的 texel 資料（約 1.03 MiB），另有 1×1 對齊材質及 32-byte 常數。實際配置與驅動開銷可能更大。曝光場增加低解析度遮罩 pass，符合條件時另有 1×1 對齊 pass。融合全解析度 Shader 增加遮罩取樣及增益，不引入獨立全解析度暗化暫存、CPU 讀回或第二次推論。剩餘成本為低解析度遮罩運算與融合取樣。

FIX04 交接紀錄記載 42,219 組 CPU 純量測試與 768 組數值對齊參考測試；FIX05 記載 968 組映射測試。這些歷史檢查涵蓋數值界線、遮罩連續性與控制映射，而非 GPU Shader 執行、Windows 播放或心理物理效益。作者對 5–10% 有用的觀察是選擇 7.5% 上限的理由，而非量測的最佳值。適合的驗證應在受控測試版本中固定來源、顯示器及其他控制值，比較有／無暗化，涵蓋移動前景、靜態背景、逆光、霧霾、天空、亮部、剪接、seek、VR 取景與缺失深度。評估自然度、空間分離感、光暈、閃爍、亮部損失、延遲與實際 GPU 時間。重用低解析度深度是一項成本選擇；邊界可能不準確，保守歷史可能滯後或抑制預期效果。不宣稱普遍改善或完美深度。

## Source code / 原始碼

- [PerceptualColorShader.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/PerceptualColorShader.h) — Color modulation, alignment, mask and exposure / 色彩調節、對齊、遮罩與曝光。
- [DX11VideoProcessorSvdLut.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DX11VideoProcessorSvdLut.cpp) — Mask ownership, geometry, strength and composition / 遮罩所有權、幾何、強度與合成。
- [Depth.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Depth/Depth.cpp) · [Depth.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Depth/Depth.h) — Original depth selection and compatibility / 原幀深度選擇及相容性。
- [DX11ProjectionState.inc](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11ProjectionState.inc) — Separate dim-only resources / 獨立暗化資源。
- [EnhancementMasterAndLayout.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/build-support/edition/tests/EnhancementMasterAndLayout.cpp) — Four-control contract / 四控制項契約。
- [Edition README](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/.github/README.md) — Release feature and research conditions / 正式功能與研究使用條件。
- Development record: `handoff.md`, VE01, FIX03, FIX04 and FIX05 (2026-11-27); November 26 Depth-Far-Dimming research task. / 開發紀錄：上述交接條目及 11 月 26 日研究任務。

## References / 參考資料

1. O'Shea, R. P., Blackburn, S. G., Ono, H. (1994). [Contrast as a depth cue](https://pubmed.ncbi.nlm.nih.gov/7941367/). Vision Research. — Contrast and pictorial depth / 對比與圖像深度。
2. [Perceived Depth in Natural Images Reflects Encoding of Low-Level Luminance Statistics (2014)](https://pmc.ncbi.nlm.nih.gov/articles/PMC4145177/). Journal of Neuroscience, 34(35), 11761–11768. — Natural-image depth statistics / 自然影像深度統計。
3. Hibbard, P., Goutcher, R., Hornsey, R., Hunter, D., Scarfe, P. (2023). [Luminance contrast provides metric depth information](https://pmc.ncbi.nlm.nih.gov/articles/PMC9929495/). Royal Society Open Science. — Local luminance and distance / 局部輝度與距離。
4. [Natural-Scene Statistics Predict How the Figure-Ground Cue of Convexity Affects Human Depth Perception](https://pmc.ncbi.nlm.nih.gov/articles/PMC3062505/). — Figure–ground and relative depth / 圖地與相對深度。
5. [Zen Mountains: An Illusion of Perceptual Transparency](https://pmc.ncbi.nlm.nih.gov/articles/PMC4950024/). — Atmospheric scattering and contrast context / 大氣散射與對比脈絡。

Previous / 上一章: [18. Adaptive Tone](Adaptive-Tone)

Next / 下一章: [20. Lookahead and Video Buffer](Lookahead-and-Video-Buffer)

# 06. Optical Flow and Motion

光流與運動向量

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

> **Edition 0.3.2** — [MFG Motion Repair](MFG-Motion-Repair) shows how MFG checks isolated vectors before generation and reuses the original flow to find stable details during output.
>
> **0.3.2 更新** — [MFG 光流校正與畫格修復](MFG-Motion-Repair) 說明生成前如何檢查孤立向量，以及輸出修復如何沿用原始光流尋找穩定細節。

Use hardware optical flow to obtain motion evidence at a practical cost. MFG, SR and motion analysis have different input needs, so the renderer keeps their policies separate rather than forcing a single flow configuration.

以硬體光流取得成本合理的運動證據。MFG、SR 與運動分析有不同的輸入需求，因此保留各自策略，而非強制共用一套光流設定。

## 6.1 Image-derived motion / 影像推估運動

Optical flow estimates the displacement of image patterns between frames. A common explanatory assumption is brightness constancy: a moving point has a similar intensity at its new position. This is a general principle, not a description of the proprietary NVOFA implementation. Video motion differs from game-engine motion because objects, geometry and camera transformations are not available directly.

光流估計畫格之間影像特徵的位移。常見的原理解釋採用亮度恆常假設：移動中的點在新位置具有相近的亮度。這是一般原理，並非 NVIDIA 專有 NVOFA 的內部實作說明。影片運動與遊戲引擎運動不同，因為無法直接取得物件、幾何及攝影機變換。

$$I_t(x,y)\approx I_{t-1}(x+u,y+v)$$

Here $(u,v)$ is a current-to-previous displacement in pixel units. Changes in illumination, occlusion and repeated patterns can make the correspondence ambiguous.

其中 $(u,v)$ 是以像素為單位的當前至前一畫格位移。光照變化、遮擋及重複紋理都可能使對應關係不明確。

## 6.2 Why hardware optical flow? / 為什麼選擇硬體光流？

I give priority to dedicated hardware acceleration where it is suitable. Optical flow is only one part of Edition's processing pipeline. The GPU must also have enough resources for video processing, reconstruction, frame generation, and presentation. This becomes especially important when handling high-resolution, high-frame-rate video such as 4K 60 fps.

My goal is not to reconstruct the exact motion of every object. I accept some estimation errors when the result is useful for frame generation and supporting analysis. A more accurate method is not necessarily a better choice if its cost reduces the stability or responsiveness of the complete renderer.

我會優先選擇適合用途的專用硬體加速。光流只是 Edition 處理管線的一部分，GPU 還必須保留足夠的資源進行影片處理、影像重建、補幀及呈現。當處理 4K 60 fps 等高解析度、高幀率影片時，這一點尤其重要。

我的目標並不是準確還原每個物體的真實運動。只要估計結果能有效服務補幀與輔助分析，我可以接受一定程度的誤差。如果更精準的方法所增加的成本降低了整套渲染器的穩定性或操作反應速度，它就不一定是更適合的選擇。

NVIDIA's [NVOFA Application Note](https://docs.nvidia.com/video-technologies/optical-flow-sdk/nvofa-application-note/index.html) describes a dedicated optical flow engine that operates independently of the graphics and CUDA cores. This makes it attractive for a renderer that also uses shaders and neural inference. However, preparing input textures, expanding the vector grid, transferring resources and synchronizing work still consume GPU resources. Hardware acceleration does not make the entire operation free.

NVIDIA 的 [NVOFA Application Note](https://docs.nvidia.com/video-technologies/optical-flow-sdk/nvofa-application-note/index.html) 說明光流專用引擎獨立於圖形與 CUDA 核心運作。對同時使用 Shader 與神經網路推論的渲染器而言，這是一項具有吸引力的特性。不過，輸入 Texture 準備、向量網格展開、資源交換及同步仍會消耗 GPU 資源。硬體加速並不代表整個運算流程沒有成本。

For illustration, a 3840×2160 image contains 8,294,400 pixels. At 60 fps it contains about 498 million pixel samples per second. This measures the input scale; throughput depends on the optical-flow hardware and implementation. A 4×4 flow grid contains 518,400 vectors per 4K frame pair, one sixteenth of the number of pixel positions. Edition may use a different working resolution depending on the route.

以 3840×2160 為例，每張影像含 8,294,400 個像素，60 fps 約相當於每秒 4.98 億個像素樣本。這反映輸入規模；實際吞吐量取決於光流硬體及實作。4×4 光流網格在一組 4K 畫格中包含 518,400 個向量，為像素位置數量的十六分之一。Edition 的實際工作解析度依處理路徑而異。

## 6.3 NVIDIA Optical Flow Accelerator / NVIDIA 光流加速器

`CDlssOpticalFlow` opens the D3D11 NVOFA interface, queries supported grid sizes, and selects a supported grid. It uses two grayscale textures (`R8_UNORM`) in alternation. The output motion grid uses `R16G16_SINT`; each component is converted from fixed-point to pixel units by dividing by 32. The first image alone cannot produce flow.

The wrapper can request forward and backward flow and matching cost. The default grid request is 4×4; supported grid sizes and fallback choices depend on hardware capabilities. If bidirectional initialization fails it retries with forward flow. Temporal hints can be disabled or reset. Actual GPU capabilities determine the available options.

`CDlssOpticalFlow` 開啟 D3D11 NVOFA 介面，查詢支援的網格尺寸並選擇可用網格。它交替使用兩張灰階 Texture（`R8_UNORM`）。輸出運動網格使用 `R16G16_SINT`，每個分量除以 32 將定點數轉為像素位移。只有第一張影像時無法產生光流。

Wrapper 可請求雙向光流及匹配成本。預設請求 4×4 網格，支援尺寸與回退選擇依硬體能力而定；雙向初始化失敗時改用單向光流重試。時序提示可停用或重置。實際可用選項依 GPU 能力而定。

```mermaid
flowchart TD
    A[Previous grayscale] --> O[NVOFA]
    B[Current grayscale] --> O
    O --> F[Fixed-point flow grid]
    F --> V[Pixel-unit motion texture]
    O -.-> R[Optional reverse flow and cost]
```

![A motion field estimates displacement at grid positions; each consumer chooses its own refinement policy.](./assets/optical-flow-grid.png)

*A motion field estimates displacement at grid positions; each consumer chooses its own refinement policy.*

*運動場估計網格位置的位移；各使用端選擇自身的細化策略。*

## 6.4 MFG and SR use different motion policies / MFG 與 SR 的運動策略不同

MFG explicitly requests forward-only flow without cost. Its motion shader reads the vector for the corresponding grid cell and can mask vectors outside the active picture. Letterbox detection can restrict the active area after confirmation. SR can use reverse-flow validation, cost-aware validation and a separate edge-aware expansion shader for the 4×4 grid, if the required resources are available.

These are different sessions. Sharing a depth resource does not mean SR and MFG always reuse the same optical-flow evaluation.

MFG 明確請求單向光流且不使用匹配成本。其運動 Shader 讀取對應網格的向量，並可遮蔽有效畫面範圍外的向量。黑邊偵測可在確認後限制有效範圍。SR 在所需資源可用時可採用反向光流驗證、成本感知驗證及針對 4×4 網格的獨立邊緣感知展開 Shader。

兩者是不同的 Session。共用深度資源並不表示 SR 與 MFG 永遠共用同一次光流推論。

**Development build · 2026-12-22 / 開發版，尚未發布**

The 8×8 original-frame difference map guides correction on the 4×4 motion grid. MFG consumes corrected B→A vectors. The [optical flow engine](Optical-Flow-Interpolation) corrects both directions before warping. The choice of engine determines how to use the same evidence.

以原始畫格的 8×8 差異輔助校正 4×4 光流網格。MFG 讀取校正後的 B→A 向量，[光流補幀](Optical-Flow-Interpolation)則在變形前分別校正兩個方向。兩者共用判斷依據。

## 6.5 Forward-backward consistency / 雙向一致性

The SR validation shader follows the estimated vector to the previous picture and tests whether the reverse vector returns to the starting point. The residual is the length of the sum of the two vectors. The basic acceptance threshold in the code increases with motion magnitude.

SR 驗證 Shader 沿著估計向量移至前一畫格，並測試反向向量是否回到起始點。殘差是兩個向量相加後的長度。程式中的基本接受門檻會隨運動幅度提高。

$$r=\lVert\mathbf f+\mathbf b\rVert,\qquad \tau=1.5+0.05\lVert\mathbf f\rVert$$

An out-of-bounds or inconsistent vector is replaced by zero. The cost-aware refinement can tighten the threshold by up to 20% for high-cost cells. Cost is a matching heuristic, not a calibrated probability of occlusion. A zero vector is not an explicit neural-network confidence mask.

超出畫面範圍或不一致的向量會以零向量取代。成本感知細化可針對高匹配成本的網格將門檻最多收緊 20%。成本屬於匹配啟發式指標，不是經校正的遮擋機率。零向量也不是明確的神經網路可信度遮罩。

## 6.6 Edge-aware expansion / 邊緣感知展開

`SrMotionRefine.h` expands a 4×4 block grid into a dense motion texture. It starts with bilinear weights at grid centers, rejects neighbors whose motion differs too much from the center, then normalizes the remaining weights. This avoids averaging unrelated motion across an estimated motion boundary. It is spatial interpolation, not temporal smoothing of the reconstructed image.

`SrMotionRefine.h` 將 4×4 區塊網格展開為密集運動 Texture。它先以網格中心計算雙線性權重，排除與中心運動差異過大的相鄰向量，再正規化剩餘權重。這樣可避免跨估計運動邊界平均不相關的運動。此方法是空間插值，而非對重建影像進行時序平滑。

$$\hat{\mathbf f}=\frac{\sum_j w_j\mathbf f_j}{\sum_j w_j},\qquad w_j=0\ \text{if}\ \lVert\mathbf f_j-\mathbf f_c\rVert>1.25+0.05\lVert\mathbf f_c\rVert$$

When no useful weight remains, the center vector is retained. This improves control over discontinuities but cannot guarantee correct correspondence at every edge.

沒有可用權重時保留中心向量。此方法改善運動不連續處的控制，但無法保證每個邊緣均有正確對應。

## 6.7 Supporting analysis and scene changes / 輔助分析與場景切換

Motion estimation can also support decisions about temporal continuity. A quiet image should not be assumed to be identical to the preceding image, and a large motion vector alone is not evidence of a scene cut. Camera pans and moving objects can also produce large vectors.

In the current implementation, an optional low-motion path uses `FlowMotionCheck` to reduce the existing forward flow into a small set of motion statistics. It checks active-picture cells and returns one of three states: Quiet, Active or Unknown. It can veto low-motion savings when motion is detected. The reduction runs on the GPU, with a nonblocking CPU readback of three counters; a missing result remains Unknown rather than being interpreted as no motion.

運動估計也可以輔助時序連續性的判斷。低運動畫面不應被視為與前一張畫面完全相同，而較大的運動向量本身也不足以證明發生切鏡。攝影機平移及物體移動也可能產生較大的向量。

現行實作中，選用的低運動路徑利用 `FlowMotionCheck` 將既有單向光流歸約為少量運動統計，檢查有效畫面內的網格，並傳回 Quiet、Active 或 Unknown 三種狀態。偵測到運動時可否決低運動節省策略。歸約在 GPU 上執行，CPU 以非阻塞方式讀取三個計數值；缺少結果時維持 Unknown，不解讀為沒有運動。

| Condition / 條件 | Current implementation / 現行實作 |
| --- | --- |
| Moving cell / 移動網格 | Motion magnitude ≥ 1 pixel / 運動幅度至少 1 像素 |
| Adjacent strong motion / 相鄰強運動 | A cell and its right or lower neighbor each move ≥ 4 pixels / 網格及右側或下方相鄰網格各自移動至少 4 像素 |
| Active / 有運動 | At least 10% of covered cells are moving, or adjacent strong motion exists / 至少 10% 有效網格移動，或存在相鄰強運動 |
| Unknown / 未知 | No matching available result or no covered cells / 無相符可用結果或有效網格 |
| Quiet / 低運動 | A valid result does not satisfy Active / 有效結果不符合 Active 條件 |

These are Edition's heuristic thresholds, not universal visual perception thresholds. The adjacent-cell test compares motion magnitudes, not vector directions. The low-motion saving policy is optional and also requires compatible decoded-frame analysis and timing.

Scene cuts are primarily identified through decoded-picture differences in the MFG route. SR also has a separate small-thumbnail scene detector. A confirmed decoded cut can reset MFG history and notify the depth and color stages under the corresponding conditions. Optical flow is a useful supporting signal in temporal analysis, but Edition does not use it as the sole scene-cut classifier. See [Repeat Frame Detection](Repeat-Frame-Detection) for the decoded-picture comparison.

這些是 Edition 的啟發式門檻，而非通用視覺感知門檻。相鄰網格測試比較運動幅度，而非向量方向。低運動節省策略是選用路徑，亦須符合解碼畫格分析及時序條件。

MFG 路徑主要透過解碼畫面差異判斷切鏡，SR 也有獨立的小型縮圖場景偵測器。確認的解碼畫面切鏡可在符合對應條件時重置 MFG 歷史，並通知深度及色彩階段。光流是時序分析的有用輔助訊號，但 Edition 並不將其作為唯一的切鏡分類器。解碼畫面比較請參閱 [Repeat Frame Detection](Repeat-Frame-Detection)。

```mermaid
flowchart TD
    A[Decoded frame pair] --> D[Picture difference]
    A --> F[Hardware optical flow]
    F --> M[MFG motion input]
    F --> Q[Optional motion statistics]
    D --> C[Scene-cut classification]
    D --> L[Optional low-motion policy]
    Q --> L
    C --> H[History reset and notifications]
```

**Where a local cut differs from motion / 局部切鏡與連續運動的差別（離線實驗）**

In 28 synthetic 640×360 pairs at 24 fps with ×4 generation, a cut occurs at B in 20 pairs. Eight have continuous motion. With a channel difference threshold of 32, lowering the required changed area traded missed cuts for false alarms.

合成案例每對生成三張中間畫格。20 組在 B 切鏡，另八組為連續運動。固定通道差異門檻 32，降低全畫面變動比例的效果有限。

| Changed area / 變動比例門檻 | Missed / 漏判 | False cuts / 誤判 |
|---|---:|---:|
| 60% | 16/20 | 2/8 |
| 40% | 14/20 | 4/8 |
| 30% | 12/20 | 6/8 |

For 16 subject cuts, filling holes and holding A inside the mask reduced the count of pixels with maximum RGB channel error above 32 by 76.556%, 79.015%, 84.600% and 87.939% at expansion radii of 0, 1, 2 and 3 cells. In case 17, the coat hem went from 15,446 such pixels at radius zero to 493 at three. A four-pixel inward feather raised that count to 952.

16 組人物切換中，遮罩補洞後回填 A，擴張三格最能覆蓋外套下緣。向內羽化四像素使整體淨改善降至 86.690%，單用光流變形加羽化則只有 0.085%。真正切鏡時兩邊沒有可追蹤的同一物件。若把八組連續運動強制當切鏡，誤傷超過 16 階的比例隨擴張從 9.02% 升至 10.52%。這套局部修補只用於研究。

With three cells of expansion and feathering, holding A still removed 86.690% of large errors on subject cuts. Warping alone removed just 0.085%. Forcing the cut decision on continuous motion increased collateral errors above 16 levels from 9.02% to 10.52% as the radius grew. This local repair remained experimental.

## 6.8 Seeing the analysis / 讓分析結果可見

I added the optical flow display for two reasons. It helps me debug the motion input, and it also allows users to see that the renderer is actively analyzing the video rather than treating frame generation as an invisible process.

`DrawMfgMotion()` draws an overlay from the matching MFG motion resource when it is available. It samples vectors at 32-pixel intervals in output coordinates, scales them from the work-picture coordinate system, and limits their displayed lengths for readability. The drawing is restricted to the active picture. It is a visualization of processed motion, not a measurement of true object movement or an accuracy score. It also does not show the SR session's distinct motion field.

我加入光流顯示有兩個原因：一方面協助我對運動輸入進行除錯，另一方面也讓使用者看到渲染器實際正在分析影片，而不只是把補幀視為不可見的處理過程。

`DrawMfgMotion()` 在相符的 MFG 運動資源可用時繪製疊加圖層。它以輸出座標中每 32 像素的間距取樣向量，將工作畫面座標的向量轉換至輸出尺度，並限制顯示長度以維持可讀性。繪製範圍限於有效畫面。這是處理後運動資訊的視覺化，而非物體真實運動的量測或準確度評分，也不是 SR Session 的獨立運動場。

## 6.9 Limitations and design trade-offs / 限制與設計取捨

Optical flow may be inaccurate at occlusions, flat areas, repeated textures and changing illumination. The validation and filtering described above are intended to keep estimates useful, not to recover exact geometry or identify every object. The SR-specific refinements are not a promise that MFG receives the same validated field.

For Edition, the important question is whether the motion input helps the complete playback system achieve a good balance of smoothness, image quality and resource use. Further refinement is worthwhile when its benefit justifies its cost. It is not necessary to maximize optical flow accuracy as a separate goal.

光流在遮擋、平坦區域、重複紋理及光照變化時可能不準確。上述驗證與過濾方法旨在維持估計結果的可用性，而不是還原精確幾何或辨識每個物體。SR 專用的細化也不代表 MFG 會取得相同的驗證後運動場。

對 Edition 而言，重要的是運動輸入能否協助整套播放系統在流暢度、影像品質及資源使用之間取得良好平衡。當改善效益值得其成本時，進一步細化才有價值；不必將光流準確度最大化當成獨立目標。

## Source code / 原始碼

- [DlssOpticalFlow.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/DlssOpticalFlow.cpp) — D3D11 NVOFA wrapper / D3D11 光流介面。
- [MotionShaders.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/MotionShaders.h) — Motion conversion and validation / 運動轉換與驗證。
- [SrMotionRefine.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/SrMotionRefine.h) — SR-specific grid refinement / SR 專用網格細化。
- [DlssSR.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/DlssSR.cpp) — SR flow selection and history / SR 光流選擇與歷史。
- [Session.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/Session.cpp) — MFG forward flow / MFG 單向光流。

- [FlowMotionCheck.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/FlowMotionCheck.cpp) — Optional motion statistics / 選用運動統計。
- [DX11VideoProcessorMfg.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DX11VideoProcessorMfg.cpp) — Motion veto and scene-cut handling / 運動否決及切鏡處理。
- [DX11DepthOverlay.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11DepthOverlay.cpp) — MFG motion visualization / MFG 運動視覺化。

## References / 參考資料

- [NVIDIA — Optical Flow SDK](https://developer.nvidia.com/opticalflow-sdk)
- [NVIDIA — NVOFA Programming Guide](https://docs.nvidia.com/video-technologies/optical-flow-sdk/nvofa-programming-guide/index.html)
- [NVIDIA — NVOFA Application Note](https://docs.nvidia.com/video-technologies/optical-flow-sdk/nvofa-application-note/index.html) — Hardware capabilities and performance context / 硬體能力及效能背景。
- [NVIDIA — An Introduction to the NVIDIA Optical Flow SDK](https://developer.nvidia.com/blog/an-introduction-to-the-nvidia-optical-flow-sdk/) — Dedicated hardware and post-processing / 專用硬體及後處理。

Previous / 上一章: [05. Frame Generation](Frame-Generation)

Next / 下一章: [06A. Optical Flow Interpolation](Optical-Flow-Interpolation)

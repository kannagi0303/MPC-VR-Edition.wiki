# 06. Optical Flow and Motion

光流與運動向量

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

## 6.1 Image-derived motion / 影像推估運動

Optical flow estimates the displacement of image patterns between frames. A common explanatory assumption is brightness constancy: a moving point has a similar intensity at its new position. This is a general principle, not a description of the proprietary NVOFA implementation. Video motion differs from game-engine motion because objects, geometry and camera transformations are not available directly.

光流估計畫格之間影像特徵的位移。常見的原理解釋採用亮度恆常假設：移動中的點在新位置具有相近的亮度。這是一般原理，並非 NVIDIA 專有 NVOFA 的內部實作說明。影片運動與遊戲引擎運動不同，因為無法直接取得物件、幾何及攝影機變換。

$$I_t(x,y)\approx I_{t-1}(x+u,y+v)$$

Here $(u,v)$ is a current-to-previous displacement in pixel units. Changes in illumination, occlusion and repeated patterns can make the correspondence ambiguous.

其中 $(u,v)$ 是以像素為單位的當前至前一畫格位移。光照變化、遮擋及重複紋理都可能使對應關係不明確。

## 6.2 NVIDIA Optical Flow Accelerator / NVIDIA 光流加速器

`CDlssOpticalFlow` opens the D3D11 NVOFA interface, queries supported grid sizes, and selects a supported grid. It uses two grayscale textures (`R8_UNORM`) in alternation. The output motion grid uses `R16G16_SINT`; each component is converted from fixed-point to pixel units by dividing by 32. The first image alone cannot produce flow.

The wrapper can request forward and backward flow and matching cost. If bidirectional initialization fails it retries with forward flow. Temporal hints can be disabled or reset. Actual GPU capabilities determine the available options.

`CDlssOpticalFlow` 開啟 D3D11 NVOFA 介面，查詢支援的網格尺寸並選擇可用網格。它交替使用兩張灰階 Texture（`R8_UNORM`）。輸出運動網格使用 `R16G16_SINT`，每個分量除以 32 將定點數轉為像素位移。只有第一張影像時無法產生光流。

Wrapper 可請求雙向光流及匹配成本；雙向初始化失敗時改用單向光流重試。時序提示可停用或重置。實際可用選項依 GPU 能力而定。

```mermaid
flowchart TD
    A[Previous grayscale] --> O[NVOFA]
    B[Current grayscale] --> O
    O --> F[Fixed-point flow grid]
    F --> V[Pixel-unit motion texture]
    O -.-> R[Optional reverse flow and cost]
```

## 6.3 MFG and SR use different motion policies / MFG 與 SR 的運動策略不同

MFG explicitly requests forward-only flow without cost. Its motion shader expands the flow grid and can mask vectors outside the active picture. Letterbox detection can restrict the active area after confirmation. SR can use reverse-flow validation, cost-aware validation and a separate edge-aware expansion shader for the 4×4 grid, if the required resources are available.

These are different sessions. Sharing a depth resource does not mean SR and MFG always reuse the same optical-flow evaluation.

MFG 明確請求單向光流且不使用匹配成本。其運動 Shader 展開光流網格，並可遮蔽有效畫面範圍外的向量。黑邊偵測可在確認後限制有效範圍。SR 在所需資源可用時可採用反向光流驗證、成本感知驗證及針對 4×4 網格的獨立邊緣感知展開 Shader。

兩者是不同的 Session。共用深度資源並不表示 SR 與 MFG 永遠共用同一次光流推論。

## 6.4 Forward-backward consistency / 雙向一致性

The SR validation shader follows the estimated vector to the previous picture and tests whether the reverse vector returns to the starting point. The residual is the length of the sum of the two vectors. The basic acceptance threshold in the code increases with motion magnitude.

SR 驗證 Shader 沿著估計向量移至前一畫格，並測試反向向量是否回到起始點。殘差是兩個向量相加後的長度。程式中的基本接受門檻會隨運動幅度提高。

$$r=\lVert\mathbf f+\mathbf b\rVert,\qquad \tau=1.5+0.05\lVert\mathbf f\rVert$$

An out-of-bounds or inconsistent vector is replaced by zero. The cost-aware refinement can tighten the threshold by up to 20% for high-cost cells. Cost is a matching heuristic, not a calibrated probability of occlusion. A zero vector is not an explicit neural-network confidence mask.

超出畫面範圍或不一致的向量會以零向量取代。成本感知細化可針對高匹配成本的網格將門檻最多收緊 20%。成本屬於匹配啟發式指標，不是經校正的遮擋機率。零向量也不是明確的神經網路可信度遮罩。

## 6.5 Edge-aware expansion / 邊緣感知展開

`SrMotionRefine.h` expands a 4×4 block grid into a dense motion texture. It starts with bilinear weights at grid centers, rejects neighbors whose motion differs too much from the center, then normalizes the remaining weights. This avoids averaging unrelated motion across an estimated motion boundary. It is spatial interpolation, not temporal smoothing of the reconstructed image.

`SrMotionRefine.h` 將 4×4 區塊網格展開為密集運動 Texture。它先以網格中心計算雙線性權重，排除與中心運動差異過大的相鄰向量，再正規化剩餘權重。這樣可避免跨估計運動邊界平均不相關的運動。此方法是空間插值，而非對重建影像進行時序平滑。

$$\hat{\mathbf f}=\frac{\sum_j w_j\mathbf f_j}{\sum_j w_j},\qquad w_j=0\ \text{if}\ \lVert\mathbf f_j-\mathbf f_c\rVert>1.25+0.05\lVert\mathbf f_c\rVert$$

When no useful weight remains, the center vector is retained. This improves control over discontinuities but cannot guarantee correct correspondence at every edge.

沒有可用權重時保留中心向量。此方法改善運動不連續處的控制，但無法保證每個邊緣均有正確對應。

## Source code / 原始碼

- [DlssOpticalFlow.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/DlssOpticalFlow.cpp) — D3D11 NVOFA wrapper / D3D11 光流介面。
- [MotionShaders.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/MotionShaders.h) — Motion conversion and validation / 運動轉換與驗證。
- [SrMotionRefine.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/SrMotionRefine.h) — SR-specific grid refinement / SR 專用網格細化。
- [DlssSR.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/DlssSR.cpp) — SR flow selection and history / SR 光流選擇與歷史。
- [Session.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/Session.cpp) — MFG forward flow / MFG 單向光流。

## References / 參考資料

- [NVIDIA — Optical Flow SDK](https://developer.nvidia.com/optical-flow-sdk)
- [NVIDIA — NVOFA Programming Guide](https://docs.nvidia.com/video-technologies/optical-flow-sdk/nvofa-programming-guide/index.html)
- [NVIDIA — What’s New in Optical Flow SDK 3.0](https://developer.nvidia.com/blog/?p=34322)

Previous / 上一章: [05. Frame Generation](Frame-Generation)

Next / 下一章: [07. Repeat Frame Detection](Repeat-Frame-Detection)

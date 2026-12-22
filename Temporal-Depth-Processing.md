# 10. Temporal Depth Processing

時序深度處理

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

Use earlier observations as additional scene evidence and stabilize the consumer mapping separately. A temporal model state, a stable normalization range and renderer lookahead solve different problems.

利用先前觀察取得額外場景證據，並另行穩定使用端的映射。模型時序狀態、穩定正規化範圍及渲染器前瞻分別解決不同問題。

## 10.1 More information, not just smoother output / 更多資訊，而不只是平滑結果

A video is a sequence of observations of a scene. A single frame may contain ambiguous boundaries, occluded surfaces or weak depth cues. Adjacent frames can provide additional observations as the camera or objects move. Motion parallax, changes in occlusion and the persistence of visual structures may help constrain the interpretation of the current frame. Some scene geometry remains ambiguous even with multiple observations.

For me, the main value of temporal processing is access to more image information. Spatial accuracy and temporal stability are both necessary. I do not consider them two alternatives from which one must be selected. A stable but incorrect depth map and an accurate-looking map that changes unpredictably between frames can both cause problems in video processing.

影片是一連串對場景的觀察。單張畫格可能存在模糊的邊界、遭遮擋的表面或不明顯的深度線索。當鏡頭或物體移動時，相鄰畫格可以提供額外觀察。運動視差、遮擋變化及持續存在的影像結構，都可能協助限制對當前畫格的解讀範圍。即使有多次觀察，部分場景幾何仍可能存在歧義。

對我來說，時序處理最大的價值在於取得更多的畫面資訊。空間準確度與時序穩定性都是必要的，而不是必須二選一的條件。穩定但錯誤的深度圖，以及單張看似準確卻在連續畫格中不可預期地變動的深度圖，都可能造成影片處理問題。

## 10.2 Spatial accuracy and temporal consistency / 空間準確度與時序一致性

For a single-image estimator, a conceptual prediction is $D_t=f(I_t)$. A causal streaming estimator can also use a state $S_{t-1}$ that contains information from earlier observations. Its prediction and updated state can be represented conceptually as:

對單張影像估計器而言，概念上的預測為 $D_t=f(I_t)$。因果串流估計器則可利用包含先前觀察資訊的狀態 $S_{t-1}$。其預測及更新後的狀態可以概念性表示為：

$$
(D_t,S_t)=F(I_t,S_{t-1})
$$

This describes an information flow, not the exact internal equations of Depth Pro 2. The model can learn relationships between observations instead of merely averaging independently generated depth maps. A useful temporal result must preserve genuine changes, such as a moving object or a newly visible background, while avoiding changes unsupported by the scene.

The Apple Depth Pro 2 research explicitly studies the tension between sharp boundaries and temporal consistency. Its multi-view transformer and depth decoder are designed to estimate depth using one or several input frames. The authors evaluate boundary sharpness and temporal jitter as distinct properties. Earlier work, including Zhang et al. (ICCV 2019) and Shao et al. (CVPR 2025), also studies the benefit of sharing information across frames. These are research contexts, not benchmarks of Edition's exported model.

這是資訊流的概念表示，而不是 Depth Pro 2 的精確內部公式。模型可以學習不同觀察之間的關係，而不只是平均各自獨立產生的深度圖。有用的時序結果應保留真實變化，例如移動物體或新出現的背景，同時避免缺乏場景依據的變化。

Apple 的 Depth Pro 2 研究明確探討清晰邊界與時序一致性之間的取捨。其多視角 Transformer 與深度解碼器可利用單張或多張輸入畫格估計深度。作者將邊界清晰度與時序抖動視為不同的評估項目。較早的研究，包括 Zhang 等人（ICCV 2019）及 Shao 等人（CVPR 2025），也探討跨畫格共用資訊的效益。這些屬於研究背景，並非 Edition 匯出模型的效能測試。

```mermaid
flowchart LR
    A[Current image] --> C[Temporal estimator]
    B[Earlier observations] --> S[Historical state]
    S --> C
    C --> D[Current depth]
    C --> E[Updated state]
    E --> F[Next inference]
```

## 10.3 Depth stability and frame generation / 深度穩定性與補幀

MFG uses estimated depth together with image and motion information. Depth helps describe spatial relationships, but it is not the only input to generation. An inaccurate boundary or a depth value that changes without a corresponding image change can contribute to incorrect reconstruction around moving or occluded surfaces. The exact behavior of the proprietary DLSS model is not exposed by the renderer.

In my viewing experience, changes in depth stability affect the amount of visible broken regions in generated frames. The issue is not limited to whether a depth overlay looks stable. The important result is how much of the generated picture is affected by artifacts. This observation motivates the use of a temporally informed depth model, but is not a quantified comparison of ZipDepth and Depth Pro 2-S.

MFG 將估計深度與影像及運動資訊一同使用。深度有助於描述空間關係，但不是生成的唯一輸入。不準確的邊界，或未伴隨相應影像變化的深度值變動，可能使移動或遮擋區域附近的重建發生錯誤。渲染器並未公開專有 DLSS 模型的精確內部行為。

依照我的觀看經驗，深度穩定性的變化會影響生成畫格中可見破塊區域的多寡。問題不只是深度疊圖看起來是否穩定，重要的是生成畫面有多少部分受到瑕疵影響。這項觀察支持採用具有時序資訊的深度模型，但並不是 ZipDepth 與 Depth Pro 2-S 的量化比較。

## 10.4 Depth Pro 2-S W4 streaming state / Depth Pro 2-S W4 串流狀態

Edition uses the optional Depth Pro 2-S model exported at 352×192 with W4 and upstream mixed FP16 precision. W4 refers to a temporal window of four frames, as documented in Apple's streaming export resources. It does not mean that Edition waits for four future frames, runs four independent models at once, or averages four output maps.

The native graph exposes paired state tensors with `past_` and `present_` names. The renderer uses two sets of GPU state buffers. One set supplies the current inference's input state and the other receives the new state. After recording the dispatch and an ordering barrier, the roles exchange. On a reset the input state is cleared. The next inference can therefore reuse prior model information without copying an entire history of decoded pictures into the graph for every invocation.

Edition 使用選用的 Depth Pro 2-S 模型，採 352×192、W4 及上游混合 FP16 精度匯出。依 Apple 串流匯出資源的定義，W4 指四畫格時序視窗，並不表示 Edition 等待四張未來畫格、同時執行四個獨立模型，或平均四張輸出深度圖。

原生圖透過 `past_` 與 `present_` 名稱提供成對的狀態張量。渲染器使用兩組 GPU 狀態緩衝，一組提供當次推論的輸入狀態，另一組接收新狀態。記錄派送與順序 Barrier 後，兩組角色互換。重置時會清除輸入狀態。因此下次推論可以重用先前的模型資訊，而不必在每次呼叫時把整段已解碼影像歷史複製進圖中。

```mermaid
flowchart TD
    A[Original frame t] --> B[DirectML graph]
    P[State bank A: past] --> B
    B --> D[Inverse depth prediction]
    B --> Q[State bank B: present]
    Q --> R[Swap banks for next dispatch]
    R --> N[Next inference]
```

`DepthStreamContract.h` bounds the interface to 32 state pairs and a state-byte limit of 64 MiB (the contract limit, not total model VRAM). It requires a reset when there is no valid previous state, the playback generation changes, PTS does not increase, the gap exceeds 250 ms, or a detected scene cut lies between the preceding and current inference. These rules concern accepted inference timestamps; under load, consecutive inferences need not correspond to every decoded frame.

`DepthStreamContract.h` 將介面限制為 32 組狀態配對及 64 MiB 的狀態位元組上限（介面限制，並非整個模型的顯示記憶體用量）。當前一狀態無效、播放世代改變、PTS 未遞增、間隔超過 250 ms，或已偵測的場景切換位於前次與當次推論之間時，必須重置。這些規則針對已接受的推論時間戳；在負載限制下，連續推論不一定涵蓋每張解碼畫格。

![W4 represents a history-aware streaming configuration; earlier information is carried through state, not four future frames.](./assets/streaming-depth-history.png)

*W4 represents a history-aware streaming configuration; earlier information is carried through state, not four future frames.*

*W4 是具歷史資訊的串流設定；較早資訊透過狀態傳遞，而不是四張未來畫格。*

## 10.5 Stabilizing depth normalization / 穩定深度正規化

A temporally consistent model does not automatically make its consumer representation temporally consistent. Edition maps each valid inverse-depth prediction into a narrow internal depth interval. If the minimum or maximum prediction changes, independently normalizing every map can change the stored depth of a surface even when its raw prediction is unchanged.

The GPU normalization stage therefore maintains a bounded reference range from the preceding accepted inference in the same sequence. It measures the overlap of the current range $[l,h]$ and the previous reference $[l_p,h_p]$, and the agreement $a$ of RGB samples. The retention factor is:

具備時序一致性的模型，並不會自動讓使用端的深度表示也具備時序一致性。Edition 將每張有效的反深度預測映射至狹窄的內部深度區間。如果最小值或最大值變動，每張圖獨立正規化可能使某個表面的儲存深度改變，即使它的原始預測沒有變動。

因此 GPU 正規化階段維護來自同一序列前次已接受推論的有界參考範圍。它測量當前範圍 $[l,h]$ 與先前參考範圍 $[l_p,h_p]$ 的重疊，以及 RGB 取樣的一致程度 $a$。保留權重為：

$$
\begin{aligned}
O &= \max(0,\min(h,h_p)-\max(l,l_p)),\\
E &= \max(h,h_p)-\min(l,l_p),\\
k &= \operatorname{clamp}\left(a\frac{O}{E},0,1\right).
\end{aligned}
$$

For valid nondegenerate ranges, the shader uses the overlap divided by the combined extent. Invalid ranges, a reset or a confirmed cut disable retention. The RGB agreement is derived from the average maximum channel difference across 1,024 spatially distributed RGB samples. The reference bounds are then updated using $k$:

對有效且非退化的範圍，Shader 使用重疊長度除以聯合範圍長度。無效範圍、重置或確認的切鏡會停用保留。RGB 一致程度由 1,024 個空間分布 RGB 取樣的平均最大通道差異推得。接著以 $k$ 更新參考邊界：

$$
(l_r,h_r)=(1-k)(l,h)+k(l_p,h_p)
$$

For a current inverse-depth sample $v$, the output uses both its current-range and reference-range representations:

對於當前反深度取樣 $v$，輸出結合其當前範圍與參考範圍的表示：

$$
\begin{aligned}
u &= \frac{v-l}{h-l},\\
r &= \operatorname{clamp}\left(\frac{v-l_r}{h_r-l_r},0,1\right),\\
d &= 0.56-0.12\operatorname{clamp}((1-k)u+kr,0,1).
\end{aligned}
$$

Without retention the mapping reduces to $d=0.56-0.12u$. A flat or invalid prediction yields neutral depth where applicable; invalid results are not published as valid estimates. The stored convention is approximately 0.44 near, 0.50 neutral and 0.56 far. These are not distances in meters.

For example, assume a current inverse-depth sample of 2 and a previous range of [1, 3]. Without normalization history, changing the range to [1, 4] changes its stored depth from 0.50 to 0.52 even though the sample itself is unchanged. With an illustrative RGB agreement of 0.9, the overlap rule gives $k=0.6$, the reference upper bound becomes 3.4, and the output is approximately 0.514. This is a numerical illustration of the shader, not measured footage.

The important distinction is that both terms use the **current** inverse-depth sample. No earlier depth-map pixels are averaged or reprojected by this normalization stage. The range reference occupies existing buffer words and does not require an additional texture, compute dispatch or readback in this implementation. The arithmetic and existing history processing still have a cost.

沒有保留時，映射簡化為 $d=0.56-0.12u$。平坦或無效預測會在適用條件下輸出中性深度；無效結果不會作為有效估計發布。儲存慣例約為近處 0.44、中性 0.50、遠處 0.56，並非以公尺為單位的距離。

例如，假設當前反深度取樣為 2，先前範圍為 [1, 3]。若不利用正規化歷史，範圍改成 [1, 4] 時，即使取樣本身未變，儲存深度也會由 0.50 變為 0.52。若示例中的 RGB 一致程度為 0.9，重疊規則得出 $k=0.6$，參考上界變為 3.4，輸出約為 0.514。這是 Shader 的數值示例，而非影片實測。

重要的區別是，兩項都使用**當前**的反深度取樣。此正規化階段不會平均或重新投影較早深度圖的像素。這項實作的參考範圍利用既有緩衝中的欄位，不需要額外的紋理、Compute Dispatch 或讀回；但相關數學運算與既有歷史處理仍有成本。

![Keeping a range reference reduces a normalization-induced jump even when the raw sample stays at 2.](./assets/depth-normalization-example.png)

*Keeping a range reference reduces a normalization-induced jump even when the raw sample stays at 2.*

*即使原始取樣維持為 2，保留參考範圍也能減少正規化造成的跳動。*

## 10.6 Scene changes and invalid history / 場景切換與無效歷史

A previous frame provides useful evidence only while its relationship to the current frame remains meaningful. A hard cut invalidates many of those relationships. A seek, source change or discontinuity can also invalidate the state even if the visible content happens to look similar.

Edition checks the stream contract before dispatch. The normalization pass also analyzes sampled RGB changes for cuts. If a cut is discovered after the model dispatch, the renderer cannot retroactively remove that history from the prediction. Instead, the affected result is rejected and the next inference resets its state. This is a deliberate validity boundary rather than an attempt to conceal an incorrect map through smoothing.

前一畫格只有在與當前畫格的關係仍具意義時，才能提供有用證據。硬切會使許多這類關係失效。即使可見內容碰巧相近，Seek、來源變更或不連續事件也可能使狀態失效。

Edition 在派送前檢查串流狀態契約。正規化階段也分析 RGB 取樣變動以偵測切鏡。如果模型派送後才發現切鏡，渲染器無法回溯移除已進入預測的歷史資訊。因此會拒絕受影響的結果，並在下一次推論重置狀態。這是刻意建立的有效性界線，而不是試圖利用平滑處理掩蓋錯誤深度圖。

## 10.7 Model history, lookahead and consumer selection / 模型歷史、前瞻與使用端選擇

Temporal model context, early processing and consumer selection are different operations. W4 uses causal model history. A playback renderer can additionally prepare decoded originals before their presentation deadlines when eligible lookahead is available. That gives the inference worker time to finish its work; it does not turn the causal W4 export into a bidirectional model.

The raw depth consumer policy selects a valid map for the original PTS, or permits a nearby past estimate no older than the supplied frame duration (with one tick of rounding tolerance and additional cache validity limits). It does not select a future map for an earlier original, blend maps in time or reproject an old map in raw mode. The source cache also checks playback generation, scene and a 200 ms maximum age. A selected depth result is protected against slot reuse until the next original. When no eligible map is available, the consumer can use neutral depth.

模型時序上下文、提前處理及使用端選擇是不同的操作。W4 使用因果模型歷史。符合前瞻條件時，影片渲染器亦可在呈現期限前準備已解碼的原始畫格，使推論工作端有時間完成工作；但這不會使因果 W4 匯出模型變成雙向模型。

RAW 深度使用端策略選擇符合原始 PTS 的有效深度圖，或允許時間差不超過傳入畫格週期的近期過去估計（包含一個時間刻度的捨入容差，以及額外快取有效性限制）。RAW 模式不會為較早原始畫格選擇未來深度圖，也不會在時間軸上混合深度圖或重新投影舊圖。來源快取亦檢查播放世代、場景及 200 ms 最大時間差限制。選中的深度結果受到保護，避免在下一張原始畫格前被重用的槽位覆寫。沒有符合條件的深度圖時，使用端可以使用中性深度。

```mermaid
flowchart TD
    A[Decoded originals with PTS] --> B[Eligible early capture]
    B --> C[Ordered W4 inference with past state]
    C --> D[Current map normalization]
    D --> E[PTS and generation indexed cache]
    F[Original being processed] --> G[Consumer validity check]
    E --> G
    G -->|Exact or eligible past| H[Depth input]
    G -->|Unavailable| I[Neutral depth]
```

**Development build · 2026-12-22 / 開發版，尚未發布**

Depth Pro 2-S supplies inverse depth q = 1/Z. With virtual near and far planes of 0.1 and 1000, the perspective camera maps this to reverse depth d = clamp((1000q − 1)/9999, 0, 1). At the near plane q = 10 gives d = 1. At the far plane q = 0.001 gives d = 0. MFG uses d with matching camera matrices. SR uses 1 − d.

Depth Pro 2-S 的原始逆深度和投影矩陣必須使用同一套虛擬尺度，不能據此推回實拍距離。近端 0.1、遠端 1000 時，MFG 的 Reverse-Z 由近端 1 降到遠端 0。SR 共用逆深度，輸出時轉為相反方向。

For MFG, MinRelativeLinearDepthObjectSeparation changed from 40 to 20. The scale and partition defaults remained 1 and 600. The viewing report found a smaller difference than the [motion scale change](Frame-Generation).

MFG 的最小相對線性深度分離參數由 40 調為 20，另兩項維持 1 和 600。實播感受到的變化小於向量比例修正，尚未分離各參數的個別貢獻。

## 10.8 Evaluation and limitations / 驗證與限制

Temporal stability is not the absence of motion in a depth map. A correct prediction should change when the scene changes. Evaluating stability alone may reward a frozen or oversmoothed map; evaluating single-image depth alone may overlook flicker and scale changes.

A useful Edition evaluation would include moving objects and camera pans, still or low-motion scenes, hard cuts and disocclusions. With matching sources, settings and hardware, one can compare depth disabled and enabled, inspect the depth overlay and the generated picture, and record depth availability, inference cost and missed deadlines. A controlled test could also compare generated-region artifact extent. No such quantitative experiment is claimed in this chapter; the reported artifact observation is the author's viewing experience.

The broader principle is to use additional temporal evidence to improve decisions rather than simply suppress changes. Whether a future-frame observation, a model state, or a statistical reference is appropriate depends on the specific processing task and its validity constraints.

時序穩定並不是深度圖完全沒有運動。當場景發生變化時，正確的預測也應改變。只評估穩定性可能反而獎勵凍結或過度平滑的深度圖；只評估單張深度則可能忽略閃爍及尺度變動。

有用的 Edition 驗證應包括移動物體、鏡頭平移、靜止或低運動畫面、硬切及遮擋解除。以相同來源、設定及硬體比較停用與啟用深度，檢查深度疊圖和生成畫面，記錄深度可用性、推論成本及錯過期限的情況。控制條件的測試亦可比較生成畫面瑕疵區域的範圍。本章並未宣稱已進行這類量化實驗；所述破塊觀察屬作者的觀看經驗。

更廣泛的原則是利用額外的時序證據改善判斷，而非單純壓制變動。是否適合使用未來畫格觀察、模型狀態或統計參考，取決於各處理任務及其有效性限制。

## Source code / 原始碼

- [Model resources](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/models/README.md) — Model configuration and license / 模型配置與授權。
- [DepthStreamContract.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Depth/DepthStreamContract.h) — State pairing and reset rules / 狀態配對與重置規則。
- [DepthNative.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Depth/DepthNative.cpp) — GPU state bank bindings and dispatch / GPU 狀態 Bank 繫結與派送。
- [DepthGpu.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Depth/DepthGpu.cpp) — Inference sequencing and late-cut rejection / 推論順序及延後切鏡拒絕。
- [DepthGpuShaders.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Depth/DepthGpuShaders.h) — Range retention and normalization / 範圍保留與正規化。
- [Depth.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Depth/Depth.cpp) — Capture, cache and publication / 擷取、快取及發布。
- [DepthRawPolicy.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Depth/DepthRawPolicy.h) — Raw depth age policy / RAW 深度時間差策略。

## References / 參考資料

- [Apple — Depth Pro 2: Sharp and Temporally Consistent Metric Monocular Depth](https://apple-aiml-research.github.io/ml-depth-pro-2/) — Model architecture and evaluation / 模型架構與評估。
- [Depth Pro 2 paper](https://arxiv.org/abs/2611.26603) — Research publication / 研究論文。
- [Apple — Core ML streaming exports](https://huggingface.co/apple/DepthPro2-coreml) — W4 window and research license / W4 視窗與研究授權。
- [Zhang et al. — Exploiting Temporal Consistency for Real-Time Video Depth Estimation (ICCV 2019)](https://openaccess.thecvf.com/content_ICCV_2019/html/Zhang_Exploiting_Temporal_Consistency_for_Real-Time_Video_Depth_Estimation_ICCV_2019_paper.html) — Historical feature information / 歷史特徵資訊。
- [Shao et al. — Learning Temporally Consistent Video Depth from Video Diffusion Priors (CVPR 2025)](https://openaccess.thecvf.com/content/CVPR2025/html/Shao_Learning_Temporally_Consistent_Video_Depth_from_Video_Diffusion_Priors_CVPR_2025_paper.html) — Cross-frame context / 跨畫格上下文。

Previous / 上一章: [09. Depth Estimation](Depth-Estimation) · Next / 下一章: [11. Native DirectML Integration](Native-DirectML-Integration)

# 21. Temporal Processing

時序處理

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

Different temporal techniques reuse different information: model state, neighboring transforms, prepared source inputs and presentation history. Keep each history tied to compatible source identity and reset it at genuine discontinuities.

不同時序技術重用不同資訊：模型狀態、相鄰轉換、已準備的來源輸入及呈現歷史。讓各歷史資料對應相容來源，並於真正的不連續處重置。

## 21.1 Time as an additional information domain / 時間作為額外資訊域

Temporal processing is not one filter. It is the use of evidence from more than one original picture, with an explicit definition of which picture a result belongs to. As discussed in [Temporal Depth Processing](Temporal-Depth-Processing), the objective is to obtain more useful information while maintaining spatial accuracy and temporal consistency. A constant output is not necessarily accurate; a varying output is not necessarily wrong.

Edition uses temporal information in several different ways: estimating motion between images, preserving neural-network state, estimating a color transformation, choosing the display cadence and preparing work early. These operations have different inputs, time spans and reset rules. Treating them as one shared history would mix incompatible observations.

時序處理不是單一濾波器，而是使用多張原幀提供的證據，並明確定義結果屬於哪張畫格。如[時序深度處理](Temporal-Depth-Processing)所述，目標是在兼顧空間準確與時序一致的前提下取得更多有效資訊。固定不變的輸出不一定準確，變動的輸出也不一定錯誤。

Edition 以不同方式使用時序資訊：估計影像間運動、保留神經網路狀態、估計色彩轉換、決定呈現節奏，以及提前準備運算。這些操作具有不同的輸入、時間範圍及重置規則；若將它們視為同一份歷史，就會混合不相容的觀察資料。

| Consumer / 使用端 | Temporal evidence / 時序證據 | Output / 輸出 |
| --- | --- | --- |
| MFG | Adjacent retained originals, motion and PTS / 相鄰保留原幀、運動與時間戳 | Generated phases / 生成相位 |
| DLSS SR / DLAA | Prior SR history, optical flow (optional bidirectional validation) / SR 歷史、光流（選用雙向驗證） | Reconstructed picture / 重建畫格 |
| W4 depth | Past state tensors / 歷史狀態張量 | Current estimate / 當前估計 |
| SVDLUT | Compatible past and ready future LUTs / 相容歷史與已就緒未來 LUT | Calibrated transform / 校正轉換 |
| Adaptive Tone | Multiple observations, then a shot anchor / 多次觀察後建立鏡頭錨點 | Held tone curve / 鎖定影調曲線 |
| Far dimming | Current depth and dedicated mask history / 當前深度及獨立遮罩歷史 | Exposure mask / 曝光遮罩 |
| Presentation | Original PTS and refresh slots / 原幀 PTS 與刷新時槽 | Due times / 呈現期限 |

## 21.2 Causal history and ready lookahead / 因果歷史與已就緒前瞻

A causal operation at original time $t$ can use observations from times at or before $t$. A renderer can also prepare later source samples before the display reaches $t$. This does not make every model bidirectional. W4 state is advanced in source order; future preparation does not feed a future state into an earlier inference. MFG closes a source interval with the next original. The temporal LUT path explicitly admits compatible ready future parameters. SR bidirectional flow means estimating flow in both directions between a pair, not unrestricted access to future SR output.

The source clock and the processing clock must remain separate. An observation completed early still has the source PTS of its own sample. The presentation deadline does not become the completion time of the inference.

在原幀時間 $t$ 的因果運算可以使用 $t$ 或之前的觀察資料。Renderer 也可以在顯示時間到達 $t$ 前準備較後方的來源樣本，但這不代表每個模型都是雙向模型。W4 狀態依來源順序推進，前瞻準備不會把未來狀態送入較早的推論。MFG 以下一張原幀封閉來源時間區間；時序 LUT 路徑明確允許相容且已就緒的未來參數。SR 的雙向光流則是對一組畫格估計兩個方向的運動，而非無限制使用未來 SR 輸出。

來源時鐘與處理時鐘必須分離。提前完成的觀察結果仍保留自身樣本的 PTS，呈現期限不會因推論完成時間而改變。

```mermaid
flowchart LR
    P[Past originals] --> C[Current original]
    C --> N[Next original]
    P --> H[Causal history]
    H --> E[Current estimate]
    C --> E
    C --> M[Interval generation]
    N --> M
    P --> L[Temporal LUT evidence]
    C --> L
    N -->|If ready and compatible| L
    E --> D[Current-frame consumers]
    L --> D
```

## 21.3 Source identity and geometry / 來源識別與幾何

A time stamp alone is not enough to establish reuse. A seek may revisit the same PTS; a crop or projection can change the image while preserving its PTS. `PrepareEarlyOriginal` and `ActivateFutureOriginal` use sample identity, PTS, epoch and processing-domain checks before adopting prepared RGB resources. A future slot is separate and budget-gated; if its identity does not match the next original, its work is discarded. The source image is reused where eligible rather than rebuilding it independently for each consumer.

Conceptually, compatibility is a conjunction, not a fuzzy match. The precise conditions differ by consumer. A resource that fails any required condition is not valid just because its timestamp is close.

僅靠時間戳不足以確認能否重用。Seek 可能回到相同 PTS；裁切或投影也可能在維持 PTS 的同時改變影像。`PrepareEarlyOriginal` 與 `ActivateFutureOriginal` 在採用已準備的 RGB 資源之前，會檢查樣本身分、PTS、epoch 與處理域。未來槽位獨立且須通過預算檢查；若不符合下一張原幀身分，就捨棄其工作。在適用條件下共享來源畫格，而非各使用端分別建立。

概念上，相容性是條件的交集而非模糊比對。實際條件依使用端不同。若不符合任一必要條件，不能只因時間戳接近就認定資源有效。

$$
\mathrm{reuse}=I_{\mathrm{sample}}\land I_{\mathrm{PTS}}\land I_{\mathrm{epoch}}\land I_{\mathrm{domain}}\land I_{\mathrm{ready}}
$$

This is a conceptual contract for the exact original reuse path, not a replacement for its individual checks.

這是精確原幀重用路徑的概念契約，而非取代個別檢查的程式公式。

## 21.4 Discontinuities and scene evidence / 不連續與場景證據

Cuts, seeks, geometry changes and source discontinuities invalidate different histories. A new segment increments the completed epoch. Depth state is reset on invalid history, a changed generation, non-increasing PTS, a gap above 250 ms or a known cut between observations. A cut discovered after inference has already used earlier attention cannot retroactively repair that inference; the result is rejected and the next inference resets its state.

SR also maintains its own history and scene evidence; MFG has independent repeat and cadence state. Color calibration restricts candidate LUTs to the same scene and checks the depth cut span when relevant. Not every flash is a cut and not every cut is detected. These policies reduce cross-scene contamination without promising perfect scene recognition.

切鏡、seek、幾何變動及來源不連續會使不同歷史失效。新 segment 會增加成品 epoch。深度狀態於歷史無效、generation 改變、PTS 非遞增、間隔超過 250 ms 或觀察之間存在已知切鏡時重置。若推論已使用較早的 attention 後才發現切鏡，不能回溯修復該推論；因此拒絕該結果並在下一次推論重置狀態。

SR 也維護自己的歷史及場景證據，MFG 則具有獨立的重複畫格與節奏狀態。色彩校正限制候選 LUT 屬於同一場景，必要時檢查深度切鏡範圍。並非每次閃光都是切鏡，也不能保證辨識所有切鏡。這些策略減少跨場景污染，而非保證完美場景辨識。

## 21.5 What the history actually changes / 歷史資訊實際改變什麼

The development experiments exposed several different failure mechanisms. ZipDepth could fluctuate on an almost static picture and affect generated blocks. The move to streaming Depth Pro 2 and the separate normalization reference addressed temporal evidence and mapping stability. The current depth map is not formed by averaging previous output pixels. Temporal B1 for SVDLUT instead regresses LUT parameters; it does not blend different video pictures. B2.1 and B2.2 constrain luma and chroma proposals in the original frame's color domain. Adaptive Tone locks a shot curve instead of chasing every brightness change. See chapters 10 and 15–19 for the corresponding math.

These are examples of matching the temporal method to the error. Motion should not be smoothed away merely because an estimated parameter is unstable. A history filter used for a display timeline is also separate from an image filter or a scheduler.

開發實驗顯示數種不同的失敗機制。ZipDepth 可能在近乎靜止的畫面中波動並影響生成破塊。改用串流 Depth Pro 2 與獨立正規化參考，分別處理時序證據與映射穩定性；現行深度圖並非將先前輸出像素平均。SVDLUT 的時序 B1 則對 LUT 參數進行迴歸，而非混合不同影片畫格。B2.1、B2.2 在原幀色彩域內限制類亮度及色度提案。Adaptive Tone 鎖定鏡頭曲線而非追逐每次亮度變化。相關數學請見第 10、15 至 19 章。

這些例子說明時序方法應對應實際誤差；不能只因估計參數不穩定就將真實運動平滑掉。用於統計時間軸的顯示平滑也不同於影像濾波或排程。

## 21.6 Bounded work and fallback / 有界工作與退化

Future samples and optional inference are used only when ready within the applicable deadline. Source delivery and optional work use bounded admission, readiness checks and cancellation. Exact prepared inputs are preferred; otherwise the consumer can use its supported normal route, a recent eligible estimate or neutral depth as appropriate. A missing future LUT is normal. A late result must not overwrite an already selected original's resource. The display must not wait indefinitely to obtain an ideal temporal window.

只在適用期限內已就緒時使用未來樣本與選用推論。來源交付及選用運算使用有界准入、就緒檢查及取消機制。優先使用精確準備的輸入；否則依使用端情況使用支援的正常路徑、近期符合條件的估計或中性深度。缺少未來 LUT 是正常情況。延遲到達的結果不得覆寫原幀已選定的資源。顯示端不能為理想時序視窗無限等待。

## 21.7 Evaluation by failure mode / 依失敗型態驗證

Test static scenes, camera pans, occlusions, mixed frame rates, scene cuts, fades, seek to a repeated PTS and resolution changes. Observe both spatial detail and temporal artifacts. Compare the same original times with fixed settings; a less variable statistic alone cannot establish that an image is better. The relevant historical tests cover state reset, source routing, frame identity and tone continuity, but do not prove every temporal model's visual accuracy.

測試靜態場景、鏡頭平移、遮擋、混合幀率、切鏡、淡入淡出、seek 回到相同 PTS 及解析度改變。觀察空間細節與時序瑕疵；在固定設定下比較相同原幀時間，統計變動變少本身不能證明影像更好。相關歷史測試涵蓋狀態重置、來源路由、畫格識別與影調連續性，但不證明每個時序模型的視覺準確度。

## Source code and engineering records / 原始碼與工程紀錄

- [DX11DepthPrefetch.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11DepthPrefetch.cpp) — Early/future source identity / 提前及未來來源識別.
- [DepthStreamContract.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Depth/DepthStreamContract.h) — State resets / 狀態重置.
- [DepthGpu.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Depth/DepthGpu.cpp) — Inference and publication / 推論及發布.
- [DlssSR.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/DlssSR.cpp) — SR history / SR 歷史.
- [SvdLutTemporalStatistics.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/SvdLutTemporalStatistics.h) — LUT regression / LUT 迴歸.
- [SvdLutRawMode.inc](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/SvdLutRawMode.inc) — Original LUT selection / 原幀 LUT 選擇.
- [AdaptiveToneShot.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/AdaptiveToneShot.h) — Shot anchor / 鏡頭錨點.
- [RepeatFrameTiming.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/RepeatFrameTiming.h) — Cadence / 節奏.
- [frame-analysis-fa03b-source-before-sr.md](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/notes/frame-analysis-fa03b-source-before-sr.md) — Source analysis history / 來源分析歷程.

Previous / 上一章: [20. Lookahead and Video Buffer](Lookahead-and-Video-Buffer)

Next / 下一章: [22. Performance Optimization](Performance-Optimization)

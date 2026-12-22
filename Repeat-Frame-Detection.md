# 07. Repeat Frame Detection

重複畫格辨識

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

A repeated decoded sample can increase the reported frame rate without adding a new moment of motion. Detecting repeats helps Edition reconstruct a useful content cadence and avoid spending generation work on the wrong intervals.

重複解碼樣本可能提高顯示幀率，卻沒有增加新的運動時刻。辨識重複畫格有助於恢復有效內容節奏，避免將生成運算花在不合適的間隔。

## 7.1 Why detect repeated frames? / 為什麼辨識重複畫格？

One reason I added repeat frame detection was that a video may be edited from material recorded at different frame rates. The publisher may export all of these clips at a single frame rate. The reported frame rate then no longer describes how often the image content actually changes.

My first priority is to recover a more natural motion rhythm from the available pictures. The next priority is to make MFG work with meaningful intervals between pictures. Avoiding unnecessary optical flow and frame generation work is an additional benefit.

我加入重複畫格辨識的其中一個原因，是影片可能由不同幀率錄製的素材剪接而成。發行商可能將所有片段以單一幀率輸出，此時影片標示的幀率便不再代表影像內容實際更新的頻率。

我最重視的是利用現有畫面恢復較自然的運動節奏，其次是讓 MFG 以有意義的畫面間隔正常運作。減少不必要的光流與補幀運算則是額外的效益。

## 7.2 Frame rate and content cadence / 幀率與內容節奏

A constant frame rate (CFR) describes regularly spaced sample times. A variable frame rate (VFR) allows those intervals to vary. Neither tells us whether two decoded pictures contain the same image. A CFR conversion may duplicate or drop pictures; this is also the documented behavior of the [FFmpeg fps filter](https://ffmpeg.org/ffmpeg-filters.html#fps).

For example, a 24 fps sequence converted to 30 fps may contain an additional repeated picture for every four content pictures. The extra sample maintains the output timeline but does not represent a new moment of motion. A later clip in the same file may have genuinely new content at every sample.

固定幀率（CFR）代表規律排列的樣本時間；可變幀率（VFR）允許這些間隔變動。兩者都無法直接告訴我們兩個解碼畫格是否包含相同影像。轉換成 CFR 時可能複製或捨棄畫格，[FFmpeg fps filter](https://ffmpeg.org/ffmpeg-filters.html#fps) 的文件也說明了這項行為。

例如將 24 fps 序列轉換為 30 fps 時，每四個內容畫格可能多出一個重複畫格。額外的樣本維持輸出時間軸，但不代表新的運動瞬間。同一檔案中的下一個片段則可能每個樣本都包含新內容。

| Sample / 樣本 | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| PTS (ms) / 時間戳 | 0 | 33.33 | 66.67 | 100 | 133.33 | 166.67 |
| Picture / 畫面 | A | B | C | D | D | E |
| Content changes / 內容更新 | — | Yes | Yes | Yes | No | Yes |

This is an illustrative 24-in-30 repeat pattern, not a required conversion phase or a measured clip. In this example the interval between retained D and E is twice the nominal sample interval. Removing D's duplicate from generation alone does not automatically make all retained presentation intervals equal.

這是 24-in-30 重複節奏的示意，並非固定的轉換相位或實測片源。本例中保留的 D 與 E 之間相隔兩倍的標稱樣本間隔。僅從補幀中排除重複的 D，並不會自動使所有保留畫格的呈現間隔相等。

![The repeated D occupies a decoded sample but adds no new motion instant.](./assets/repeat-content-cadence.png)

*The repeated D occupies a decoded sample but adds no new motion instant.*

*重複的 D 占用一個解碼樣本，但沒有增加新的運動時刻。*

## 7.3 Real-world video and streams / 實際影片與串流

In practice, the problem is not limited to mixed-rate editing. Live streams can change their frame rate, and a recording of a stream can contain irregular timing, repeated pictures or missing pictures after a delivery problem. This is why I do not want the viewer to have to identify the original frame rate or manually select a repeat pattern.

These situations need different handling. A repeated decoded picture is evidence that little or no image content has changed. A long PTS interval alone is not evidence of a duplicate. A missing picture cannot be recovered exactly by removing another picture or by generating an intermediate one. An intentional still image is also valid content.

實際情況不只包含混合幀率剪接。直播串流可能改變幀率，串流錄製也可能在傳輸異常後留下不規則時序、重複畫面或遺失畫格。因此，我不希望觀看者必須自行辨識原始幀率或手動選擇重複節奏。

這些情況需要不同的處理方式。重複的解碼畫面代表內容幾乎沒有變化；單憑較長的 PTS 間隔並不能證明畫格重複。真正遺失的畫格無法藉由排除其他畫格或生成中間畫面精確還原。刻意保留的靜止畫面也是有效內容。

| Situation / 情況 | Useful evidence / 判斷依據 | Handling principle / 處理原則 |
| --- | --- | --- |
| Mixed-rate CFR edit / 混合幀率剪接 | Regular PTS, repeated pictures / 規律 PTS、重複畫面 | Bridge eligible short repeats / 跨越符合條件的短重複區間 |
| Genuine VFR / 真正的可變幀率 | Changing PTS intervals / PTS 間隔改變 | Use actual intervals; avoid forcing CFR / 使用實際間隔，不強制固定幀率 |
| Recorded stream stall / 串流錄製停頓 | Repeats or an irregular interval / 重複畫面或不規則間隔 | Bound interpolation; retain valid pictures / 限制插值區間、保留有效畫面 |
| Missing picture or discontinuity / 遺失畫格或不連續 | Gap or discontinuity / 間隔或不連續 | Do not assume the missing content / 不假定遺失的內容 |
| Intentional still / 刻意靜止 | Long run of similar pictures / 長時間相似畫面 | Keep presenting the held picture / 持續呈現靜止畫面 |

The table identifies cases that influence the decoded timeline. DirectShow provides sample timestamps on a shared stream timeline; Edition works with the decoded samples it receives rather than trying to diagnose the network or reconstruct a publisher's edit history.

上表列出影響解碼時間軸的各種情況。DirectShow 提供共用串流時間軸上的樣本時間戳；Edition 處理實際接收到的解碼樣本，而不是診斷網路或還原發行商的剪接歷史。

## 7.4 Difference metrics / 差異指標

Lossy encoding can introduce small differences even between pictures that originally came from the same image. Edition uses bounded pixel differences instead of requiring identical bytes. I accept a degree of estimation error as long as the resulting visual distortion remains acceptable. This does not require perfect identification of every repeated picture.

`DecodedFrameDifference.cpp` compares supported decoded images. For NV12 the pixel difference is the maximum absolute difference of luma and the corresponding chroma components; for RGB it is the maximum absolute color-channel difference. The GPU reduction accumulates whole-picture and local tile statistics. A CPU NV12 path is also available.

有損編碼可能使原本來自同一影像的畫格出現微小差異。Edition 使用有界像素差異，而不是要求位元組完全相同。只要最終視覺失真仍在可接受範圍內，我可以接受一定程度的估計誤差，並不要求完美辨認每個重複畫格。

`DecodedFrameDifference.cpp` 比較支援的解碼影像。對 NV12，像素差異為亮度訊號及對應色度訊號絕對差的最大值；對 RGB，則為各色彩通道絕對差的最大值。GPU 歸約同時累積全畫面及局部區塊統計，另有 CPU NV12 路徑。

$$d_i=\max(|Y_i-Y_i'|,|Cb_i-Cb_i'|,|Cr_i-Cr_i'|)$$

$$\bar d=\frac{1}{N}\sum_i d_i,\qquad p_k=\frac{\#\{i:d_i>k\}}{N}$$

The differences are expressed in 8-bit code units. A global mean alone could hide a small moving object or text inside a large still area. Edition also examines local 16×16 windows assembled from 8×8 tiles. All duplicate thresholds must pass. Low-motion classification is separate and only measured when requested.

差異以 8 位元訊號單位表示。單靠全畫面平均可能忽略大面積靜止背景中的小型移動物體或文字。Edition 也檢查由 8×8 區塊組成的局部 16×16 視窗。重複判斷必須滿足全部門檻；低運動分類是另一項判斷，僅在有需要時量測。

| Metric / 指標 | Duplicate / 重複 | Low motion / 低運動 |
| --- | ---: | ---: |
| Mean difference / 平均差異 | ≤ 0.28 | ≤ 0.65 |
| Fraction above 8 / 差異大於 8 的比例 | ≤ 0.06% | ≤ 0.5% |
| Fraction above 16 / 差異大於 16 的比例 | ≤ 0.008% | ≤ 0.1% |
| Largest local difference sum / 最大局部差異總和 | ≤ 2048 | ≤ 3072 |
| Largest local count above 16 / 最大局部大差異數量 | ≤ 24 | Not required / 不要求 |

These are implementation thresholds in the pinned revision, not a published human-visibility threshold. They do not guarantee semantic identity or establish that all changes below them are invisible.

這些是固定版本的實作門檻，不是經研究發表的人眼可見性門檻。它們不保證畫面語意完全相同，也不代表所有低於門檻的變化均不可察覺。

## 7.5 Repeat admission and MFG / 重複畫格准入與 MFG

A duplicate classification does not automatically authorize skipping a picture. `QueueMfg()` checks the timestamp sequence, whether the picture comparison is available, the repeat span and the generation budget. The bridge limit is based on 3.5 times the input period, clamped to 80–250 ms. The predicted end of a short repeat interval must also fit the display-slot budget and the supported generation multiplier.

In an eligible non-completed route, a confirmed short repeat can be bypassed. When the next retained picture arrives, its actual media PTS closes the interval. MFG can then work across the gap between retained pictures instead of generating motion from every repeated sample. The completed-frame route is not granted this same early bypass by this condition.

重複分類並不會自動允許略過畫格。`QueueMfg()` 檢查時間戳序列、畫面比較是否可用、重複區間與生成預算。跨越區間的上限以輸入週期的 3.5 倍為基礎，限制於 80–250 ms。預估的短重複區間終點也必須符合顯示時槽預算與支援的生成倍率。

在符合條件的非 Completed 路徑中，可略過確認的短重複畫格。下一張保留畫面抵達時，以實際媒體 PTS 結束區間。MFG 便能跨越保留畫面之間的間隔，而非對每個重複樣本生成運動。Completed 路徑並不因這個條件取得相同的提前略過權限。

```mermaid
flowchart TD
    A[Decoded picture and PTS] --> B[Compare picture]
    B --> C{Confirmed duplicate?}
    C -->|No or unknown| R[Retain or normal handling]
    C -->|Yes| D{Short and within slot budget?}
    D -->|No| R
    D -->|Yes| E{Eligible bypass route?}
    E -->|No| R
    E -->|Yes| F[Bypass repeat and track gap]
    F --> G[Next retained picture]
    G --> H[Bounded MFG interval]
```

A busy GPU readback is not evidence of a duplicate. A busy comparison can still close an already confirmed repeat span without dropping the unknown picture. Long holds remain visible so that subtitles and OSD can continue to advance. Confirmed cuts and invalid bridges reset MFG history when required.

GPU Readback 忙碌不代表畫格重複。比較尚未完成時，仍可用該保留畫格結束先前已確認的重複區間，而不捨棄未知畫面。長時間靜止的畫面仍會呈現，使字幕與 OSD 能繼續更新。確認切鏡及無效跨越區間會在需要時重置 MFG 歷史。

## 7.6 Restoring a more regular motion cadence / 恢復較均勻的運動節奏

Duplicate removal and presentation timing are different operations. `RepeatFrameTiming` maintains up to eight retained intervals, with no hard-coded 24 fps content assumption. At least four plausible intervals are needed before fitting a timing correction; the window must contain both repeated and non-repeated intervals. Evidence is cleared when the timestamp grid is not plausible, the cadence breaks, or the display grid changes.

For each interval $d_i$ (in chronological order, oldest first), the code calculates its mean and a bounded endpoint correction. This estimates evenly spaced endpoints around the center of the recent media times, rather than adding an unbounded delay on every frame.

重複畫格排除與呈現時序是不同操作。`RepeatFrameTiming` 保留最多八個有效畫格間隔，不預設內容為 24 fps。至少需要四個符合條件的間隔才能擬合時序修正，視窗內必須同時存在有重複與無重複的區間。當時間戳網格不合理、節奏不連續或顯示網格變更時，會清除這些證據。

對每個間隔 $d_i$（由最早至最新排列），程式計算其平均值與有界端點修正。這是在近期媒體時間的中心附近估計均勻排列的端點，而不是在每張畫格上無限制地累加延遲。

$$S=\sum_{i=0}^{n-1}d_i,\qquad W=\sum_{i=0}^{n-1}i\,d_i,\qquad \bar d=S/n$$

$$\delta=\operatorname{clamp}\left(\frac{(n-1)S-2W}{2n},-L,L\right),\qquad L=\min(T_{input}/2,16.6667\,\mathrm{ms})$$

Here $T_{input}$ is the estimated input period. The implementation uses integer 100 ns units; 166,667 ticks correspond to 16.6667 ms. The fit is restricted to a plausible input grid (8–80 ms period, at most one bypassed repeat per interval, and interval error within one twelfth of the input period). Longer holds must not be treated as a regular repeat cycle.

其中 $T_{input}$ 為估計的輸入週期。實作使用整數 100 ns 單位；166,667 ticks 相當於 16.6667 ms。擬合只在合理的輸入網格中進行（週期 8–80 ms、每區間最多略過一個重複畫格、間隔誤差不超過輸入週期的十二分之一）。較長的靜止區間不應被視為規律的重複週期。

$$q_i=\operatorname{round}\left(\frac{t_i+\delta_i-t_0}{T_d}\right),\qquad T_d=1/f_d$$

The corrected endpoint is mapped to the display refresh grid when the grid is valid. If the corrected slot conflicts with the previous slot or exceeds the allowed multiplier, the code retries the raw media-time slot. If necessary it retains ordered presentation times instead of forcing an occupied refresh slot. The original media PTS remain attached to the pictures. See [Frame Timing and Presentation](Frame-Timing-and-Presentation) for the display-slot model.

在顯示網格有效時，修正端點會映射至顯示器刷新時槽。若修正時槽與前一時槽衝突或超出允許倍率，程式會改用原始媒體時間對應的時槽；必要時保留順序正確的呈現時間，而不強制佔用已使用的刷新時槽。原始媒體 PTS 仍隨畫格保留。顯示時槽模型請見 [Frame Timing and Presentation](Frame-Timing-and-Presentation)。

```mermaid
flowchart TD
    A[Retained intervals and repeat counts] --> B{Plausible recent cadence?}
    B -->|Yes| C[Fit bounded endpoint correction]
    B -->|No| D[Clear evidence and use media time]
    C --> E[Display refresh grid]
    D --> E
    E --> F{Valid ordered slot budget?}
    F -->|Yes| G[Use presentation timing]
    F -->|No| H[Retry raw slot or preserve order]
```

This is a local timing estimate, not an inverse editing algorithm. It can reduce irregular presentation of a stable repeat pattern, but it cannot infer a unique original capture cadence from arbitrary edits, missing frames or network stalls. It does not change playback speed or intentionally move the audio clock.

這是一種局部時序估計，而非反向剪接演算法。它可以減少穩定重複模式造成的呈現不均，但無法從任意剪接、遺失畫格或網路停頓推知唯一的原始拍攝節奏。它不改變播放速度，也不刻意移動音訊時鐘。

## 7.7 Efficiency and practical validation / 效率與實際驗證

A repeated picture normally contains little new motion information. Bridging an eligible repeated interval can avoid a redundant input comparison by optical flow and a generation evaluation for the skipped input; it can also give interpolation a more useful pair of pictures. The difference detector itself consumes resources, and the longer interval may need more generated pictures, so the total GPU saving depends on the clip and route.

I consider the restored motion rhythm more important than the saving itself. A missed repeat can leave the original uneven rhythm; a false duplicate may suppress real motion. Both need to be evaluated by the resulting viewing experience, not only by the count of bypassed frames or the output FPS.

重複畫格通常很少包含新的運動資訊。跨越符合條件的重複區間，可以避免對略過的輸入再執行一次光流比較及生成評估，也可以為插值提供更有意義的畫面組合。差異辨識本身仍需運算，而且較長的區間可能需要生成更多畫格，因此整體 GPU 節省量取決於影片與路徑。

我認為恢復運動節奏比節省運算本身更重要。漏判重複可能留下原有的不均勻節奏；誤判重複可能抑制真實運動。兩者都應依最終觀看體驗評估，而不只是略過畫格數或輸出 FPS。

| Validation case / 驗證案例 | What to observe / 觀察重點 |
| --- | --- |
| Mixed 24/30/60 fps material / 混合 24/30/60 fps 素材 | Retained cadence and transitions / 保留節奏與轉換 |
| Slow camera pan / 緩慢鏡頭平移 | Even motion without new judder / 運動均勻、不引入新頓挫 |
| Static title and small moving details / 靜態字卡與小型移動細節 | False duplicates and unintended motion / 誤判重複與非預期運動 |
| Stream with irregular timestamps / 不規則時間戳串流 | Actual PTS, bounded spans, audio sync / 實際 PTS、有界區間、影音同步 |
| Long still and scene cut / 長靜止與切鏡 | Hold presentation and history reset / 持續呈現與歷史重置 |

These are suggested validation cases, not a published benchmark or a claim that every case has been tested. The feature is intended to work without the viewer manually identifying a content frame rate. It remains subject to route compatibility, GPU capacity and the available source evidence.

這些是建議驗證案例，並非已發表的效能測試，也不代表所有案例均已實測。此功能的設計目標是不需要觀看者手動辨識內容幀率，仍受路徑相容性、GPU 能力與可取得的來源證據限制。

## Source code / 原始碼

- [DecodedFrameDifference.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/DecodedFrameDifference.cpp) — GPU and CPU metrics and classification / GPU、CPU 指標及分類。
- [AutoCadence.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/AutoCadence.h) — Repeat display-slot budget / 重複畫格顯示時槽預算。
- [RepeatFrameTiming.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/RepeatFrameTiming.h) — Retained interval fit and display slots / 保留區間擬合與顯示時槽。
- [DX11VideoProcessorMfg.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DX11VideoProcessorMfg.cpp) — QueueMfg repeat policy / 重複畫格排程策略。

## References / 參考資料

- [FFmpeg — fps filter](https://ffmpeg.org/ffmpeg-filters.html#fps) — CFR conversion by duplication or dropping / 透過複製或捨棄畫格轉換固定幀率。
- [FFmpeg — mpdecimate filter](https://ffmpeg.org/ffmpeg-filters.html#mpdecimate) — Related content-difference filtering; not the Edition algorithm / 相關內容差異過濾方法，非 Edition 的演算法。
- [Microsoft — Clock Times](https://learn.microsoft.com/en-us/windows/win32/directshow/clock-times) — Stream time and sample presentation / 串流時間與樣本呈現。
- [Related chapter — Frame Timing and Presentation](Frame-Timing-and-Presentation)

Previous / 上一章: [06A. Optical Flow Interpolation](Optical-Flow-Interpolation)

Next / 下一章: [08. Super Resolution and DLAA](Super-Resolution-and-DLAA)

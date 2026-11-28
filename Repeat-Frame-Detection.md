# 07. Repeat Frame Detection

重複畫格辨識

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

## 7.1 Repeated pictures and source cadence / 重複畫面與來源節奏

A video may contain repeated decoded pictures even when its timestamps advance normally. For example, a 24 fps picture sequence can be carried in a 30 fps stream. Generating motion from every delivered pair may spend GPU time on duplicate content and produce an uneven motion rhythm. Edition checks the decoded picture before deciding whether a short repeated interval can be bridged by MFG.

影片即使時間戳正常前進，也可能包含重複解碼畫面。例如 24 fps 畫面序列可以放在 30 fps 串流中。對每組交付畫面生成運動，可能將 GPU 時間耗在重複內容上並產生不均勻的運動節奏。Edition 檢查解碼畫面，再決定短暫的重複區間是否可由 MFG 跨越。

```mermaid
flowchart LR
    A[Original A] --> B[Repeated A]
    B --> C[Original B]
    A -.-> G[MFG over retained interval]
    C -.-> G
    G --> O[Display-paced output]
```

This is an illustration of an eligible short repeat, not a guarantee that all identical pictures are removed. The original timestamps remain important; a long still picture must still be displayed so that subtitles and the OSD can advance.

此圖示意符合條件的短暫重複畫格，並不保證所有相同畫面均會移除。原始時間戳仍然重要；長時間靜止的畫面仍需呈現，使字幕及 OSD 能繼續更新。

## 7.2 Difference metrics / 差異指標

`DecodedFrameDifference.cpp` compares supported decoded images. For NV12 the pixel difference is the maximum of the absolute luma and corresponding chroma differences; for RGB it is the maximum absolute channel difference. Values are expressed in 8-bit code units. The GPU reduction accumulates whole-picture metrics and local tile statistics. There is also a CPU NV12 path.

`DecodedFrameDifference.cpp` 比較支援的解碼影像。對 NV12，像素差異為亮度訊號及對應色度訊號絕對差的最大值；對 RGB，則為各色彩通道絕對差的最大值。數值以 8 位元訊號單位表示。GPU 歸約同時累積全畫面指標與局部區塊統計，另有 CPU NV12 路徑。

$$d_i=\max(|Y_i-Y_i'|,|Cb_i-Cb_i'|,|Cr_i-Cr_i'|)$$

$$\bar d=\frac{1}{N}\sum_i d_i,\qquad p_k=\frac{\#\{i:d_i>k\}}{N}$$

The global mean is not sufficient. A small moving subtitle or object can disappear in a whole-picture average. The implementation also checks maxima over local 16×16 windows assembled from 8×8 tiles. The thresholds below are the actual duplicate and low-motion tests in this revision, not thresholds from a published paper.

只有全畫面平均並不足夠，小範圍移動文字或物體可能被全畫面平均掩蓋。實作也檢查由 8×8 區塊組成的局部 16×16 視窗最大值。下表門檻為本版本實際重複與低運動判斷，並非取自論文的門檻。

| Metric / 指標 | Duplicate / 重複 | Low motion / 低運動 |
| --- | ---: | ---: |
| Mean difference / 平均差異 | ≤ 0.28 | ≤ 0.65 |
| Fraction above 8 / 差異大於 8 的比例 | ≤ 0.06% | ≤ 0.5% |
| Fraction above 16 / 差異大於 16 的比例 | ≤ 0.008% | ≤ 0.1% |
| Largest local difference sum / 最大局部差異總和 | ≤ 2048 | ≤ 3072 |
| Largest local count above 16 / 最大局部大差異數量 | ≤ 24 | Not required / 不要求 |

Low-motion classification is used only when requested. These tests are deliberately conservative but are not proof of semantic identity.

低運動分類僅在啟用對應量測時使用。這些測試刻意保守，但無法證明畫面內容在語意上完全相同。

## 7.3 Timing-aware admission / 依時序決定是否略過

`QueueMfg()` uses the duplicate classification only when the timestamp sequence and route are compatible. It bounds the repeat span using the source duration, then checks the projected display-slot budget with `RepeatFitsDisplayBudget()`. A confirmed short repeat can be bypassed on an eligible non-completed path. The following retained picture closes the interval, using its actual PTS rather than a fabricated fixed cadence.

The bridge limit is the source duration multiplied by 3.5, clamped to 80–250 ms. This is a bound on the bridge, not a fixed frame delay. Long holds, incompatible routes, scene cuts and unavailable comparison results require conservative handling. A busy readback is not evidence of a duplicate.

`QueueMfg()` 僅在時間戳序列及路徑相容時採用重複分類。它根據來源畫格時長限制重複區間，再以 `RepeatFitsDisplayBudget()` 檢查預估的顯示時槽預算。確認的短重複畫格可在符合條件的非 Completed 路徑略過。下一張保留畫面以實際 PTS 結束區間，而不是虛構固定節奏。

跨越區間的上限為來源畫格時長乘以 3.5，再限制於 80–250 ms。這是跨越區間的限制，而非固定畫格延遲。長時間靜止、路徑不相容、切鏡及比較結果不可用時，均需保守處理。Readback 忙碌不代表畫格重複。

```mermaid
flowchart TD
    A[Decoded picture and PTS] --> B[Compare picture]
    B --> C{Confirmed duplicate?}
    C -->|No or unknown| R[Retain or normal handling]
    C -->|Yes| D{Short and within slot budget?}
    D -->|No| R
    D -->|Yes| E{Eligible route?}
    E -->|No| R
    E -->|Yes| F[Bypass repeat and track gap]
```

## 7.4 Validation / 驗證

A useful test set includes repeated cadence, variable frame rate, static title cards, moving small text, slow pans and scene cuts. Compare source PTS and retained originals, not just the output FPS. A false duplicate can suppress real motion; a missed duplicate mainly reduces the opportunity for savings. These cases need separate visual and timing checks.

有效的測試集合應包含重複節奏、可變幀率、靜態字卡、移動小文字、緩慢平移與切鏡。應比對來源 PTS 與保留原始畫格，而不僅是輸出 FPS。誤判重複可能抑制真實運動；漏判重複主要減少節省運算的機會。這些情況需要分別進行視覺與時序檢查。

## Source code / 原始碼

- [DecodedFrameDifference.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/DecodedFrameDifference.cpp) — GPU and CPU metrics and classification / GPU、CPU 指標及分類。
- [AutoCadence.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/AutoCadence.h) — Repeat display-slot budget / 重複畫格顯示時槽預算。
- [RepeatFrameTiming.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/RepeatFrameTiming.h) — Retained interval timing / 保留區間時序。
- [DX11VideoProcessorMfg.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DX11VideoProcessorMfg.cpp) — QueueMfg repeat policy / 重複畫格排程策略。

## References / 參考資料

- [Microsoft — Clock Times](https://learn.microsoft.com/en-us/windows/win32/directshow/clock-times)
- [Related chapter — Frame Timing and Presentation](Frame-Timing-and-Presentation)

Previous / 上一章: [06. Optical Flow and Motion](Optical-Flow-and-Motion)

Next / 下一章: [08. Super Resolution and DLAA](Super-Resolution-and-DLAA)

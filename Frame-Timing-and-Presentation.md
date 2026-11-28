# 04. Frame Timing and Presentation

畫格時序與呈現

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

## 4.1 Three different rates / 三種不同頻率

Source FPS, generated output FPS and display refresh rate describe different parts of playback. Source FPS describes the video samples, output FPS describes pictures prepared or presented by the renderer, and refresh rate describes display refresh cycles. A target rate is not the same as a measured presentation rate.

At 60 Hz, the nominal interval between display refreshes is:

來源 FPS、生成輸出 FPS 與顯示刷新率描述播放過程中的不同環節。來源 FPS 描述影片樣本頻率，輸出 FPS 描述渲染器準備或呈現的畫格頻率，刷新率則描述顯示更新週期。目標頻率不等於實際測得的呈現頻率。

在 60 Hz 顯示環境中，名義上的刷新時間間隔為：

$$T_d=\frac{1}{60}\;\mathrm{s}\approx16.67\;\mathrm{ms}$$

A renderer can have more than one refresh interval of queued work. The interval is a presentation cadence, not a promise that each individual GPU operation must always finish in 16.67 ms.

渲染器可以擁有超過一個刷新間隔的佇列工作。該間隔代表呈現節奏，而不是保證每個個別 GPU 運算都必須在 16.67 ms 內完成。

## 4.2 DirectShow timestamps / DirectShow 時間戳

DirectShow sample times use 100 ns units. Presentation decisions must account for the graph reference clock, stream time, segment boundaries and source timing. Edition stores frame timestamps and uses them in generation and presentation planning rather than treating FPS as the only timing input.

The graph reference clock and stream time are related but not identical. Stream time is relative to the running graph's start reference; pause, seek and new segments require explicit state handling. The scheduler must not carry a stale timing assumption across an incompatible timeline change.

DirectShow 樣本時間以 100 ns 為單位。呈現決策須考慮 Graph 參考時鐘、串流時間、區段邊界及來源時序。Edition 保存畫格時間戳，將其用於生成與呈現規劃，而不是只以 FPS 作為時序輸入。

Graph 參考時鐘與串流時間彼此相關但並不相同。串流時間相對於 Graph 播放起始基準；暫停、Seek 及新區段須明確處理狀態。排程器不可將過期時序假設延續至不相容的時間軸變更。

## 4.3 Automatic cadence / 自動補幀節奏

A fixed multiplier is not sufficient when the source FPS and refresh rate do not have an integer ratio. For example, 24 fps on 60 Hz has an average of 2.5 display intervals per source interval. Independently rounding every source interval to three slots would not preserve that average.

Edition implements a cumulative slot calculation in `AutoDisplaySlots()`. Let $t_i$ be a retained original PTS, $t_0$ the common epoch PTS and $f_d$ the display refresh rate. The source uses 100 ns ticks:

當來源 FPS 與刷新率不是整數比例時，固定倍率並不足夠。例如 24 fps 在 60 Hz 顯示器上，平均每個來源畫格間隔對應 2.5 個刷新間隔。將每個來源間隔各自四捨五入成三個時槽，無法維持該平均值。

Edition 在 `AutoDisplaySlots()` 中採用累積時槽計算。令 $t_i$ 為保留的原始畫格 PTS、$t_0$ 為共用 Epoch PTS、$f_d$ 為顯示刷新率。來源時間使用 100 ns 刻度：

$$q_i=\left\lfloor\frac{(t_i-t_0)f_d}{10^7}+0.5\right\rfloor$$

$$n_i=\max(1,q_i-q_{i-1})$$

The common epoch preserves the fractional remainder across intervals. The following idealized example uses an exact 24 fps source and 60 Hz display. It shows the calculation, not a capture from a running renderer.

共用 Epoch 使小數餘量可跨間隔保留。以下理想化範例使用精確 24 fps 片源與 60 Hz 顯示器，展示計算方式，並非實際播放擷取結果。

| Original index / 原始畫格序號 | Ideal slot position / 理想時槽位置 | Rounded slot / 取整時槽 | Interval budget / 間隔預算 |
| ---: | ---: | ---: | ---: |
| 0 | 0.0 | 0 | — |
| 1 | 2.5 | 3 | 3 |
| 2 | 5.0 | 5 | 2 |
| 3 | 7.5 | 8 | 3 |
| 4 | 10.0 | 10 | 2 |

```mermaid
flowchart LR
    A[O0] --> B[G] --> C[G] --> D[O1] --> E[G] --> F[O2] --> H[G] --> I[G] --> J[O3]
    classDef original stroke-width:3px;
    class A,D,F,J original;
```

O means an original picture; G means a possible generated picture. This is a conceptual slot sequence. Actual phase placement and submission also depend on valid PTS, runtime limits, available generated pictures and deadlines. Timestamp quantization can affect the exact phase of the alternation.

`AutoDisplaySlots()` rejects unknown or invalid timing, including reversed timestamps or intervals above its quarter-second limit. Its return value is a budget; the caller is responsible for runtime limits and actual generation decisions.

O 代表原始畫格，G 代表可能生成的畫格。這是概念時槽序列。實際相位配置及提交仍取決於有效 PTS、Runtime 限制、可用生成畫格及呈現期限。時間戳量化也可能影響交替節奏的確切相位。

`AutoDisplaySlots()` 會拒絕未知或無效時序，包括時間戳逆序或超過四分之一秒限制的間隔。其回傳值為時槽預算；Runtime 限制與實際生成決策由呼叫端負責。

## 4.4 Repeat frames and retained originals / 重複畫格與保留原始畫格

A nominal 30 fps stream can contain repeated pictures from a lower-rate source. Simply interpolating every decoded pair may reproduce the repeated-picture cadence. Edition includes decoded-frame comparison and repeat timing policies. `RepeatFitsDisplayBudget()` estimates whether a retained source span can fit the available generation budget; with variable frame rate, the eventual generation count depends on the next actual PTS.

Repeat detection is different from removing a late, distinct original picture. The first changes which repeated pictures are retained as interpolation endpoints; the second would lose real source content. The project prioritizes retained originals over generated phases when balancing presentation deadlines.

The `OriginalFrameProtection` policy defines Force, Prefer and Off modes. `CanReplaceOriginal()` only allows replacement under its explicit mode and timing conditions; the Force branch does not allow a generated candidate to replace an eligible original via this policy. This is a local scheduling rule, not a global guarantee against playback failure or frame cancellation.

名義上 30 fps 的串流可能包含來自較低幀率來源的重複畫格。如果單純對每對解碼畫格插幀，可能保留原本的重複畫格節奏。Edition 包含解碼畫格比較及重複畫格時序策略。`RepeatFitsDisplayBudget()` 估算保留的來源跨度是否符合可用生成預算；在可變幀率中，最終生成數仍取決於下一個實際 PTS。

重複幀辨識不同於移除逾期且內容不同的原始畫格。前者改變哪些重複影像被保留作為插幀端點；後者則會失去真實來源內容。專案在平衡呈現期限時，優先維護保留的原始畫格，而非生成相位。

`OriginalFrameProtection` 策略定義 Force、Prefer 與 Off 模式。`CanReplaceOriginal()` 僅在明確模式及時序條件符合時允許替換；Force 分支不允許生成候選透過此策略取代符合條件的原始畫格。這是局部排程規則，並非對播放失敗或畫格取消的全域保證。

## 4.5 Deadlines and completed buffering / 呈現期限與完成畫格緩衝

Edition uses frame deadlines and ready resources to decide when pictures can be presented. For the completed target, `PrepareEditionRender()` records `pts`, `end`, and `due`, where `due` is the frame start time plus the configured video delay. The completed queue retains pictures until they are eligible for presentation and their resources can be safely reused.

Edition 利用畫格呈現期限及就緒資源判斷何時可以呈現影像。對完成畫格目標，`PrepareEditionRender()` 記錄 `pts`、`end` 與 `due`，其中 `due` 為畫格開始時間加上設定的影片延遲。完成佇列保留影像，直到其符合呈現條件且資源可安全重用。

```mermaid
flowchart TD
    A[Original PTS] --> B[Calculate frame deadline]
    B --> C[Prepare original / generated picture]
    C --> D{GPU resource ready?}
    D -->|Not ready| E[Wait or recover under policy]
    D -->|Ready| F[Presentation decision]
    E --> F
    F --> G[Present eligible picture]
    F --> H[Retire eligible late generated phase]
```

This diagram separates production readiness from presentation eligibility. A real implementation also checks queue ordering, playback cancellation, route identity and the current clock. A generated phase can be retired without treating it as an original-source picture.

此圖將生產端就緒狀態與呈現資格分開。實作還須檢查佇列順序、播放取消、路徑識別及目前時鐘。生成相位可以被移除，而不將它視為原始來源畫格。

## 4.6 Clock recovery / 時鐘復原

The upstream renderer waits for the graph clock to indicate that a sample is due. Edition adds cancellation-aware, bounded waiting in `WaitForRenderTime()`. It checks for lost clock advice and prolonged waits while running; when a clock stall is detected, a fallback uses the estimated source frame duration to continue scheduling. Real pause is handled separately.

The goal of recovery is to prevent indefinite waits. It does not make a stalled external clock accurate, nor does it guarantee perfect audio/video synchronization in every failure state.

原版渲染器等待 Graph 時鐘通知樣本到期。Edition 在 `WaitForRenderTime()` 中加入可取消且有界的等待。在播放期間檢查遺失的時鐘通知與過長等待；偵測到時鐘停滯時，回退機制利用估算的來源畫格時間繼續排程。真正的暫停狀態另行處理。

復原的目標是防止無限等待，並非使停滯的外部時鐘變得精確，也不能保證所有錯誤狀態下皆能完美影音同步。

## 4.7 What to measure / 應量測的項目

| Metric / 指標 | Meaning / 意義 |
| --- | --- |
| Original source cadence / 原始來源節奏 | Retained source PTS intervals / 保留來源 PTS 間隔 |
| Planned target FPS / 規劃目標 FPS | Intended output rate, not measured delivery / 預期輸出率而非實測呈現率 |
| Presented FPS / 呈現 FPS | Pictures actually presented over time / 一段時間內實際呈現的畫格 |
| Late generated phases / 逾期生成相位 | Optional interpolation work that misses its deadline / 未能在期限內完成的選用插幀 |
| Contiguous ready buffer / 連續就緒緩衝 | Prepared video duration available for presentation / 可供呈現的連續準備影片長度 |
| GPU processing time / GPU 處理時間 | Work duration, separate from queue duration / 運算時間，與佇列時間不同 |

These measures should be compared under the same source, settings, resolution and display mode. A higher FPS number alone does not establish smoother presentation. This chapter describes source behavior and analytical examples; it does not report new benchmark measurements.

上述指標應在相同片源、設定、解析度及顯示模式下比較。單靠較高 FPS 數字不足以證明呈現更流暢。本章描述原始碼行為及分析範例，並未提供新的實測效能數據。

## Source code / 原始碼

- [AutoCadence.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/AutoCadence.h) — cumulative slot budget and repeat fit / 累積時槽預算與重複幀適用判斷。
- [OriginalFrameProtection.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/OriginalFrameProtection.h) — local original replacement policy / 局部原始畫格替換策略。
- [VideoRendererScheduling.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/VideoRendererScheduling.cpp) — graph clock wait and cancellation / Graph 時鐘等待與取消。
- [DX11VideoPipeline.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11VideoPipeline.cpp#L63-L147) — completed frame timestamps and due time / 完成畫格時間戳及期限。
- [DX11VideoProcessorCompletedFrames.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DX11VideoProcessorCompletedFrames.cpp) — queue and completed presentation / 佇列與完成畫格呈現。
- [PresentationThread.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/PresentationThread.cpp) — presentation thread / 呈現執行緒。

## References / 參考資料

- [Microsoft — Reference Clocks](https://learn.microsoft.com/en-us/windows/win32/directshow/reference-clocks)
- [Microsoft — Clock Times](https://learn.microsoft.com/en-us/windows/win32/directshow/clock-times)
- [Microsoft — CBaseRenderer](https://learn.microsoft.com/en-us/windows/win32/directshow/cbaserenderer)

See also / 另見: [Technology Map](Technology-Map)

Next / 下一章: [05. Frame Generation](Frame-Generation)

# 04. Frame Timing and Presentation

畫格時序與呈現

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

> **[Edition 0.3.2](https://github.com/kannagi0303/MPC-VR-Edition/blob/92f51eeb8f132bcdd82092e809db809fa2a5ed17/Source/DX11VideoProcessorCompletedFrames.cpp#L50-L122)** — When MFG is off or the source already meets the display rate, this recovery applies to buffered originals outside active interpolation batches. Edition can prepare one more frame while the GPU finishes the first. It may skip an overdue original only after four consecutive late samples, each at least 80 ms or three frame periods late, whichever is greater. If the delay shrinks by more than a quarter frame during that window, it keeps the original.
>
> **0.3.2 更新** — MFG 關閉或來源幀率已達顯示需求時，這項追時策略僅適用於沒有進行中補幀批次的緩衝原幀。Edition 可在 GPU 完成前一幀前預先處理下一幀。只有連續四次落後都達到 80 毫秒與三個幀期中較長者，才可能略過逾期原幀。若期間落後已縮短超過四分之一幀，仍會保留原幀。

Smooth playback requires more than a high frame count. Edition uses source timestamps and display timing to select output slots, protects eligible originals, and uses buffered work to meet presentation deadlines.

流暢播放不只是提高幀數。Edition 依來源時間戳與顯示時序選擇輸出時槽，保護符合條件的原幀，並利用緩衝處理滿足呈現期限。

## 4.1 Motion perception / 運動感知

When I evaluate playback smoothness, I mainly watch camera pans. During a pan, edges and textures move across a large part of the image. Uneven movement is easier for me to notice there than in an FPS counter. Camera pans are therefore my primary visual test.

Human vision is sensitive to both spatial and temporal changes. Watson, Ahumada and Farrell's [window of visibility model](https://opg.optica.org/josaa/abstract.cfm?uri=josaa-3-3-300) relates the visibility of sampling artifacts to motion speed, image detail and the observer's visual sensitivity. A [psychophysical study of judder](https://journal.smpte.org/periodicals/SMPTE%20Motion%20Imaging%20Journal/124/7/21/) further investigates the perception of uneven motion. These studies provide a background for using pans as a practical test; they do not establish a universal required frame rate.

當我評估播放流暢度時，主要觀看鏡頭平移。在平移過程中，邊緣與紋理會橫跨畫面大部分區域移動。相較於 FPS 計數器，我更容易從這種畫面察覺不均勻的運動。因此鏡頭平移是我主要的視覺測試方式。

人類視覺對空間與時間上的變化都具有感知能力。Watson、Ahumada 與 Farrell 提出的[可見性視窗模型](https://opg.optica.org/josaa/abstract.cfm?uri=josaa-3-3-300)，將取樣失真的可見程度與移動速度、影像細節及觀察者的視覺敏感度連結。[Judder 心理物理研究](https://journal.smpte.org/periodicals/SMPTE%20Motion%20Imaging%20Journal/124/7/21/) 進一步探討不平順運動的感知。這些研究為使用鏡頭平移進行實際測試提供理論背景，但沒有定義通用的必要幀率。

For an edge moving at constant screen velocity $v$, the distance between successive sampled positions is:

對以固定螢幕速度 $v$ 移動的邊緣，相鄰取樣位置的距離為：

$$\Delta x_i=v(t_i-t_{i-1})$$

Even if the average FPS is the same, unequal presentation intervals can make movement uneven. Motion blur, display persistence, eye tracking and viewing conditions also affect the perceived result. The following example compares two sequences with the same mean interval; it illustrates timing, not measured perception or actual Edition output.

即使平均 FPS 相同，不均勻的呈現間隔也可能使運動不平順。動態模糊、顯示持續時間、眼球追蹤及觀看條件也會影響感知結果。下表比較平均間隔相同的兩個序列，僅用於說明時序，並非感知實測或 Edition 實際輸出。

| Sequence / 序列 | Intervals / 間隔 (ms) | Mean / 平均 (ms) | Positions at 600 px/s / 位置 (px) |
| --- | --- | ---: | --- |
| Even / 均勻 | 16.67, 16.67, 16.67, 16.67 | 16.67 | 0, 10, 20, 30, 40 |
| Uneven / 不均勻 | 33.33, 8.33, 16.67, 8.33 | 16.67 | 0, 20, 25, 35, 40 |

This is an abstract timing example, not a fixed 60 Hz refresh sequence. On a fixed-refresh display, missed refreshes or repeated pictures can also make apparent motion uneven.

這是抽象時序範例，而非固定 60 Hz 刷新序列。在固定刷新率的顯示器上，錯過刷新或重複畫格也可能使感知運動不均勻。

![At the same average cadence, uneven intervals produce irregular motion steps.](./assets/motion-spacing.png)

*At the same average cadence, uneven intervals produce irregular motion steps.*

*即使平均節奏相同，不均勻的間隔也會造成不規則的運動步進。*

## 4.2 Three different rates / 三種不同頻率

Source FPS, generated output FPS and display refresh rate describe different parts of playback. Source FPS describes the video samples, output FPS describes pictures prepared or presented by the renderer, and refresh rate describes display refresh cycles. A target rate is not the same as a measured presentation rate.

At 60 Hz, the nominal interval between display refreshes is:

來源 FPS、生成輸出 FPS 與顯示刷新率描述播放過程中的不同環節。來源 FPS 描述影片樣本頻率，輸出 FPS 描述渲染器準備或呈現的畫格頻率，刷新率則描述顯示更新週期。目標頻率不等於實際測得的呈現頻率。

在 60 Hz 顯示環境中，名義上的刷新時間間隔為：

$$T_d=\frac{1}{60}\;\mathrm{s}\approx16.67\;\mathrm{ms}$$

A renderer can have more than one refresh interval of queued work. The interval is a presentation cadence, not a promise that each individual GPU operation must always finish in 16.67 ms.

渲染器可以擁有超過一個刷新間隔的佇列工作。該間隔代表呈現節奏，而不是保證每個個別 GPU 運算都必須在 16.67 ms 內完成。

## 4.3 DirectShow timestamps / DirectShow 時間戳

DirectShow sample times use 100 ns units. Presentation decisions must account for the graph reference clock, stream time, segment boundaries and source timing. Edition stores frame timestamps and uses them in generation and presentation planning rather than treating FPS as the only timing input.

The graph reference clock and stream time are related but not identical. Stream time is relative to the running graph's start reference; pause, seek and new segments require explicit state handling. The scheduler must not carry a stale timing assumption across an incompatible timeline change.

DirectShow 樣本時間以 100 ns 為單位。呈現決策須考慮 Graph 參考時鐘、串流時間、區段邊界及來源時序。Edition 保存畫格時間戳，將其用於生成與呈現規劃，而不是只以 FPS 作為時序輸入。

Graph 參考時鐘與串流時間彼此相關但並不相同。串流時間相對於 Graph 播放起始基準；暫停、Seek 及新區段須明確處理狀態。排程器不可將過期時序假設延續至不相容的時間軸變更。

## 4.4 Automatic cadence / 自動補幀節奏

I want frame generation to be simple to use. Once I enable it, the renderer should handle the relationship between source timing and display refresh rate. I do not want to calculate a multiplier for each video or change it whenever the source rate changes.

我希望補幀功能使用起來很簡單。啟用後，來源時序與顯示刷新率之間的關係應由渲染器處理，而不是每播放一部影片就必須計算倍率，或在來源幀率改變時重新調整。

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

![The shared timing epoch produces alternating three- and two-slot intervals in the idealized example.](./assets/cadence-24-to-60.png)

*The shared timing epoch produces alternating three- and two-slot intervals in the idealized example.*

*共用時序 Epoch 在理想化範例中形成三、二時槽交替的間隔。*

## 4.5 Repeat frames and retained originals / 重複畫格與保留原始畫格

Generated frames may contain reconstruction errors, such as distorted edges or incorrect details. I give original pictures priority because they retain the decoded source information instead of relying on an additional interpolation step. I think of them as visual anchors, somewhat like I-frames in MPEG video coding. When work must be reduced, my preference is to give up generated pictures first.

This is an analogy, not a codec dependency. An MPEG I-picture is intra-coded without reference to other pictures. Edition receives decoded pictures regardless of their original I, P or B coding type. A retained original can still be enhanced or scaled; it is not necessarily lossless or unchanged. The policy protects source-picture presentation, not the compressed bitstream or a special codec frame type.

生成畫格可能包含重建誤差，例如邊緣變形或錯誤細節。我優先保留原始畫格，因為它們保有解碼來源資訊，不依賴額外的插幀步驟。我將它們視為視覺上的基準，有點像 MPEG 影片編碼中的 I-frame。必須減少運算工作時，我傾向優先放棄生成畫格。

這是一個比喻，並非編碼相依關係。MPEG 的 I-picture 採用畫格內編碼，不依賴其他影像。Edition 接收已解碼畫格，不論來源原先採用 I、P 或 B 類型編碼。保留的原始畫格仍可能經過強化或縮放，並不必然是無損或完全未修改。此策略保護的是來源畫格的呈現，而非壓縮位元流或特定編碼畫格類型。

A nominal 30 fps stream can contain repeated pictures from a lower-rate source. Simply interpolating every decoded pair may reproduce the repeated-picture cadence. Edition includes decoded-frame comparison and repeat timing policies. `RepeatFitsDisplayBudget()` estimates whether a retained source span can fit the available generation budget; with variable frame rate, the eventual generation count depends on the next actual PTS.

Repeat detection is different from removing a late, distinct original picture. The first changes which repeated pictures are retained as interpolation endpoints; the second would lose real source content. The project prioritizes retained originals over generated phases when balancing presentation deadlines.

The `OriginalFrameProtection` policy defines Force, Prefer and Off modes. `CanReplaceOriginal()` only allows replacement under its explicit mode and timing conditions; the Force branch does not allow a generated candidate to replace an eligible original via this policy. This is a local scheduling rule, not a global guarantee against playback failure or frame cancellation.

名義上 30 fps 的串流可能包含來自較低幀率來源的重複畫格。如果單純對每對解碼畫格插幀，可能保留原本的重複畫格節奏。Edition 包含解碼畫格比較及重複畫格時序策略。`RepeatFitsDisplayBudget()` 估算保留的來源跨度是否符合可用生成預算；在可變幀率中，最終生成數仍取決於下一個實際 PTS。

重複幀辨識不同於移除逾期且內容不同的原始畫格。前者改變哪些重複影像被保留作為插幀端點；後者則會失去真實來源內容。專案在平衡呈現期限時，優先維護保留的原始畫格，而非生成相位。

`OriginalFrameProtection` 策略定義 Force、Prefer 與 Off 模式。`CanReplaceOriginal()` 僅在明確模式及時序條件符合時允許替換；Force 分支不允許生成候選透過此策略取代符合條件的原始畫格。這是局部排程規則，並非對播放失敗或畫格取消的全域保證。

## 4.6 Deadlines and completed buffering / 呈現期限與完成畫格緩衝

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

## 4.7 Buffer stability / 緩衝穩定性

I regard small, repeated instabilities as potential risks. They may accumulate until playback can no longer recover smoothly. If the buffer repeatedly loses its reserve under otherwise sustainable load, I prefer to investigate the underlying flow rather than simply hide the symptom with a larger buffer or a faster refill rule.

A buffer is not a guarantee of stability. A simple model of the ready video reserve is the following, where $B$ is available duration, $P$ is newly completed playable duration and $C$ is consumed duration over the same observation interval. For the actual accounting rules, see [Lookahead and Video Buffer](Lookahead-and-Video-Buffer).

我將微小且反覆出現的不穩定視為潛在風險。它們可能逐漸累積，最後使播放無法平順復原。如果在原本可負擔的運算負載下，緩衝反覆失去儲備，我傾向調查根本流程，而不是只用更大的緩衝或更快的回填策略掩蓋現象。

緩衝並不保證穩定。以下是簡化的就緒影片儲備模型，其中 $B$ 為可用時長、$P$ 為新完成且可播放的時長，$C$ 為同一觀察期間所消耗的時長。實際緩衝計算規則請參閱 [前瞻處理與影片緩衝](Lookahead-and-Video-Buffer)。

$$B_{k+1}=\max(0,B_k+P_k-C_k)$$

If production persistently falls behind consumption, increasing the initial reserve only delays depletion. Temporary fluctuations, however, can be normal, especially during startup, a source change, a seek or heavy GPU work. A changing buffer value alone is not proof of a software defect or a crash.

In `CompletedAdmissionBlock()`, the renderer checks the graph clock, queue limit, permitted lookahead, presentation deadlines, GPU fences, memory budget and MFG bank availability. These constraints help distinguish actual ready work from work merely submitted to the GPU. Recovery remains bounded by resource safety.

如果生產持續落後於消耗，增加初始儲備只會延後耗盡。短暫波動則可能是正常現象，尤其是在啟動、換片、Seek 或 GPU 高負載時。緩衝數值變動本身不能證明程式存在錯誤或即將崩潰。

在 `CompletedAdmissionBlock()` 中，渲染器檢查 Graph 時鐘、佇列上限、允許的前瞻範圍、呈現期限、GPU Fence、記憶體預算與 MFG Bank 可用性。這些限制有助於區分真正就緒的工作與僅已提交至 GPU 的工作。復原仍須遵守資源安全限制。

![A persistent producer deficit drains a finite reserve; larger capacity merely delays depletion.](./assets/buffer-producer-deficit.png)

*A persistent producer deficit drains a finite reserve; larger capacity merely delays depletion.*

*持續的生產不足會耗盡有限儲備；較大容量只會延後耗盡。*

## 4.8 Lookahead for temporal stability / 用於時序穩定的前瞻處理

I do not consider access to future pictures an overwhelming advantage over game rendering in general. Its value depends on the processing method. I find it particularly useful for adjustments that need to remain stable over time, rather than treating lookahead only as extra time for GPU work.

For example, a future original can provide evidence for a color or tone decision that might otherwise change abruptly from one frame to the next. `PrepareFutureOriginal()` and `ActivateFutureOriginal()` check timestamps, source identity, epoch and route compatibility. The lookahead is conditional and does not guarantee a useful future result for every frame. Temporal processing must avoid combining incompatible scenes or using results from an old playback timeline.

我不認為能取得未來畫格，在整體上就是相較於遊戲渲染的巨大優勢，其價值取決於處理方法。我認為它對需要維持時序穩定的調整特別有幫助，而不是只將前瞻視為額外的 GPU 運算時間。

例如，未來原始畫格可以為色彩或影調決策提供資訊，減少逐幀突然變動的可能性。`PrepareFutureOriginal()` 與 `ActivateFutureOriginal()` 檢查時間戳、來源識別、Epoch 與路徑相容性。前瞻有啟用條件，不保證每幀都能取得有用的未來結果。時序處理必須避免混合不相容的場景，或使用舊播放時間軸的結果。

## 4.9 Window-independent processing / 與視窗尺寸分離的處理

Window resizing is mainly an interaction problem for me. I want to switch between windowed and full-screen viewing, or drag the window size, without making video enhancement unnecessarily restart. For supported routes, Edition separates its processing canvas from presentation geometry.

對我而言，視窗縮放主要是操作體驗問題。我希望切換視窗與全螢幕，或拖曳視窗尺寸時，不會使影片強化不必要地重新啟動。在支援的路徑中，Edition 將內部處理畫布與呈現幾何分離。

```mermaid
flowchart LR
    A[Source picture] --> B[Display-fit processing canvas]
    B --> C[Prepared video]
    C --> D[Presentation geometry]
    E[Window resize] --> D
    F[Source or display mode change] --> B
```

`UpdateProcessingResolution()` fits the source aspect ratio inside the display dimensions when available. Otherwise it uses a window-independent source-based size. For display width $W$, height $H$ and effective picture aspect ratio $a$, the unrounded canvas dimensions are:

`UpdateProcessingResolution()` 在可取得顯示尺寸時，將來源長寬比適配至顯示器範圍內；否則使用獨立於視窗的來源基準尺寸。若顯示器寬度為 $W$、高度為 $H$、有效影像長寬比為 $a$，則取整前的畫布尺寸為：

$$w=\min(W,Ha),\qquad h=w/a$$

For eligible running windowed paths, `SetWindowRect()` can defer and coalesce swap-chain resize requests during a continuous drag. A real processing-size change can still reset MFG history, and unsupported routes can require a different recovery path. The fixed canvas is independent of window dimensions, not immutable across all source or display changes.

對符合條件且正在播放的視窗路徑，`SetWindowRect()` 可在連續拖曳期間延後並合併 Swap Chain 尺寸變更要求。真正的處理尺寸變更仍可能重置 MFG 歷史，不支援的路徑也可能需要不同復原方式。固定畫布是指獨立於視窗尺寸，而不是在所有來源或顯示器變更下永遠不變。

## 4.10 Clock recovery / 時鐘復原

The upstream renderer waits for the graph clock to indicate that a sample is due. Edition adds cancellation-aware, bounded waiting in `WaitForRenderTime()`. It checks for lost clock advice and prolonged waits while running; when a clock stall is detected, a fallback uses the estimated source frame duration to continue scheduling. Real pause is handled separately.

The goal of recovery is to prevent indefinite waits. It does not make a stalled external clock accurate, nor does it guarantee perfect audio/video synchronization in every failure state.

原版渲染器等待 Graph 時鐘通知樣本到期。Edition 在 `WaitForRenderTime()` 中加入可取消且有界的等待。在播放期間檢查遺失的時鐘通知與過長等待；偵測到時鐘停滯時，回退機制利用估算的來源畫格時間繼續排程。真正的暫停狀態另行處理。

復原的目標是防止無限等待，並非使停滯的外部時鐘變得精確，也不能保證所有錯誤狀態下皆能完美影音同步。

## 4.11 What to measure / 應量測的項目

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

- [DX11Presentation.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11Presentation.cpp#L83-L208) — processing size and resize policy / 處理尺寸與縮放策略。
- [DX11DepthPrefetch.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11DepthPrefetch.cpp#L454-L510) — future original preparation and activation / 未來原始畫格準備與啟用。

## References / 參考資料

- [Watson, Ahumada & Farrell (1986), *Window of visibility: a psychophysical theory of fidelity in time-sampled visual motion displays*](https://opg.optica.org/josaa/abstract.cfm?uri=josaa-3-3-300) — visual background / 視覺理論背景。
- [Watson (2013), *High Frame Rates and Human Vision: A View through the Window of Visibility*](https://journal.smpte.org/periodicals/SMPTE%20Motion%20Imaging%20Journal/122/2/8/) — visual sampling and display artifacts / 視覺取樣與顯示失真。
- [*A Psychophysical Study Exploring Judder Using Fundamental Signals and Complex Imagery* (2015)](https://journal.smpte.org/periodicals/SMPTE%20Motion%20Imaging%20Journal/124/7/21/) — judder perception / Judder 感知。
- [Library of Congress — MPEG-2 Video Encoding (H.262)](https://www.loc.gov/preservation/digital/formats/fdd/fdd000028.shtml) — codec picture types / 編碼畫格類型。

The visual perception studies are supporting literature for the explanation above, not claims that Edition implements their models or that they were consulted during the original development.

上述視覺感知研究為本文提供理論背景，並不代表 Edition 實作了這些研究模型，或宣稱它們曾在原始開發階段被參考。

- [Microsoft — Reference Clocks](https://learn.microsoft.com/en-us/windows/win32/directshow/reference-clocks)
- [Microsoft — Clock Times](https://learn.microsoft.com/en-us/windows/win32/directshow/clock-times)
- [Microsoft — CBaseRenderer](https://learn.microsoft.com/en-us/windows/win32/directshow/cbaserenderer)

See also / 另見: [Technology Map](Technology-Map)

Previous / 上一章: [03. Video Processing Pipeline](Video-Processing-Pipeline)

Next / 下一章: [05. Frame Generation](Frame-Generation)

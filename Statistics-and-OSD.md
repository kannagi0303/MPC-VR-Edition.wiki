# 25. Statistics and OSD

統計資訊與 OSD

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

Make the processing state understandable without making its display part of the scheduler. Distinguish measured events, planned cadence, resource availability and visual smoothing.

讓處理狀態容易理解，而不讓統計顯示介入排程。區分實測事件、計畫節奏、資源可用性及視覺平滑。

## 25.1 Observability without changing playback / 不改變播放的可觀測性

Edition exposes two different views of the processing system. The compact statistics panel shows measured playback and resource information, plus effective settings and status. The optional corner notice describes active features and the planned MFG cadence. Debug diagnostics and depth/optical-flow overlays provide more detailed inspection. The original MPC-VR statistics remain selectable.

These views are observers, not a second scheduler. Showing statistics should not change which frames are admitted, how temporal weights are calculated or when a frame is presented. The development work EVS01–EVS10 progressively refined the presentation of existing measurements, rather than increasing the amount of GPU work merely to draw a more detailed display.

Edition 提供兩種不同的處理系統資訊：精簡統計面板顯示實測播放與資源資料、有效設定及狀態；選用角落提示描述作用中的功能及計畫 MFG 節奏。除錯診斷及深度／光流疊圖提供進一步檢查。原版 MPC-VR 統計仍可選用。

這些顯示是觀察端，而非第二套排程器。顯示統計不應改變畫格准入、時序權重或呈現時間。EVS01 至 EVS10 的開發逐步改善既有量測的呈現方式，而非只為繪製更詳細資訊增加 GPU 運算。

## 25.2 Measured cadence, target cadence and GPU telemetry / 實測節奏、目標節奏與 GPU 遙測

The source frame rate, MFG output rate and DXGI presentation statistics refer to different events. A nominal rate describes media timing; a generated-frame count describes accepted or presented generated pictures depending on the counter; DXGI Present is not proof of a physical panel refresh. The debug view helps distinguish original-frame losses from generated skips and failed presentations. A transient reading should not be treated as a sustained fault.

On an eligible NVIDIA system the optional NVML sampler obtains GPU, memory controller, decoder and optical-flow engine activity off the Present thread. The sampler declines arbitrary GPU selection on a multi-NVIDIA-GPU system and returns unavailable for stale or unsupported values. The compact `Free (est.)` field multiplies the refresh period by the sampled unused fraction of GPU core activity. It is a heuristic display value, not a measured fence-to-deadline interval, available VRAM or guaranteed usable compute time.

來源幀率、MFG 輸出速率與 DXGI 呈現統計對應不同事件。標稱幀率描述媒體時序；生成畫格計數依計數器代表已接受或已呈現生成畫格；DXGI Present 不證明面板實際刷新。除錯畫面可協助區分原幀遺失、生成幀略過與呈現失敗。瞬間讀值不應視為持續故障。

在符合條件的 NVIDIA 系統上，選用 NVML sampler 於 Present 執行緒之外取得 GPU、記憶體控制器、解碼及光流引擎活動。多 NVIDIA GPU 系統不任意選取 GPU，過期或不支援值回報不可用。精簡的 `Free (est.)` 欄位將刷新週期乘以取樣 GPU 核心未使用比例，這是顯示用估算，不是實測 fence 至期限間隔、可用 VRAM 或保證可用運算時間。

$$
T_{\mathrm{free,est}}=T_{\mathrm{refresh}}(1-U_{\mathrm{GPU}}/100)
$$

| Field / 欄位 | Meaning / 意義 |
| --- | --- |
| GPU / Mem Bus | Sampled GPU core / memory-controller activity; not VRAM occupancy / 取樣 GPU 核心／記憶體控制器活動，非 VRAM 容量 |
| Depth | Published maps per second and measured pack/model/post GPU duration when available / 已發布深度圖速率及可用時的 GPU pack／model／post 時間 |
| DLSS SR | NGX GPU timing when valid, otherwise status / 有效 NGX GPU 時間，否則顯示狀態 |
| DLSS MFG | Current effective multiplier or bypass/error status / 當前有效倍率或略過／錯誤狀態 |
| Enhancement percentages / 強化百分比 | Effective configured strengths, not quality or per-frame success rate / 有效設定強度，非畫質或逐幀成功率 |

## 25.3 Video and analysis timeline / 影片及分析時間軸

The timeline projects retained resources onto a media-time axis relative to the playhead. Video shows ready and queued horizons as described in chapter 20. Depth marks cached result PTS, LUT marks retained eligible parameter resources, and SR Input marks retained compatible RGB inputs. An SR Input mark does not mean SR inference has completed. A mark has nominal source-frame width for visualization; it is not proof that every nearby original has a valid estimate. Known scene cuts appear separately.

EVS03 corrected the mismatch between a slowly refreshed statistics snapshot and the presenter's moving stream clock. On the completed route, `DrawEditionTimeline` uses the stream time and fence already sampled for that presentation, subtracting video delay to obtain the media playhead. It refreshes resource marks using existing CPU metadata, without a new GPU readback. Other paths retain their actual last snapshot instead of inventing scrolling movement.

時間軸將保留資源投影至相對於播放頭的媒體時間軸。Video 顯示第 20 章所述的就緒及排入範圍；Depth 標示快取結果 PTS；LUT 標示保留且符合條件的參數資源；SR Input 標示保留且相容的 RGB 輸入。SR Input 標記不代表 SR 推論已完成。標記使用標稱來源畫格寬度作為視覺表示，不證明鄰近原幀皆有有效估計。已知切鏡另行標示。

EVS03 修正低頻更新統計快照與呈現端移動串流時鐘的落差。在成品路徑中，`DrawEditionTimeline` 使用該次呈現已取樣的 stream time 與 fence，扣除影片延遲得到媒體播放頭。利用既有 CPU metadata 更新資源標記，而不新增 GPU readback。其他路徑保留實際最後快照，不虛構捲動。

```mermaid
flowchart TD
    A[Existing presenter clock and fence] --> B[Relative media-time axis]
    C[Completed queue metadata] --> D[Video ready and queued]
    E[Depth / LUT / SR Input metadata] --> F[Retained sample intervals]
    B --> D
    B --> F
    D --> G[Display-only visual filter]
    F --> G
    H[Known cut PTS] --> I[Rasterized timeline]
    G --> I
```

![Video, depth, LUT and SR Input represent different resource states along media time.](./assets/statistics-resource-timeline.png)

*Video, depth, LUT and SR Input represent different resource states along media time.*

*Video、Depth、LUT 與 SR Input 分別代表媒體時間軸上的不同資源狀態。*

## 25.4 Stable visual bands, truthful measurements / 穩定視覺色帶與真實量測

The user observed that rapidly moving edges and internal boundaries in Depth/LUT tracks were visually uncomfortable even during stable playback. EVS04 tried a bounded one-source-frame frontier hold; EVS05 replaced it with smoothing of both ends of retained runs and video horizons. This is deliberately a display-only change. It does not increase cache availability, move PTS or influence scheduling.

The current visual time constant is 250 ms. Using elapsed media time from the existing presenter clock, the first-order display filter moves the previous relative coordinate toward the target. Short gaps up to a nominal source-frame duration can be merged only in the drawing; large gaps retain visible separation. Empty or disabled rows clear immediately. Backward time, changed axis, first sample or a gap of at least 1 s resets the filter. One-pixel rectangle hold reduces raster rounding oscillation. Cut markers remain exact. Numeric water-level measurements are unchanged.

使用者觀察到即使播放穩定，Depth／LUT 色帶邊緣及內部邊界快速移動仍會造成視覺不適。EVS04 嘗試一個來源畫格範圍的前緣保持；EVS05 改為平滑保留區間兩端及影片範圍。這刻意僅修改顯示，不增加快取可用性、不移動 PTS、不影響排程。

現行視覺時間常數為 250 ms。以既有呈現時鐘的媒體時間差，使用一階顯示濾波使先前相對座標靠近目標。至多一個標稱來源畫格的短缺口只在繪圖中合併；大缺口仍保留可見分離。空白或停用列立即清除。時間倒退、軸改變、首次取樣或至少 1 秒間隔會重置濾波。單像素矩形保持減少光柵取整振盪。切鏡標記保持精確，數字水位量測不變。

$$
\alpha=\frac{\Delta t}{250\ \mathrm{ms}+\Delta t},\qquad x_{\mathrm{visual}}^{\prime}=x_{\mathrm{visual}}+\alpha(x_{\mathrm{target}}-x_{\mathrm{visual}})
$$

| Display color / 顯示色 | Meaning / 意義 |
| --- | --- |
| Bright green `#75D6A4` | Video ready or retained resource / 影片就緒或保留資源 |
| Dark green `#345E4E` | Video queued, or video-ready context on analysis tracks / 影片排入，或分析列上的影片就緒背景 |
| Dark gray `#26313B` | Uncovered, empty or unknown / 未涵蓋、空白或未知 |
| White cut marker / 白色切鏡標記 | Known scene boundary / 已知場景界線 |

The filtered extent is for display only and may lag or lead actual availability; admission uses the actual resource state.

濾波後範圍僅供顯示，可能落後或超前實際可用性；准入仍使用實際資源狀態。

## 25.5 Feature notice and planned FPS / 功能提示與計畫幀率

The corner notice collects observed feature results, with an explicit exception for MFG target cadence. It reports supported successful AI enlargement rather than ordinary window scaling; DLAA at 1:1 does not count as an enlargement. The cadence text is based on nominal media FPS, display refresh and the available/requested multiplier under the existing capability policy. `SetCadence()` rounds the source and bounded target to integer labels and only reports an increase. It is not a measurement of presented FPS.

EVS07 introduced a result-oriented notice; EVS08–09 clarified Auto FPS and planned FPS semantics. `Notice` groups changes for 600 ms and holds the visible result for 5 s after successful drawing. Explicit settings changes may rearm or remove a notice; transient seek, scene cut or fallback does not repeatedly rearm it. The statistics panel takes precedence. The feature indicators are compact observations/latched state, not a per-frame image-quality certification.

角落提示收集已觀察到的功能結果，但 MFG 目標節奏是明確例外。它回報支援且成功的 AI 放大，而非一般視窗縮放；1:1 DLAA 不算放大。節奏文字依標稱媒體 FPS、顯示刷新率及既有能力策略下可用／要求倍率決定。`SetCadence()` 將來源及有界目標取整為整數標籤，只回報提升。這不是實測呈現 FPS。

EVS07 引入結果導向提示，EVS08 至 09 釐清 Auto FPS 與計畫 FPS 語意。`Notice` 聚合變更 600 ms，成功繪製後顯示 5 秒。明確設定改變可重新觸發或移除提示；暫時 seek、切鏡或 fallback 不會反覆觸發。統計面板優先顯示。功能指示為簡潔觀察／鎖定狀態，而非逐幀畫質認證。

$$
f_{\mathrm{target,label}}=\operatorname{round}(\min(f_{\mathrm{source}}m,f_{\mathrm{refresh}}))
$$

For example, a valid 23.976 fps Auto configuration with sufficient multiplier at 60 Hz can display `24fps -> 60fps`, even if some generated frames are skipped during playback.

例如有效 23.976 fps Auto 設定在 60 Hz 且倍率足夠時可顯示 `24fps -> 60fps`，即使播放期間部分生成幀被略過。

## 25.6 OSD drawing cost and validation / OSD 繪製成本與驗證

EVS10 replaced the multiple outline draws with an 80% opaque black backing (alpha 204), one white text group and one green indicator group. The font and rectangle are independently initialized on first eligible use. Font height follows the actual presentation surface: the smaller of height/40 and width/48 is rounded up to an even number and clamped to 18–72 pixels. For a 16:9 surface this gives 18 at 720p, 28 at 1080p and 54 at 2160p. The short notice needs at most three drawing calls rather than the earlier eighteen. This is a draw-call count, not measured GPU overhead.

The EVS05/EVS10 records include randomized timeline cases, synthetic presenter sequences, unchanged geometry reuse and corner layout checks with mock drawing methods. The visual panel's approximate geometry must not be compared as if it were raw timing data. Native GPU timing, actual glyph size and full visual acceptance require the real renderer.

EVS10 將多次描邊繪製改為 80% 不透明黑色底板（alpha 204）、一組白色文字及一組綠色指示文字。字型及矩形於首次符合條件時獨立初始化。字高依實際呈現表面決定：取高度/40 與寬度/48 較小值，向上取偶數並限制在 18 至 72 像素。16:9 表面之 720p、1080p、2160p 分別為 18、28、54。短提示最多三次繪製呼叫，而先前為十八次。這是繪製呼叫數，而非實測 GPU 開銷。

EVS05／EVS10 紀錄涵蓋隨機時間軸案例、合成呈現序列、未改變幾何的重用及 mock 繪製方法中的角落排版檢查。視覺面板近似幾何不能當成原始時序資料比較。原生 GPU 時間、實際字形尺寸及完整視覺驗收仍需真正 Renderer。

## Source code and engineering records / 原始碼與工程紀錄

- [DX11Statistics.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11Statistics.cpp) — Statistics and live timeline / 統計與即時時間軸.
- [VisualStatistics.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/VisualStatistics.h) — Display-only filters / 顯示專用濾波.
- [GpuLoadSampler.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/GpuLoadSampler.h) — Optional NVML telemetry / 選用 NVML 遙測.
- [FeatureOsd.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/FeatureOsd.h) — Result notice and cadence / 結果提示及節奏.
- [DX11FeatureStatus.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11FeatureStatus.cpp) — Observation and drawing / 觀察及繪製.
- [DX11DepthOverlay.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11DepthOverlay.cpp) — Diagnostic overlays / 診斷疊圖.
- [evs03-presenter-clock-timeline.md](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/notes/evs03-presenter-clock-timeline.md) — Presenter time / 呈現端時間.
- [evs04-stable-cache-frontier.md](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/notes/evs04-stable-cache-frontier.md) — Retired frontier approach / 退役的前緣方法.
- [evs05-stable-visual-bands.md](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/notes/evs05-stable-visual-bands.md) — Visual smoothing / 視覺平滑.
- [evs08-auto-fps-notice.md](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/notes/evs08-auto-fps-notice.md) — Target cadence / 目標節奏.
- [evs10-scaled-opaque-osd.md](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/notes/evs10-scaled-opaque-osd.md) — Scaled backing and validation / 縮放底板及驗證.

Previous / 上一章: [24. VR Projection](VR-Projection)

Next / 下一章: [26. Research and Validation](Research-and-Validation)

# 20. Lookahead and Video Buffer

前瞻處理與影片緩衝

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

Use video that has already arrived to prepare useful work ahead of its presentation deadline. Distinguish queued resources from the contiguous GPU-ready prefix, and correct producer stalls instead of simply enlarging the buffer.

利用已抵達的影片資料在呈現期限前準備有用運算。區分已排入佇列的資源與連續 GPU 就緒區間，並修正生產端阻塞，而非只是擴大緩衝。

## 20.1 Video as a source of future information / 影片提供的未來資訊

A game normally produces its next image in response to simulation and user input. A recorded video has already been produced. If the decoder and source can supply samples early, the renderer can process them before their presentation deadlines. This creates opportunities to prepare DLSS inputs, estimate depth, analyze color, and generate intermediate pictures without moving the display schedule. It also allows some algorithms to use observations from both sides of a target frame.

DirectShow normally schedules samples against stream time derived from the graph reference clock [1,2]. Edition separates the time at which a sample is received and processed from the time at which its result is presented. This is renderer-side buffering of decoded and processed video, not a network download buffer, a replacement audio clock, or a promise that future frames are available on every stream.

The development goal is to make more information and processing time available while maintaining smooth playback, original-frame priority, and responsive seeking, resizing and stopping. The available lead is a resource, not a reason to delay an original until all optional work finishes.

遊戲通常依模擬結果與使用者操作產生下一張影像；已錄製的影片則早已完成製作。如果解碼器與來源能提前交付樣本，Renderer 就可以在呈現期限之前處理它們。這讓 DLSS 輸入、深度估計、色彩分析及中間畫格生成能提前準備，而不必移動顯示時程。部分演算法也因此能使用目標畫格前後的觀察資料。

DirectShow 通常依 Filter Graph 參考時鐘所衍生的串流時間排程樣本 [1,2]。Edition 將樣本接收與處理時間，和處理結果的呈現時間分離。這是 Renderer 端已解碼及處理影片的緩衝，而非網路下載緩衝、替代音訊時鐘，也不保證每種串流都有未來畫格可用。

開發目標是取得更多資訊與處理時間，同時保持流暢播放、原幀優先及 seek、縮放、停止的反應速度。可用前瞻時間是一項資源，而不是等待所有選用工作完成才交付原幀的理由。

## 20.2 Producer, completed queue and presenter / 生產端、成品佇列與呈現端

The completed-frame queue belongs to the presenter rather than to MFG. A progressive NV12 SDR source on the supported BGRA8 D3D11 output route can use the queue even when MFG is disabled, including a source already running at the display rate. The eligibility check also requires a valid clock, device, picture and window geometry. Interlacing, HDR, incompatible output formats and active depth or motion overlays are among the exclusions in `CanBufferCompletedSample()`. Unsupported cases retain the existing playback routes.

An original may be staged in the decoder-delivery worker, processed into a video-only canvas, or admitted through the synchronous input route. MFG can produce a pending batch of phases. Composition moves eligible results into the completed queue as independently owned textures with due times and fence values. The presenter uses the current stream time and checks GPU completion before consuming the queue. A pending generation batch is not itself a completed presentation frame.

成品畫格佇列屬於呈現端，而不是 MFG。在支援的 BGRA8 D3D11 輸出路徑中，逐行 NV12 SDR 來源即使未啟用 MFG，仍可使用成品佇列，包括已達顯示器刷新率的來源。准入檢查也要求有效的時鐘、裝置、畫面與視窗幾何。`CanBufferCompletedSample()` 排除交錯掃描、HDR、不相容輸出格式及啟用深度或光流疊圖等情況。不支援的情形沿用既有播放路徑。

原幀可能在解碼交付 worker 中暫存、處理至獨立影片畫布，或透過同步輸入路徑准入。MFG 可產生尚待完成的相位批次。合成將符合條件的結果移入成品佇列，成為獨立持有、附有呈現期限及 fence 值的材質。呈現端依目前串流時間及 GPU 完成狀態消費佇列。尚待生成的批次本身不是已完成的呈現畫格。

```mermaid
flowchart TD
    A[Decoder sample with PTS] --> B[Admission and optional early analysis]
    B --> C[Process original]
    C --> D{MFG route?}
    D -->|Yes| E[Pending generation batch]
    E --> F[Compose eligible phases and original]
    D -->|No| F
    F --> G[Completed textures with due times and fences]
    G --> H[Presenter]
    I[DirectShow stream clock] --> B
    I --> H
    H --> J[Display]
```

## 20.3 Bounded lead and actual ready water level / 有界前瞻與實際就緒水位

`CompletedLead` is 2 seconds and `CompletedStartupLead` is 250 ms in this baseline. These are maximum admission leads for source samples (with video delay included), not fixed delays added to every frame, nor guaranteed minimum ready reserves. The admission check also rejects new work when the completed queue reaches 256 entries, when the GPU fence backlog exceeds eight, or when deadline, bank or memory constraints prevent safe processing. Admission may resume on a later retry. The startup lead is not an unconditional instruction to wait for 250 ms of frames.

Let $s$ be stream time, $d_i$ the due time of queued entry $i$, $f_i$ its completion fence and $F$ the completed fence snapshot. `GetCompletedBufferTime()` counts the leading prefix of entries whose due times are strictly increasing and whose fences have completed. Let $k$ be the length of that prefix. The reported horizons (100 ns units) are:

此基準中的 `CompletedLead` 為 2 秒，`CompletedStartupLead` 為 250 ms。這些是來源樣本的最大准入前瞻（包含影片延遲），不是每張畫格固定增加的延遲，也不保證最小就緒儲備。成品佇列達 256 項、GPU fence 差值超過八，或期限、bank、記憶體限制不允許安全處理時，准入檢查也會阻止新工作，之後可重試。啟動前瞻上限不是無條件要求先等待 250 ms 的成品畫格。

令 $s$ 為串流時間、$d_i$ 為佇列第 $i$ 項的呈現期限、$f_i$ 為其完成 fence、$F$ 為 GPU 已完成 fence 的快照。`GetCompletedBufferTime()` 從佇列前端計算呈現時間嚴格遞增且 fence 已完成的連續前綴。令 $k$ 為該前綴的長度。回報的時間範圍（100 ns 為單位）如下：

$$
Q=\max(0,\max_i(d_i-s)),\qquad R=\max(0,\max_{1\leq i\leq k}(d_i-s))
$$

An empty set contributes zero. The prefix stops at the first unordered or unfinished entry. A later signaled texture does not bypass the earlier entry in this measurement. Strictly increasing due times do not, by themselves, prove that every display refresh has a picture; therefore this is an ordered ready horizon rather than a proof of gap-free playback. `CompletedBufferAudit` is a diagnostic cross-check of signaled, ordered-ready and queued extents, not another admission authority.

空集合貢獻為零。前綴在第一個時間順序異常或 GPU 尚未完成的項目停止。後方已完成的材質不能在此量測中跨過前方項目。期限嚴格遞增本身不證明每個刷新時槽皆有畫格，因此這是有序就緒的時間範圍，而非無缺格播放的證明。`CompletedBufferAudit` 用於診斷已完成、有序就緒及已排入的範圍差異，不是另一個准入控制器。

```mermaid
flowchart LR
    A[Ready A] --> B[Ready B] --> C[Unfinished C] --> D[Ready D] --> E[Queued E]
    B --> R[Ready horizon ends here]
    E --> Q[Queued horizon ends here]
```

![The queued horizon may extend beyond the first unfinished frame; the ready horizon stops there.](./assets/ready-vs-queued.png)

*The queued horizon may extend beyond the first unfinished frame; the ready horizon stops there.*

*排入佇列範圍可能超過第一張尚未完成畫格；就緒範圍則在該處停止。*

## 20.4 GPU memory and texture ownership / GPU 記憶體與材質所有權

Buffering finished 4K images is expensive even when inference uses small inputs. `TextureBytes()` estimates BGRA8 storage by aligning the row pitch to 256 bytes and the total to 64 KiB. Let $W,H$ denote the dimensions. The estimate is:

即使模型使用低解析度輸入，緩衝已完成的 4K 影像仍需要大量記憶體。`TextureBytes()` 將 BGRA8 列寬對齊 256 bytes、總量對齊 64 KiB。令 $W,H$ 為尺寸，估計值為：

$$
T=65536\left\lceil\frac{256\lceil4W/256\rceil H}{65536}\right\rceil
$$

| Example / 範例 | Estimated size / 估計大小 | 120 textures / 120 張材質 |
| --- | ---: | ---: |
| 1920 × 1080 BGRA8 | 7.9375 MiB | 952.5 MiB |
| 3840 × 2160 BGRA8 | 31.6875 MiB | 3802.5 MiB |

120 is an illustration for two seconds at 60 frames per second, not a fixed queue allocation. Driver allocations, source textures, generated banks and model resources have separate costs. The renderer queries `IDXGIAdapter3::QueryVideoMemoryInfo` [3] and normally updates its budget at most every 250 ms. The completed pool limit is capped at 4096 MiB and half the reported budget, also accounting for retained allocations, memory pressure and half of available headroom after a 256 MiB reserve. If the budget is unavailable the baseline uses a conservative 256 MiB limit and restricts overlap. This is different from a guaranteed 4 GiB allocation or an estimate of total renderer usage.

Recycling only becomes safe after the relevant fence completes, including the last back-buffer read. Matching reclaimable textures can be reused; incompatible reclaimable textures can be released. Up to four free textures may be retained subject to the pool-size condition. Generated bank output remains owned by the pending batch until composed or retired; a signaled producer fence alone does not permit overwriting data that the presenter still needs.

120 張是 60 FPS、兩秒的示例，而非固定配置的佇列。驅動配置、來源材質、生成 bank 與模型資源另有成本。Renderer 透過 `IDXGIAdapter3::QueryVideoMemoryInfo` [3] 查詢預算，通常最多每 250 ms 更新一次。成品池上限受 4096 MiB、回報預算的一半，以及已保留配置、記憶體壓力與扣除 256 MiB 儲備後一半的可用餘裕共同限制。無法取得預算時，基準使用保守的 256 MiB 上限並限制重疊處理。這不同於保證配置 4 GiB，也不等於 Renderer 總使用量。

只有相關 fence 完成後（包括最後一次 back-buffer 讀取）才能安全回收。相容且可回收的材質可重用，不相容的則可釋放。符合池容量條件時最多保留四張可回收材質。生成 bank 輸出在合成或退役前仍由待處理批次持有；生產端 fence 已完成並不表示可覆寫呈現端仍需要的資料。

## 20.5 Using time that already exists / 使用既有的可用時間

The source delivery path can use a max-lead wait to prepare the active original. `PrepareEarlyOriginal()` and `ServiceEarlyOriginal()` capture or complete eligible depth, LUT and SR-related inputs while admission is blocked by the existing lookahead limit. When the staged delivery worker actually has the next original, `PrepareFutureOriginal()` can prepare it too. It never waits for a nonexistent successor just to complete a temporal window.

The original-color staging route is restricted to stable local-file playback, a valid original sample, normal rate, supported SDR, a ready color model and compatible geometry. The queue retains the media sample reference rather than always cloning a decoder surface; DirectShow allocator ownership must be respected [4]. It applies bounded backpressure when the pending slot is occupied. Other routes drain staging and use the existing delivery path. Pause, seek, format change and cancellation are not treated as normal steady-state staging opportunities.

早期來源交付可利用最大前瞻等待期間提前準備目前原幀。`PrepareEarlyOriginal()` 與 `ServiceEarlyOriginal()` 在既有前瞻上限阻擋准入時，擷取或完成符合條件的深度、LUT 及 SR 相關輸入。暫存 worker 確實取得下一個原幀時，也可由 `PrepareFutureOriginal()` 提前準備。它不會為了填滿時序視窗而等待尚不存在的下一幀。

原幀色彩暫存路徑僅適用於穩定本地檔案播放、有效原幀樣本、正常倍速、支援的 SDR、模型已就緒且幾何相容的情況。佇列保留媒體樣本參考而不是一律複製解碼材質，必須遵守 DirectShow 配置器的所有權 [4]。待處理槽被占用時施加有界背壓。其他路徑先排空暫存，再沿用既有交付路徑。暫停、seek、格式改變及取消不屬於一般穩態暫存機會。

**Development build · 2026-12-22 / 開發版，尚未發布**

**Deadline / 截止時間** — The queue targets 2 s, with a 0.25 s startup target. The analysis window is capped at 1.85 s. The first draw freezes the available grade. A missing curve stays neutral. The model can recover after startup or a low buffer. / 兩秒是目標水位，啟動目標僅 0.25 秒。分析上限 1.85 秒，首次繪製就固定當下可用結果，缺少曲線則保持中性。啟動或低水位造成空白調色時，後續可重新分析。

At 23.976 fps a full two seconds spans roughly 48 originals. Typical samples cover the first 0.751 s for tone and 0.667 s for LUTs. The spare time absorbs readback and inference delays. Individual shots may end sooner. The two-second target does not guarantee 48 available pictures.

以 23.976 fps 計，兩秒約有 48 張原始畫格。順利時，影調取樣涵蓋前 0.751 秒，LUT 候選涵蓋前 0.667 秒。剩餘時間可吸收回讀和推論延遲，也可能先遇到下一個切點。

Matching geometry uses a fused output draw. Resizing may need a scratch texture. At 352×192, two snapshots per original can add about 50 MiB over 48 originals. Direct playback outside the completed queue, projection and diagnostic paths can retain earlier behavior. / 尺寸吻合時融合至輸出，縮放時可能多用中間貼圖。48 張原圖的深度與遮罩快照估計額外約 50 MiB。未走成品佇列、投影及診斷等路徑仍可能沿用原流程。

## 20.6 Water-level regressions and engineering history / 水位回歸與工程演進

During November 2026 development, resizing or resuming playback could cause the ready horizon to fall gradually to zero before recovering. A video could still appear to play while generated phases were skipped. The useful observation was the sustained decline and recovery pattern, not a single statistic screenshot. The following summarizes recorded experiments; it does not assert every historical diagnosis was independently confirmed on all hardware.

2026 年 11 月開發期間，縮放或恢復播放後曾出現就緒水位逐漸下降至零再回補。影片可能表面仍在播放，但生成相位被略過。值得關注的是持續下降及回補的型態，而非單張統計截圖。下表整理當時實驗紀錄，不表示每項歷史診斷都已在所有硬體獨立確認。

| Experiment / 實驗 | Observation and decision / 觀察與決定 |
| --- | --- |
| November 18: resize surfaces / 縮放材質 | A display-sized reusable SVDLUT scratch surface removed repeated window-size allocations; the author reported the ready level almost stopped dropping in that test. / 以顯示尺寸重用 SVDLUT 暫存材質，消除反覆依視窗尺寸配置；作者回報該輪水位幾乎不再下降。 |
| November 19: second MFG batch / 第二批 MFG | Restored overlap on the upscale-before-MFG asynchronous route; several short playback tests no longer bottomed out. / 恢復先升頻的非同步 MFG 重疊准入；數部影片的短期實播未再觸底。 |
| November 22: B-Audit-11 | Ordinary resizing and seek improved; four or five rapid resizes could still temporarily lose MFG. / 一般縮放及 seek 改善，短時間連續四五次縮放仍可能暫時失去 MFG。 |
| B12 and B13 | Low-water gating and early-original enqueue with a still-owned pending bank caused regressions; both were rolled back. / 低水位門檻與仍持有 bank 的原幀提前入列造成回歸，兩者均撤回。 |
| B14 design / 設計 | Identify original ownership and generated bank lifetime as separate problems. This record was a proposal, not proof that B14 shipped. / 辨識原幀所有權與生成 bank 生命週期為不同問題；此紀錄為提案，並非 B14 已正式實作的證明。 |

The important lesson is that enlarging a queue cannot fix a blocked producer, an unnecessary resource rebuild, or a bank that cannot be safely released. A buffer drains whenever the effective production horizon fails to keep up with the clock. An apparently healthy queued extent can hide a fence or ordering bottleneck.

重要的經驗是：加大佇列無法解決生產端阻塞、不必要的資源重建或無法安全釋放的 bank。當有效生產時間範圍無法跟上時鐘，緩衝便會下降。看似充足的排入範圍也可能掩蓋 fence 或順序瓶頸。

## 20.7 Admission, fairness and geometry / 准入、公平性及幾何

The pinned code contains later, narrowly scoped safeguards. Before reusing an MFG bank, `CompletedOverlapBlock()` checks protected groups, capacity, pending phases, deadlines and memory. The second upscale-before-MFG batch has a limited overlap exception; it does not bypass ownership. During resize, pending targets that all match the fixed processing canvas can continue under the normal resource rules. Window-sized, mixed or incompatible queues retain the geometry gate.

`TryResizeBankRecovery()` first tries normal composition. Only resize recovery with genuine slot or bank pressure and less than the 250 ms ready reserve may try the original-priority recovery. The reserve is an emergency floor for that decision, not a new target. When a successful Present takes at least half a refresh interval, `CompletedPresentFairness` can grant one bounded producer opportunity. It retains a four-fast-present hysteresis and does not waive the GPU, memory or bank gates. These are responses to scheduling contention, not mechanisms that change playback speed.

Late generated phases may be retired at composition or presentation. The completed presenter can drop a generated frame when a newer eligible picture or a near-due original needs the refresh. The original phase is distinguished from generated phases; the design prioritizes original frames, subject to existing playback discontinuity and fallback behavior. See [Frame Timing and Presentation](Frame-Timing-and-Presentation) and [Frame Generation](Frame-Generation).

固定版本包含後續較精確的保護。`CompletedOverlapBlock()` 在重用 MFG bank 前檢查受保護批次、容量、待處理相位、期限及記憶體。先升頻再 MFG 的第二批具有有限重疊例外，但不會跳過所有權。縮放時，若所有待處理目標均符合固定處理畫布，可在一般資源規則下繼續。視窗尺寸、混合或不相容佇列保留幾何門檻。

`TryResizeBankRecovery()` 先嘗試正常合成。只有縮放恢復期間確實遇到 slot 或 bank 壓力，且就緒儲備低於 250 ms 時，才可嘗試原幀優先的恢復方式。此儲備是該決策的緊急下限，不是新的水位目標。成功的 Present 耗時至少半個刷新週期時，`CompletedPresentFairness` 可提供一次有界生產機會，保留四次快速 Present 的遲滯，但不免除 GPU、記憶體或 bank 門檻。這些是排程競爭的處理方式，而不是改變播放速度的機制。

過期生成相位可在合成或呈現時退役。較新的合格畫格或接近期限的原幀需要刷新時，成品呈現端可略過生成幀。原幀相位與生成相位區分，設計優先保留原幀，仍受既有播放不連續及退化行為約束。參閱 [畫格時序與呈現](Frame-Timing-and-Presentation) 與 [補幀](Frame-Generation)。

## 20.8 Validation and boundaries / 驗證與界線

The meaningful test is sustained ready video under ordinary playback, single and repeated window changes, pause/resume, seek, startup, file switching, changing cadence and memory pressure. Compare ready and queued horizons, original and generated presentation counts, fence backlog, bank ownership, resource recreation, and time to recover. A paused zero water level or isolated variation is not itself a failure. A full queue is not proof of smooth presentation; the clock and actual presentation intervals matter.

A local file may have substantial lead, but a live stream can only provide already delivered samples. Some configurations use the legacy presenter instead of the completed queue. Optional lookahead analysis must be skipped or fall back when data is unavailable. The historical playback observations cover short tests; long-duration stability and route coverage remain separate acceptance tasks.

有效的驗證應涵蓋一般播放、單次與連續視窗變動、暫停恢復、seek、啟動、換片、變動節奏及記憶體壓力。比較就緒與排入範圍、原幀與生成幀呈現數、fence 積壓、bank 所有權、資源重建及恢復時間。暫停時水位為零或單次波動本身不是失敗。滿佇列也不證明呈現流暢，仍需觀察時鐘及實際呈現間隔。

本地檔案可能具備較多前瞻，但直播串流只能供應已交付的樣本。部分設定使用既有呈現路徑而非成品佇列。資料不可用時，選用前瞻分析必須略過或退化。歷史播放觀察涵蓋短期測試；長時間穩定性及各路徑的覆蓋仍為獨立驗收項目。

## Source code / 原始碼

- [DX11VideoProcessorCompletedFrames.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DX11VideoProcessorCompletedFrames.cpp) — Completed queue, ownership, admission and presenter / 成品佇列、所有權、准入與呈現端.
- [DX11EditionState.inc](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11EditionState.inc) — Lead constants / 前瞻常數.
- [CompletedBufferPolicy.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/CompletedBufferPolicy.h) — Resize recovery and fairness / 縮放恢復及公平性.
- [CompletedBufferAudit.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/CompletedBufferAudit.h) — Diagnostic audit / 診斷稽核.
- [VideoRendererScheduling.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/VideoRendererScheduling.cpp) — Source delivery and bounded waits / 來源交付與有界等待.
- [DX11DepthPrefetch.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11DepthPrefetch.cpp) — Early and future preparation / 提前及未來準備.
- [DX11Presentation.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11Presentation.cpp) — Processing canvas and geometry / 處理畫布及幾何.
- [DecodedFrameLookahead.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Depth/DecodedFrameLookahead.cpp) — Staged source delivery / 來源交付暫存.
- [DX11VideoProcessorMfg.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DX11VideoProcessorMfg.cpp) — Generation phases and batches / 生成相位與批次.
- Development records (November 18–22, 2026): 修改與評估流程, 實作時序統計實驗, B14_MFG_RESOURCE_OWNERSHIP_DESIGN.md. Historical notes, not current implementation contracts. / 開發紀錄，非現行實作契約。

## References / 參考資料

1. Microsoft. [Overview of Data Flow in DirectShow](https://learn.microsoft.com/en-us/windows/win32/directshow/overview-of-data-flow-in-directshow).
2. Microsoft. [Clock Times](https://learn.microsoft.com/en-us/windows/win32/directshow/clock-times).
3. Microsoft. [DXGI_QUERY_VIDEO_MEMORY_INFO](https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_4/ns-dxgi1_4-dxgi_query_video_memory_info).
4. Microsoft. [About Media Samples and Allocators](https://learn.microsoft.com/en-us/windows/win32/directshow/about-media-samples-and-allocators).

Previous / 上一章: [19. Depth-aware Enhancement](Depth-aware-Enhancement)

Next / 下一章: [21. Temporal Processing](Temporal-Processing)

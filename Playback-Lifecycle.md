# 23. Playback Lifecycle

播放生命週期

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

Treat startup, seek, resize, media change and shutdown as part of the viewing experience. Cancel obsolete work promptly while preserving resource lifetime until outstanding GPU operations can safely finish.

將啟動、定位、縮放、換片及退出納入觀看體驗。迅速取消過期工作，同時維持資源生命週期，直到尚未完成的 GPU 運算可以安全結束。

## 23.1 Playback is a lifecycle, not a render loop / 播放是一個生命週期，而非單純渲染迴圈

Edition is a DirectShow renderer. A playback session can pass through stopped, paused, running, flushing and segment transitions. The video processor can also encounter a device, output format or processing-route change. A normal render loop is only one part of this system. Every asynchronous analysis job, texture and scheduled picture needs a defined lifetime across these transitions.

During development, changing media or closing MPC-BE could sometimes take several seconds. The developer observed that this did not occur with the EVR route in the same use case. The initial engineering question was which renderer waits held up the player, not whether the AI model could be made to finish faster. SR, MFG, depth, LUT initialization, scheduling and delivery were examined as distinct paths.

Edition 是 DirectShow Renderer。一次播放可經過停止、暫停、執行、flush 及 segment 轉換；影片處理器也可能遇到裝置、輸出格式或處理路由變動。一般渲染迴圈只是系統的一部分，每項非同步分析工作、材質及已排程畫格皆需具有跨越這些轉換的明確生命週期。

開發期間，更換影片或關閉 MPC-BE 有時需要數秒。開發者觀察到相同使用情況下 EVR 路徑不會出現此現象。最初的工程問題是 Renderer 哪些等待拖延播放器，而非如何讓 AI 模型更快完成。SR、MFG、深度、LUT 初始化、排程及交付各自受到檢查。

## 23.2 Startup and optional preparation / 啟動與選用準備

Play first is the default startup policy. Playback begins while selected extended features prepare; supported features become active when ready. Wait for Extended deliberately prepares enabled SR/MFG before normal playback when applicable. MFG still needs a valid source pair. The startup overlay indicates initialization before the first successful presentation; the result notice reports the later activation of supported features.

Cold initialization may include shader compilation, device resources, native graph compilation, model weights or NGX warmup. Asynchronous preparation can keep this cost away from the interactive path, but it cannot make the cost disappear. The accepted design avoids reinitializing an unaffected model simply because another setting changes.

Play first 為預設啟動策略：播放開始時，所選擴充功能可同時準備，在支援條件下就緒後啟用。Wait for Extended 則在適用時於一般播放前準備已啟用 SR／MFG；MFG 仍須具備有效來源畫格對。啟動疊圖表示首次成功呈現前的初始化狀態；結果提示則回報支援功能之後的啟用。

冷啟動可能包含 Shader 編譯、裝置資源、原生圖編譯、模型權重或 NGX warmup。非同步準備可讓互動路徑避開部分成本，但不能消除成本。已接受的設計避免因其他設定改變而重新初始化不受影響的模型。

## 23.3 Permanent cancellation tickets / 永久取消票證

The `PlaybackCancellation` object supplies a shared ticket containing an atomic cancellation flag and a manual-reset event. `Cancel()` marks the active ticket and signals the event. Restart creates a new ticket, exchanges it under a mutex and cancels the old ticket before another caller can observe the new one. It never resets the old event. A worker holding an old reference therefore cannot become valid again when a new source starts.

`CancelEditionDelivery()` is called before the input Receive lock or RendererLock on the relevant stop/flush paths. It signals delivery and lookahead cancellation. This ordering is important: a worker waiting for a presentation deadline should be woken before the control thread waits for the lock the worker may need to release. `WaitForRenderTime()` includes bounded checks and the cancellation event; clock advise loss and a stalled clock are handled separately from normal pause.

`PlaybackCancellation` 提供含原子取消旗標與手動重置事件的共用票證。`Cancel()` 標記有效票證並發出事件訊號。Restart 建立新票證，在 mutex 保護下交換，並在其他呼叫端能看到新票證前取消舊票證。不會重置舊事件，因此持有舊引用的 worker 不會因新片源啟動而重新有效。

`CancelEditionDelivery()` 於相關 stop／flush 路徑取得輸入 Receive lock 或 RendererLock 之前呼叫，通知交付與前瞻取消。此順序很重要：等待呈現期限的 worker 應先被喚醒，再讓控制執行緒等待可能需要 worker 釋放的鎖。`WaitForRenderTime()` 包含有界檢查及取消事件；時鐘 advise 遺失、時鐘停滯與一般暫停分開處理。

```mermaid
flowchart TD
    A[Stop or flush request] --> B[Cancel old ticket and wake waits]
    B --> C[Acquire renderer lock]
    C --> D[Invalidate epoch and clear queues]
    D --> E{Terminal Stop?}
    E -->|Yes| F[Fast retirement where safe]
    E -->|No| G[Reset timeline history]
    F --> H[New playback]
    G --> I[EndFlush if still active]
    H --> J[New cancellation ticket]
    I --> J
```

## 23.4 Seek, pause, stop and NewSegment / 定位、暫停、停止與新 Segment

Pause is not terminal teardown. When entering pause from running, the completed backbuffer is invalidated for redraw as needed. A fresh pause/run from stopped begins a new playback generation. Flush invalidates the completed epoch, source time and queues, and resets model history. In `FlushEdition`, real Stop additionally calls fast MFG/depth/VE retirement, whereas ordinary seek retains the history-reset route. EndFlush cannot restart a stopped graph by accident.

FIX26 corrected an explicit timeline boundary: DirectShow NewSegment can arrive without a preceding flush. Clearing only completed frames would leave the old legacy MFG worker, prepared picture or queue capable of presenting invalid old PTS. The corrected hook tests the legacy thread, prepared frame, fallback and queue occupancy, stops the legacy route outside its queue mutex, resets healthy MFG history and clears auto timing/input-mode state. This is source-proven prevention of a stale ownership path, not a measured NewSegment failure reproduced on Windows.

暫停不是終止性清理。從執行進入暫停時，成品 backbuffer 依需要失效以供重繪。由停止進入新的暫停／執行會建立新播放世代。Flush 使成品 epoch、來源時間及佇列失效，並重置模型歷史。在 `FlushEdition` 中，真正 Stop 額外呼叫 MFG／深度／VE 快速退休，一般 seek 則保留歷史重置路徑。EndFlush 不能意外重新啟動已停止的 Graph。

FIX26 修正明確時序界線：DirectShow NewSegment 可在未先 flush 的情況下到達。若只清除成品畫格，舊 legacy MFG worker、已準備畫格或佇列仍可能呈現無效舊 PTS。修正接點檢查 legacy 執行緒、已準備畫格、fallback 及佇列占用，在 queue mutex 外停止 legacy 路徑，重置正常 MFG 歷史並清除 auto timing／輸入模式狀態。這是原始碼證實的舊所有權路徑防範，而非在 Windows 重現並量測的 NewSegment 故障。

## 23.5 Fast shutdown without unsafe destruction / 快速退出而不進行不安全銷毀

A running GPU dispatch or model initialization cannot be assumed cancellable. Fast retirement separates the player's interactive stop path from eventual resource destruction. MFG can retire unsafe in-flight sessions and warmup work; the depth GPU worker and SVDLUT ModelWorker have their own retirement mechanisms. Where the implementation allows asynchronous retirement, it preserves ownership of resources and pins the renderer module when needed so worker code remains valid. Completed work is reaped later through the existing retirement paths.

A retired job must not publish into a new timeline or reuse memory still referenced by a device. Fast exit is not killing a worker, forcibly freeing a GPU texture or detaching a thread that still uses renderer-owned objects. A fallback join or driver wait may still be required when retirement is unsafe. This is a latency-reduction design, not a real-time guarantee of zero milliseconds to close.

不能假定已執行的 GPU dispatch 或模型初始化可以取消。快速退休將播放器的互動停止路徑與最終資源銷毀分離。MFG 可退休仍不安全的在途 session 及 warmup；深度 GPU worker 與 SVDLUT ModelWorker 也有各自的退休機制。在實作允許非同步退休時，保留資源所有權並在需要時固定 Renderer module，確保 worker 程式碼仍有效。已完成工作經既有退休路徑於後續回收。

退休工作不得發布至新時間軸，也不得重用裝置仍引用的記憶體。快速退出並非強制殺死 worker、強制釋放 GPU 材質或分離仍使用 Renderer 物件的執行緒。無法安全退休時可能仍須 join 或等待驅動。這是降低延遲的設計，而非保證零毫秒關閉的即時契約。

![Logical cancellation prevents obsolete publication; physical resources survive until safe retirement.](./assets/cancellation-retirement.png)

*Logical cancellation prevents obsolete publication; physical resources survive until safe retirement.*

*邏輯取消阻止過期結果發布；實體資源則保留至可以安全退休。*

## 23.6 Geometry, route changes and retained ownership / 幾何、路由變動與保留所有權

An ordinary window resize should not rebuild the analysis/model domain if the internal display-fit canvas remains suitable. Chapter 20 describes the buffer recovery work and chapter 22 the resource reuse rules. A real format change, output-domain change or device reset has stronger invalidation requirements than a resize. In-timeline fallback is also different from invalidating an entire segment: retained originals may still need presentation when switching a supported processing route.

The Phase 4 closeout covers the accepted normal SDR workflow. HDR metadata ownership, Dolby Vision discovered inside CopySample, internal VP rebuilds, settings-triggered legacy drains, legacy EOS and device/presenter failures were recorded as separate unverified boundaries. An unconditional queue clear on every transition could discard acknowledged originals or invalidate a target still being composed. It is intentionally not a general fix.

若內部 display-fit 畫布仍適合，一般視窗縮放不應重建分析／模型域。第 20 章說明緩衝恢復，第 22 章說明資源重用規則。真正的格式變動、輸出域變動或裝置重置比縮放有更嚴格的失效需求。同一時間軸內的 fallback 也不同於使整個 segment 失效：切換支援的處理路徑時，已保留原幀可能仍需呈現。

Phase 4 收斂涵蓋已接受的一般 SDR 工作流程。HDR metadata 所有權、CopySample 內發現的 Dolby Vision、內部 VP 重建、設定觸發的 legacy drain、legacy EOS 及裝置／呈現端故障均記錄為獨立未驗證界線。每次轉換都無條件清空佇列可能丟棄已確認原幀或使仍在合成的目標失效，因此刻意不將其視為通用修正。

## 23.7 Lifecycle verification / 生命週期驗證

The historical work used entry-first diagnostics for slow exit, then tested cancellation, deferred initialization, worker retirement and normal playback. The developer reported improved exit responsiveness on ordinary media switches and closes. The FIX26 note records 1,026 mocked segment scenarios per compiler, including active and idle legacy routes. These tests validate the extracted control logic; they do not execute real driver work.

A native acceptance matrix must include cold start, stop during warmup, switching media, seek, pause/resume, end-of-stream, repeated resize, device recreation and settings changes. Measure time to player responsiveness separately from eventual GPU resource retirement. A successful short clip is not full lifecycle coverage.

歷史工作使用入口優先的診斷追查退出延遲，再測試取消、延後初始化、worker 退休及一般播放。開發者回報一般換片及關閉的反應速度改善。FIX26 筆記記錄每個編譯器 1,026 組模擬 segment 情境，包括有效及閒置 legacy 路徑。這些測試驗證擷取的控制邏輯，不執行真正驅動運算。

原生驗收矩陣須包含冷啟動、warmup 中停止、換片、seek、暫停恢復、EOS、連續縮放、裝置重建及設定變動。播放器恢復互動的時間應與 GPU 資源最終退休時間分開量測。短片成功不能代表完整生命週期覆蓋。

## Source code and engineering records / 原始碼與工程紀錄

- [PlaybackCancellation.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/PlaybackCancellation.h) — Cancellation tickets / 取消票證.
- [VideoRendererScheduling.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/VideoRendererScheduling.cpp) — Bounded waits / 有界等待.
- [VideoRendererLifecycle.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/VideoRendererLifecycle.cpp) — Graph transitions / Graph 轉換.
- [DX11Lifecycle.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11Lifecycle.cpp) — History and retirement / 歷史及退休.
- [Session.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/Session.cpp) — NGX retirement / NGX 退休.
- [DepthGpu.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Depth/DepthGpu.cpp) — Depth worker retirement / 深度 worker 退休.
- [SvdLutModel.inc](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/SvdLutModel.inc) — LUT worker retirement / LUT worker 退休.
- [FastExitTiming.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/FastExitTiming.h) — Historical exit diagnostics / 退出診斷.
- [ve01-fix26-phase4-closeout.md](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/notes/ve01-fix26-phase4-closeout.md) — Segment boundary and unverified cases / Segment 界線及未驗證情境.

Previous / 上一章: [22. Performance Optimization](Performance-Optimization)

Next / 下一章: [24. VR Projection](VR-Projection)

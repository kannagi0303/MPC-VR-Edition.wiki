# 22. Performance Optimization

效能最佳化

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

Optimize the full playback route instead of maximizing one isolated feature. Favor source-resolution analysis, fused shading, valid resource reuse and bounded optional work, while keeping frame and GPU ownership correct.

最佳化完整播放路徑，而非單獨追求某一功能的極限。優先採用來源或低解析度分析、融合 Shader、有效資源重用及有界選用運算，同時維持畫格與 GPU 所有權正確。

## 22.1 Optimize the complete route / 最佳化整條路徑

Edition combines processing stages with different cost profiles. The objective is sustained presentation at the display cadence rather than the highest isolated inference rate. A saved shader call is useful only if it does not compromise color, timing or resource ownership. A high GPU utilization value does not by itself show whether the renderer meets deadlines. The original upstream renderer remains the foundation, so optimizations must respect its device, format and presentation boundaries.

The project explored native D3D12 output and later retained the D3D11 head and tail with D3D12 generation. The design favors demonstrated usefulness instead of moving every operation to the newest API. The native DirectML work similarly simplified model deployment without implying that every model or GPU is equally fast.

Edition 結合具有不同成本特性的處理階段。目標是持續符合顯示節奏，而非最高的獨立推論速率。只有在不破壞色彩、時序及資源所有權時，省下一次 Shader 呼叫才有價值。GPU 使用率高低本身不表示 Renderer 是否符合期限。原版 Renderer 仍是基礎，因此最佳化必須尊重其裝置、格式及呈現界線。

專案曾探索原生 D3D12 輸出，之後保留 D3D11 頭尾與 D3D12 補幀。設計優先考慮實際效益，而非將每項運算搬到最新 API。原生 DirectML 也同樣精簡模型部署，並不表示每個模型或 GPU 具有相同速度。

## 22.2 Resolution and processing frequency / 解析度與處理頻率

Consider 3840 × 2160 at 60 Hz. One full-frame operation touches 497,664,000 pixel positions per second. If a compatible operation can instead be applied to 1920 × 1080 originals at 24 fps before upscale and generation, it touches 49,766,400 positions per second: one tenth of the nominal pixel workload. This pixel-work ratio explains why the processing position matters; it is separate from actual GPU time and visual quality. Sampling, memory traffic, model overhead and the actual active picture affect the cost.

The source-color route applies eligible adjustments before SR and MFG. MFG can then interpolate already enhanced originals. Low-resolution depth and LUT analysis are shared where possible, while full-resolution shader work remains necessary for the output. The renderer cannot assume every post-scale filter commutes with SR or generation; route and color-domain checks are required.

以 3840 × 2160、60 Hz 為例，每次全畫面操作每秒涉及 497,664,000 個像素位置。若相容的運算可在升頻與補幀之前，改於 1920 × 1080、24 fps 的原幀執行，每秒則為 49,766,400 個位置，即名目像素工作量的十分之一。此像素工作量比值說明處理位置的重要性；實際 GPU 時間及畫質則須另行比較。取樣、記憶體流量、模型額外開銷及實際有效畫面皆影響成本。

來源色彩路徑在 SR 與 MFG 前套用符合條件的調整，MFG 可直接插值已強化的原幀。低解析度深度及 LUT 分析盡可能共用，而輸出仍需要完整解析度 Shader 運算。Renderer 不能假定每個後置濾鏡都能與 SR 或補幀交換順序，必須檢查路由及色彩域。

$$
W_{\mathrm{pixels}}=w h f,\qquad \frac{1920\cdot1080\cdot24}{3840\cdot2160\cdot60}=0.1
$$

| Work / 工作 | Typical domain / 典型處理域 |
| --- | --- |
| Depth inference / 深度推論 | 352 × 192 original analysis / 原幀分析 |
| SVDLUT inference / SVDLUT 推論 | 256 × 256 thumbnail / 縮圖 |
| Color composition / 色彩合成 | Eligible original before enlargement, or supported fallback / 符合條件的升頻前原幀或支援的退化路徑 |
| Subtitles, final composition / 字幕與最終合成 | Presentation domain / 呈現域 |

![Processing position can reduce the nominal pixel workload to one tenth in this example.](./assets/source-vs-output-work.png)

*Processing position can reduce the nominal pixel workload to one tenth in this example.*

*在此計算範例中，調整處理位置可將名目像素工作量降至十分之一。*

## 22.3 Resource ownership before reuse / 先確認資源所有權再重用

The completed-frame path must preserve the image until its presentation fence retires it. FIX27 transferred private completed color targets rather than copying an already suitable result again. FIX28 integrated resource reuse and fixed successful shader caching. FIX29 reused the early source RGB preparation when sample, PTS, epoch and domain matched. A separate future scratch is allocated only through the existing budget-checked route. These changes avoid unnecessary work without treating all textures as interchangeable.

Decoder-owned samples, MFG original snapshots and NGX banks have different lifetimes. A decoder clone may detach an allocator reference; an original snapshot protects an outstanding original; a generated bank cannot be overwritten while the presenter still uses it. Removing a copy without proving ownership and synchronization can introduce corruption or stall the producer. The final audit deliberately retained those required copies and fences.

成品畫格路徑須保留影像，直至呈現 fence 安全退休。FIX27 移交私有成品色彩目標，而非再次複製已符合條件的結果。FIX28 整合資源重用及成功 Shader 快取。FIX29 在樣本、PTS、epoch 與處理域相符時重用提前準備的來源 RGB；獨立未來暫存僅經既有預算檢查路徑配置。這些修改減少不必要的工作，而非認定所有材質可互換。

解碼器持有的樣本、MFG 原幀快照及 NGX bank 具有不同生命週期。複製解碼樣本可能用來解除 allocator 引用；原幀快照保護未完成呈現的原幀；呈現端仍使用生成 bank 時不得覆寫。若未證明所有權及同步安全就移除複製，可能導致破圖或阻塞生產端。最終稽核因此保留必要複製與 fence。

## 22.4 Fusing work and scheduling optional analysis / 融合運算與選用分析排程

The fused color shader combines calibrated LUT, adaptive tone, preferred color and depth-aware exposure where the route allows it. This is different from invoking a second AI model for every color effect. Master/individual zero settings bypass unnecessary work. Optional analysis may also use time already available in the presenter loop. `OptionalColorWork::MayPrime` requires more than 2 ms of slack and at most four outstanding completion signals; the policy alternates eligible tone and VE work. This is an admission heuristic, not a measurement of GPU headroom.

The history of resize regressions showed why fixed processing dimensions and bounded presentation work matter. Repeated allocation, lock competition and bank lifetime can cause a water-level decline even when instantaneous rendering appears adequate. See [Lookahead and Video Buffer](Lookahead-and-Video-Buffer).

融合色彩 Shader 在支援路徑中合併已校正 LUT、自適應影調、偏好色彩與深度感知曝光。這不同於每項色彩效果都啟用另一個 AI 模型。總開關或個別強度為零時略過不必要運算。選用分析也可利用呈現迴圈既有時間；`OptionalColorWork::MayPrime` 要求超過 2 ms 的餘裕且最多四個未完成 fence 訊號，策略於符合條件的影調與 VE 工作間輪替。這是准入啟發式條件，不是 GPU 餘裕量測。

過去縮放回歸顯示固定處理尺寸與有界呈現工作的重要性。反覆配置、鎖競爭及 bank 生命週期可能在瞬時渲染看似足夠時導致水位下降，詳見[前瞻處理與影片緩衝](Lookahead-and-Video-Buffer)。

## 22.5 Submission and initialization reuse / 提交與初始化重用

FIX30 grouped immediately adjacent D3D12 transition barriers without changing the ordered barrier descriptions, copies or NGX evaluation. The historical audit derived the API-call counts below for $n=m-1$ generated phases in an evaluation with multiplier $m$. No resource transition or required fence was removed.

The same revision caches the complete twelve-word MFG constant payload (48 bytes). An unchanged payload skips `UpdateSubresource` after the first upload, but binding remains necessary because other passes may change context state. Fixed shader bytecode uses a successful-value cache: compilation happens outside the lock, only successful immutable bytes are published, and each device still creates its own shader objects. Cold initialization is not eliminated; simultaneous misses can compile twice.

FIX30 將緊鄰的 D3D12 transition barrier 合併提交，但不改變 barrier 描述的順序、複製操作或 NGX 評估。歷史稽核推導了下列 API 呼叫次數，其中倍率 $m$ 的一次評估包含 $n=m-1$ 個生成相位。沒有移除任何資源狀態轉換或必要 fence。

同版本快取 MFG 完整的十二個整數常數資料（48 bytes）。首次上傳後資料完全相同時略過 `UpdateSubresource`，但其他 pass 可能改變 context 狀態，因此仍須綁定。固定 Shader bytecode 使用成功值快取：在鎖外編譯、只發布成功且不可變的 bytes，各裝置仍須建立自己的 Shader 物件。首次初始化無法省略；同時發生快取未命中時可能重複編譯。

$$
B_{\mathrm{old}}=6+6n,\qquad B_{\mathrm{new}}=2+4n
$$

| Multiplier / 倍率 | Previous calls / 舊呼叫數 | Grouped calls / 合併呼叫數 |
| --- | ---: | ---: |
| x2 | 12 | 6 |
| x3 | 18 | 10 |
| x4 | 24 | 14 |
| x5 | 30 | 18 |
| x6 | 36 | 22 |

API call counts are not GPU execution-time measurements.

API 呼叫數不等於 GPU 執行時間量測。

## 22.6 Measure the bottleneck before changing it / 先量測瓶頸再修改

A useful performance comparison holds the source, processing order, settings, display, driver and sampling interval constant. Observe actual presentation rate, original/generated drops, ready reserve, inference time, GPU engine utilization, memory budget and startup/exit separately. A momentary 56.94 fps screenshot in a 60 Hz path is not evidence of sustained regression; nor is a full buffer evidence of perfect cadence. NVML core idle percentage is not time remaining before the next presentation deadline.

The FIX31 closeout froze the accepted common SDR architecture after FIX30 rather than extending optimization indefinitely. Its recorded portable tests check scheduling, ownership, input reuse and command descriptions. They are not measured improvements in D3D/NGX/DML performance. Reopen a route when a concrete regression or matched profiling result warrants it.

有效效能比較應固定片源、處理順序、設定、顯示器、驅動及取樣區間，分別觀察實際呈現速率、原幀／生成幀丟棄、就緒儲備、推論時間、GPU 引擎使用率、記憶體預算及啟動／退出。60 Hz 路徑的一張 56.94 fps 截圖不足以證明持續性回歸；滿水位也不代表節奏完美。NVML 核心閒置百分比不是下一次呈現期限前的剩餘時間。

FIX31 收斂紀錄在 FIX30 之後凍結已接受的一般 SDR 架構，而非無限延伸最佳化。紀錄中的可攜測試檢查排程、所有權、輸入重用及命令描述，並非 D3D／NGX／DML 效能提升的實測。只有具體回歸或配對 profiling 結果支持時，才重新研究相應路徑。

## Source code and engineering records / 原始碼與工程紀錄

- [DX11VideoPipeline.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11VideoPipeline.cpp) — Composition and ownership / 合成及所有權.
- [DX11DepthPrefetch.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11DepthPrefetch.cpp) — Early source reuse / 提前來源重用.
- [OptionalColorWork.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/OptionalColorWork.h) — Optional admission / 選用准入.
- [FixedShaderBytecode.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/FixedShaderBytecode.h) — Shader bytecode / Shader 位元碼.
- [SuccessfulValueCache.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/SuccessfulValueCache.h) — Successful cache / 成功值快取.
- [Session.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Mfg/Session.cpp) — Submission and resources / 提交與資源.
- [ve01-fix27-completed-color-transfer.md](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/notes/ve01-fix27-completed-color-transfer.md) — FIX27 ownership / 所有權.
- [ve01-fix28-phase5-integrated-pass.md](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/notes/ve01-fix28-phase5-integrated-pass.md) — FIX28 integrated pass / 整合 pass.
- [ve01-fix29-phase5-sr-source-reuse.md](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/notes/ve01-fix29-phase5-sr-source-reuse.md) — FIX29 source reuse / 來源重用.
- [ve01-fix30-phase5-submission-reuse.md](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/notes/ve01-fix30-phase5-submission-reuse.md) — FIX30 submission / 提交.
- [ve01-fix31-phase5-closeout.md](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/notes/ve01-fix31-phase5-closeout.md) — FIX31 limits / 收斂限制.

Previous / 上一章: [21. Temporal Processing](Temporal-Processing)

Next / 下一章: [23. Playback Lifecycle](Playback-Lifecycle)

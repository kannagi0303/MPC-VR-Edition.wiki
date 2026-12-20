# 26. Research and Validation

研究與驗證

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

Preserve the reasons for design choices and the evidence behind them. Source inspection, numerical tests, reference agreement and viewing observations answer different questions; together they support practical integration and future maintenance.

保存設計選擇的理由及其背後的證據。原始碼核對、數值測試、參考一致性與觀看觀察回答不同問題，共同支撐實用化整合及未來維護。

## 26.1 Research as an engineering process / 研究作為工程過程

Edition began by integrating DLSS into a renderer already used for daily viewing. It then added complementary analysis and image enhancement, using external research and existing implementations where appropriate. This wiki records why a method was selected, how the implementation uses it and where the method is limited. A paper's result, a reference implementation, a modified renderer and a user's viewing observation are different forms of evidence.

The main design direction is to combine useful technologies into a practical video processing system. Novelty alone is not sufficient; the added work must fit the playback environment. A working method may be replaced, simplified or rejected when its cost, behavior or visual result is unsuitable. The retained D3D11/D3D12 hybrid, the move to native DirectML, the color experiments and the retired far-dimming slider illustrate this approach.

Edition 從將 DLSS 整合至日常使用的 Renderer 開始，再加入互補分析及影像強化，適當利用外部研究與既有實作。本 Wiki 記錄選擇方法的理由、程式如何使用它及其限制。論文結果、參考實作、修改後 Renderer 及使用者觀看觀察屬於不同種類的證據。

主要設計方向是將有效技術整合為實用影片處理系統。只有新穎性並不足夠，新增工作必須適合播放環境。已可運作的方法仍可能因成本、行為或視覺成果不合適而被取代、精簡或拒絕。保留 D3D11／D3D12 Hybrid、改用原生 DirectML、色彩實驗及退役遠景暗化滑桿皆是此方向的例子。

## 26.2 Evidence levels and provenance / 證據層級與來源歸屬

An engineering claim should state both its baseline and its evidence type. Source inspection can establish control flow or formulas but cannot establish the observed GPU runtime. A deterministic fixture can test a boundary with generated input but cannot reproduce a driver or display. A reference-model comparison checks implementation agreement under its stated inputs; it does not prove the model is perceptually superior. Real playback shows behavior on a particular system and clip, not universal compatibility.

Historical patch identifiers (for example FIX26–31 and EVS01–10) refer to experimental overlays, not independent releases. The numbered wiki chapters use the pinned Edition 0.3.1 source as their implementation baseline. Earlier records explain decisions, not the present contract where the code has changed. External papers and product documentation are linked as research background unless a direct implementation relationship is established.

工程主張應說明基準及證據類型。原始碼檢查能建立控制流程或公式，卻不能建立實際 GPU 運作時間。確定性 fixture 能用生成輸入測試界線，但不能重現驅動或顯示器。參考模型比對檢查特定輸入下的實作一致性，不證明模型感知品質較優。實播顯示特定系統與片源的行為，不代表普遍相容。

歷史補丁識別（例如 FIX26 至 31、EVS01 至 10）指實驗增量，而非獨立 release。Wiki 編號章節以固定 Edition 0.3.1 原始碼作為實作基準。較早紀錄用來解釋決策，若程式已有改變則不視為現行契約。外部論文與產品文件作為研究背景引用，除非已建立直接實作關係。

| Evidence / 證據 | Can establish / 可支持 | Cannot establish alone / 單獨不能支持 |
| --- | --- | --- |
| Source review / 原碼審查 | Branch, format and lifetime rules / 分支、格式及生命週期規則 | Driver behavior / 驅動行為 |
| CPU fixture / CPU 測試替身 | Arithmetic, ordering and reset / 算術、順序及重置 | GPU execution parity / GPU 執行一致性 |
| Native integration / 原生整合 | Real API and setting-page behavior under test / 測試中的真實 API 與設定頁行為 | All media/driver combinations / 所有媒體／驅動組合 |
| Matched playback / 配對實播 | Cadence, cost and artifacts for a fixed setup / 固定配置的節奏、成本及瑕疵 | Universal compatibility / 普遍相容性 |
| Psychophysical experiment / 心理物理實驗 | Preference within its tested population and conditions / 測試人群及條件內偏好 | A universal ideal image / 普遍理想影像 |

## 26.3 Reproducible baselines and model validation / 可重現基準與模型驗證

The build system can reuse verified model resources or construct the pinned depth pair from the checked-in recipe and official Safetensors checkpoint. The converter checks the checkpoint/configuration digests and generated tensor/resource identities. The model preparation guide records a reference DirectML partition validation with no CPU execution and ten consecutive frames, including a history reset at frame eight. This is historical export parity evidence, not a newly measured depth accuracy benchmark. The Apple model license limits use to permitted research; it remains disabled by default.

SVDLUT validation likewise distinguishes tensor layout, parameter packing, thumbnail preprocessing, shader output, temporal calibration and actual viewing. A color banding regression prompted review of the reference pipeline rather than treating a symptom as a sufficient reason for more filtering. Retain the exact configuration and reference resource when comparing results.

建置系統可重用已驗證模型資源，或由已提交 recipe 及官方 Safetensors checkpoint 建立固定版本深度資源對。轉換器檢查 checkpoint／設定 digest 與生成張量／資源身分。模型準備指南記錄單一 DirectML partition、無 CPU 執行及連續十畫格（第八畫格重置歷史）的參考驗證。這是歷史匯出一致性證據，而非新增深度準確度基準量測。Apple 模型授權限制於允許研究用途，預設仍停用。

SVDLUT 驗證同樣區分張量排列、參數封裝、縮圖前處理、Shader 輸出、時序校正及實際觀看。色帶回歸促使檢查參考管線，而非認為出現症狀就足以再增加濾波。比較結果時應保留精確設定及參考資源。

## 26.4 Regression suites and engineering closure / 回歸測試與工程收斂

The repository includes C++ fixtures and an existing Windows integration runner under `build-support/edition/tests/`. The runner covers settings persistence, processing-source transition tests and property-page tests with and without VR profiles; some tests extract actual production fragments. Independent tests include depth stream state, buffer calculation, color composition, resource reuse, visual statistics and notice behavior. The existing upstream boundary checking script is a separate integration guard, not a proof that Edition preserves every upstream output.

FIX31 records 27 portable suites per compiler (54 passes total), using Clang ASan/UBSan and GCC UBSan in Linux. Two legacy tests used minimal Windows Session/Runtime substitutes. This historical result excludes complete Windows-only integration, shader compilation and graph diagnostics where native dependencies were absent. The historical EVS10 test similarly checks drawing contracts and simulated timelines rather than real GPU cost. These are recorded results; this wiki revision does not rerun those suites.

儲存庫於 `build-support/edition/tests/` 包含 C++ fixture 及既有 Windows 整合測試 runner。Runner 涵蓋設定保存、處理來源轉換及有／無 VR profile 的設定頁測試；部分測試擷取實際生產程式片段。獨立測試包含深度串流狀態、緩衝計算、色彩合成、資源重用、視覺統計及提示行為。既有 upstream boundary 檢查腳本為獨立整合保護，不證明 Edition 保留每項原版輸出。

FIX31 紀錄每個編譯器 27 組可攜測試（合計 54 次通過），於 Linux 使用 Clang ASan／UBSan 與 GCC UBSan。兩組 legacy 測試使用最小 Windows Session／Runtime 替身。此歷史結果不包含完整 Windows 專用整合、Shader 編譯及缺少原生相依性的圖診斷。歷史 EVS10 測試同樣檢查繪製契約及模擬時間軸而非真實 GPU 成本。這些是紀錄中的結果，本次 Wiki 修訂未重新執行上述測試。

```powershell
# Existing Windows development entry point, after the normal build.
powershell -ExecutionPolicy Bypass -File .\build-support\edition\tests\run-page-tests.ps1
```

The exact runner options and prerequisites are defined by the pinned script. No new test project or required playback dependency is introduced by this documentation.

確切 runner 選項及前置需求由固定版本腳本定義。本文件不新增測試專案或必要播放相依性。

## 26.5 Practical playback acceptance matrix / 實用播放驗收矩陣

The primary development environment is Windows 11, MPC-BE, RTX 4060 Ti 16 GB and a 3840 × 2160 60 Hz display. Use matched clips, time ranges, driver, settings and display mode. Separate cold startup from warm steady state. Repeat resize, pause and seek tests because a single successful transition may hide accumulated queue pressure. Use the original frames as visual and timing references and avoid treating occasional generated skips as original loss.

The following matrix is proposed regression coverage. Record the actual result of each case separately.

主要開發環境為 Windows 11、MPC-BE、RTX 4060 Ti 16 GB 及 3840 × 2160、60 Hz 顯示器。使用配對片源、時間區間、驅動、設定及顯示模式，分開冷啟動與暖機後穩態。重複縮放、暫停及 seek 測試，因單次成功可能隱藏累積佇列壓力。以原幀為視覺及時序參考，不將偶爾生成幀略過視為原幀遺失。

以下矩陣是建議的回歸覆蓋範圍；應另行記錄各案例的實際結果。

| Case / 情境 | Inspect / 檢查 |
| --- | --- |
| 4K 23.976 → 60 | MFG cadence, skips, ready reserve / 補幀節奏、略過、就緒儲備 |
| 720p or 1080p 29.97 → 60 | SR + MFG, both eligible processing orders, actual source input reuse / SR + MFG、符合條件的兩種順序、實際輸入重用 |
| Source at display rate | MFG bypass; preserve normal video cadence / MFG 略過、保留影片節奏 |
| Mixed cadence or live capture | Repeat detection, irregular PTS, scene changes / 去重、不規則 PTS、場景變動 |
| Static titles, fades, pans, occlusions | Color stability, banding, depth jumps and generated artifacts / 色彩穩定、色帶、深度跳動及生成瑕疵 |
| Repeated resize, pause/resume, seek | Ready/queued recovery, original continuity / 就緒／排入恢復、原幀連續性 |
| Cold start, switch media, stop | Responsiveness, stale jobs and retirement / 反應速度、過期工作及退休 |
| HDR / DoVi / unsupported routes | Upstream compatibility and explicit fallback / 原版相容性與明確退化 |
| Settings and profile presence | Apply/Cancel/Default, visibility and persistence / 套用／取消／預設、可見性及保存 |

## 26.6 Quality, performance and preference / 畫質、效能與偏好

Measure the phenomena separately. Performance needs sustained cadence, original/generated counters, resource pressure and matched timing. Reconstruction quality needs static and motion-rich test scenes, not only a still image. Color preference needs comparison at the same source frame and a calibrated viewing environment if a general claim is intended. A metric such as pixel error cannot by itself settle subjective preference; see [Color Science](Color-Science) and [Super Resolution and DLAA](Super-Resolution-and-DLAA).

A practical experimental record should include the exact revision, source format, enabled processing route, driver/display, observation interval, what was actually measured, what failed and which conditions were not tested. Preserve a previously accepted baseline for rollback. If a change regresses playback, isolate the relevant domain instead of accumulating compensations.

分別量測不同現象。效能需要持續節奏、原幀／生成幀計數、資源壓力與配對時序。重建畫質需要靜態及運動豐富場景，而非只看靜態畫面。若要提出一般性主張，色彩偏好需要相同來源畫格與校準觀看環境。像素誤差等單項指標無法自行決定主觀偏好，見[色彩科學](Color-Science)與[超解析度及 DLAA](Super-Resolution-and-DLAA)。

實用實驗紀錄應包含精確版本、來源格式、啟用路徑、驅動／顯示器、觀察區間、實際量測內容、失敗內容與未測條件。保留先前已接受基準以便 rollback；若修改導致播放回歸，應隔離相關處理域而非累積補償。

See [MFG Motion Repair](MFG-Motion-Repair) for the two repair steps, 4K playback results and trade-offs measured against a 120 fps reference.

參見 [MFG 光流校正與畫格修復](MFG-Motion-Repair)，了解兩層修復、4K 實播結果及 120 fps 原片對照後的取捨。

## 26.7 Known boundaries and future work / 已知界線與未來工作

For a concise cross-chapter index of feature eligibility and fallback, see [Current Boundaries](Current-Boundaries).

功能適用條件與退化的跨章簡明索引，請參考 [現行限制與後續方向](Current-Boundaries)。

The normal SDR engineering path was accepted during development and the Phase 5 closeout ended open-ended optimization. This does not mean every original MPC-VR function or exceptional transition has been exhaustively tested. In particular, native HDR/DoVi and internal format transitions, settings-related legacy drain, legacy EOS and device failure remain separate validation obligations in the Phase 4/5 notes. GPU and Windows-native test coverage must be stated for the exact build being tested. No numerical improvement in subjective viewing quality or general GPU performance follows from the test pass counts.

The project remains an extension of the original renderer. It is reasonable to revisit an algorithm when a new model, a real playback issue or a stronger research result offers practical benefit. The wiki is a map of implementation and evidence at its stated baseline, not a final claim that video processing has been solved.

一般 SDR 工程路徑於開發期間獲接受，Phase 5 收斂結束無止境最佳化。這不表示每項原版 MPC-VR 功能或特殊轉換已完整測試。尤其原生 HDR／DoVi 及內部格式變動、設定相關 legacy drain、legacy EOS 與裝置故障，在 Phase 4／5 筆記仍是獨立驗證義務。GPU 與 Windows 原生測試覆蓋須對應實際測試的版本；不能由測試通過次數推導主觀觀看畫質或一般 GPU 效能的數值提升。

專案仍是對原版 Renderer 的延伸。當新模型、真實播放問題或更強研究結果能帶來實用效益時，重新檢視演算法是合理的。本 Wiki 是指定基準的實作及證據地圖，而非宣稱影片處理問題已全部解決。

## Source code and engineering records / 原始碼與工程紀錄

- [run-page-tests.ps1](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/build-support/edition/tests/run-page-tests.ps1) — Native test runner / 原生測試 runner.
- [ProcessingSourceIntegration.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/build-support/edition/tests/ProcessingSourceIntegration.cpp) — Source integration / 來源整合.
- [DepthStreamContract.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/build-support/edition/tests/DepthStreamContract.cpp) — Streaming state test / 串流狀態測試.
- [CompletedBufferCalculation.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/build-support/edition/tests/CompletedBufferCalculation.cpp) — Ready horizon tests / 就緒範圍測試.
- [MfgSubmissionReuse.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/build-support/edition/tests/MfgSubmissionReuse.cpp) — Submission tests / 提交測試.
- [VisualStatistics.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/build-support/edition/tests/VisualStatistics.cpp) — Visual statistics tests / 視覺統計測試.
- [README.md](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/build-support/depth/README.md) — Model preparation and validation / 模型準備及驗證.
- [ve01-fix26-phase4-closeout.md](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/notes/ve01-fix26-phase4-closeout.md) — Phase 4 scope / Phase 4 範圍.
- [ve01-fix31-phase5-closeout.md](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/notes/ve01-fix31-phase5-closeout.md) — Portable results and closure / 可攜測試成果與收斂.
- [evs10-scaled-opaque-osd.md](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/notes/evs10-scaled-opaque-osd.md) — Display tests / 顯示測試.

Previous / 上一章: [25. Statistics and OSD](Statistics-and-OSD)

[Return to Home / 返回首頁](Home) · [Technology Map / 技術索引](Technology-Map)

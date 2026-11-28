# Current Boundaries / 現行限制與後續方向

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

This is a compact index of the design boundaries described across the technical chapters. It distinguishes feature eligibility, intended fallback and areas that need additional validation. For exact conditions, use the linked chapter and pinned source.

本頁集中整理各技術章節描述的設計界線，區分功能適用條件、預定退化行為，以及仍需要額外驗證的範圍。確切條件請參考連結章節及固定版本原始碼。

| Area / 領域 | Current boundary / 現行界線 | Detail / 細節 |
| --- | --- | --- |
| DLSS SR / MFG | Hardware, driver, format, geometry and processing route determine eligibility; source at or above display cadence can bypass MFG. / 適用性取決於硬體、驅動、格式、幾何及處理路徑；片源節奏達到顯示刷新率時可略過 MFG。 | [03](Video-Processing-Pipeline), [05](Frame-Generation), [08](Super-Resolution-and-DLAA) |
| Motion and repeats / 運動與重複幀 | Occlusion, thin detail, text and repeated patterns remain difficult; unknown comparison is not confirmed repeat. / 遮擋、細節、文字與重複紋理仍具挑戰；未知比較不視為確認重複。 | [06](Optical-Flow-and-Motion), [07](Repeat-Frame-Detection) |
| Optional depth / 選用深度 | Research-only resource subject to its license; disabled by default. Relative consumer depth is an estimate. Neutral depth is available to SR/MFG when needed. / 研究資源受模型授權限制，預設停用；使用端相對深度為估計值。SR/MFG 必要時使用中性深度。 | [09](Depth-Estimation), [10](Temporal-Depth-Processing) |
| Color / 色彩 | Supported SDR routes; preference-oriented controls are not HDR tone mapping. Color-family heuristics can affect unrelated objects of similar color. / 限支援 SDR 路徑；偏好強化不是 HDR tone mapping。色系啟發式可能影響相似顏色的其他物體。 | [12](Color-Science), [16](Memory-Color), [17](Skin-Tone), [18](Adaptive-Tone) |
| Far Dimming / 遠景微暗化 | Optional valid depth, matching source coordinates, stabilized mask and highlight protection; maximum 7.5% linear-light attenuation at full Color Enhancement. / 須有選用有效深度、相符來源座標及穩定遮罩，並受亮部保護；Color Enhancement 全強度時最多 7.5% 線性光衰減。 | [19](Depth-aware-Enhancement) |
| Lookahead / 前瞻 | Available delivered samples, fences, deadlines and memory budget limit work; live input may provide little lead. / 受已交付樣本、Fence、期限及記憶體預算限制；直播可能只有少量前瞻資料。 | [20](Lookahead-and-Video-Buffer), [21](Temporal-Processing) |
| Lifecycle / 生命週期 | Safe retirement may still require waiting. Native HDR/DoVi, internal format transitions, legacy drain/EOS and device failure are separate validation obligations. / 安全退休仍可能需要等待；原生 HDR/DoVi、內部格式變動、legacy drain/EOS 與裝置失敗屬獨立驗證義務。 | [23](Playback-Lifecycle), [26](Research-and-Validation) |
| VR projection / VR 投影 | Supported progressive SDR full SBS profile and built-in lens mapping; not general VR lens calibration. / 支援逐行 SDR 完整 SBS 設定檔與內建鏡頭映射，並非通用 VR 鏡頭校準。 | [24](VR-Projection) |
| Statistics / 統計 | Planned cadence, estimated GPU slack and smoothed visual bands have different meanings from measured presentation and actual readiness. / 計畫節奏、估計 GPU 餘裕與平滑色帶，不等同於實測呈現及實際就緒。 | [25](Statistics-and-OSD) |

## Further research / 後續研究

The priorities are continued playback compatibility, reliable route-specific behavior, and practical quality/cost improvements when new research or actual playback problems justify them. The acceptance matrix in [Chapter 26](Research-and-Validation) lists useful regression cases. Future matched playback measurements can be maintained separately from the design chapters as hardware, drivers and revisions change.

後續重點為持續維護播放相容性、可靠的路徑行為，並在新研究或實際播放問題提供理由時改善畫質及成本。[第 26 章](Research-and-Validation) 的驗收矩陣列出有用的回歸案例。未來的配對實播量測可以獨立維護，以對應硬體、驅動及版本變更。

[Home / 首頁](Home) · [Architecture and Design Overview / 架構與設計總覽](Architecture-and-Design-Overview)

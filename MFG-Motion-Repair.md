# MFG Motion Repair

MFG 光流校正與畫格修復

**Implementation and offline experiments / 實作與離線實驗 · 2026-12-20**

[Edition 0.3.2 — `92f51ee`](https://github.com/kannagi0303/MPC-VR-Edition/commit/92f51eeb8f132bcdd82092e809db809fa2a5ed17) · [Motion correction / 光流校正](https://github.com/kannagi0303/MPC-VR-Edition/blob/92f51eeb8f132bcdd82092e809db809fa2a5ed17/Source/Mfg/MotionCorrection.hlsl) · [Repair mask / 修復遮罩](https://github.com/kannagi0303/MPC-VR-Edition/blob/92f51eeb8f132bcdd82092e809db809fa2a5ed17/Source/Mfg/FrameRepair.cpp) · [Output shader / 輸出著色器](https://github.com/kannagi0303/MPC-VR-Edition/blob/92f51eeb8f132bcdd82092e809db809fa2a5ed17/Source/Mfg/RepairOutput.hlsl)

> **Edition 0.3.2** records the original two-stage decision. [Chapter 05](Frame-Generation) explains why the development build later removed the second stage. [Chapter 06A](Optical-Flow-Interpolation) covers the independent engine.
>
> 本篇保留 0.3.2 當時的兩層設計與實驗數據。後續移除第二層的原因見[第 05 章](Frame-Generation)，獨立光流引擎見[第 06A 章](Optical-Flow-Interpolation)。

## What we kept / 最後留下什麼

Imagine a camera panning behind a fixed subtitle. A single motion vector can pull part of a letter along with the background. Edition 0.3.2 handles this in two steps. Both source frames (A and B) stay intact. G is a generated frame between them.

想像鏡頭往右移，字幕留在原地。只要一個光流向量跟著背景跑，生成畫格（G）裡的一小段筆畫就可能被拉走。Edition 0.3.2 分兩步處理，兩張原始畫格（A、B）都保持原樣。

1. **Before generation / 生成前** — The GPU checks the existing 8 × 8 frame differences and 4 × 4 optical flow. It suppresses isolated motion when the image stays stable and nearby vectors barely move.
   GPU 沿用 8 × 8 畫格差異與 4 × 4 光流。當畫面穩定、相鄰向量幾乎不動，才抑制孤立的大向量。
2. **During output / 輸出時** — For stable bright strokes with dark outlines, the output shader blends A and B according to the time of G. All generated frames between A and B share one mask. This step requires 1:1 8-bit BGRA/RGBA output and skips downscaling and post-generation super resolution.
   對穩定的亮色筆畫和深色描邊，每對 A、B 共用一份遮罩。輸出 Shader 依 G 的時間位置混合 A、B，局部修補 G。這一步限符合條件的 8-bit BGRA/RGBA 1:1 輸出，縮小或後置超解析時略過。

### Why stop here? / 為什麼停在這裡？

The extra GPU time was small (median +0.028 and +0.070 ms per source pair on an RTX 4060 Ti), but the gain was inconsistent. Adding a moving-background check without a Cost Buffer reduced subtitle outliers by 519 (0.048%) on Night Line. Kinetic 07 had 14 more high-error tiles. Dynamic weighting, Cost Buffer and mesh warping remain offline experiments.

再加一層「周圍背景在移動」的判斷，RTX 4060 Ti 每對原幀的額外耗時中位數只有 0.028 和 0.070 ms。但字幕片淨少 519 個異常點（約 0.048%），機械魚片卻多了 14 個大誤差區塊。兩片的指標不同，不能相抵。考量改善幅度、誤修風險與維護成本，Dynamic、Cost Buffer 和網格變形留在離線研究。

**Playback check / 先前播放對照** — We played the 48-second version of Night Line at 4K output (24 → 60 fps) once per setting. The player recorded 60.00 fps with AB off and 60.01 fps with AB on during seconds 12–46. Full-run rates were 58.72 and 58.48 fps respectively. These rates come from player events. The offline studies below sample G before static AB repair.

Night Line 的 48 秒版以 4K 輸出，由 24 補到 60 fps，AB 關、開各播 48 秒。第 12–46 秒分別為 60.00、60.01 fps，含啟動的全段為 58.72、58.48 fps。這是播放器呈現紀錄，單次對照無法判定啟動波動的原因。以下離線實驗另取靜態 AB 修復前的 G 評估。

## Moving texture experiment / 移動紋理實驗

The conservative pass reduced the count of high-error tiles by **196 out of 510,382**. Allowing the generated frame to adjust the alignment accounted for just **six** of those 196. The method can improve a local defect, but it leaves most large errors untouched. We recommend keeping it experimental.

保守版讓大誤差區塊從 **510,382 減至 510,186**。淨減少的 196 格中，讓生成畫格微調對齊位置只多貢獻了 **6 格**。局部破損可以改善，但大部分嚴重誤差仍未處理。這項方法目前僅用於離線研究，尚未整合進播放器。

![Kinetic 07, a rotating wheel, moving foreground and crossing mechanical fish](./assets/mfg-motion-scene.png)

### What changed / 測了什麼

A and B are adjacent source frames. G is the frame that DLSS Multi Frame Generation produces between them. A fixed overlay can use the same pixel coordinates in both originals. For a moving object, the same coordinates may instead show different surfaces. We tested one reconstruction pass that samples A and B along the estimated trajectory and leaves G alone when the evidence is weak.

A 和 B 是前後兩張原幀，G 是 DLSS Multi Frame Generation 在兩者之間產生的畫格。固定圖層可以比較同一座標，但移動物件在同一座標往往已換成別的表面。本實驗把運動對齊和 AB 融合放在同一次重建中，沿預估軌跡取樣。缺乏足夠證據時保留 G。

[RePix-VFI, sections 3.3–3.4](https://arxiv.org/html/2611.33016v1) uses each generated prediction as a reference to estimate new correspondences from both originals. A trained network then fuses the resulting images. Here the generator is MFG. We reuse the existing B-to-A flow and test five local positions against G. We did not run the paper's diffusion model, two additional flow estimates per G or learned fusion network.

[RePix-VFI](https://kaist-viclab.github.io/RePix-VFI_site/) 利用生成結果重新估計兩端原幀到中間時刻的對應，再由訓練過的網路融合。我們只借用「讓 G 協助定位」這個概念，使用 MFG、現有 B→A 光流與五個局部候選位置。實驗沒有執行論文的擴散模型、每張 G 額外兩組光流或神經網路融合。

### A known intermediate frame / 如何取得真實中間幀

Kinetic 07 is an eight-second synthetic sequence at 3840 × 2160 and 120 fps. Two mechanical fish cross in front of a rotating wheel. Flexible strands, narrow fins and a moving foreground bar create repeated patterns and occlusions. The four two-second labels mark parts of one continuous shot. The motion types overlap.

Kinetic 07 是 8 秒、3840 × 2160、120 fps 的合成影片。兩尾機械魚在旋轉葉輪前交錯，飄動細絲、狹長魚鰭及前景遮擋桿用來測試重複紋理與遮擋。四個每段兩秒的標記屬於同一個連續鏡頭，各種運動同時存在。

| Item / 項目 | Protocol / 方法 |
|---|---|
| Reference / 對照 | 960 decoded H.264 frames, 8-bit 4:2:0, limited range, BT.709 matrix / 解碼後 960 張，以有限範圍 BT.709 矩陣轉換 |
| Input / 輸入 | 24 fps, indices 0, 5, …, 955. All 192 decoded frames matched the reference samples byte for byte. / 每五張取一張，192 張解碼像素全部一致 |
| Generation / 生成 | MFG ×5, 191 pairs × 4 phases = 764 generated frames / 每對原幀產生四張 G |
| Timing / 時間 | Pair k uses frames 5k and 5k+5. G at phase j/5 is scored against 5k+j, j = 1…4. / 只比較時間完全吻合的畫格 |
| Exclusions / 排除 | No scoring of source frames. Frames 956–959 lack a right endpoint. / 原幀不計分，最後四張缺少後端原幀 |

Only the scorer and preview received the intermediate reference images. The input and reference used the same NV12-to-RGB conversion. All metrics were computed before encoding viewing copies. The two runs had identical baseline squared-error sums for every G. We used the first run to choose stricter safeguards, so this clip is development data.

只有評分與預覽會讀取原片的中間幀。輸入和對照共用同一套 NV12 轉 RGB 流程，所有指標都在輸出影片編碼前計算。兩輪每張 G 的基準平方誤差總和均一致。第二輪門檻參考了第一輪結果，因此本片屬於開發素材，仍需用獨立素材驗證。

### When to intervene / 何時修復

1. **Project motion / 投影運動。** For B pixel b and B-to-A vector v, the predicted location at phase t is x = b + (1 − t)v. Sample A at x + tv and B at x − (1 − t)v. Reject weak texture, inconsistent nearby vectors, large endpoint differences and depth discontinuities. / 從 B 往 A 推算中間位置。排除紋理不足、鄰近向量不一致、兩端差異過大及深度突變的候選。
2. **Check alignment / 檢查對齊。** Both variants validate the surrounding contour against G. The fixed variant keeps the projected position. The guided variant may shift both source samples by two pixels left, right, up or down. The search uses 12 surrounding samples and penalizes any shift. / 兩種方案都用 G 周圍的輪廓驗證。固定版沿用光流預測位置，引導版可將兩端取樣一起往上下左右移兩個像素。搜尋以外圈 12 個樣點評分，非零偏移另加懲罰。
3. **Demand a cluster / 要求成片異常。** In each 16 × 16 tile, at least 5 of 16 sampled positions must have agreeing endpoints and a luma discrepancy of at least 48 on a 0–255 scale. Four must form a 2 × 2 cluster on the sample grid. A changed pixel also needs three supporting neighbors out of four. / 每格 16 × 16，在 16 個樣點中至少 5 點須同時滿足兩端一致、與 G 亮度差至少 48 級，其中四點在取樣網格上相鄰形成 2 × 2。實際改寫時還要求四個鄰點至少三個支持。
4. **Guard the replacement / 保護正常畫面。** The stricter variant raises endpoint agreement from 11 to 12 samples, raises local contrast from 48 to 64, checks a second ring for both sides of the contour, and requires the replacement color to occur nearby in G. Blend up to 70% of the aligned AB estimate and taper at tile boundaries. / 保守版將兩端一致樣點從 11 提至 12，最低對比從 48 提至 64，另取外圈檢查明暗兩側，並要求替換顏色在 G 附近也有出現。對齊後的 AB 最多混入 70%，接近區塊邊界時逐步減弱。

The gate approximates defect size from sparse samples. It cannot guarantee that every changed pixel belongs to a large, visible artifact. / 這些門檻從稀疏樣點推估破損面積，無法保證所有改動都落在肉眼可見的大瑕疵上。

### Results / 測量結果

For scoring only, a **high-error tile** contains at least 64 of 256 pixels whose absolute luma error against the reference is 48 or more. A **new** tile crossed that threshold after repair. A **clean-pixel regression** went from an error of 8 or less to 32 or more. Counts are summed over time. These are reproducible proxies for damage, not counts of distinct visible ghosts.

評分時，16 × 16 內至少 64 個像素與原片的亮度誤差達 48 級，就列為**大誤差區塊**。原本未達標、修後達標的格子計為新增。**正常像素明顯退步**指誤差從 8 級以內升至至少 32 級。數字跨幀累計，同一物件可多次計入，不能直接當成觀眾看見的殘影數量。

| Variant / 方案 | Tiles below threshold after repair¹ / 降至門檻下 | New / 新增 | Net reduction / 淨減少 | Clean-pixel regressions / 正常像素明顯退步 | Global Y-PSNR |
|---|---:|---:|---:|---:|---:|
| MFG baseline / 原始生成 | — | — | — | — | 24.3816 dB |
| High threshold, fixed / 高門檻固定版 | 1,889 | 233 | 1,656 | 27,857 | 24.3967 dB |
| High threshold, guided / 高門檻引導版 | 2,106 | 331 | 1,775 | 45,455 | 24.3988 dB |
| Conservative, fixed / 保守固定版 | 209 | 19 | 190 | 1,777 | 24.3837 dB |
| Conservative, guided / 保守引導版 | 216 | 20 | 196 | 1,924 | 24.3837 dB |

¹ Only tiles that started at or above the threshold are counted in this column. The baseline had 510,382 high-error tiles. / 此欄只計原本達到門檻、修後降至門檻下的格子。原始 MFG 共有 510,382 格達到門檻。

**A high success rate among edits can conceal poor coverage.** The conservative guided pass changed 72,710 pixels. Of those, 66,456 improved, 6,249 worsened and 5 had unchanged rounded luma error. It touched only 1,343 of the 510,382 high-error tiles (0.26%). Its net reduction was 0.038%. Of the changed pixels, 3,518 were in tiles below the original threshold.

**只看改對的比例容易高估整體效果。** 保守引導版修改 72,710 個像素，其中 66,456 點改善、6,249 點變差、5 點的整數亮度誤差相同。雖然改動中有 91.4% 更接近原片，卻只觸及 1,343 個大誤差區塊（0.26%），淨減少比例僅 0.038%。另有 3,518 個改動像素位於原本未達大誤差門檻的格子中。

The conservative guided pass lowered frame-wide mean absolute luma error in 597 frames, raised it in 42 and left 125 unchanged. The two central phases had the most high-error tiles. The phases closest to the endpoints accounted for 17 of the 20 newly affected tiles.

保守引導版有 597 幀的全畫面平均絕對亮度誤差下降，42 幀上升，125 幀不變。兩個中間時刻的大誤差區塊最多，新增的 20 格中卻有 17 格出現在最接近原幀的兩個時刻。

| Phase / 時刻 | Baseline / 原有大誤差格 | Touched / 有改動 | Recovered¹ / 降至門檻下 | New / 新增 |
|---|---:|---:|---:|---:|
| 1/5 | 102,993 | 308 | 36 | 8 |
| 2/5 | 147,598 | 315 | 60 | 3 |
| 3/5 | 150,866 | 363 | 65 | 0 |
| 4/5 | 108,925 | 357 | 55 | 9 |

### Where the method fails / 失敗案例

![The largest local error reduction and increase under conservative guidance](./assets/mfg-motion-repair.png)

The center of each crop contains the 16 × 16 tile with the largest decrease (top) or increase (bottom) in summed absolute luma error across the conservative guided run. Each 256 × 256 crop is shown at 2×. These are extremes, not representative frames.

上、下兩排分別取保守引導版中，區塊亮度絕對誤差總和下降最多與上升最多的案例。每張截取 256 × 256，放大兩倍，評分區塊在正中央。這些是極端案例，不能代表平均效果。

- **Frame 246, 2.050 s.** The light edge of the red fish is partly restored. The surrounding outline still bends. / **第 246 幀。** 紅魚的淺色斜邊補回一部分，旁邊的輪廓仍然彎曲。
- **Frame 929, 7.742 s.** Several thin lines cross a bright fin. The repair extends a light patch onto a dark surface. / **第 929 幀。** 多條細線與亮色魚鰭交錯，修復把淺色區域延伸到原本應該偏暗的位置。

The first guided attempt was more aggressive. It could create a second bright tip where the reference showed only the background. This led to the additional contour and color checks.

第一輪引導版較積極。在原片只有背景的位置，它會多補出一個亮色端點。這也是第二輪加入輪廓和鄰近顏色檢查的原因。

![Initial guided pass, frames 713 and 377, selected by the same tile error rule](./assets/mfg-motion-first-pass.png)

### Cost and limits / 成本與限制

D3D11 GPU timestamps cover candidate projection, matching and a full-resolution output pass. Both variants ran on the same G, fixed first. Each row has 764 valid measurements. Fixed and guided timings can differ with cache state and GPU clocks. We did not time decoding, existing depth and MFG work, scoring, readback or encoding in this interval.

D3D11 GPU 時間戳涵蓋候選投影、位置比對及完整解析度輸出。每張 G 先跑固定版再跑引導版，每列各有 764 筆有效量測。快取與 GPU 時脈可能影響差異。時間未包含解碼、既有深度與 MFG、評分、讀回或影片編碼。

| Variant / 方案 | Median / 中位數 | Mean / 平均 | P95 | P99 |
|---|---:|---:|---:|---:|
| High threshold, fixed / 高門檻固定版 | 0.286 ms | 0.416 ms | 0.733 ms | 1.961 ms |
| High threshold, guided / 高門檻引導版 | 0.296 ms | 0.444 ms | 0.599 ms | 2.330 ms |
| Conservative, fixed / 保守固定版 | 0.214 ms | 0.268 ms | 0.279 ms | 1.736 ms |
| Conservative, guided / 保守引導版 | 0.232 ms | 0.315 ms | 0.660 ms | 1.569 ms |

**Decision.** The conservative position search removed six additional high-error tiles on balance but caused 147 more clean-pixel regressions. If reproducible defects appear in real footage, use the fixed variant as a control and check whether two motion candidates at occlusion boundaries can improve coverage without copying a foreground color onto the background. Measure flicker and held-out live footage before considering integration.

**研究判斷。** 保守版搜尋位置後只多淨減少六格，卻多了 147 個原本接近正確的像素明顯退步。若實拍影片出現可重現的破損，可保留固定版作為對照，比較遮擋交界的兩組候選運動，檢查能否提高覆蓋率又避免把前景貼到背景。整合前還需使用獨立實拍素材並量測連續畫格閃爍。

## Local triangle warp / 局部三角網格實驗

**Adding vertex correction did not improve the overall result on this clip.** At frame 169, the largest local gain lowered mean absolute luma error from 83.05 to 46.60. At frame 776, the largest loss raised it from 60.32 to 97.40, back to the original G error. These examples compare the same 16 × 16 region before and after vertex correction.

**頂點校正在這支影片上沒有改善整體結果。** 第 169 幀改善最多的區塊，平均絕對亮度誤差從 83.05 降到 46.60。第 776 幀退步最多的區塊則從 60.32 回到原始 G 的 97.40。兩例都比較校正前後同一個 16 × 16 區塊。

We kept the same flow seed, depth gate and defect thresholds. Two triangles cover each candidate tile. Four corners at ±14 pixels from the center define inverse maps from G to A and B. A corner falls back to the seed if its flow, depth or endpoint colors disagree. We reject flipped or severely distorted triangles. The guided variant also tries a one-pixel shift in each cardinal direction per corner. At least four of five nearby samples must agree with both the endpoint consistency test and the G prediction. These are estimates of intact regions. Only scoring uses the reference.

沿用原來的光流起點、深度篩選和破損門檻。每格以中心向四角各延伸水平、垂直 14 像素，用兩個三角形將 G 的取樣位置分別映回 A、B。頂點光流、深度或兩端顏色不可靠時沿用起始向量，翻面或面積變化過大時整格放棄。校正版另在每個頂點搜尋上下左右各 1 像素，至少五個周邊樣點中的四個須通過 AB 一致性及 G 比對。正常區域由此推估，原片中間幀只供評分。

| Method / 方法 | Recovered − new / 修復減新增 | Changed pixels / 改動像素 | Worse / 誤差增大 | Clean regressions / 明顯誤修 | Mean GPU ms/G, runs 1 and 2 / 兩輪均值 |
|---|---:|---:|---:|---:|---:|
| Conservative guided control / 上輪保守引導版 | 216 − 20 = 196 | 72,710 | 6,249 (8.59%) | 1,924 (2.65%) | 0.430 / 0.451 |
| Mesh / 三角網格 | 198 − 19 = 179 | 66,546 | 5,201 (7.82%) | 1,728 (2.60%) | 0.470 / 0.588 |
| Mesh with vertex correction / 網格加頂點校正 | 196 − 22 = 174 | 66,468 | 5,276 (7.94%) | 1,728 (2.60%) | 0.618 / 0.737 |

Percentages use changed pixels as the denominator. Both runs rotated the order of all three methods on the same 764 generated frames. Quality counts matched exactly across runs. The control reproduced the earlier scores. Timing varied, so compare methods within each run. The second run retained separate output textures for matched crops. Times include projection, matching and repair only.

百分比以各自改動的像素為分母。兩輪都對同一批 764 張 G 輪換三種方法的執行順序，畫質統計逐幀一致，對照組也重現上一輪分數。第二輪分開保留三張輸出紋理以擷取同位置對照。計時只含投影、匹配及修復，請在同輪比較。

The guided mesh touched 1,202 of 510,382 high-error tiles (0.24%). Its lower count of regressions came with fewer changes. The control shifts the whole tile by up to two pixels, so only the two mesh rows isolate vertex correction. The shared seed gate can still miss damage at motion boundaries.

校正網格只觸及 510,382 格大誤差中的 1,202 格（0.24%）。誤修總數下降的同時，改動也變少。舊版搜尋整格位移最多 2 像素，只有兩個網格版本之間能單獨比較校正效果。共用的起始向量篩選仍可能漏掉運動交界的破損。

## Before generation — NVOFA Cost / 生成前的光流成本圖

**Offline only.** We replayed Kinetic 07 from the same 192 source frames, regenerating all 764 intermediate frames for each variant. Only the input motion filter changed. No post-generation patch was applied. Enabling the 8-bit cost output by itself produced identical raw vectors and identical rounded luma in every G.

**僅離線測量。** 每個版本都從相同的 192 張原幀重新生成 764 張 G，只變更輸入光流的校正方式，未套用生成後修補。單獨開啟 8-bit Cost 時，原始向量及所有 G 的逐像素整數亮度完全相同。

The control attenuated eight isolated vectors. We also tried allowing one moving neighbor among four. The center and neighbor each needed motion of at least two pixels and quiet source tiles. We kept the original center contrast and luma votes. The cost variant also required both costs to exceed the mean cost of the three slow neighbors. A qualifying center could be attenuated independently of its neighbor.

原版衰減了 8 個孤立向量。實驗允許四鄰中恰有一個快速鄰居，中心和該鄰居都要移動至少 2 像素且落在靜區，維持中央的亮度投票與對比條件。Cost 版另要求兩者的成本值均高於其餘三個慢速鄰居的平均值。每次只校正通過條件的中心。

| Variant / 版本 | Additional vectors / 額外改動向量 | Recovered / 降至門檻下 | New / 新增 | Net / 淨減少 | Clean regressions / 明顯誤修像素 |
|---|---:|---:|---:|---:|---:|
| Cost output alone / 只輸出成本圖 | 0 | 0 | 0 | 0 | 0 |
| Allow a neighbor / 放寬相鄰限制 | 6 | 643 | 635 | 8 | 8,177 |
| Allow a neighbor with cost / 相鄰加成本判斷 | 4 | 650 | 645 | 5 | 8,220 |

The baseline still had 510,382 high-error tiles. Differences extended to later frames. These sequence counts do not identify individual vector errors. In the four affected 16 × 16 tiles across four phases each, 71 changed luma samples improved and 55 worsened. Total absolute error rose by five levels across 4,096 samples. No tile crossed the severity threshold in either direction. Four events on one clip are insufficient to recommend this rule.

基準為 510,382 格大誤差。差異延續至後續畫格，全片數字無法直接判斷單一向量是否校正正確。只看四個改動位置所屬的 16 × 16 格及各自四張 G，亮度誤差下降 71 點、上升 55 點。4,096 個樣點的絕對誤差合計增加 5 級，沒有區塊跨過大誤差門檻。單片四例不足以建議採用這項規則。

The two sites rejected by the cost rule both had slightly lower local error when corrected without cost. The six sites were all in the top or bottom text bands. This clip gives little evidence about real hand motion. There is no ground truth for the flow vectors themselves.

被 Cost 排除的兩處，在不看 Cost 的版本中，局部誤差合計分別減少 10 和 6 級。六個位置都落在上下文字帶。這支片沒有真實向量標註，也不足以判斷揮手等實拍場景。

**Timing on RTX 4060 Ti.** We separately alternated four optical flow and filter variants over four replays. After excluding the first ten pairs per replay, 724 matched observations remained per variant. The median paired GPU time difference versus the control was −0.008 ms for cost output alone and +0.031 ms for the full rule. For the latter the mean was +0.132 ms and the interquartile range was −0.272 to +0.589 ms. These small differences are sensitive to run conditions. The interval ends at filter completion and excludes MFG and display.

**RTX 4060 Ti 計時。** 另用四輪交錯順序量測光流至校正結束，每輪排除前十對原幀，每版留下 724 筆配對資料。與原版相比，單開 Cost 的 GPU 耗時差中位數為 −0.008 ms，相鄰校正加 Cost 為 +0.031 ms。後者均值 +0.132 ms，四分位區間 −0.272 至 +0.589 ms。波動大於中位差，不能據此聲稱固定開銷或加速。未計 MFG 生成及顯示。

### Night Line — fixed subtitles / 固定字幕對照

The offline study used the 24-second 1080p24 version of Night Line with a moving background. We kept the decoded differences at source resolution and scaled the image on the GPU to 3840 × 2160 before MFG ×5. Each variant produced 2,300 generated frames from 575 pairs. We scored the output before static AB repair. The bypass used raw vectors.

離線實驗採用 Night Line 的 24 秒版，來源為 1080p24，背景持續移動。原幀差異依解碼解析度計算，GPU 放大到 4K 後送入 MFG ×5。每版 575 對原幀、2,300 張 G，取靜態 AB 修復前的結果評分。旁路版直接送入原始向量。

There is no high-speed reference. We scored opaque subtitle interiors after eroding the mask by one pixel. A and B had to agree within 12 luma levels. A sample counted as an outlier if G went more than 32 levels outside their range. The denominator was 546,256,252 pixel observations across time.

沒有高速原片。原字幕不透明遮罩內縮一像素，僅保留 A、B 亮度相差不超過 12 級的點。G 超出兩端亮度區間超過 32 級就計一次異常。共評估 546,256,252 個像素次。這個指標不等同肉眼可見的抖動次數。

| Input filter / 輸入校正 | Vectors changed / 改動向量 | Outliers / 異常像素次 |
|---|---:|---:|
| Bypass / 旁路 | 0 | 1,089,321 |
| Current / 原版 | 224 | 1,088,870 |
| Current with cost output / 只輸出成本圖 | 224 | 1,088,870 |
| Allow a neighbor / 放寬相鄰 | 1,202 | 1,089,017 |
| Allow a neighbor with cost / 相鄰加成本判斷 | 959 | 1,089,180 |

Compared with the current filter, the cost rule removed 5,847 outliers and introduced 6,157. It improved the random drift section by 270 but added 10 during slow motion, 406 during acceleration and 164 during reversal. Keep the current filter for now.

相鄰加成本判斷相對原版消除 5,847 點，新增 6,157 點。隨機漂移少了 270 點，慢移、加速及反向分別增加 10、406、164 點。建議維持原版。

Two alternating timing runs on the RTX 4060 Ti yielded 1,130 matched pairs per variant after warm-up. From flow submission through correction, the full rule added a mean 0.0032 ms per pair versus the current filter. The median difference was −0.0007 ms, with an interquartile range of −0.0520 to +0.0462 ms. This does not establish a speedup or a playback frame rate.

RTX 4060 Ti 另做兩輪交錯計時，排除暖機後每版有 1,130 筆配對資料。光流至校正結束平均增加 0.0032 ms／對，中位差 −0.0007 ms，四分位區間 −0.0520 至 +0.0462 ms。無法據此宣稱加速或推算播放幀率。

### Adaptive motion and cost weights / 動態運動與成本權重

**Offline follow-up.** The original isolated-vector correction stays in place. For a candidate with one moving neighbor, a GPU pass samples 128 × 64 flow cells over the active picture once per source pair. The correction shader also examines a 5 × 5 neighborhood excluding the candidate and its moving neighbor. At both scales it measures the fraction moving faster than one pixel, their mean speed (capped at 64 pixels per sample) and the mean unit direction projected onto the candidate. Fast, widespread motion aligned with the candidate reduces attenuation.

**離線追加實驗。** 保留原有孤立向量校正。對恰有一個移動鄰居的候選點，每對原幀先由 GPU 在有效畫面抽樣 128 × 64 個光流點，校正時另看 5 × 5 鄰域，排除中心和該鄰居。全域與局部都計算速度超過 1 像素的比例、這些點的平均速度（單點上限 64 像素），以及平均單位方向在候選方向上的投影。當運動範圍廣、速度快且方向支持該向量時，減輕對它的抑制。

One variant uses those motion weights alone. The other also scales the correction by the lower cost of the two candidates relative to the three slow neighbors. This soft weight can only reduce correction strength. Both clips use the same parameters. Each variant regenerates the sequence before any static AB repair.

一版只用運動權重，另一版再取兩個候選中較低的 Cost，與三個慢速鄰居的平均 Cost 比較。此連續權重只能降低校正強度。兩片採相同參數，每版重新生成 G，評估時都未套用靜態 AB 修復。

**Night Line** · 2,300 generated frames per variant. The current filter produced 1,088,870 subtitle outliers. / 每版 2,300 張 G，現有第一層的字幕異常為 1,088,870 像素次。

| Variant / 版本 | Extra vectors / 額外向量 | Removed / 消除 | Introduced / 新增 | Net reduction / 淨減少 | Severe regressions / 明顯誤修 |
|---|---:|---:|---:|---:|---:|
| Motion only / 動態運動 | 978 | 5,178 | 4,528 | +650 | 501 |
| Motion and cost / 動態運動加 Cost | 889 | 2,721 | 2,767 | −46 | 71 |

Motion alone reduced outliers by 15, 63, 418 and 154 in the four sections. Adding cost changed these reductions to −1, 21, −52 and −14. Cost protected more previously stable pixels, but also reduced recoveries from severe to near-normal errors from 1,122 to 131. Here severe means more than 32 levels outside the AB range, and near-normal means at most eight.

四段依序為慢移、加速、反向、隨機漂移。只用運動權重依序少 15、63、418、154 點，加 Cost 後淨減少量為 −1、21、−52、−14。Cost 讓更多穩定像素免於明顯誤修，但由嚴重異常回到接近正常的點數也從 1,122 降至 131。此處以超出 AB 亮度區間超過 32 級為嚴重，最多 8 級為接近正常。

**Kinetic 07** · 764 generated frames per variant. With motion alone, 557 tiles recovered and 583 newly crossed the high-error threshold. With cost, 618 recovered and 661 newly crossed it. The original 510,382 high-error tiles thus increased by 26 and 43 respectively. Both variants slightly reduced total absolute luma error. Only six and five extra vectors changed. No directly affected tile crossed the threshold. Changes persisted into later frames.

**Kinetic 07** · 每版 764 張 G。動態運動版消除 557 格、新增 583 格；加 Cost 消除 618 格、新增 661 格。原有 510,382 格大誤差分別增加 26 和 43 格。兩版的全片亮度絕對誤差總和都微降。額外改動僅 6 和 5 個向量，直接改動位置沒有區塊跨越門檻，差異延續到後續畫格。

| Share of changed luma samples with greater error / 亮度改動中誤差增加占比 | Motion / 動態運動 | Motion and cost / 加 Cost |
|---|---:|---:|
| Night Line, stable subtitle mask / 固定字幕遮罩 | 46.13% | 46.16% |
| Kinetic 07, full frame / 全幅 | 49.74% | 49.75% |

The percentages include one-level changes. They do not measure the probability that a motion vector is wrong. / 包含僅相差一級的亮度變動。此比例無法用來判斷光流向量出錯的機率。

Median paired GPU time differences on the RTX 4060 Ti, in ms per source pair, from optical flow through correction including the global survey. / RTX 4060 Ti 每對原幀 GPU 耗時差中位數（ms），從光流到校正結束，包含全域抽樣。

| Clip / 片段 | Matched pairs / 配對筆數 | Motion / 動態運動 | Motion and cost / 加 Cost | Interquartile range with cost / 加 Cost 差值四分位區間 |
|---|---:|---:|---:|---:|
| Night Line | 1,130 | +0.015 | +0.018 | −0.036 to +0.074 |
| Kinetic 07 | 724 | +0.040 | +0.027 | −0.390 to +0.368 |

Timing varied more than the median differences. The motion-only variant reduced Night Line outliers by 0.060% relative to the current filter. Neither variant consistently beat the current filter on both clips. Keep the original behavior pending independent footage. / 計時波動大於中位差。只用運動權重時，Night Line 異常相對原版減少 0.060%。兩版都未能在兩片穩定勝出，建議維持現狀。

### Stationary regions against moving backgrounds / 移動背景中的固定區域

We kept the isolated-vector correction intact and tested a narrower version of motion-only Dynamic. An additional correction still needs a stable center, checked against decoded 8 × 8 differences and luma samples. We sampled 16 points around it, about 32 working pixels away. Four or more must show motion of at least two pixels on changing tiles, across at least two sides. The length of their mean unit direction must reach 0.65. The algorithm uses no subtitle mask, scene labels or cost output. It detects a local motion pattern, without identifying the object.

保留既有孤立向量校正。無 Cost 的 Dynamic 仍需先通過中心的 8 × 8 解碼差異與亮度檢查，再看距離約 32 個工作像素的外圈 16 點。至少 4 點分布在兩側以上、位於有變化的區塊且移動至少 2 像素，平均單位方向向量長度須達 0.65。判斷不讀取字幕遮罩或章節標籤，只辨識局部運動型態。

| Night Line | Extra vectors / 額外向量 | Overlap with subtitle mask / 碰到字幕遮罩 | Net fewer outliers / 淨減少 | Severe regressions / 明顯誤修 | Severe recoveries / 嚴重異常恢復 |
|---|---:|---:|---:|---:|---:|
| Motion only / 動態運動 | 978 | 856 (87.5%) | 650 | 501 | 1,122 |
| With moving surround / 加外圈條件 | 752 | 679 (90.3%) | 519 | 451 | 1,057 |

Overlap counts a 4 × 4 cell if it touches any opaque subtitle pixel. It measures location only. Against the current filter the new variant removed 4,893 subtitle outliers and introduced 4,374. The four sections improved by 3, 2, 295 and 219 respectively. Directly affected 16 × 16 tiles had 75 fewer outliers versus 97 fewer with motion alone.

事後以 4 × 4 光流格是否碰到不透明字幕像素計算重合。重合只能說明位置，不能證明修正正確。相對現有第一層，外圈版消除 4,893 點、新增 4,374 點。慢移、加速、反向、隨機漂移分別淨減少 3、2、295、219 點。只看直接改動的 16 × 16 格，外圈版淨少 75 點，原 Dynamic 淨少 97 點。

Kinetic 07 had just two extra corrections. No directly affected tile crossed the threshold. Across the sequence there were 14 more high-error tiles than with the current filter, versus 26 more with motion alone. Both clips reproduced the earlier control scores. The share of changed samples with increased error was 46.18% on Night Line and 49.74% on Kinetic 07.

Kinetic 07 只額外修了兩個向量。直接位置沒有區塊跨過門檻，全片比原版多 14 格大誤差，先前只用運動權重則多 26 格。兩片原版重測均重現先前評分。改動亮度中誤差增加的比例，字幕片為 46.18%，機械魚片為 49.74%。

**Conclusion.** Keep the existing first stage and static AB repair. On the RTX 4060 Ti the new moving-surround version added a median 0.028 ms per source pair for Night Line and 0.070 ms for Kinetic 07, including optical flow and correction. The respective paired interquartile ranges were −0.029 to +0.085 ms and −0.178 to +0.446 ms. This is a small measured cost with substantial variability. The subtitle gain was under 0.05% relative to the current count, and the moving-object study showed no consistent benefit.

**研究結論。** 保留現有第一層與靜態 AB 修復。RTX 4060 Ti 從光流至校正結束的配對耗時差中位數，外圈版每對原幀在字幕片增加 0.028 ms，在機械魚片增加 0.070 ms，四分位區間各為 −0.029 至 +0.085 ms、−0.178 至 +0.446 ms。增量小但波動明顯。字幕異常相對降幅不到 0.05%，移動物件也未穩定受益。

## Offline run details / 離線實驗環境

- GeForce RTX 4060 Ti, driver 621.24, DLSS-G 310.9.16, NVIDIA default preset, Ada compatibility, D3D11/D3D12, full 3840 × 2160. No display or player timing. / 全幅離線處理，未量測播放器或顯示器。
- Development build based on `f5d36095a25b4063c7868afd1b47820d6d07c953` with local changes. The run used first-stage motion correction and the MFG output before the existing static repair draw. / 使用含本機變更的開發版本。保留第一層光流修正，直接取 MFG 生成結果，未先套用靜止字幕修復。
- The experiment used decoded 8 × 8 differences, raw 4 × 4 B-to-A optical flow and an exact-time B depth estimate from Depth Pro 2-S (352 × 192). The offline harness waited for depth. A live renderer may have to skip it. / 使用解碼端 8 × 8 差異、原始 4 × 4 單向光流與 B 同時間的深度圖。離線允許等候深度，即時播放未必能取得。
- The 120 fps reference for Kinetic 07 was one compressed synthetic clip. PSNR uses pooled squared error of rounded BT.709 luma, peak 255. No claims about HDR, natural footage, perceived ghost counts or sustained 4K 120 fps playback. / Kinetic 07 的 120 fps 對照來自一支壓縮過的合成影片。PSNR 採全體像素的整數亮度平方誤差，峰值 255。結果不能外推至 HDR、實拍、肉眼殘影數或即時 4K 120 fps 播放。

[Research and Validation / 研究與驗證](Research-and-Validation) · [Frame Generation / 畫格生成](Frame-Generation) · [Optical Flow and Motion / 光流與運動](Optical-Flow-and-Motion)

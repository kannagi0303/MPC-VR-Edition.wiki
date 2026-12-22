# 06A. Optical Flow Interpolation / 全畫面光流補幀

**Development build · 2026-12-22 / 開發版，尚未發布**

In Edition Extended, enable frame generation and select **Optical Flow** under **Engine**. It draws the entire intermediate picture without running DLSS MFG. Both engines use the motion correction described in [Chapter 06](Optical-Flow-and-Motion). Only one engine draws the intermediate frames.

在 Edition Extended 開啟補幀，將 Engine 選為 **Optical Flow**，就能用光流直接生成整張中間畫格。兩種引擎共用[第 06 章](Optical-Flow-and-Motion)的前段光流校正，選光流時不執行 DLSS MFG。

## 06A.1 From slow motion to playback / 從慢動作到原速播放

The editing experiment slowed 24 fps footage to 20% at 60 fps. Each source interval then spanned 12.5 display intervals on average. This made it easy to see a rotating panel bend or split as it passed behind a post. At normal speed the same display has only 2.5 intervals per source interval. We used normal-speed viewing to judge whether the distortion was distracting.

剪輯實驗將 24 fps 素材放慢至 20%，輸出 60 fps。相鄰原始畫格平均跨越 12.5 個顯示間隔，方便逐步觀察旋轉板被立柱遮住時，輪廓如何彎曲或破開。播放器維持原速，平均只有 2.5 個間隔。慢動作用來定位問題，原速用來判斷觀感。

## 06A.2 Where each pixel comes from / 每個像素從哪裡來

NVOFA estimates motion on a 4×4 grid. Divide the signed S10.5 components by 32 to get pixel displacement. The shader looks up source positions in A and B for the requested phase, samples the images with six-tap half-pixel filtering and uses occlusion masks to limit contributions from hidden surfaces.

NVOFA 每 4×4 像素提供一個向量。帶符號的 S10.5 分量除以 32 就是像素位移。著色器按時間比例回查 A、B 的取樣位置，以六抽頭濾波取得半像素樣本，再依遮擋遮罩降低不可見表面的權重。

For a uniform 40 px move to the right, halfway through the interval, output x = 25 samples A at 5 and B at 45. Apply the phase before clamping at the image boundary. Outside the active picture, copy A.

例如物件向右移動 40 像素，時間過半時，輸出位置 x = 25 要讀 A 的 5 和 B 的 45。先按時間換算位移，再限制取樣座標。有效畫面外的黑邊沿用 A。

The current pair supplies both directions. Neighboring fields help with occlusion only when the frame sequence and timing match. Positive neighboring intervals must agree with the current interval within 5% or 1 ms, whichever is smaller. Otherwise the current pair stands alone.

同一對畫格分別估算 A→B 和 B→A。前後相鄰畫格的光流可補充遮擋資訊，但連續三對同方向光流無法直接提供同一對的反向對應。序列須連續，時間間隔須為正，與當前間隔的差距不得超過 5% 或 1 毫秒中較小者。不符合時只用當前一對。

## 06A.3 The rotating panel / 旋轉物件

We kept every fifth frame of a synthetic 3840×2160, 120 fps sequence. The 192 originals at 24 fps left 764 intermediate pictures with known references. Frame 683 is 60% of the way from 680 to 685. Its 640×360 crop starts at (2320, 1280). The offline comparison fed different vectors to MFlowFps with no MFG, depth or first-stage correction.

從 4K 120 fps 合成片每五張取一張，留下 192 張原始畫格和 764 張可對照真值的中間畫格。第 683 張位於 680 到 685 的 60%，取左上角 (2320, 1280) 的 640×360 區域。這輪只替換 MFlowFps 的向量來源，排除 MFG、深度與第一層校正。

| Motion input / 光流來源 | 764 generated frames Y MAE / 764 張生成圖亮度平均絕對誤差 | #683 crop Y MAE / 局部誤差 | #683 absolute Y error > 32 / 大誤差像素 | RTX 4060 Ti median ms per pair / 每對估流中位耗時 |
|---|---:|---:|---:|---:|
| One direction, inverse lookup / 單向反查 | 2.801 | 26.60 | 29.96% | 6.655 |
| Three successive pairs / 三段同向 | 2.867 | 26.80 | 31.07% | 6.776 |
| Both directions / 同對雙向 | 2.814 | 25.92 | 30.39% | 11.363 |

Bidirectional flow improved the left face of the panel (19.69 → 15.73) but hurt the ring (18.82 → 24.41). The normal-speed viewing report favored the bidirectional result. GPU times cover motion estimation, dependent copies and conversion over 185 pairs, excluding upload and readback.

雙向讓板子左側的誤差降低，圓環反而變差。原速觀看較喜歡雙向的呈現。表中計時取 185 對，包含估流、相依拷貝和向量轉換，排除上傳及回讀。三段同向還需要下一張原圖，若預讀尚未備妥，24 fps 下相差約 41.67 毫秒。

## 06A.4 What the GPU comparison proves / GPU 對照能證明什麼

With identical vectors, the isolated HLSL implementation matched all three YUV420P8 planes of [MVTools](https://github.com/pinterf/mvtools) 2.7.50 on 764 of 764 generated pictures before encoding. Settings were pel 2, sharp 2, mask 2, ml 100, block 16 and overlap 8. This checks the warp arithmetic. The vectors themselves can still follow the wrong surface.

同一批向量下，獨立 HLSL 實驗在編碼前逐張比對，764 張的三個平面都與 MVTools 一致。這能驗證變形運算，仍無法保證光流追對物件，也不能推論播放器最後的 RGB 輸出與真值相同。

Isolated D3D11 GPU medians were 0.846 ms per new original for half-pixel preparation and 1.000 ms per generated frame for occlusion and warping. With four intermediate frames per pair, the combined median was 1.212 ms per generated frame (P95 1.653 ms).

獨立 GPU 計時中，半像素準備每張新原圖中位數 0.846 毫秒，遮擋與變形每張生成圖 1.000 毫秒。每對生成四張時，分攤後中位數 1.212 毫秒，P95 為 1.653 毫秒。這裡未含估流、解碼、傳輸及顯示，不能直接當作播放時間。

A separate inward-fill experiment reduced wall-region error from 4.6091 to 3.0528 on 116 generated pictures with injected errors and lossy compression. The rotating sequence got slightly worse (3.06961 → 3.09672). The fill stayed experimental. After the player supplied more complete warp inputs, the reported wall flicker disappeared, though small brief deviations remained.

另一次實驗在有損壓縮的白牆樣本注入異常向量，再從可信邊界向內填補。牆面改善，旋轉片略差，因此未採用這項填補。播放器補齊變形所需資料後，實播回饋指出白牆已不再閃爍，偶爾仍有短暫的小幅偏移。

**Development source / 開發版程式位置**

Under `Source/Mfg/`, `FlowInterpolation.cpp` selects the fields, `FlowOcclusion.hlsl` builds the masks and `FlowInterpolate.hlsl` draws the intermediate picture.

追查畫面變形時，先核對所選畫格及光流方向，再看遮擋遮罩與最後的取樣位置。

Previous / 上一章: [06. Optical Flow and Motion](Optical-Flow-and-Motion)

Next / 下一章: [07. Repeat Frame Detection](Repeat-Frame-Detection)

# 01. MPC Video Renderer Architecture

原版 MPC Video Renderer 架構

> Source baseline / 原始碼基準: [MPC Video Renderer 0.11.1 — `6be828b`](https://github.com/Aleksoid1978/VideoRenderer/commit/6be828bfc415aa72286862e6e262eb652abd9a53).

## 1.1 Role of the renderer / 渲染器的角色

MPC Video Renderer is a DirectShow video renderer. It receives decoded video samples, converts the samples into pictures suitable for display, and presents them at the required time. It is not a video decoder. A decoder reconstructs the compressed video; the renderer processes and displays the decoded result.

MPC Video Renderer 是 DirectShow 影片渲染器。它接收已解碼的影片樣本，將樣本轉換為適合顯示的影像，並在指定時間呈現。它不是影片解碼器。解碼器負責還原壓縮影片，渲染器負責處理並顯示解碼結果。

The player manages a DirectShow filter graph. A source filter and splitter deliver compressed streams to decoders. The audio and video renderers receive their respective decoded samples. A shared graph reference clock provides a common time base.

播放器管理 DirectShow Filter Graph。來源 Filter 與分離器將壓縮影音串流交給解碼器，音訊與影片渲染器分別接收解碼結果。共用的 Graph 參考時鐘提供共同時間基準。

```mermaid
flowchart TD
    S[Source / Splitter] --> VD[Video Decoder]
    S --> AD[Audio Decoder]
    VD --> VR[MPC Video Renderer]
    AD --> AR[Audio Renderer]
    VR --> D[Display]
    AR --> O[Audio Output]
    C[Graph Reference Clock] -.-> VR
    C -.-> AR
```

This is a simplified filter graph. The source and splitter may be one filter, and the reference clock may come from an audio renderer or another graph component.

這是簡化的 Filter Graph。來源與分離器可能是同一個 Filter；參考時鐘也可能來自音訊渲染器或其他 Graph 元件。

## 1.2 Sample delivery and timing / 樣本傳遞與時序

A DirectShow `IMediaSample` carries video data and may carry start and end timestamps, format changes and state flags. The input pin negotiates the media type and allocator with the upstream decoder. Hardware decoder surfaces can also be shared through supported interfaces.

DirectShow 的 `IMediaSample` 攜帶影片資料，也可能包含開始與結束時間戳、格式變更及狀態旗標。輸入 Pin 與上游解碼器協商媒體格式與記憶體配置方式；支援的介面也可用來傳遞硬體解碼表面。

In the upstream implementation, `CMpcVideoRenderer::Receive()` calls `PrepareReceive()`, handles the paused state, and waits for render time. `DoRenderSample()` delegates the sample to the selected video processor. The D3D11 `ProcessSample()` gets its timestamp, calls `CopySample()`, and renders the first picture. When double-rate deinterlacing is active, a second field-based picture may be rendered if it is not too late.

在原版實作中，`CMpcVideoRenderer::Receive()` 呼叫 `PrepareReceive()`、處理暫停狀態，並等待呈現時間。`DoRenderSample()` 將樣本交給選定的影片處理器。D3D11 的 `ProcessSample()` 取得時間戳、呼叫 `CopySample()`，再呈現第一張畫面。雙倍速去交錯啟用時，若時序仍允許，也可呈現第二張基於場的畫面。

```mermaid
sequenceDiagram
    participant D as Decoder
    participant R as CMpcVideoRenderer
    participant P as CDX11VideoProcessor
    participant X as DXGI
    D->>R: IMediaSample
    R->>R: PrepareReceive / wait for render time
    R->>P: DoRenderSample / ProcessSample
    P->>P: CopySample / Render
    P->>X: Present
```

The sequence describes normal running playback. Paused seeking, format changes and double-rate deinterlacing have additional paths. Upstream timing is not equivalent to the multi-frame generation scheduler introduced by Edition.

此時序圖描述一般播放狀態。暫停定位、格式變更與雙倍速去交錯另有處理路徑。原版的時序管理不等同於 Edition 加入的多幀生成排程器。

## 1.3 D3D9 and D3D11 / D3D9 與 D3D11

The original renderer contains two graphics backends. The Direct3D 9 backend uses DXVA2 video processing and D3D9 shaders. The Direct3D 11 backend uses a D3D11 video processor, D3D11 shaders and DXGI presentation. Both backends can use hardware-assisted or shader-based processing, depending on the input format and device capabilities.

原版包含兩種圖形後端。Direct3D 9 後端使用 DXVA2 Video Processor 與 D3D9 Shader；Direct3D 11 後端使用 D3D11 Video Processor、D3D11 Shader 與 DXGI 畫格呈現。兩者皆可依輸入格式與裝置能力選用硬體輔助或 Shader 處理。

```mermaid
flowchart TD
    A[Decoded sample] --> B{Selected backend}
    B --> C[D3D9]
    B --> D[D3D11]
    C --> E[DXVA2 VP / D3D9 shaders]
    D --> F[D3D11 VP / D3D11 shaders]
    E --> G[D3D9 presentation]
    F --> H[DXGI presentation]
```

| Area / 領域 | D3D9 | D3D11 |
| --- | --- | --- |
| Hardware video processing / 硬體影片處理 | DXVA2 VP | D3D11 VP |
| Shader processing / Shader 處理 | Pixel shaders | Pixel shaders; compute shaders for some tasks |
| Presentation / 呈現 | D3D9 | DXGI swap chain |

The Edition extensions described in later chapters target D3D11. This does not mean that the upstream D3D9 path was replaced by a D3D12 renderer.

後續章節所述 Edition 擴充功能以 D3D11 為目標。這不代表原版 D3D9 路徑已被 D3D12 渲染器取代。

## 1.4 Color reconstruction and conversion / 色度重建與色彩轉換

Many decoded videos use a YCbCr format with subsampled chroma. NV12 stores one full-resolution luma plane and an interleaved chroma plane at half the width and height. P010 also uses 4:2:0 sampling but carries 10-bit values in 16-bit storage. A renderer must reconstruct the chroma samples and interpret the correct color range, matrix and transfer function before display.

許多解碼影片使用色度次取樣的 YCbCr 格式。NV12 儲存一個全解析度亮度平面，以及寬高各為一半的交錯色度平面。P010 同樣採用 4:2:0 取樣，但以 16 位元儲存空間承載 10 位元值。渲染器必須在顯示之前重建色度樣本，並正確解讀色彩範圍、矩陣與轉移函數。

Chroma upsampling and image upscaling are different operations. The first reconstructs missing chroma samples within the source picture; the second changes the spatial dimensions of the picture. Hardware video processors may combine them in a single processing operation.

色度升取樣與影像放大是不同的操作。前者在來源影像內重建缺少的色度樣本；後者改變整張影像的空間尺寸。硬體 Video Processor 可以在同一次處理中完成兩者。

```mermaid
flowchart LR
    Y[Full-size Y plane] --> C[Color reconstruction]
    UV[Half-size CbCr plane] --> C
    C --> R[RGB picture]
    R --> S[Optional spatial scaling]
```

For normalized nonlinear Rec.709 RGB, the luma relation is:

對正規化的非線性 Rec.709 RGB，亮度訊號關係為：

$$Y'=0.2126R'+0.7152G'+0.0722B'$$

The equation illustrates one color-space relationship, not the complete conversion for every source. The upstream code uses media format and color metadata to choose the required conversion. HDR and other matrix coefficients require their own handling.

此公式說明其中一種色彩空間關係，並非所有來源的完整轉換。原版程式依媒體格式與色彩中繼資料選擇所需的轉換。HDR 與其他矩陣係數需另行處理。

## 1.5 Video processor and shader routing / Video Processor 與 Shader 路徑

The D3D11 video processor (`CD3D11VP`) uses `ID3D11VideoContext::VideoProcessorBlt()` for supported inputs. It can perform color conversion, filtering, scaling and deinterlacing within the capabilities of the driver. The original code also includes NVIDIA and Intel super-resolution extensions and an NVIDIA RTX Video HDR extension. These are not newly introduced DLSS algorithms in Edition.

D3D11 Video Processor（`CD3D11VP`）對支援的輸入使用 `ID3D11VideoContext::VideoProcessorBlt()`，可在驅動程式能力範圍內執行色彩轉換、濾波、縮放與去交錯。原版也已包含 NVIDIA、Intel 超解析度擴充及 NVIDIA RTX Video HDR 擴充；這些並非 Edition 新增的 DLSS 演算法。

`CDX11VideoProcessor::Process()` can render directly through the video processor when no additional shader transformation or post-processing is needed. Otherwise it uses an intermediate texture. If hardware processing is not ready, it can use a conversion shader or an existing source texture. Optional resizing and post-processing follow.

當不需要額外 Shader 轉換或後處理時，`CDX11VideoProcessor::Process()` 可以透過 Video Processor 直接渲染至目標；否則使用中間 Texture。若硬體處理未就緒，可改用色彩轉換 Shader 或既有來源 Texture，再進行必要的縮放與後處理。

```mermaid
flowchart TD
    A[Decoded picture] --> B{D3D11 VP ready?}
    B -->|Yes| C{Direct output possible?}
    C -->|Yes| F[Render target]
    C -->|No| D[VP intermediate texture]
    B -->|No| E[Conversion shader or source texture]
    D --> G[Resize and optional post-processing]
    E --> G
    G --> F
```

Shader scaling is a spatial reconstruction problem. A simple separable resampling model is:

Shader 縮放屬於空間重建問題。簡化的可分離取樣模型可表示為：

$$I'(x,y)=\sum_{i,j} I(i,j)h(x/s_x-i)h(y/s_y-j)$$

Here, $h$ is a reconstruction kernel and $s_x,s_y$ are the scale factors. The upstream shader collection includes Lanczos and Spline kernels. This formula explains the general method; the actual implementation selects different paths and kernels according to settings.

其中 $h$ 為重建核，$s_x,s_y$ 為縮放倍率。原版 Shader 集合包含 Lanczos 與 Spline 等重建核。此公式說明一般原理；實際實作依設定選擇不同路徑及重建核。

## 1.6 HDR, overlays and final output / HDR、疊加層與最終輸出

The upstream renderer already handles HDR10, HLG, partial Dolby Vision support, HDR-to-SDR conversion and HDR metadata output. The D3D11 path includes optional HDR measurement, tone mapping, post-scale shaders and final dithering. Dithering helps reduce visible quantization patterns when high-precision processing is converted to a lower output bit depth.

原版已支援 HDR10、HLG、部分 Dolby Vision、HDR 轉 SDR 與 HDR 中繼資料輸出。D3D11 路徑包含選用的 HDR 測量、影調映射、縮放後 Shader 與最終 Dithering。當高精度處理結果轉為較低位元深度輸出時，Dithering 有助於減少可見的量化紋理。

Subtitles, alpha bitmaps and playback statistics are also part of the upstream renderer. In ordinary D3D11 rendering, `Render()` obtains the swap-chain back buffer, processes the picture, composites the applicable overlays and calls `Present(1, 0)`. Some special paths, such as stereo conversion, place subtitles at a different point.

字幕、Alpha Bitmap 與播放統計也是原版功能。在一般 D3D11 渲染中，`Render()` 取得 Swap Chain Back Buffer、處理畫面、合成適用的疊加層，再呼叫 `Present(1, 0)`。立體影像轉換等特殊路徑可能在不同階段合成字幕。

## 1.7 What Edition builds on / Edition 的基礎

The original renderer already solves many display problems. Edition retains this foundation and adds analysis, reconstruction and scheduling work that can use several video frames. The new architecture must coexist with the original format handling, player integration, hardware video processing and presentation behavior.

原版已解決許多顯示相關問題。Edition 保留這個基礎，再加入可利用多個影片畫格的分析、重建與排程工作。新架構必須與原有格式處理、播放器整合、硬體影片處理及呈現機制共存。

## Source code / 原始碼

| Source / 原始碼 | Main area / 主要內容 |
| --- | --- |
| [VideoRenderer.cpp](https://github.com/Aleksoid1978/VideoRenderer/blob/6be828bfc415aa72286862e6e262eb652abd9a53/Source/VideoRenderer.cpp#L536-L640) | Sample delivery and clock wait / 樣本傳遞與時鐘等待 |
| [VideoRendererInputPin.cpp](https://github.com/Aleksoid1978/VideoRenderer/blob/6be828bfc415aa72286862e6e262eb652abd9a53/Source/VideoRendererInputPin.cpp) | Input negotiation / 輸入協商 |
| [DX11VideoProcessor.cpp: ProcessSample](https://github.com/Aleksoid1978/VideoRenderer/blob/6be828bfc415aa72286862e6e262eb652abd9a53/Source/DX11VideoProcessor.cpp#L2480-L2538) | Sample handling / 樣本處理 |
| [DX11VideoProcessor.cpp: Process](https://github.com/Aleksoid1978/VideoRenderer/blob/6be828bfc415aa72286862e6e262eb652abd9a53/Source/DX11VideoProcessor.cpp#L3637-L3794) | VP and shader routing / VP 與 Shader 路徑 |
| [DX11VideoProcessor.cpp: Render](https://github.com/Aleksoid1978/VideoRenderer/blob/6be828bfc415aa72286862e6e262eb652abd9a53/Source/DX11VideoProcessor.cpp#L2951-L3166) | Composition and presentation / 合成與呈現 |
| [D3D11VP.cpp](https://github.com/Aleksoid1978/VideoRenderer/blob/6be828bfc415aa72286862e6e262eb652abd9a53/Source/D3D11VP.cpp#L712-L956) | Vendor extensions and VP operation / 廠商擴充與 VP 操作 |
| [DX9VideoProcessor.cpp](https://github.com/Aleksoid1978/VideoRenderer/blob/6be828bfc415aa72286862e6e262eb652abd9a53/Source/DX9VideoProcessor.cpp) | D3D9 backend / D3D9 後端 |
| [DXVA2VP.cpp](https://github.com/Aleksoid1978/VideoRenderer/blob/6be828bfc415aa72286862e6e262eb652abd9a53/Source/DXVA2VP.cpp) | DXVA2 hardware VP / DXVA2 硬體 VP |
| [Shader sources](https://github.com/Aleksoid1978/VideoRenderer/tree/6be828bfc415aa72286862e6e262eb652abd9a53/Shaders) | Conversion, scaling, HDR and final passes / 轉換、縮放、HDR、最終處理 |

## References / 參考資料

- [MPC Video Renderer upstream README](https://github.com/Aleksoid1978/VideoRenderer/blob/6be828bfc415aa72286862e6e262eb652abd9a53/Readme.md)
- [Microsoft — Overview of Data Flow in DirectShow](https://learn.microsoft.com/en-us/windows/win32/directshow/overview-of-data-flow-in-directshow)
- [Microsoft — Clock Times](https://learn.microsoft.com/en-us/windows/win32/directshow/clock-times)
- [Microsoft — VideoProcessorBlt](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11videocontext-videoprocessorblt)

Next / 下一章: [02. Edition Architecture](Edition-Architecture)

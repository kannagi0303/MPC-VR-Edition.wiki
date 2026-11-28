# 00. Why MPC Video Renderer? / 為什麼選擇 MPC Video Renderer？

Start with a renderer that already works well. Edition focuses on adapting and combining existing technologies for everyday video playback, rather than replacing the player or pursuing a new algorithm for its own sake.

從已能良好運作的渲染器出發。Edition 著重調整並整合既有技術，使其適合日常影片播放，而非替換播放器或為了創新而開發新演算法。

## 0.1 Background / 背景

I started this project to try NVIDIA DLSS Frame Generation for video playback with the player and renderer I already use. I was interested in how these technologies could improve the viewing experience, not in building another media player from scratch.

MPC Video Renderer provides an existing playback foundation. By extending it, Edition can focus on video processing, image quality, motion, and performance while keeping the original playback environment.

我開始這個專案，是想在原本使用的播放器與渲染器中，嘗試將 NVIDIA DLSS Frame Generation 應用於影片播放。我關心的是如何利用這些技術改善觀看體驗，而不是從頭建立另一個媒體播放器。

MPC Video Renderer 提供了既有的播放基礎。透過擴充它，Edition 能保留原有的播放環境，並將開發重心放在影片處理、畫質、動態表現及效能。

## 0.2 An existing playback architecture / 既有的播放架構

MPC Video Renderer is an open-source DirectShow video renderer licensed under GPL v3. The upstream project provides full support for MPC-BE. DirectShow separates media reading, stream splitting, decoding, and rendering into components called filters.

This separation makes it possible to extend the video renderer without replacing the player, video decoder, or audio processing system. It also provides an existing system for media timestamps, playback state, subtitles, and display output.

MPC Video Renderer 是以 GPL v3 授權發布的開放原始碼 DirectShow 影片渲染器。原版專案提供對 MPC-BE 的完整支援。DirectShow 將媒體讀取、串流分離、解碼及渲染分成稱為 Filter 的元件。

這種架構讓我們可以擴充影片渲染器，而不必替換播放器、影片解碼器或音訊處理系統。同時也能利用既有的媒體時間戳、播放狀態、字幕與顯示輸出機制。

```mermaid
flowchart TD
    A[Media Source / Splitter] --> B[Video Decoder]
    A --> C[Audio Decoder]
    B --> D[MPC Video Renderer]
    C --> E[Audio Renderer]
    D --> F[Display]
    E --> G[Audio Output]
    H[Graph Reference Clock] -.-> D
    H -.-> E
```

The renderer receives decoded video before it is displayed. This is a practical place to apply image enhancement, super resolution, and frame generation. The diagram is a simplified filter graph; the actual filters and clock source depend on the player and media.

渲染器在影像顯示之前接收已解碼的影片，因此是適合加入影像強化、超解析度及補幀技術的位置。此圖為簡化的 Filter Graph；實際使用的 Filter 與參考時鐘來源會因播放器及媒體而異。

## 0.3 Active development and modern technologies / 積極開發與現代技術

One reason I chose MPC Video Renderer is its active development. Its release history, source changes, and nightly builds show ongoing work on compatibility, playback, and new GPU features.

I was also interested in its support for NVIDIA RTX Video Super Resolution (VSR). The original renderer already integrates newer GPU features, including RTX Video HDR, through the D3D11 video processor. These features exist alongside conventional hardware video processing and shaders.

For me, choosing a project that continues to develop is important. It provides an existing foundation that can evolve with hardware, drivers, and video playback requirements.

我選擇 MPC Video Renderer 的其中一個原因，是它仍在積極開發。從版本發布紀錄、原始碼變更與 Nightly Builds 可以看出，它持續改善相容性、播放功能，並加入新的 GPU 特性。

我也很重視它對 NVIDIA RTX Video Super Resolution（VSR）的支援。原版渲染器已透過 D3D11 Video Processor 整合包括 RTX Video HDR 在內的新式 GPU 功能，並與傳統硬體影片處理及 Shader 共存。

對我而言，選擇一個持續發展的專案相當重要。它不只是現有的技術基礎，也能隨著硬體、驅動程式及影片播放需求繼續發展。

For the actual VSR and RTX Video HDR integration in the base version, see [`CD3D11VP::SetSuperResNvidia()` and `CD3D11VP::SetRTXVideoHDRNvidia()`](https://github.com/Aleksoid1978/VideoRenderer/blob/6be828bfc415aa72286862e6e262eb652abd9a53/Source/D3D11VP.cpp#L712-L879). The availability of these features depends on the hardware, driver, format, and settings.

原版 VSR 與 RTX Video HDR 的實際整合可參考上方兩個函式。這些功能是否可用，取決於硬體、驅動程式、格式及設定。

## 0.4 Existing technologies / 既有技術

The original renderer already covers many parts of video playback. Edition does not need to replace these parts just to introduce a new image processing method.

原版渲染器已涵蓋影片播放中的許多處理環節。Edition 不需要為了加入新的影像處理方法而取代這些既有功能。

| Technology / 技術 | Role / 用途 |
| --- | --- |
| Direct3D 9 / 11 | GPU rendering / GPU 渲染 |
| DXVA2 / D3D11 Video Processor | Hardware video processing / 硬體影片處理 |
| Chroma upsampling | Chroma reconstruction / 彩度重建 |
| Color space conversion | Conversion between video and output color representations / 影片與輸出色彩表示轉換 |
| Deinterlacing | Interlaced video processing / 去交錯處理 |
| Shader-based scaling | Image resizing / 影像縮放 |
| RTX Video Super Resolution | Driver-supported video upscaling / 驅動程式支援的影片放大 |
| HDR processing | HDR output and tone mapping / HDR 輸出與影調映射 |
| Dithering | Reduce visible quantization artifacts / 降低量化誤差的可見性 |
| Subtitle composition | Subtitle display / 字幕合成 |
| Frame presentation | Timing and display output / 時序與顯示輸出 |

The original project supports both hardware video processing and shader-based paths. Not every video format uses the same path. This flexibility is useful when adding new methods while retaining existing behavior.

原版專案同時支援硬體影片處理與 Shader 處理路徑。並非所有影片格式都使用相同路徑。這種彈性有利於在保留既有運作方式的同時加入新方法。

## 0.5 Extending rather than replacing / 擴充而非重新建立

Edition is not designed to replace every conventional method with AI. Hardware video processing and shaders are already useful for many tasks. AI models are added where they offer a practical benefit, such as image reconstruction, frame generation, or depth estimation.

I prefer to combine existing technologies and research rather than develop a new method for every task. The important part is choosing the right technology for each purpose and finding a way for these technologies to work together.

Edition 的設計目的不是以 AI 取代所有傳統方法。硬體影片處理與 Shader 已經適合許多工作。AI 模型則用於能帶來實際效益的處理，例如影像重建、補幀或深度估計。

我更傾向結合既有的技術與研究成果，而不是為每一項工作重新發明一種方法。重要的是為每個用途選擇合適的技術，並找出讓這些技術共同運作的方式。

```mermaid
flowchart TD
    subgraph Base[Original MPC Video Renderer]
        A[DirectShow playback]
        B[Video Processor / Shaders]
        C[Presentation and display]
    end
    subgraph Added[Edition extensions]
        D[DLSS SR / DLAA]
        E[DLSS Frame Generation]
        F[Depth Estimation]
        G[Video Enhancement]
    end
    A --> H[Integrated video processing]
    B --> H
    C --> H
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I[Display]
```

The diagram groups technologies by origin. Their conditional processing order is described in [Video Processing Pipeline](Video-Processing-Pipeline).

此圖依技術來源分組，條件式處理順序請參閱 [影片處理管線](Video-Processing-Pipeline)。

## 0.6 Trade-offs and design goals / 取捨與設計目標

Using an existing renderer also means working within its architecture. DirectShow is a legacy Windows media framework, and Edition must respect its filter graph, sample delivery, and playback state. Adding new GPU processing requires careful work on frame timing, texture ownership, synchronization, and compatibility with the original paths.

Edition focuses on image quality, playback smoothness, and processing efficiency. I do not think higher GPU usage alone means a better viewing experience. A new method should provide a useful visual improvement at a reasonable cost. Where possible, the same motion, depth, or frame data can serve more than one feature.

採用既有渲染器也代表必須在其架構內進行開發。DirectShow 是 Windows 的舊有媒體框架，Edition 必須配合其 Filter Graph、樣本傳遞及播放狀態。加入新的 GPU 處理時，也必須仔細處理畫格時序、材質資源的所有權、同步及原有路徑的相容性。

Edition 著重畫質、播放流暢度及處理效率。我不認為更高的 GPU 使用量本身就代表更好的觀看體驗。新的方法應以合理的運算成本帶來有意義的視覺改善。在條件允許時，同一份運動、深度或畫格資料也可以供多項功能使用。

## References / 參考資料

- [MPC Video Renderer — source and project information](https://github.com/Aleksoid1978/VideoRenderer)
- [MPC Video Renderer 0.11.1.2636 — Edition's upstream base](https://github.com/Aleksoid1978/VideoRenderer/releases/tag/0.11.1)
- [Upstream release history](https://github.com/Aleksoid1978/VideoRenderer/releases)
- [Upstream development history](https://github.com/Aleksoid1978/VideoRenderer/blob/master/history.txt)
- [Nightly Builds](https://github.com/Aleksoid1978/VideoRenderer/wiki/Nightly-builds)
- [Super Resolution — upstream Wiki](https://github.com/Aleksoid1978/VideoRenderer/wiki/Super-Resolution)
- [D3D11VP.cpp — pinned upstream implementation](https://github.com/Aleksoid1978/VideoRenderer/blob/6be828bfc415aa72286862e6e262eb652abd9a53/Source/D3D11VP.cpp)
- [MPC-BE](https://github.com/Aleksoid1978/MPC-BE)
- [Microsoft — About DirectShow Filters](https://learn.microsoft.com/en-us/windows/win32/directshow/about-directshow-filters)
- [Microsoft — About the Filter Graph Manager](https://learn.microsoft.com/en-us/windows/win32/directshow/about-the-filter-graph-manager)
- [MPC-VR-Edition — version 0.3.1 README](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/.github/README.md)

---

[Home / 首頁](Home) · Next / 下一頁: [01. MPC Video Renderer Architecture](MPC-Video-Renderer-Architecture)

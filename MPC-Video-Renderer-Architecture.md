# 01. MPC Video Renderer Architecture

原版 MPC Video Renderer 架構

> Source baseline / 原始碼基準: [MPC Video Renderer 0.11.1.2636 — `6be828b`](https://github.com/Aleksoid1978/VideoRenderer/commit/6be828bfc415aa72286862e6e262eb652abd9a53).

Keep the original playback foundation. DirectShow supplies the media timeline, and MPC Video Renderer supplies video processing and presentation. Edition adds processing choices at that boundary.

保留原有播放基礎。DirectShow 提供媒體時間軸，MPC Video Renderer 負責影片處理及呈現；Edition 在這個介面上增加處理選擇。

## 1.1 Role of the renderer / 渲染器的角色

MPC Video Renderer receives decoded video samples through DirectShow. It processes these samples into pictures suitable for display and presents them at the required time. The video decoder and audio renderer remain separate components of the playback system.

A video sample can carry timestamps and format information in addition to the decoded picture. The graph reference clock provides a common time base for playback. This separation is important because Edition can extend video processing without replacing the decoder, audio renderer, or player.

MPC Video Renderer 透過 DirectShow 接收已解碼的影片樣本，將其處理為適合顯示的影像，並在指定時間呈現。影片解碼器與音訊渲染器仍是播放系統中的獨立元件。

影片樣本除了已解碼的影像，也可以攜帶時間戳及格式資訊。Filter Graph 的參考時鐘提供共同的播放時間基準。這種分工相當重要，因為 Edition 可以擴充影片處理，而不必取代解碼器、音訊渲染器或播放器。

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

This is a simplified DirectShow filter graph. The source and splitter may be one filter, and the reference clock may come from an audio renderer or another graph component.

這是簡化的 DirectShow Filter Graph。來源與分離器可能是同一個 Filter，參考時鐘也可能來自音訊渲染器或其他 Graph 元件。

## 1.2 Rendering foundation / 渲染基礎

The original renderer contains Direct3D 9 and Direct3D 11 backends. Both support hardware video processing and shaders. The D3D11 backend uses a DXGI swap chain for presentation and provides the foundation for the extended features in Edition.

The processing path depends on the video format, hardware capabilities and renderer settings. For example, the D3D11 video processor can write directly to the render target when no additional shader processing is needed. Other paths use intermediate textures for conversion, resizing or additional processing.

原版渲染器包含 Direct3D 9 與 Direct3D 11 兩種後端，兩者皆支援硬體影片處理與 Shader。D3D11 後端透過 DXGI Swap Chain 呈現畫格，也是 Edition 擴充功能所使用的基礎。

實際處理路徑取決於影片格式、硬體能力及渲染器設定。例如，不需要額外 Shader 處理時，D3D11 Video Processor 可以直接將結果寫入渲染目標；其他路徑則使用中間 Texture 進行轉換、縮放或額外處理。

```mermaid
flowchart TD
    A[Decoded video] --> B{Video processing path}
    B --> C[Hardware Video Processor]
    B --> D[Shader conversion / Source texture]
    C -->|Direct output when possible| F[Render target]
    C -->|Intermediate texture| E[Scaling / Optional post-processing]
    D --> E
    E --> F
    F --> G[Applicable overlays]
    G --> H[Presentation]
```

The diagram summarizes the original D3D11 processing paths. It is not a fixed sequence for all formats and settings. The original renderer also handles deinterlacing, HDR, subtitles, dithering and vendor-specific features such as RTX Video Super Resolution (VSR).

此圖概述原版 D3D11 的處理路徑，並非所有格式及設定都遵循相同的固定順序。原版也處理去交錯、HDR、字幕、Dithering，以及 RTX Video Super Resolution（VSR）等廠商提供的擴充功能。

## 1.3 Preserving the original capabilities / 保留原版能力

Before starting Edition, I already used MPC Video Renderer as my default renderer. I was satisfied with its stable and smooth playback, support for new features, and open-source development. I did not start Edition because I was dissatisfied with the original renderer. It was simply the most natural foundation for my project.

The design goal is to retain all of the original renderer's capabilities while providing additional processing options. DLSS SR, for example, is an additional option, not a replacement for RTX VSR or the original scaling methods. New paths have their own compatibility requirements; not every feature can be active at the same time or on every video format.

在開始 Edition 之前，我就已經將 MPC Video Renderer 作為預設渲染器。我很滿意它穩定、流暢的播放表現、對新特性的支援，以及開放原始碼的開發方式。我並不是因為對原版不滿才開始開發 Edition，而是對我而言，它是最自然的開發基底。

設計目標是在保留原版所有能力的前提下，提供額外的處理選項。例如，DLSS SR 是新增的選項，而不是取代 RTX VSR 或原版的縮放方法。新增的處理路徑也有各自的相容性條件，並非所有功能都能同時啟用或適用於所有影片格式。

## 1.4 From frame generation to further research / 從補幀延伸至其他研究

My original plan was to add DLSS Multi Frame Generation (MFG). As development progressed, I also became interested in DLSS Super Resolution (SR). Both belong to the same DLSS technology stack, so extending the project to include SR was a natural direction for further research.

DLSS was originally designed for real-time graphics, especially games. Games can provide depth and motion information from their rendering engines. A decoded video does not normally contain the same information. This raised a research question for me: if the renderer could estimate depth from video and provide suitable motion information, could DLSS also produce better results for video playback?

The purpose of this research is to explore the potential of these technologies, especially when depth information is available. It is not based on the assumption that DLSS must produce better results than the original renderer's methods. Estimated depth and motion are also different from the data available in a game engine, so the results need to be evaluated in actual playback.

我最初只打算加入 DLSS Multi Frame Generation（MFG）。隨著開發進行，我也開始對 DLSS Super Resolution（SR）產生興趣。兩者屬於相同的 DLSS 技術棧，因此將研究延伸至 SR 是很自然的方向。

DLSS 原先是為即時圖形渲染所設計，尤其是遊戲。遊戲可以由渲染引擎提供深度與運動資訊，而已解碼的影片通常不包含相同的資訊。這讓我產生了一個研究問題：如果渲染器能從影片估計深度，並提供適合的運動資訊，DLSS 是否也能在影片播放中帶來更好的結果？

這項研究的目的，是探索這些技術的應用潛力，尤其是在具備深度資訊的情況下，而不是預先認定 DLSS 一定優於原版的處理方法。估計得到的深度與運動資訊也不同於遊戲引擎提供的資料，因此仍需要透過實際播放評估結果。

The next chapter introduces the architecture of Edition and how these extensions fit into the existing playback system.

下一章將介紹 Edition 的架構，以及這些擴充功能如何融入既有的播放系統。

## References / 參考資料

- [MPC Video Renderer — upstream README](https://github.com/Aleksoid1978/VideoRenderer/blob/6be828bfc415aa72286862e6e262eb652abd9a53/Readme.md)
- [VideoRenderer.cpp — DirectShow sample delivery and timing](https://github.com/Aleksoid1978/VideoRenderer/blob/6be828bfc415aa72286862e6e262eb652abd9a53/Source/VideoRenderer.cpp#L536-L640)
- [DX11VideoProcessor.cpp — VP and shader routing](https://github.com/Aleksoid1978/VideoRenderer/blob/6be828bfc415aa72286862e6e262eb652abd9a53/Source/DX11VideoProcessor.cpp#L3637-L3794)
- [D3D11VP.cpp — vendor extensions](https://github.com/Aleksoid1978/VideoRenderer/blob/6be828bfc415aa72286862e6e262eb652abd9a53/Source/D3D11VP.cpp#L712-L879)
- [NVIDIA DLSS](https://github.com/NVIDIA/DLSS)
- [MPC-VR-Edition — README](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/.github/README.md)

---

Previous / 上一章: [00. Why MPC Video Renderer?](Why-MPC-Video-Renderer) · [Home / 首頁](Home) · Next / 下一章: [02. Edition Architecture](Edition-Architecture)

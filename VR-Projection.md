# 24. VR Projection

VR 投影

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

Convert a supported fisheye source to a conventional 16:9 composition before shared video processing. Stereographic mapping and the two framing controls provide a usable balance between view direction, edge distortion and unavailable coverage.

先將支援的魚眼來源轉換成一般 16:9 構圖，再進入共用影片處理。球極投影及兩項取景控制在視線方向、邊緣扭曲與不可用範圍間提供實用取捨。

## 24.1 A flat view from a fisheye source / 從魚眼來源取得平面視野

VR Projection is an optional preprocessing route for ordinary flat-screen viewing. It selects one eye of a supported full side-by-side fisheye picture and maps it to a 16:9 canvas. The goal is a usable conventional viewing composition with black regions preserved where the selected lens has no source coverage.

The November 17–18 development record describes testing different projection and framing approaches with a local preview. The developer selected pure stereographic projection with finite framing and reported that the initial result was good, then requested a wider control range and integration with SR/MFG. The current source confirms the stereographic mapping; it is not an equirectangular panorama output.

VR Projection 是面向一般平面螢幕觀看的選用影片前處理路徑。它選取支援的完整左右並排魚眼畫面中的一眼，映射至 16:9 畫布。目標是取得適合一般觀看的構圖，並在所選鏡頭沒有來源涵蓋的區域保留黑色。

11 月 17 至 18 日開發紀錄描述利用本機預覽測試不同投影及構圖方式。開發者選定純球極投影及有限取景，回報初期成品良好，再要求更廣控制範圍及 SR／MFG 整合。現行原始碼確認為球極映射，而非等距柱狀全景輸出。

![Projection selects one eye and remaps the supported lens to a flat picture before ordinary video processing.](./assets/vr-projection-overview.png)

*Projection selects one eye and remaps the supported lens to a flat picture before ordinary video processing.*

*投影選取一眼，將支援鏡頭映射成平面畫面後，再進入一般影片處理。*

## 24.2 Supported input and profiles / 支援來源與設定檔

`CanProjectJvr()` requires an enabled valid projection, a source width exactly twice its height (two square eyes), progressive SDR, no rotation, flip or half-over-under conversion, and no RTX Video HDR. The supported preset is not a general detector for every VR180, VR360 or camera lens. The projection reads profile files next to the renderer under `VRProfiles/`. `FindMediaProfile()` accepts type `JVR_SBS`, requires a name, matches a filename case-insensitively, and otherwise chooses the longest matching prefix. An exact match takes priority.

Profiles control recognition; the current optical center and focal value are built into `jvr::Eye`, not read from the INI. The supplied build-support example defines the profile name and matching prefix. Keeping file matching separate from the renderer avoids embedding every filename convention in C++.

`CanProjectJvr()` 要求啟用且有效的投影、來源寬度恰為高度兩倍（兩個正方形眼畫面）、逐行 SDR、不旋轉、不翻轉、不進行半高上下轉交錯，且未使用 RTX Video HDR。支援的預設不是可辨識每種 VR180、VR360 或攝影鏡頭的通用偵測器。投影讀取 Renderer 旁 `VRProfiles/` 的設定檔。`FindMediaProfile()` 接受 `JVR_SBS` 類型並要求名稱，先不分大小寫比對完整檔名，否則採用最長相符前綴；完整比對優先。

設定檔控制辨識；目前光學中心與焦距值內建於 `jvr::Eye`，不是從 INI 讀取。隨建置提供的範例定義名稱與比對前綴。將檔名辨識與 Renderer 分離，避免將各種檔名慣例硬編入 C++。

```ini
[Profile]
Name=Example

[Match]
StartsWith=JVR-

[Projection]
Type=JVR_SBS
```

Illustrative profile with a neutral name; the shipped example is in `build-support/VRProfiles/`.

中性名稱的示意設定檔；隨附範例位於 `build-support/VRProfiles/`。

## 24.3 Inverse stereographic mapping / 反球極投影映射

Inverse mapping visits each output pixel once and finds its source coordinate. For output plane coordinates $(x,y)$, the shader forms the unnormalized inverse stereographic ray $r$. The common positive normalization can be omitted because the subsequent equidistant fisheye lookup needs only its direction. The built-in vertical plane half-height is $2\tan(110^\circ/4)$ and the horizontal half-width is 16/9 times this value. The nominal 110-degree vertical field applies at the centered unit-scale projection.

For a pitched ray $(r_x,r_y,r_z)$, the radial distance and lens angle are computed with `length` and `atan2`. The lens uses the optical center $(0.5,0.5)$ and focal coefficient $299.3/1024$ in eye-local normalized coordinates. This is a fixed equidistant lens approximation, not a per-camera calibrated distortion model.

反向映射逐一走訪輸出像素並尋找來源座標。對輸出平面座標 $(x,y)$，Shader 建立未正規化的反球極射線 $r$。因後續等距魚眼查找只需方向，可省略共同正的正規化係數。內建垂直平面半高為 $2\tan(110^\circ/4)$，水平半寬為此值的 16/9 倍。標稱 110 度垂直視角適用於置中單位尺度投影。

對俯仰後射線 $(r_x,r_y,r_z)$，以 `length` 與 `atan2` 計算徑向距離及鏡頭角度。鏡頭於眼區域正規化座標中使用光學中心 $(0.5,0.5)$ 及焦距係數 $299.3/1024$。這是固定等距鏡頭近似，並非逐攝影機校準的畸變模型。

$$
r=(x,y,1-(x^2+y^2)/4),\quad H=2\tan(110^\circ/4),\quad W=16H/9
$$

$$
\rho=\sqrt{r_x^2+r_y^2},\quad \theta=\operatorname{atan2}(\rho,r_z),\quad
uv_{eye}=(0.5,0.5)+\frac{299.3}{1024}\frac{\theta(r_x,r_y)}{\max(\rho,10^{-7})}
$$

Outside the eye rectangle the shader returns black. It also guards the undefined rear-axis azimuth and clamps the bilinear sampling coordinate half a texel inside the selected eye, preventing sampling across the SBS seam.

眼區域之外 Shader 輸出黑色；也保護後方光軸方位角未定義的情況，將雙線性取樣座標限制於所選眼邊界內半個 texel，防止跨越 SBS 接縫。

## 24.4 Vertical framing and reprojection / 垂直取景與重投影

A vertical crop translation and a virtual camera pitch are different geometric operations. The former shifts the window on the projection plane; the latter rotates rays before the fisheye lookup. They can produce different edge shapes even when their central ray points in the same direction. `MakeView()` splits the requested center angle into pitch and residual plane shift.

Let $v$ be Vertical framing in percent and $q$ be Reprojection in percent. A positive framing value moves the view downward in the implemented coordinate convention. At 0% reprojection all the displacement is a plane shift; at 100% it is a pitch. Values above 100% are extrapolation with a compensating residual, not a larger field of view. The default framing is 0%, reprojection 50%; the current limits are −60 to +60 and 0 to 200 respectively.

垂直裁切平移與虛擬鏡頭俯仰是不同幾何操作。前者在投影平面移動視窗，後者在魚眼查找之前旋轉射線。即使中央射線朝向同一方向，邊緣形狀仍可能不同。`MakeView()` 將要求的中央角度拆分為俯仰與剩餘平面偏移。

令 $v$ 為垂直取景百分比、$q$ 為重投影百分比。在實作座標慣例中，正取景值使視野向下。0% 重投影將位移全部交由平面偏移處理；100% 全部交由俯仰。超過 100% 是含補償偏移的外插，而非更大視角。預設取景 0%、重投影 50%；現行範圍分別為 −60 至 +60 與 0 至 200。

$$
a=2\arctan(Hv/100),\quad p=aq/100,\quad s=2\tan((a-p)/2)
$$

The shader adds $s$ to the plane y coordinate, forms the inverse ray and rotates its y/z components by the pitch. This is the actual two-control construction, not a linear blend of two rendered images.

Shader 將 $s$ 加至平面 y 座標、建立反向射線，再以俯仰旋轉 y/z 分量。這是實際雙控制構造，而非兩張已渲染影像的線性混合。

```mermaid
flowchart LR
    A[Vertical framing] --> B[Center angle]
    C[Reprojection ratio] --> D[Pitch and residual shift]
    B --> D
    D --> E[Inverse stereographic ray]
    E --> F[Fisheye lookup]
    F --> G[Selected eye or black]
```

## 24.5 Fixed canvas and processing integration / 固定畫布與處理整合

`SourceFrameSize()` fixes the 16:9 intermediate canvas to the center sampling density of the built-in profile. If the square eye has height $h$, it rounds the desired height to a multiple of nine and derives the width as a multiple of sixteen. Window presentation then uses `FitFrame()` for a centered 16:9 picture. Framing and pitch do not by themselves change the source canvas dimensions.

`PrepareJvrFrame()` obtains native RGB through the video processor or color conversion, then projects to a BGRA8 intermediate. `ProcessingSourceRect()` exposes the projected dimensions to the common pipeline. Supported SR, MFG and color/depth routes can then operate on this picture rather than mixing the original SBS coordinate system with projected geometry. The projected source has its own domain; cached data must match it. No claim is made that all optional prefetch routes are available with projection.

`SourceFrameSize()` 依內建設定的中央取樣密度固定 16:9 中間畫布。若正方形眼區域高度為 $h$，將所需高度取整為九的倍數並產生十六的倍數寬度。視窗呈現再用 `FitFrame()` 置中 16:9 畫面。取景及俯仰本身不改變來源畫布尺寸。

`PrepareJvrFrame()` 透過影片處理器或色彩轉換取得原生 RGB，再投影至 BGRA8 中間畫格。`ProcessingSourceRect()` 將投影尺寸提供給共用管線。支援的 SR、MFG、色彩／深度路徑可在此畫面運作，而非混合原始 SBS 座標系與投影幾何。投影來源有自己的處理域，快取資料必須符合它。不宣稱投影支援所有選用預取路徑。

$$
u=\max(1,\operatorname{round}(2Hfh/9)),\qquad (w_o,h_o)=(16u,9u),\qquad f=299.3/1024
$$

```mermaid
flowchart TD
    A[Decoded full SBS] --> B[Native color conversion]
    B --> C[One-eye inverse projection]
    C --> D[Fixed 16:9 BGRA canvas]
    D --> E[Eligible depth and color analysis]
    D --> F[Common video processing]
    E --> F
    F --> G[SR / MFG as supported]
    G --> H[Presentation with black regions]
```

## 24.6 Geometric limits and validation / 幾何限制與驗證

Stereographic projection preserves local angles but does not preserve all straight lines or object sizes. Near objects and peripheral regions may still look different from an ordinary rectilinear camera. Black pixels indicate unavailable source coverage rather than recovered image data. Lens variation, source cropping and extreme pitch can affect the result. This route does not estimate hidden surfaces or reconstruct stereo depth.

The historical preview and early implementation were checked with geometry cases and shader sample outputs; the developer reported favorable initial viewing and requested extended controls. For current regression work, verify center-ray equivalence, the ±framing and reprojection endpoints, SBS eye isolation, black boundaries, aspect ratio and temporal continuity when the setting changes. Test SR/MFG and depth/color integration separately from the projection math. This chapter does not claim newly executed Windows projection tests.

球極投影保留局部角度，但不保留所有直線或物體尺寸。近物及周邊區域仍可能與一般直線透視攝影機不同。黑色像素表示沒有來源涵蓋，而非恢復影像資料。鏡頭差異、來源裁切與極端俯仰皆可能影響結果。此路徑不估計隱藏表面或重建立體深度。

歷史預覽及早期實作曾檢查幾何案例與 Shader 樣本輸出；開發者回報初期觀感良好並要求擴大控制。現行回歸驗證應檢查中央射線等價、取景正負與重投影端點、SBS 眼隔離、黑邊、長寬比及設定改變時的時序連續性。SR／MFG、深度／色彩整合應與投影數學分開測試。本章不宣稱新增 Windows 投影測試。

## Source code and engineering records / 原始碼與工程紀錄

- [JvrProjection.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/JvrProjection.h) — Projection geometry and profile matching / 投影幾何及設定檔比對.
- [DX11VideoProcessorJvr.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DX11VideoProcessorJvr.cpp) — Inverse mapping shader / 反向映射 Shader.
- [SettingsValues.h](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/SettingsValues.h) — Control ranges / 控制範圍.
- [DX11VideoPipeline.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Edition/DX11VideoPipeline.cpp) — Processing integration / 處理整合.
- [jvrporn.ini](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/build-support/VRProfiles/jvrporn.ini) — Shipped matching profile / 隨附比對設定檔.

Previous / 上一章: [23. Playback Lifecycle](Playback-Lifecycle)

Next / 下一章: [25. Statistics and OSD](Statistics-and-OSD)

# 11. Native DirectML Integration

原生 DirectML 整合

> Source baseline / 原始碼基準: [Edition 0.3.1 — `240ad48`](https://github.com/kannagi0303/MPC-VR-Edition/commit/240ad482f538b2ccaf4917d70d17c11f99c58f89).

Prepare model graphs as deployable resources, then execute them with a shared native DirectML layer. This keeps model preparation separate from playback and reduces the runtime dependency stack.

先將模型圖準備成可部署資源，再由共用原生 DirectML 層執行。如此分離模型準備與播放，並精簡執行階段依賴。

## 11.1 Why a common inference interface? / 為什麼選擇統一的推論接口？

DirectML is a low-level machine learning API built on Direct3D 12. It describes tensor operations and their connections through a common Windows interface. This allows an application to use compatible GPU hardware without implementing each neural network operator separately for every GPU vendor.

I prefer a common interface to maintaining a separate implementation for each type of hardware. I also want to avoid requiring users to install several inference runtimes or development environments. A simpler technology stack makes the distribution size and its dependencies easier to control. Model preparation should not become a repeated task during playback or installation.

DirectML 是建立在 Direct3D 12 之上的低階機器學習 API。它透過統一的 Windows 接口描述張量運算及其連接關係，讓應用程式可以利用相容的 GPU 硬體，而不需要為每個 GPU 廠商分別實作每一種神經網路運算子。

相較於為每種硬體維護一套實作，我更傾向使用統一的接口。我也不希望使用者必須安裝多套推論執行環境或開發環境。較單純的技術棧讓發行體積及相依性更容易控制。模型準備也不應成為播放或安裝時反覆進行的工作。

## 11.2 Native execution and inference frameworks / 原生執行與推論框架

ONNX is a model interchange format. ONNX Runtime is an inference engine that can load ONNX models and delegate operations to execution providers, including DirectML. CUDA and TensorRT provide other NVIDIA-oriented compute and inference paths. These technologies have different roles; using DirectML directly is not equivalent to choosing a different ONNX Runtime execution provider.

Edition uses a native graph execution layer for its depth and SVDLUT models. The renderer loads prepared resources, reconstructs the DirectML operator graph, compiles it for the selected device, and records inference into D3D12 command lists. ONNX Runtime is not part of this playback path. Model conversion and reference validation are separate from playback.

ONNX 是模型交換格式。ONNX Runtime 是能載入 ONNX 模型並透過執行提供者（包括 DirectML）執行運算的推論引擎。CUDA 與 TensorRT 則提供其他以 NVIDIA 硬體為主的運算及推論路徑。這些技術具有不同的角色；直接使用 DirectML 不等於選擇另一種 ONNX Runtime 執行提供者。

Edition 對深度及 SVDLUT 模型採用原生圖執行層。渲染器載入事先準備的資源，重建 DirectML 運算子圖，針對所選裝置編譯，再將推論錄製到 D3D12 命令清單中。ONNX Runtime 不屬於此播放路徑。模型轉換與參考驗證和播放分開處理。

```mermaid
flowchart TD
    A[Prepared model] --> B[ONNX Runtime]
    B --> C[DirectML execution provider]
    C --> D[DirectML]
    E[Edition native graph resources] --> F[NativeGraphExecution]
    F --> D
    D --> G[Direct3D 12 GPU]
```

The diagram compares the two abstraction paths, not their measured speed. Removing a runtime layer reduces the number of deployed components, but does not automatically make model computation faster. A high-level runtime can offer optimizations, broader model support, and convenient diagnostics. A native implementation must take responsibility for these areas where needed.

此圖比較兩種抽象層路徑，而非實測速度。移除一層執行環境可減少部署元件，但不代表模型運算必然加快。高階推論引擎可以提供最佳化、更廣泛的模型支援與便利的診斷；原生實作則必須在需要時自行處理這些工作。

## 11.3 Prepare once, execute repeatedly / 一次準備，反覆執行

The native depth resources are a fixed graph description and a separate weight pool. The graph describes operators, tensor shapes and connections. The weight pool contains the learned parameters. These files are Edition-specific serialized resources, not a standard DirectML model file format or GPU machine code. The compiled operator is created at runtime for the device; the model does not need to be exported from its original training framework again when a video is opened.

For the Depth Pro 2-S 352×192 W4 model, the ordinary build uses a checked-in graph recipe and the pinned Safetensors checkpoint. The native C++ converter reconstructs the required tensors and writes the validated split pair. The conversion itself does not require Python, PyTorch, ONNX Runtime, DirectML or a GPU. A validated pair can be reused in later builds. Regenerating the recipe for model maintenance is a different workflow and can still require the upstream Python exporter and ONNX Runtime validation tools.

原生深度資源由固定的圖描述及獨立權重池組成。圖描述運算子、張量形狀與連接關係；權重池包含學習所得的參數。這些檔案是 Edition 專用的序列化資源，而非 DirectML 標準模型檔案格式或 GPU 機器碼。編譯後的運算子於執行時針對裝置建立，開啟影片時不必再次從原訓練框架匯出模型。

對於 Depth Pro 2-S 352×192 W4 模型，一般建置使用已納入原始碼的圖配方與固定版本的 Safetensors checkpoint。原生 C++ 轉換工具重建所需張量並輸出經驗證的兩個檔案。轉換本身不需要 Python、PyTorch、ONNX Runtime、DirectML 或 GPU。後續建置可重複使用已驗證的資源。為模型維護而重新產生配方是另一條流程，仍可能需要上游 Python 匯出工具與 ONNX Runtime 驗證工具。

```mermaid
flowchart TD
    subgraph P[Resource preparation]
        A[Pinned Safetensors checkpoint] --> C[Native CPU converter]
        B[Checked-in graph recipe] --> C
        C --> D[Validated graph]
        C --> E[Validated weights]
    end
    subgraph R[Playback]
        D --> F[Native loader]
        E --> F
        F --> G[Compile and initialize]
        G --> H[Repeated GPU dispatch]
    end
```

| Resource / 資源 | Purpose / 用途 |
| --- | --- |
| `dp2-s-w4-352x192-fp16.dmlgraph` | Depth graph description / 深度圖描述 |
| `depthpro2-s-fp16.dmlweights` | Depth model weights / 深度模型權重 |
| `svdlut-fivek-srgb.dmlgraph` | SVDLUT graph with initializer data / SVDLUT 圖與初始化資料 |
| `DirectML.dll` | Native inference API / 原生推論 API |

This table describes the main model resources, not the full list of renderer dependencies. The optional Apple model resources remain subject to their research license. See [09. Depth Estimation](Depth-Estimation) for the model configuration and restrictions.

此表列出主要模型資源，而非渲染器的完整相依性清單。選用的 Apple 模型資源仍須遵守研究授權。模型配置及限制請參閱第 09 章。

## 11.4 Shared native graph execution / 共用原生圖執行層

`NativeGraphExecution` in `DepthNative.cpp` provides the common execution foundation. `SvdLutModel.inc` uses the same helpers instead of maintaining another independent DirectML loader. The graph description is converted into DirectML operators and graph edges. `IDMLDevice1::CompileGraph` compiles the graph into a dispatchable object.

The initialization stage uploads the weights and invokes `IDMLOperatorInitializer`. The compiled operator reports its persistent and temporary resource requirements. Edition allocates the required buffers and creates binding tables for inputs, outputs and working resources. A command recorder then records each dispatch into a D3D12 command list.

`DepthNative.cpp` 中的 `NativeGraphExecution` 提供共用執行基礎。`SvdLutModel.inc` 使用相同的輔助程式，而非另外維護一個獨立的 DirectML 載入器。圖描述會被轉換成 DirectML 運算子與圖連接，再透過 `IDMLDevice1::CompileGraph` 編譯成可派送的物件。

初始化階段上傳權重並呼叫 `IDMLOperatorInitializer`。編譯後的運算子會提供持久及暫存資源需求。Edition 配置所需的緩衝區，並為輸入、輸出及工作資源建立繫結表。命令錄製器再將每次派送錄製到 D3D12 命令清單中。

```mermaid
flowchart TD
    A[Load DirectML.dll] --> B[Create DML device]
    B --> C[Decode graph and CompileGraph]
    C --> D[Upload weights and initialize operator]
    D --> E[Allocate and bind resources]
    E --> F[RecordDispatch]
    F --> G[Execute and synchronize]
    G --> H[Consume result]
    H --> F
```

The common execution layer does not mean the two models use a single graph, queue, or identical data path. Each model retains its own input and output contract and resource lifetime.

共用執行層不代表兩個模型共用同一張圖、佇列或完全相同的資料路徑。各模型仍保有自己的輸入輸出契約與資源生命週期。

## 11.5 GPU resource integration / GPU 資源整合

The depth worker creates its D3D12 device on the adapter used by the D3D11 renderer. It opens shared capture textures and uses a shared fence to ensure that the source image is ready before the D3D12 queue reads it. Packing, model inference and depth normalization run on the GPU. The resulting depth texture is accessible to the D3D11 consumers. Small validity and timing results are read back for scheduling and diagnostics.

SVDLUT follows a different route. Its worker uploads a compact model input and reads the model parameters back after dispatch. These parameters are packed for the D3D11 color-processing stage. The parameter readback and packing are deliberate CPU-visible steps. The shared interface simplifies the inference implementation while allowing different data paths for different tasks.

深度工作執行緒在 D3D11 渲染器使用的顯示卡上建立 D3D12 裝置，開啟共用擷取紋理，並透過共用 Fence 確保 D3D12 佇列讀取來源影像前資料已就緒。張量打包、模型推論與深度正規化在 GPU 上進行。產生的深度紋理可供 D3D11 使用端存取。少量有效性及計時結果會回讀，用於排程和診斷。

SVDLUT 採取不同路徑。其工作執行緒上傳較小的模型輸入，並在派送完成後回讀模型參數，再將參數打包供 D3D11 色彩處理階段使用。參數回讀及封裝是有意保留的 CPU 可見步驟。共用接口簡化推論實作，同時允許不同任務採用不同的資料路徑。

For the W4 depth model, the runtime also binds two alternating state banks. A dispatch reads the past state and writes the next state into the other bank. On a reset, the input state is cleared. The inference sequence and state validity are described in [10. Temporal Depth Processing](Temporal-Depth-Processing).

對 W4 深度模型而言，執行層也繫結兩組交替使用的狀態 Bank。一次派送讀取過去狀態，並將下一個狀態寫入另一組 Bank。重置時清除輸入狀態。推論順序及狀態有效性請參閱第 10 章。

## 11.6 Compatibility, deployment and maintenance / 相容性、部署與維護

DirectML provides a common API across DirectX 12-compatible GPUs. The actual graph still depends on the supported DirectML version, operators, tensor formats, driver and available memory. API compatibility is not proof that a particular graph has been tested on every GPU. Edition's NVIDIA DLSS and optical flow features have their own hardware requirements; the common inference layer does not remove them.

The smaller dependency stack does not remove the need for model files, GPU drivers, DirectML itself, or the other renderer libraries. It also does not guarantee a smaller total package than every alternative: learned weights may dominate the size. The practical advantage is that the set of model runtime dependencies and prepared resources can be controlled without shipping several vendor-specific inference stacks for the same task.

DirectML 為相容 DirectX 12 的 GPU 提供統一 API。但實際的圖仍取決於 DirectML 版本、運算子、張量格式、驅動程式及可用記憶體。API 相容性不能證明特定模型已在每種 GPU 上完成測試。Edition 的 NVIDIA DLSS 與光流功能仍有各自的硬體需求；共用推論層不會移除這些限制。

較精簡的相依技術棧不代表可以移除模型檔案、GPU 驅動程式、DirectML 本身或渲染器的其他函式庫，也不保證總發行體積一定比所有替代方案小：學習權重可能占據主要空間。實際優勢在於可控制模型執行相依性與事先準備的資源，而不必為同一任務發行多套廠商專用推論環境。

Microsoft currently maintains DirectML, while new feature development for Windows-based ONNX Runtime deployments has moved to Windows ML. This is a long-term maintenance consideration. It does not invalidate Edition's existing native integration, but future model requirements and API support need to be reviewed before extending the implementation.

Microsoft 目前仍維護 DirectML，而以 Windows 為基礎的 ONNX Runtime 部署之新功能開發已移往 Windows ML。這是長期維護上需要考量的因素。它不代表 Edition 既有原生整合失效，但日後擴充時仍需要檢視模型需求及 API 支援情況。

## 11.7 Validation and trade-offs / 驗證與取捨

The depth converter documentation records SHA-256 verification of the pinned inputs and reconstructed pack, as well as reference validation of one DirectML partition without CPU execution across ten consecutive frames with a history reset at frame eight. It also provides maintenance commands to validate a split pair through the native loader against the adapted ONNX model. These are model-preparation and parity checks; they do not establish playback performance on all hardware.

For another model, operator coverage, numerical precision, graph size, memory use, startup time, per-frame latency and cancellation behavior would all need to be evaluated. A model cannot be assumed to work merely because it can be exported to ONNX. A vendor-specific engine may be appropriate when it delivers a meaningful advantage, but it adds another integration and deployment path to maintain.

The design goal is a practical common foundation, not the largest possible collection of inference backends. A new model or runtime should justify its cost in the complete video-processing pipeline, rather than only in an isolated inference benchmark.

深度轉換工具文件記錄了固定輸入及重建資源包的 SHA-256 驗證，以及單一 DirectML 分區、沒有 CPU 執行、連續十張畫格並於第八張重置歷史的參考驗證。文件也提供維護指令，透過原生載入器將分離資源與調整後的 ONNX 模型比較。這些是模型準備及一致性檢查，並不能證明所有硬體的播放效能。

若要加入其他模型，仍需驗證運算子覆蓋、數值精度、圖大小、記憶體使用、啟動時間、每幀延遲與取消行為。不能僅因模型可以匯出 ONNX 就認為一定能運作。若廠商專用引擎能提供實質優勢，也可能適合採用，但會增加另一條需要維護的整合及部署路徑。

設計目標是實用的共用基礎，而非盡可能收集各種推論後端。新模型或執行環境應在完整影片處理管線中證明其成本的合理性，而不只是單獨的推論效能測試。

## Source code / 原始碼

- [DepthNative.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Depth/DepthNative.cpp) — Common graph loader, initialization, bindings and state banks / 共用圖載入、初始化、繫結及狀態 Bank。
- [DepthGpu.cpp](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/Depth/DepthGpu.cpp) — D3D11/D3D12 interop and inference / 跨 API 資源交換與推論。
- [SvdLutModel.inc](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/Source/DLSS/SvdLutModel.inc) — Shared graph helpers and SVDLUT worker / 共用圖輔助程式與 SVDLUT 工作執行緒。
- [Depth model preparation](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/build-support/depth/README.md) — Native converter, recipe and validation / 原生轉換工具、配方及驗證。
- [Model resources](https://github.com/kannagi0303/MPC-VR-Edition/blob/240ad482f538b2ccaf4917d70d17c11f99c58f89/models/README.md) — Resource pair and research license / 資源檔案與研究授權。

## References / 參考資料

- [Microsoft — DirectML overview](https://learn.microsoft.com/en-us/windows/ai/directml/dml) — Native API, hardware abstraction and maintenance status / 原生 API、硬體抽象與維護狀態。
- [Microsoft — Direct Machine Learning](https://learn.microsoft.com/en-us/windows/win32/direct3d12/dml-redirect) — DirectX 12 compatibility / DirectX 12 相容性。
- [Microsoft — CompileGraph](https://learn.microsoft.com/en-us/windows/win32/api/directml/nf-directml-idmldevice1-compilegraph) — Graph compilation / 圖編譯。
- [Microsoft — Binding in DirectML](https://learn.microsoft.com/en-us/windows/ai/directml/dml-binding) — Resource binding and dispatch / 資源繫結與派送。
- [Microsoft — IDMLOperatorInitializer](https://learn.microsoft.com/en-us/windows/win32/api/directml/nn-directml-idmloperatorinitializer) — Operator initialization / 運算子初始化。
- [Microsoft — DirectML version history](https://learn.microsoft.com/en-us/windows/ai/directml/dml-version-history) — Redistributable runtime / 可再發行執行環境。

Previous / 上一章: [10. Temporal Depth Processing](Temporal-Depth-Processing)

Next / 下一章: [12. Color Science](Color-Science)

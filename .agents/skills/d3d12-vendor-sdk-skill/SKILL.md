---
name: d3d12-vendor-sdk-invariants
description: 守护 DirectX 12 多厂商超分与帧生成（NVIDIA Streamline DLSS 4/DLSS-D/DLSS-G + Reflex、AMD FSR 4.1/FSR-FG ffx_api 2.3、Intel XeSS 3 libxess/libxell/xefg_swapchain）以及 DXGI Swapchain、全屏切换、RTSS 兼容与描述符堆状态机。在修改 d3d12_dlss.cpp、d3d12_surface.cpp、d3d12_fg_facade.cpp、超分/插帧 Provider、交换链管理或渲染 Pass 资源屏障时触发。
---

# D3D12 三厂超分 / 帧生成与交换链状态机守护

本规范定义了 MCDR（C++23 / MSBuild）与 Illusion（NeoForge 26.x / Kotlin）混合架构下，接入与维护 **Streamline 2.14.16**、**AMD FSR SDK 2.3 (FSR 4.1 / FSR-FG)** 与 **Intel XeSS 3 (XeSS-SR / XeLL / XeSS-FG)** 时必须严格遵守的底层不变量。

执行任何跨后端代码生成或重构前，如需查询具体函数签名、枚举位掩码或坐标缩放公式，先读取 `references/sdk_mapping_table.md`。

---

## 一、 核心系统级不变量（违反必导致 TDR / 死锁 / 崩溃）

### 1. 描述符堆强制恢复守卫（P273 `restoreDrawHeap`）
- **约束**：AMD `ffxDispatch`（FSR 4.1 超分、FSR-FG `PrepareV2`、FSR Ray Regeneration、FSR Radiance Caching）与 Intel `xessD3D12Execute` / `xefgSwapChain*` 在内部执行时，会篡改 `ID3D12GraphicsCommandList` 当前绑定的 `ID3D12DescriptorHeap`。
- **动作**：在调用上述任意 AMD / Intel SDK 执行函数的**下一行**，必须立即调用引擎主堆恢复函数（如 `restoreDrawHeap(cmdList)`），重新绑定引擎的 `CBV_SRV_UAV` 与 `SAMPLER` Ring-Buffer 堆，防止后续 Tone Mapping、OIT 或 GUI Pass 句柄失效。

### 2. 双队列栅栏排空与懒加载互斥（P280 Dual-Queue Drain）
- **约束**：三大闭源 SDK 的常驻显存合计超过 2.5 GB，且 `AsyncComputeQueue` 与主渲染 `DirectQueue` 并行推进帧生成。
- **动作**：
  1. **禁止启动时全量初始化**：仅初始化当前激活的 SR / FG 后端。
  2. **帧首延迟切换**：UI 修改后端或触发窗口缩放时，仅置位原子待处理标记（`m_pendingBackendSwitch` / `m_resizePending`），**严禁**在渲染帧中途或 `WndProc` 内销毁资源。
  3. **双队列排空序列**：在下一帧帧首（`OnFrameStart`）执行切换或 `ResizeBuffers` 前，必须向 **Graphics (`DirectQueue`)** 和 **Compute (`AsyncComputeQueue`)** 两个队列同时插入 Fence 并 `WaitForSingleObject` 等待空闲 -> 释放所有 BackBuffer RTV -> 销毁旧 Context / 解包旧 Swapchain -> 重建并绑定共享瞬态堆（Placed Resource Aliasing）。

### 3. 交换链归属权与 RTSS OSD 兼容守卫（P250 & `SeamlessWindowHost`）
- **原生 Factory 隔离**：`CreateDXGIFactory1` 创建的 `gRawDxgiFactory` **永久保持纯净**，严禁对其直接调用 `mcdr_sl_upgrade_interface(&gRawDxgiFactory)`。
- **单路包裹（Wrap-on-Existing）**：
  - `FG == OFF`：直接用 `gRawDxgiFactory->CreateSwapChainForHwnd` 创建原生 `IDXGISwapChain4*`（无代理层介入，保障 RTSS OSD 正常显示）。
  - `FG == ON`：先创建原生 `IDXGISwapChain4*`，再交由**唯一激活**的 FG 后端进行包装（Streamline 局部工厂/接口升级、FSR `SwapChainWrapDX12` 或 XeSS `InitFromSwapChain`）。切换 SR 后端时**严禁**触碰或重建 Swapchain。
- **子窗口与 GL 上下文隔离**：
  - 使用独立穿透子窗口 `hD3D12Wnd`（`WS_CHILD | WS_CLIPSIBLINGS` + `WS_EX_TRANSPARENT | WS_EX_NOPARENTNOTIFY`，`WM_NCHITTEST -> HTTRANSPARENT`）隔离 GLFW 主窗口的 OpenGL 污染。
  - 调用 `CreateSwapChainForHwnd` 前，当前线程必须临时执行 `wglMakeCurrent(nullptr, nullptr)` 挂起残留 `HGLRC`，创建后再恢复，并确保主循环已短路 `glfwSwapBuffers`。
  - Swapchain 必须包含 `DXGI_USAGE_RENDER_TARGET_OUTPUT` 与 `DXGI_SWAP_CHAIN_FLAG_ALLOW_TEARING`。

### 4. 真独占全屏（FSE）撕裂标志与热键守卫
- 创建 Swapchain 后立即调用 `dxgiFactory->MakeWindowAssociation(hD3D12Wnd, DXGI_MWA_NO_WINDOW_CHANGES | DXGI_MWA_NO_ALT_ENTER)` 禁用 DXGI 自动拦截 `Alt+Enter`。
- 进入 FSE 前必须先剥离 `WS_CHILD` 与 `WS_EX_TRANSPARENT`（`SetParent(hD3D12Wnd, nullptr)` 改为 `WS_POPUP`），并在 `D3D12SurfaceWndProc` 中将键鼠与 `WM_INPUT` 转发回 `hMainGlfwWnd`。
- **Present 标志铁律**：当处于真独占全屏（`m_isExclusiveFS == true`）时，调用 `Present(syncInterval, flags)` **严禁传入 `DXGI_PRESENT_ALLOW_TEARING`**（否则必报 `DXGI_ERROR_INVALID_CALL`）；仅在非独占全屏且关闭 VSync 时附加 `DXGI_PRESENT_ALLOW_TEARING`。

### 5. D3D12 资源状态屏障批量契约
- 在调用任意后端的 `Evaluate` / `Dispatch` 之前，由统一调度层通过单次 Batch `ResourceBarrier` 确保：
  - 所有输入纹理（`Color`, `Depth`, `MotionVectors`, `ReactiveMask`, `G-Buffer`）处于 `D3D12_RESOURCE_STATE_NON_PIXEL_SHADER_RESOURCE`。
  - 输出纹理（`colorOutput` / `DLSSOutput`）处于 `D3D12_RESOURCE_STATE_UNORDERED_ACCESS`。

---

## 二、 三厂 SDK 专属状态机约束

### 1. NVIDIA Streamline 2.14.16 (`DLSS-SR` / `DLSS-D` / `DLSS-G` / `Reflex`)
- **P213 单次 Tag 合并**：每帧必须且只能调用**一次** `slSetTagForFrame`，将 `ScalingInputColor`、`ScalingOutputColor`、`Depth`、`MotionVectors`、`HUDLessColor`（及可选 `UIColorAndAlpha`）打包在同一数组中一次性提交，禁止分多次零散打 Tag。
- **P213e/f 惰性 Options 下发**：维护脏标记，仅当开关状态、目标生成帧数或显示分辨率发生变化时才调用 `slDLSSGSetOptions`；关闭帧生成时必须显式下发 `mode = sl::DLSSGMode::eOff`。
- **P247 Reflex 前置守卫**：只有当 `slReflexSetOptions` 成功执行（`m_optionsValid == true`）后，才允许调用 `slReflexSleep` 与 6 大 `slReflexSetMarker`；启用 `DLSS-G` 时必须强制开启低延迟模式，否则 Streamline 会直接拒绝插帧。
- **DLSS-D 耦合降噪拓扑**：当启用 `Streamline_DLSS_D`（Ray Reconstruction）时，`supportsCoupledDenoising == true`，管线必须**自动 Bypass（跳过）**独立降噪器（NRD / FSR Ray Regeneration），直接将未降噪的 Raw HDR Color 连同 `DiffuseAlbedo`、`SpecularAlbedo`、`WorldNormalRoughness`、`SpecularHitDistance` 喂给 `DLSS-D`。

### 2. AMD FSR SDK 2.3 (`ffx_api` — FSR 4.1 / FSR-FG 4.0 / FSR Ray Regeneration)
- **统一 5 函数模型**：统一使用 `ffxCreateContext` / `ffxDestroyContext` / `ffxConfigure` / `ffxQuery` / `ffxDispatch` 与 `pNext` 链式描述符，禁止引入旧版 FSR 3.0 源码头文件。
- **UI 合成免重绘 JVM**：使用 `ffxConfigureDescFrameGenerationRegisterUiResourceDX12` 直接绑定 `D3D12GUISplit` 独立 GUI 纹理，并设置 `FFX_FRAMEGENERATION_UI_COMPOSITION_FLAG_ENABLE_INTERNAL_UI_BLENDING | FFX_FRAMEGENERATION_UI_COMPOSITION_FLAG_USE_PREMUL_ALPHA`，将 `presentCallback` 设为 `nullptr`，避免在 Present 阶段逆向回调 JVM 重绘 UI。
- **双命令列表录制**：在 3D/超分后于 `drawCmdList` 上录制 `ffxDispatchDescFrameGenerationPrepareV2`（随后立即 `restoreDrawHeap`）；在 Present 前通过 `ffxQueryDescFrameGenerationGetInterpolationCommandListDX12` 获取插帧专用命令列表并录制 `ffxDispatchDescFrameGeneration`。
- **光追降噪无自动降级**：FSR 4.1 超分在非 RDNA4 显卡上会自动静默回退到 FSR 3.1.5，但 **FSR Ray Regeneration (`amd_fidelityfx_denoiser.dll`) 强依赖 RDNA4 + SM 6.6 且无内置回退**，不支持时 `ffxCreateContext` 会直接报错，必须由引擎回退到 `NRD` 或分析型降噪。

### 3. Intel XeSS 3 (`libxess.dll` / `libxell.dll` / `xefg_swapchain`)
- **强制低延迟共生**：创建与运行 `XeSS-FG`（含 3x/4x MFG）前，必须先初始化 `XeLL` (`xellD3D12CreateContext`) 并通过 `xefgSwapChainSetLatencyReduction` 绑定 `xell_context_handle_t`。
- **独立单调帧号**：全链路统一使用门面维护的独立 `gFgFrameId`（从 1 起步，每次有效 Present 严格 `+1`，绝不使用易跳变的 `submitCount`）传入 `xefgSwapChainTagFrameConstants`、`xefgSwapChainD3D12TagFrameResource` 与 `xefgSwapChainD3D12Present`。
- **外部堆管理**：查询 `xefgSwapChainGetProperties` 分配独立 `SHADER_VISIBLE` `CBV_SRV_UAV` 描述符堆（避免污染引擎主堆）以及 `pTempBufferHeap` / `pTempTextureHeap`；在窗口 `OnResize` 时必须调用 `xefgSwapChainD3D12UpdateExternalHeapOnResize`。

---

## 三、 Minecraft 26.3 渲染管线专属约束

1. **斩断 FG 对 SR 的强依赖**：当 SR 关闭（直通渲染）但 FG 开启时，在 `D3D12GUISplit` 介入前执行一次 `CopyResource(DLSSOutput, mainSceneTarget)`，确保 `hudlessColor` 始终拥有独立的无 UI 全屏快照。
2. **反色准星（XOR Crosshair）Alpha 修复**：在将 GUI 绘制到透明清屏 `(0,0,0,0)` 的 `D3D12GUISplit` 目标时，针对原版准星 Pass 采样 `HUDlessColor` 手动计算反色 RGB，改用标准 AlphaBlend 并强制输出 `Alpha = 1.0`，防止准星在插帧下消失。
3. **全屏 GUI 单帧熔断**：检测到 `Minecraft.getInstance().screen != null`（打开背包/箱子/暂停菜单）时，置位 `bypassGenerationThisFrame = true` 单帧关闭插帧（不销毁 Swapchain），关闭界面首帧恢复并置 `resetHistory = true`。
4. **闭源 DLL 发行隔离**：`sl.dlss_g.dll`、`amd_fidelityfx_framegeneration_dx12.dll` 等闭源商业库严禁打包进模组 JAR；运行时动态探测多路径加载，缺失时将 `caps.available` 置 `0` 并在 `caps.note` 写入明确缺失文件名供 Kotlin UI 展示。

---

## 四、 修改代码后的自检清单

- [ ] 是否在所有 `ffxDispatch` / `xess*` / `xefg*` 调用后紧跟了 `restoreDrawHeap(cmdList)`？
- [ ] `ResizeBuffers` 或切换 FG 后端前是否同时等待了 `DirectQueue` 与 `AsyncComputeQueue` 的 Fence？
- [ ] `Present` 调用处是否已阻断 `m_isExclusiveFS == true` 时传入 `DXGI_PRESENT_ALLOW_TEARING`？
- [ ] 修改 C++ ABI 结构体（`mcdr_fg_caps` / `PipelineConfig`）时，是否同步更新了 Kotlin `commonMain` 契约？

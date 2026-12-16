# RenderXuX 重命名说明

本仓库将官方 RenderDoc 的**运行时标识**改为 `renderXuX`，用于自用构建。源码目录名（`renderdoc/`、`qrenderdoc/` 等）未整体改名，以免工程路径全部失效。

当前实际可用的抓帧路径是 **UI 启动目标并注入 `renderXuX.dll`**，不是 Vulkan Implicit Layer。Layer 相关改名仍然保留，便于以后走第二种方式。

---

## 1. RenderDoc 截帧原理

截帧的核心不是 UI，而是把捕获 DLL 加载进**目标进程**，在图形 API 真正出图之前把调用记下来，最后写成 `.rdc`。

```
目标进程加载 renderXuX.dll
        │
        ▼
DllMain → LibraryHooks::RegisterHooks()
        │
        ▼
挂钩 DXGI / D3D11 / D3D12 / OpenGL / Vulkan
        │
        ▼
Present / vkQueuePresent 等提交点触发捕获
        │
        ▼
序列化命令、资源、状态 → .rdc
        │
        ▼
qrenderXuX.exe 只负责打开 .rdc 做回放（不参与画那一帧）
```

DLL 进进程后发生的事情（`renderdoc/os/win32/win32_libentry.cpp`）：

1. 用 `GetModuleFileName` 看当前 exe。若是 `explorer.exe` / `dllhost.exe` 则直接退出，避免钩系统进程。
2. 在已加载模块里找导出 `renderXuX__replay__marker`。找到说明这是 UI/回放程序，只做 replay 初始化，**不装捕获 hook**。
3. 找不到则调用 `LibraryHooks::RegisterHooks()`，对各图形库做 IAT / 导出挂钩。
4. 之后目标再 `CreateDXGIFactory`、`D3D12CreateDevice`、`vkCreateInstance` 等，都会先经过 RenderDoc 的包装对象，命令被记录。

`.rdc` 默认写在 `%TEMP%\RenderXuX\`。

### 1.1 方式 A：UI 进程注入（当前在用）

对应 UI 里的 Launch Application / 注入已有进程。代码在 `Process::LaunchAndInjectIntoProcess` / `Process::InjectIntoProcess`（`win32_process.cpp`）。

典型顺序：

1. `qrenderXuX.exe` 创建目标进程（常先挂起，避免图形 API 在注入前就初始化完）。
2. `VirtualAllocEx` + `WriteProcessMemory` 把 DLL **完整路径**写进目标地址空间。
3. `CreateRemoteThread`，线程入口是目标进程里的 `LoadLibraryW`，参数就是那段路径 → 加载 `renderXuX.dll`。
4. 远程调用 DLL 导出：`INTERNAL_SetCaptureFile`、`INTERNAL_SetCaptureOptions`、`INTERNAL_GetTargetControlIdent` 等，把捕获目录和选项传进去。
5. 恢复主线程。UI 通过 Target Control 端口连上目标，F12 / 界面按钮触发抓一帧。

这条路径 **D3D11/12、DXGI、OpenGL、Vulkan 都可用**，不依赖 Vulkan Loader，也不依赖 ImplicitLayers 注册表。

目标进程里因此会出现：父进程名、注入进来的模块名和**完整路径**、DLL 导出符号、可选的捕获环境变量。反截帧通常扫的就是这些。

### 1.2 方式 B：Vulkan Implicit Layer（本机当前未走通 / 未使用）

只对 **Vulkan** 有效。Windows 上 Loader 读：

`HKLM\SOFTWARE\Khronos\Vulkan\ImplicitLayers`

值为 json 的完整路径。json 的 `enable_environment` 存在时才会真正加载 DLL。本仓库对应：

| 项 | 值 |
|----|----|
| Layer 名 | `VK_LAYER_RENDERXUX_Capture` |
| 启用环境变量 | `ENABLE_VULKAN_RENDERXUX_CAPTURE=1` |
| 禁用环境变量 | `DISABLE_VULKAN_RENDERXUX_CAPTURE_1_48` |
| 导出函数前缀 | `VK_LAYER_RENDERXUX_Capture*` |
| Manifest | `renderXuX.json`，`library_path` 为 `.\\renderXuX.dll` |

目标自己启动，Loader 把 `renderXuX.dll` 当 layer 拉进来，**没有** `CreateRemoteThread`。父进程可以不是 `qrenderXuX.exe`。D3D 没有这套机制。

D3D 仍只能走方式 A，或全局 hook（`renderXuXshim*.dll`）。

---

## 2. 检测一般扫什么，本仓库如何绕过

项目侧常见提示类似「检测到不兼容程序 RenderDoc」。那是**目标程序自己的关键字 / 特征扫描**，不是 RenderDoc 报错。扫描通常发生在进程启动后、创建设备前后，常见手段：

| 扫描对象 | 官方 RenderDoc 会露出什么 | 本仓库现状 |
|----------|---------------------------|------------|
| 进程名 / 父进程 | `qrenderdoc.exe`、`renderdoccmd.exe` | 已改为 `qrenderXuX.exe`、`renderXuXcmd.exe` |
| 已加载模块文件名 | `renderdoc.dll` | 已改为 `renderXuX.dll` |
| 模块完整路径 | 路径里的 `RenderDoc`、`renderdoc` | **未改**。仓库若在 `F:\RenderDoc\...`，注入后 `GetModuleFileName` 仍带该串 |
| Vulkan layer 名 / json / 环境变量 | `VK_LAYER_RENDERDOC_Capture`、`ENABLE_VULKAN_RENDERDOC_CAPTURE`、`renderdoc.json` | 已改为 `RENDERXUX` / `renderXuX.json` |
| 窗口标题 | `RenderDoc` | UI 文案里仍有大量 `RenderDoc`（注入成功时目标不一定扫窗口） |
| DLL 导出 | `RENDERDOC_GetAPI` | **未改**。`GetProcAddress(mod, "RENDERDOC_GetAPI")` 仍能命中 |
| PE 版本信息 | `ProductName=RenderDoc`，`CompanyName=Baldur Karlsson` | 产品名已改 `RenderXuX`；公司名仍是 Baldur Karlsson |
| 命名内核对象 | `RENDERDOC_CRASHHANDLE` | **未改** |
| 工具信息扩展 | `vkGetPhysicalDeviceToolProperties` 的 `name` | 已改为 `RenderXuX` |
| `VkApplicationInfo` | 捕获时替换为 RenderDoc 应用/引擎名 | 已改为 `RenderXuX Capturing App` / `RenderXuX` |

**当前能截帧，是因为方式 A 下目标主要按「进程名 / DLL 文件名 / Layer 名」这类字面量拦截。** 这些已经改成 `renderXuX` / `RENDERXUX`，扫描对不上 `renderdoc` 就放行。图形挂钩逻辑没有改，只是换了对外标识。

这不是隐藏注入本身：`CreateRemoteThread` + `LoadLibraryW`、DXGI/D3D hook、包装 COM 对象都还在。若检测改成扫导出 `RENDERDOC_GetAPI`、路径子串 `RenderDoc`、或 Baldur Karlsson，仍会拦。

### 2.1 已改的运行时标识（绕过用到的）

`RDOC_BASE_NAME` / `ProjectName` 为 `renderXuX`，连带改了：

- 产物：`renderXuX.dll`、`renderXuX.json`、`qrenderXuX.exe`、`renderXuXcmd.exe`、`renderXuXshim32/64.dll`
- Layer：名称、json、`library_path`、enable/disable 环境变量、layer 导出前缀
- 捕获目录：`%TEMP%\RenderXuX\`
- 回放标记：`renderXuX__replay__marker`（必须与 DLL 查找名一致，否则 UI 会被当成目标而闪退）
- Vulkan 工具名、部分 `VkApplicationInfo` / AGS 引擎名

Windows 文件名大小写不敏感，资源管理器里 DLL 可能显示为 `renderxux.dll`。

### 2.2 刻意未改（避免破坏编译 / 脚本）

- 源码目录与 `.vcxproj` 文件名
- C/C++ API：`RENDERDOC_GetAPI`、`RENDERDOC_EXPORTS`、`eRENDERDOC_*`
- Python：`import renderdoc` / `pymodules\renderdoc.pyd`
- HLSL 入口名如 `RENDERDOC_QuadOverdrawPS`
- 第三方目录 `3rdparty/`

### 2.3 目标进程里仍可能出现的字符串

若再次被关键字拦截，可继续改（改完需全量重编）：

- DLL 导出：`RENDERDOC_GetAPI` 及 `RENDERDOC_*`
- 环境变量：`RENDERDOC_CAPFILE`、`RENDERDOC_CAPOPTS`、`RENDERDOC_DEBUG_LOG_FILE`
- 命名对象：`RENDERDOC_CRASHHANDLE`
- PE 版本信息：`CompanyName = Baldur Karlsson`
- PDB / 编译路径、注入路径中的 `RenderDoc`

需要避开路径检测时：把编好的 exe/dll/json 拷到**不含** `RenderDoc` / `renderdoc` 的目录再启动或再注册 layer。

---

## 3. 产物对照

重新 **Clean + Rebuild** 后，输出目录（如 `x64\Development\`）应为：

| 原来 | 现在 |
|------|------|
| `renderdoc.dll` | `renderXuX.dll` |
| `renderdoc.json` | `renderXuX.json` |
| `qrenderdoc.exe` | `qrenderXuX.exe` |
| `renderdoccmd.exe` | `renderXuXcmd.exe` |
| `renderdocshim32/64.dll` | `renderXuXshim32/64.dll` |

---

## 4. 怎么抓帧

### 4.1 方式 A（当前）：UI Launch / 注入

1. 只保留一套 `renderXuX*` / `qrenderXuX*`，删掉同目录旧的 `renderdoc.dll`、`qrenderdoc.exe` 等。
2. 打开 `qrenderXuX.exe`，Launch 你们的项目（或注入已有进程）。
3. 目标里出现 overlay 后按捕获键；或在 UI 里点 Capture。
4. 用同一 UI 打开生成的 `.rdc`（默认 `%TEMP%\RenderXuX\`）。

机器上若还装着官方 RenderDoc，建议先退出官方 UI，避免注入到错误的 `renderdoc.dll`。

### 4.2 方式 B：Vulkan Layer（备用）

1. 打开 `qrenderXuX.exe`，按提示把 ImplicitLayers 指到**实际写出的** `renderXuX.json`，不要再用 `renderdoc.json` 或 `ENABLE_VULKAN_RENDERDOC_CAPTURE`。
2. 设置 `ENABLE_VULKAN_RENDERXUX_CAPTURE=1` 后**直接启动**目标（不要用 UI Launch）。
3. 用 `qrenderXuX.exe` 打开 `%TEMP%\RenderXuX\` 下的 `.rdc`。

同时存在官方 `VK_LAYER_RENDERDOC_Capture` 时，目标扫 layer 列表仍可能命中，需关掉或删除官方那条注册表。

---

## 5. UI 闪退（已修）

`qrenderXuX.exe` 必须导出回放标记，DLL 启动时用 `RDOC_BASE_NAME` 去查找：

- EXE 导出：`renderXuX__replay__marker`（`REPLAY_PROGRAM_MARKER()`）
- DLL 查找：`renderXuX__replay__marker`

若仍导出 `renderdoc__replay__marker`，DLL 会把 UI 当成目标进程并安装捕获 hook，表现为窗口起来几秒后闪退。

**改完后必须整解决方案 Rebuild。** 可用：

```text
dumpbin /exports x64\Development\qrenderXuX.exe
```

确认存在 `renderXuX__replay__marker`。再用：

```text
dumpbin /dependents x64\Development\qrenderXuX.exe
```

确认依赖 `renderXuX.dll`，而不是旧的 `renderdoc.dll`。

---

## 6. 编译后请清理旧文件

同目录里若还留着旧产物，模块枚举和加载都可能扫到 `renderdoc`：

- `renderdoc.dll`
- `renderdoc.json`
- `qrenderdoc.exe`
- `renderdocui.exe`
- `renderdoc.pdb`

只保留 `renderXuX*` / `qrenderXuX*` 一套。

---

## 7. 关键源码位置

| 内容 | 位置 |
|------|------|
| 产物名 | `renderdoc/renderdoc.vcxproj` 的 `ProjectName`、`CMakeLists.txt` 的 `RDOC_BASE_NAME` |
| DLL 入口 / 是否当作回放程序 | `renderdoc/os/win32/win32_libentry.cpp` |
| 注入（LoadLibraryW 远程线程） | `renderdoc/os/win32/win32_process.cpp`（`InjectDLL`、`InjectIntoProcess`） |
| 挂钩分发 | `renderdoc/hooks/hooks.cpp`，以及 `dxgi_hooks.cpp` / `d3d11` / `d3d12` / `vk_layer.cpp` |
| 回放标记 | `renderdoc/api/replay/renderdoc_replay.h` |
| Layer 宏 | `renderdoc/common/globalconfig.h` |
| Layer 模板 | `renderdoc/driver/vulkan/renderdoc.json` |
| Layer 导出 | `renderdoc/driver/vulkan/vk_layer.cpp` |
| 应用内 API 导出 | `renderdoc/replay/app_api.cpp`（`RENDERDOC_GetAPI`） |
| PE 版本信息 | `renderdoc/data/renderdoc.rc` |

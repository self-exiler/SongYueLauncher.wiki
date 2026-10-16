# 部署篇：上游整合包 vs 官方 ComfyUI，差别在哪

> 本篇不重述官方 ComfyUI 的安装教程，而是回答一个问题：来自 patientx-cfz 的上游整合包（comfyui-rocm，本项目按其脚本开发）相比官方 ComfyUI 多做了什么。搞清这些差异，你就知道 A 卡部署真正依赖什么，以及在项目里应该怎么配。

## 1. 定位：整合包不是魔改，是"官方核心 + A 卡缝合层"

先说结论。整合包并没有改写 ComfyUI 本体，官方仓库代码原样同步。它补的是官方流程里完全缺失、但 A 卡跑起来必需的整条环境链。

| 维度        | 官方 ComfyUI（Windows 默认）                            | 上游整合包（comfyui-rocm）                                       |
| ----------- | ------------------------------------------------------- | ---------------------------------------------------------------- |
| Python      | 用户自行安装系统 Python                                 | 便携式 Embeddable Python（`python_env`），随包分发、不污染系统 |
| PyTorch     | 官方 CUDA 版（`pip install torch` 默认给 CUDA wheel） | AMD 官方 TheRock nightly 源，按显卡 gfx 架构配送的 ROCm 版       |
| ROCm 运行时 | 无（不需要）                                            | pip 轮子安装 + `rocm-sdk init` 展开 HIP / MIOpen / rocBLAS     |
| 加速算子    | CUDA 版 Triton、flash-attn 等                           | Windows 可用的 ROCm 版专属轮子（见第 2 节）                      |
| 启动方式    | 裸 `python main.py`                                   | `comfyui-rocm.bat` 做架构感知的初始化与启动                    |
| 更新方式    | `git pull` + `pip install -r requirements.txt`      | 两个专门 updater，核心是"过滤 torch，守护 ROCm 构建"             |

一句话：整合包 = 官方 ComfyUI 核心 + 为 A 卡补齐的环境链。普通 N 卡用户不需要这些，A 卡用户少任何一块都可能跑不起来。

## 2. 最核心的差异：PyTorch 与 ROCm 的来源

官方 ComfyUI 的 Windows 安装流程默认装 CUDA 版 PyTorch，A 卡用户按同样步骤装完只会得到 CPU 运行。整合包把这一层整个换掉：

- `torch[device-架构]` 不是普通的 PyPI 包，而是 AMD 官方源按 gfx 架构分别构建的 PyTorch（`device-gfx1100`、`device-gfx1200`…每个架构一个轮子）。这是官方 ComfyUI 流程里根本不存在的概念；
- ROCm 运行时也是 pip 轮子（`rocm` / `rocm-sdk-devel` / `rocm-sdk-libraries`），安装后通过 `rocm-sdk init` 把 HIP、MIOpen、rocBLAS 等 DLL 展开进 site-packages。也就是说整个 ROCm 环境被装进了 Python 环境里，不依赖系统级 ROCm 安装，这比 Linux 端"手动装 ROCm 再装 torch"的传统方式省事得多。

> 当前不支持名单：`gfx1250 / gfx110x / gfx115x`（含 RX 7000/RDNA3）在 Windows 侧尚无可用 PyTorch 构建，install.bat 检测到会直接退出，等 AMD 官方出 Windows 轮子。这是 NVIDIA 路线完全不存在的"架构地狱"。

## 3. 官方没有的特殊轮子（重点）

以下这些包基本都不在 PyPI 的稳定路径上，要么没有 Windows 版、要么版本对不上 ROCm、要么是社区重构。整合包逐一从对应 GitHub Release 或指定索引装 wheel，本项目的 `wheel-catalog.json` 把这批轮子的来源与架构规则结构化收编（`ghRepo` 走 GitHub release，`spec` 直接交给 uv pip）。

| 轮子                        | 版本 / 来源                                                                                                           | 官方 ComfyUI 为什么没有                                | 干什么用                                      |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ | --------------------------------------------- |
| `triton-windows`          | `==3.7.0.post26`（钉死）                                                                                            | 官方只面向 CUDA 版 Triton；Windows + ROCm 需要社区构建 | Triton 编译器（A 卡注意力内核加速的基础设施） |
| `sageattention`           | gfx1201：`thehybrid1337/sageattention-rocm-gfx1201-win` 原生编译轮子；其余架构：`patientx/sageattention-autotune` | 官方从未内置 SageAttention 的 ROCm 构建                | 显存/速度优化的注意力实现（对 A 卡尤其明显）  |
| `bitsandbytes`            | `0.50.2.dev0`（`0xDELUXA/bitsandbytes_win_rocm` 社区构建，cp312）                                                 | 官方 bitsandbytes 只维护 CUDA 版                       | 4bit 量化加载（NF4 / FP8 等低精度推理）       |
| `flash-attention`（可选） | `v2.8.4_win-rocm` + `amd_aiter`（均为 `0xDELUXA` / ROCm 社区轮子）                                              | 官方 flash-attn 面向 CUDA；ROCm 版需社区构建           | 注意力算子加速；失败仅警告跳过，不影响安装    |

要点：

- 这些轮子不是"锦上添花"：在 A 卡上跑 SDXL / FLUX 等大模型，SageAttention 与 Triton 几乎决定能不能跑动、能跑到多快；
- 版本号必须钉死：ROCm 生态对 torch 的构建很敏感，升级到不匹配的版本最容易引发"装上就崩"；所以安装脚本写死版本、更新器用 `--force-reinstall --no-deps` 原地重装，并拒绝 pip 顺手升级 torch；
- 架构差异也体现在轮子上：比如 gfx1201 用独立编译的 SageAttention 原生轮子，其余架构用 autotune 版。同一个包在不同显卡上来源不同，这就是 `wheel-catalog.json` 里 `archRules` 存在的意义。

## 4. 差异不止轮子：启动层的 A 卡适配

整合包相对官方的另一大差异在 `comfyui-rocm.bat`。启动前做五件事，官方 `python main.py` 一概没有：

1. 初始化运行时：`rocm-sdk init` 确保 ROCm 运行时可用，`rocm-sdk path --root` 取 HIP 根路径；
2. 按架构施加 SDP / 注意力开关（官方完全没有的"架构分叉"）：
   - RDNA1/2（gfx101/gfx103）：关 Flash / MemEff 两个 SDP 后端，改用 Math SDP + `--use-quad-cross-attention`，保证老卡稳定；
   - 新卡：开 `TORCH_ROCM_AOTRITON_ENABLE_EXPERIMENTAL`；
   - RDNA4（gfx120）：整体替换启动参数为 `--enable-manager --enable-manager-legacy-ui --use-ck-attention`（CK 注意力）；
3. 重定向缓存与库路径：`TRITON_CACHE_DIR`、`PYTORCH_TUNABLEOP_CACHE_DIR`、`MIOPEN_SYSTEM_DB_PATH`、`ROCBLAS_TENSILE_DB_PATH/LIBPATH` 全部指到便携环境内的目录（官方流程里这些路径散落在用户目录）；
4. 注入 A 卡适配启动参数：`--disable-triton-backend`（自带的 INT8-Fast-ROCM 节点在 Triton 后端下会崩，且它比原生更快）、`--enable-dynamic-vram`（对 A 卡更友好）、`--cache-lru 20` 等；
5. 同步钉死版本的核心依赖包（comfyui-frontend-package 等 6 个），再启动 `main.py`。

这一层对应到本项目就是 `gpu-templates.json` 的三套模板（rdna12 / rdna3 / rdna4）加 `gpu-arch-map.json`（显卡型号 → gfx 架构 → 模板）。"应用模板"等价于脚本里那些架构分叉的复刻。

## 5. 更新逻辑的差异：保护 torch 是第一位

| 场景                   | 官方做法                                           | 整合包做法                                                                                                                                                                                                                                                                                            |
| ---------------------- | -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ComfyUI 本体升级       | `git pull` + `pip install -r requirements.txt` | `comfyui-rocm-updater.bat`：`git ls-remote` 对比 `.last_update_hash` → shallow clone 到 `_update_temp` → robocopy 增量同步（排除 `python_env models output input user custom_nodes`）→ 更新 3 个 tracked 节点 → 更新其余依赖时过滤掉 requirements.txt 里的 torch/torchvision/torchaudio |
| 底层 ROCm/PyTorch 变动 | 无对应概念                                         | `rocm-pytorch-package-updater.bat`：卸载 `rocm*` + torch 全家 → 按原架构分支重装 → kpack 修复 → 验证                                                                                                                                                                                           |

关键点：官方更新链路里 torch 只是 requirements.txt 的一行，pip 会随手更新它；在整合包里 torch 是被守护的对象。两个 updater 要么显式过滤，要么整包重装，绝不让 pip 把 ROCm 构建覆盖成不匹配的版本。这是 A 卡生态"脆"的现实反映，也是本项目「环境与更新页」把"过滤 torch"固化成硬规则的原因。

## 6. 所以整合包到底改了什么（小结）

| 层面   | 改变                                                                                      |
| ------ | ----------------------------------------------------------------------------------------- |
| 未改变 | ComfyUI 本体代码（官方仓库原样同步，robocopy 只做文件增量）                               |
| 改变 1 | Python 运行时：系统 Python → 便携 `python_env`                                         |
| 改变 2 | PyTorch 来源：用户自装 CUDA 版 → AMD 官方 nightly 源按架构配送                           |
| 改变 3 | ROCm 运行时：系统级安装 → pip 轮子 + `rocm-sdk init`                                   |
| 改变 4 | 加速轮子：无 → triton / sageattention / bitsandbytes / flash-attn(+aiter) 一套专属 wheel |
| 改变 5 | Custom nodes：无 → 预置 6 个（含 ROCm 专用节点 INT8-Fast-ROCM、h3-sla-attention）        |
| 改变 6 | 启动：裸 `python main.py` → 架构感知的环境变量 + 注意力后端 + 启动参数                 |
| 改变 7 | 更新：裸 git+pip → robocopy 热更新 + torch 守护重装器                                    |

一句话：整合包 = 官方 ComfyUI 核心 + 为 A 卡补齐的 Python 环境 / ROCm / PyTorch / 专属轮子 / 架构适配层。主页与原理篇讲"为什么"，本篇讲"多出来的每一块是什么"；[松月启动器](https://github.com/self-exiler/SongYueLauncher) 则是把本篇所述零散机制进一步工程化（uv 管理、模板化配置、镜像三分法）。

## 参考来源

- 上游整合包：[https://github.com/patientx-cfz/comfyui-rocm](https://github.com/patientx-cfz/comfyui-rocm)；官方 ComfyUI：[https://github.com/comfyanonymous/ComfyUI](https://github.com/comfyanonymous/ComfyUI)

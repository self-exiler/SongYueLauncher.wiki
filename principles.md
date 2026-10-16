# 原理篇：A 卡为什么能跑 ComfyUI

> 一句话结论：A 卡跑 ComfyUI 的当前最优路径，是使用 AMD 官方开源构建系统 TheRock 产出的、基于 ROCm（HIP 后端）的 PyTorch。其余历史方案，包括 CPU 纯算、DirectML 转译、ZLUDA 转译，要么慢到不可用，要么停维护或性能折扣严重。

## 背景：问题出在生态，而不是显卡本身

ComfyUI 与绝大多数 AI 绘图框架一样，底层依赖 PyTorch。而 PyTorch 的 GPU 加速历史上默认走 NVIDIA 的 CUDA：`torch.cuda.*` API、cuDNN、cuBLAS 整套闭源生态。AMD 显卡没有 CUDA，所以 A 卡跑 PyTorch 过去一直是"绕路"工程。

AMD 的官方答案是 ROCm（Radeon Open Compute），一套开源 GPU 计算软件栈，提供 HIP 编程模型、ROCm 运行时与数学库，对标 CUDA。基于 ROCm 编译的 PyTorch 会把 `torch.cuda.*` API 透明映射到 HIP 设备上，也就是说 ComfyUI 一行代码都不用改，就能在 A 卡上跑。

难点在于：ROCm 官方长期只支持 Linux；Windows 下的支持直到近两年才逐步落地，且 PyTorch 官方并不提供 Windows ROCm 的正式轮子。于是 A 卡用户在过去几年尝试了各种"中转"方案。

## 历史方案盘点

### 1. CPU 纯算运行

安装普通的 CPU 版 PyTorch（`pip install torch` 默认无 GPU 支持），ComfyUI 也能启动，全部计算走 CPU。

- 优点：零门槛、任何机器可用、不存在兼容问题。
- 致命缺点：速度慢 1 到 2 个数量级。一张 512×512 的图可能需要几分钟到十几分钟，复杂工作流基本不可用。
- 定位：只适合验证代码正确性或临时应急，不是可用的生产路径。

### 2. DirectML 转译（微软 DX12 后端）

微软推出的 DirectML 是 Windows 上跨厂商的机器学习加速接口，PyTorch 有对应的 `torch-directml` 分支。它通过 DX12 把计算调度到 AMD / Intel / NVIDIA / Qualcomm 任意显卡上。

- 优点：Windows 原生、安装简单、老卡也能用（只要支持 DX12）。
- 缺点（社区实测总结）：
  - 性能折扣大：深度学习场景普遍约为 CUDA 的 1/3 甚至更低（有测试显示耗时约为 CUDA 的 3 倍）；
  - 算子覆盖不全：PyTorch 大量算子没有 DirectML 实现，复杂模型或训练任务容易直接报错；
  - 不支持分布式训练（DDP），只适合简单推理；
  - 维护放缓：微软对 PyTorch-DirectML 的迭代节奏和 PyTorch 上游不同步，版本长期落后。
- 定位：能让老 A 卡"动起来"的兜底方案，适合简单推理与入门体验，不适合 ComfyUI 的正常出图与复杂工作流。

### 3. ZLUDA 转译（CUDA → HIP 翻译层）

ZLUDA 由开发者 Andrzej Janik（vosen）制作，核心思路是做一个 CUDA 兼容层：拦截 CUDA 应用的 API 调用，翻译成 AMD 的 HIP/ROCm 指令，让未修改的 CUDA 程序跑在 A 卡上（曾支持过 Intel，后聚焦 AMD）。

历史轨迹非常曲折：

- 2020 年立项，先作为 Intel 内部试验项目；
- 后获 AMD 资助约两年，2024 年 2 月开源；
- 2024 年 8 月，AMD 律师撤销开源许可，项目从 GitHub 下架；
- 此后"死而复生"，获未知机构资助重整团队，转向 AI 领域，2026 年发布 ZLUDA 6 并支持 ROCm 7（Windows / Linux）；
- 但商业资助已结束，项目转回爱好者维护模式。

现实局限：

- 单人或小团队维护的开源项目，不是企业级方案，无长期保障；
- CUDA 十余年积累的 API 面极大，转译层覆盖率有限，自定义扩展（如部分 custom nodes 的 CUDA 算子）可能不兼容；
- 仍存在可测量的性能损耗（实测中移除 ZLUDA 链路后吞吐大幅提升）；
- 验证过的显卡型号很窄（如仅 RX 9060 XT 等少数型号有公开复现）。

定位：技术方向有想象空间，但作为每天出图的 ComfyUI 主力方案可靠性不足。

## 当前最优：AMD 官方 TheRock 构建的 ROCm 版 PyTorch

用户常提到的"AMD 官方 Rocky 项目"，正式名称是 TheRock（[https://github.com/ROCm/TheRock](https://github.com/ROCm/TheRock)），AMD 的开源构建与发布系统。它取代了过去单一的整体发布流程，用模块化流水线持续生成 ROCm 组件与 PyTorch 的每日构建（nightly wheel），同时覆盖 Linux 与 Windows。

### 为什么这是当前最优

1. 官方出身、持续维护：构建产物来自 AMD 官方流水线（`nightly.repo.amd.com` / `rocm.nightlies.amd.com`），与 Radeon 驱动、ROCm 版本配套演进，而不是社区个人打包。
2. 性能接近原生：PyTorch 的 HIP 后端直接调用 ROCm 的 rocBLAS、MIOpen、rocFFT、hipBLASLt 等库，算子完整、支持训练，无转译层损耗。
3. 代码零改动：`torch.cuda.*` API 在 ROCm 版 PyTorch 中仍可用（`torch.cuda.is_available()` 返回 `True`，设备名显示你的 A 卡），ComfyUI 开箱即用。
4. 按显卡架构（gfx 代号）配送：官方源按 gfx 架构代号提供对应轮子（`torch[device-gfxXXXX]` 命名），安装时按显卡型号精确匹配；并非所有消费卡都有可用构建（见下文"架构支持现状"）。

### 需要澄清的一点："编译"不是必选项

对官方支持的显卡与 ROCm 版本，你不需要自己从源码编译 PyTorch。直接 `pip install` 官方 TheRock 构建产物即可（见 [[deployment]] 部署篇）。只有在以下情况才需要自行编译或找第三方构建：

- 你的显卡不在官方支持范围内（例如部分较老型号在 Windows 上无官方支持）；
- 你需要官方源中不存在的自定义架构；
- 你想尝试未被官方流水线覆盖的最新 commit。

上游 comfyui-rocm 整合包与本项目（松月启动器）的安装脚本，正是直接消费 AMD 官方 New Nightly 仓库的 torch 轮子：

```bat
python -m pip install "torch[device-!arch!]" "torchvision[device-!arch!]" torchaudio rocm-sdk-devel ^
  --pre --index-url https://nightly.repo.amd.com/rocm/whl-next/
```

### Windows 支持的时间线（为什么"以前不行、现在行"）

| 时间          | 事件                                                                           | 意义                                        |
| ------------- | ------------------------------------------------------------------------------ | ------------------------------------------- |
| 2016+         | ROCm 成立，长期只支持 Linux                                                    | A 卡 Windows 用户只能绕路                   |
| ~2021         | ZLUDA 转译层活跃期                                                             | 非官方、不稳定                              |
| 2024.02       | ZLUDA 开源                                                                     | 社区关注度最高峰                            |
| 2024.08       | AMD 律师撤销 ZLUDA 开源许可并下架                                              | 转译路线受挫                                |
| 2025 下半年起 | ROCm 逐步为 Windows 带来 Radeon PyTorch 支持（预览版）                         | A 卡 Windows 原生之路打通                   |
| 2026.07       | ROCm 7.x 系列预览期结束，TheRock 构建系统正式投入生产（官方文档已迭代至 10.x） | Windows + Linux 双平台、按架构 wheel 常态化 |

### 显卡架构（gfx 代号）与当前支持现状

安装脚本通过 `detect_gpu.py` 探测你的显卡架构，按三种情况路由（以 `docs/功能参考脚本/install.bat` 为准）：

| 架构代号                                                      | 对应显卡（示例）                                 | 安装脚本的行为                                                                                                        |
| ------------------------------------------------------------- | ------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| `gfx942 / gfx950`                                           | Instinct MI300 / MI325、MI350 / MI355            | 数据中心卡，走独立 staging 源（`rocm.nightlies.amd.com/v2-staging/*-dcgpu/`），不读多架构仓库                       |
| `gfx1250 / gfx110x / gfx115x`                               | 部分新 APU / RX 7000（RDNA3）/ Ryzen AI          | 尚无可用 PyTorch 构建，install.bat 直接报"not yet supported"并退出，等上游适配                                        |
| 其余受支持架构（`gfx908 / gfx101x / gfx103x / gfx120x` 等） | Radeon VII、RX 5000、RX 6000、RX 9000（RDNA4）等 | 统一走 AMD 官方 new nightly 多架构源（`nightly.repo.amd.com/rocm/whl-next/`），按 `torch[device-架构]` 装对应轮子 |

> 需要注意：RX 7000（gfx110x）在 Windows 侧暂时没有官方 PyTorch 轮子，脚本会判不支持，这是当前上游的真实状态（Linux 端支持并不等于 Windows 端有构建）。具体某张卡支持到哪个 ROCm 版本，以 AMD 官方兼容矩阵为准（[https://rocm.docs.amd.com](https://rocm.docs.amd.com)），本表随上游更新。

## 四条路线横向对比

| 维度                      | CPU 纯算         | DirectML        | ZLUDA                    | ROCm + TheRock 构建的 PyTorch |
| ------------------------- | ---------------- | --------------- | ------------------------ | ----------------------------- |
| 加速原理                  | 无（纯 CPU）     | DX12 跨厂商调度 | CUDA→HIP 转译           | HIP 原生后端                  |
| 是否需要改代码            | 否               | 否              | 否                       | 否                            |
| 相对 CUDA 性能            | 慢 1~2 个数量级  | 约 1/3 或更低   | 接近但仍有损耗           | 最接近原生                    |
| 算子/功能完整性           | 完整（但慢）     | 不全，无 DDP    | 覆盖面有限               | 完整                          |
| 维护状态                  | PyTorch 官方持续 | 微软维护放缓    | 商业资助终止，爱好者维护 | AMD 官方持续（当前推荐）      |
| 是否值得作为 ComfyUI 主力 | 否               | 否（仅兜底）    | 否（可靠性不足）         | 是                            |

## 参考来源

- AMD ROCm 官方文档：[https://rocm.docs.amd.com/](https://rocm.docs.amd.com/)
- TheRock 构建系统：[https://github.com/ROCm/TheRock](https://github.com/ROCm/TheRock)
- ZLUDA 项目历史与 ZLUDA 6（基于公开报道，2026）：转译层现状与局限
- PyTorch-DirectML 社区实测（性能约为 CUDA 1/3、无 DDP、维护放缓）
- patientx-cfz/comfyui-rocm 整合包脚本（安装源与分支逻辑直接引用自其 `install.bat`）

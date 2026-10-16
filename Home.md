# ComfyUI AMD 显卡使用指南

> 以本项目 [SongYue Launcher（松月启动器）](https://github.com/self-exiler/SongYueLauncher) 为楔子，写给所有想在 AMD 显卡（A 卡）上把 ComfyUI 跑起来、跑得更好的人。

ComfyUI 是当下最流行的节点式 AI 绘图工具之一，但它的默认加速生态长期绑定 NVIDIA CUDA。AMD 用户想在 A 卡上跑 ComfyUI，需要走一条与 N 卡完全不同的技术路线：ROCm + 基于 TheRock 官方构建的 PyTorch。本 Wiki 从原理讲起，落到可操作的部署与调优，既覆盖本项目的使用，也独立成册，方便任何 A 卡用户参考。

## 快速导航

| 页面 | 内容 | 状态 |
| --- | --- | --- |
| [[principles]] 原理篇 | A 卡跑 ComfyUI 的原理：CPU / DirectML / ZLUDA 三条历史路线的局限，为什么现在是 ROCm 时代 | 已发布 |
| [[deployment]] 部署篇 | 上游整合包 vs 官方 ComfyUI：差别在哪（重点：A 卡专属特殊轮子） | 已发布 |
| 调优篇（规划中） | 启动参数、环境变量、显存与注意力优化（SageAttention / CK / Quad-Cross） | 规划中 |
| 排障篇（规划中） | 常见报错定位与修复（rocm-sdk init 失败、kpack 缺失、SDP 后端、动态显存等） | 规划中 |
| 更新维护篇（规划中） | 核心仓库热更新、ROCm/PyTorch 包重装、custom_nodes 管理、镜像三分法 | 规划中 |

> 规划中页面会在完成内容后补充进来；本 Wiki 采用扁平结构，新增页面只需在 `_Sidebar.md` 与本页地图中加入导航。

## 这个 Wiki 与项目的关系

- **项目的定位**：松月启动器把原来散落在批处理脚本里的启动、调参、环境变量、日志、环境安装与组件更新，集中成一个 Windows 图形化应用（WinUI 3），面向 AMD ROCm 平台的 ComfyUI 用户。
- **Wiki 的定位**：以该项目所依赖的 [patientx-cfz/comfyui-rocm](https://github.com/patientx-cfz/comfyui-rocm) 整合包脚本为蓝本，讲清「A 卡 ComfyUI 整套体系」的工作原理与部署方法。即使你不用本项目，也能通过 [[deployment]] 部署篇理解这些脚本多出来的每一块在做什么；使用本项目的用户，则能更清楚背后的每一步在做什么。

## 核心结论（先给答案）

1. 历史方案都不够好：CPU 运行慢到不可用；DirectML 转译性能打折、算子不全、维护放缓；ZLUDA 转译层经历下架与复活，商业支持不稳定。
2. 当前最优方案：按照 AMD 官方开源构建系统 TheRock 产出的 PyTorch（基于 ROCm / HIP 后端）安装部署，性能接近原生、算子完整、持续维护。这正是本项目与上游整合包的做法。
3. 部署路径：`install.bat` 一键安装（Python Embeddable + 按显卡架构自动选源安装 ROCm 版 PyTorch + 专用轮子），之后 `comfyui-rocm.bat` 日常启动，两个 updater 负责后续更新。

## 相关链接

- AMD ROCm 官方文档：<https://rocm.docs.amd.com/>
- TheRock 构建系统仓库：<https://github.com/ROCm/TheRock>
- 上游整合包：<https://github.com/patientx-cfz/comfyui-rocm>
- 本项目仓库：<https://github.com/self-exiler/SongYueLauncher>
- ComfyUI 本体：<https://github.com/comfyanonymous/ComfyUI>

# VisionTrack · 目标检测与跟踪系统

一个面向演示和论文撰写的本地桌面系统，计划将改进的 RT-DETR 目标检测模型与改进 ByteTrack 跟踪器集成到统一的逐帧处理流程中，通过 PySide6 界面展示检测、跟踪和运行统计，并保存可追溯的结果。

> **项目状态：设计阶段。** 当前仓库包含系统顶层设计和协作配置，尚未提供应用代码、安装脚本或可运行程序。下文的功能与架构均为计划内容；详细设计与验收标准见 [SYSTEM_DESIGN.md](SYSTEM_DESIGN.md)。

## 计划功能

- **输入与推理**：读取单图、视频、图片序列和摄像头画面，加载用户提供的 RT-DETR `.pt` 权重，支持仅检测和检测加跟踪模式。
- **可视化与交互**：展示检测框、类别、置信度、轨迹 ID、轨迹线和目标计数，提供播放、暂停、单帧前进、停止与跟踪状态重置。
- **参数与指标**：调整检测阈值、跟踪参数和显示选项，展示 FPS、检测和跟踪耗时等运行指标。
- **结果留存**：必要日志和摘要写入 MySQL，不可用时明确报错并阻止运行。结果保存默认关闭，开启后按内置规则导出至指定目录。

## 技术方案

首版面向 Windows，优先使用 NVIDIA GPU，CUDA 不可用时自动回退 CPU，采用 Python 推理核心与 PySide6 本地桌面界面。检测使用自定义 Ultralytics RT-DETR，跟踪使用 BoxMOT 中的改进 ByteTrack；模型后端计划使用 PyTorch，权重格式为 `.pt`。

```text
视频 / 图片序列 / 摄像头
          ↓
     FrameSource
          ↓
 RT-DETR 检测器适配器
          ↓
 ByteTrack 跟踪器适配器
          ↓
  指标统计与画面渲染
          ↓
 PySide6 展示 / 结果导出
```

推理核心通过结构化逐帧结果与界面交互，适配器负责隔离模型和跟踪器的内部数据格式。视频和图片序列计划顺序处理每一帧；摄像头采用实时模式，允许覆盖旧帧以降低延迟。

## 当前内容

```text
.
├── README.md
├── SYSTEM_DESIGN.md          # 系统目标、接口、阶段与验收标准
├── AGENTS.md                 # Agent 协作配置
└── docs/agents/              # Issue、triage 和领域文档规则
```

系统计划集成本地 RT-DETR 和 BoxMOT 算法仓库；这些算法实现及模型权重不包含在当前仓库中。环境版本、依赖安装和启动方式将在实现并验证后补充。

## 开发计划

1. 核对本机环境和 MySQL 写入权限，验证权重加载及单帧检测、跟踪接口。
2. 实现无界面推理核心、视频逐帧处理和结构化结果导出。
3. 确认高保真原型后实现 PySide6 界面、播放控制、参数配置和实时统计。
4. 制作轻量 VisionTrack.exe 启动器，复用本机 detr 环境及两个算法仓库。
5. 完成功能、性能、稳定性和复现测试，整理截图及报告。

实施顺序见[开发计划与 16 个 Issue](.scratch/system-development/spec.md)，详细设计见 [系统顶层设计](SYSTEM_DESIGN.md)。

## 协作

本项目使用本地 Markdown 跟踪工作事项，约定见 [Issue tracker](docs/agents/issue-tracker.md)。领域文档规则和 triage 标签分别见 [领域文档](docs/agents/domain.md) 与 [Triage 标签](docs/agents/triage-labels.md)。

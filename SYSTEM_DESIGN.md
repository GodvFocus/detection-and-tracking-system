# 目标检测与目标跟踪可视化系统顶层设计

## 1. 设计结论

系统采用“单进程 Python 推理核心 + PySide6 本地桌面界面”的方向。推理核心与界面分离，界面只接收结构化的逐帧结果。首版面向 Windows + NVIDIA GPU + 本地视频/图片/摄像头演示，后续可以在不改动核心推理模块的情况下替换为 Web 界面或远程服务。

当前已确认的产品约束如下：

- 界面固定使用 PySide6，不建设 Web 界面。
- 系统主要面向演示和论文撰写，生产部署不是首版必需项，但保留 Windows 打包和后续服务化部署的扩展路径。
- 模型后端只支持 PyTorch，权重格式只支持 `.pt`。
- 摄像头使用实时模式，允许丢弃旧帧以保持画面低延迟。
- 视频文件使用演示模式，按实际推理 FPS 顺序处理每一帧，不主动丢帧。
- 首版不引入 ONNX、TensorRT 或其它推理后端。

首版不直接复用 BoxMOT 的 CLI 作为系统入口，也不使用 BoxMOT 的 Hugging Face RT-DETR detector。原因是当前检测模型是 `RTDETR-main` 中改造过的 Ultralytics `RTDETR`，而 BoxMOT 的 `boxmot.detectors.rtdetr.RTDetrStrategy` 面向 Hugging Face `RTDetrV2ForObjectDetection`。系统直接调用本地 `ultralytics.RTDETR`，再把检测结果转换为 BoxMOT tracker 的统一输入。

## 2. 已确认的仓库事实

- `E:\Experiment\RTDETR-main\detect.py` 通过 `ultralytics.RTDETR(weight)` 进行预测。
- `E:\Experiment\RTDETR-main\track.py` 当前调用的是 Ultralytics 内置 `model.track()`，它不是改进 ByteTrack 的集成入口。
- `E:\Experiment\boxmot\boxmot\trackers\bytetrack\bytetrack.py` 的自定义 `ByteTrack.update()` 接收 `numpy.ndarray`，每行格式为 `[x1, y1, x2, y2, conf, cls]`，图像可作为第二个参数传入。
- `update()` 返回 `[x1, y1, x2, y2, track_id, conf, cls, det_ind]`。
- 当前自定义 ByteTrack 已包含 PAKF、Pixel 几何关联、MDRM、生命周期侧向复核、低分更新减半、CMC 和输出框裁切等开关。
- 已在 `D:/anaconda3/envs/detr` 中验证自定义 RT-DETR 权重可以产生 `Results.boxes.data`，并能直接驱动当前 ByteTrack 返回轨迹。
- `boxmot/boxmot/engine/demo_track.py` 已证明逐帧循环可行，但存在硬编码路径、配置分散、宽泛异常捕获和结果未结构化等问题，不宜作为最终系统入口。

## 3. 系统目标

### 必须支持

1. 输入视频文件、图片序列和摄像头。
2. 加载用户提供的 RT-DETR `.pt` 权重。
3. 逐帧检测并使用改进 ByteTrack 生成稳定 ID。
4. 画面叠加检测框、类别、置信度、ID、轨迹线和计数。
5. 播放、暂停、单帧前进、停止、重置跟踪状态。
6. 在线调整置信度阈值、跟踪参数和可视化选项。
7. 保存带标注视频、逐帧 JSONL/CSV 和运行配置。
8. 展示 FPS、检测耗时、跟踪耗时、当前目标数、累计目标数和 ID 切换等运行指标。

### 暂不纳入首版

- 多路视频同时推理。
- 分布式推理和远程设备调度。
- 在线训练或权重微调。
- 直接支持任意第三方检测器的插件市场。
- 复杂用户权限系统。

## 3.1 本章范围与工程闭环

本章聚焦系统工程和算法集成。目标检测模型改进、目标跟踪算法改进及其算法对比实验属于前置章节，本章将已经验证过的 RT-DETR 权重和改进 ByteTrack 作为可复用算法模块，不重复论证其算法有效性。

本章需要回答的工程问题如下：

1. 如何把自定义 RT-DETR 和改进 ByteTrack 集成为稳定的逐帧处理管线。
2. 如何统一检测结果、跟踪结果、可视化结果和导出结果的数据格式。
3. 如何在视频演示模式和摄像头实时模式下处理不同的帧调度需求。
4. 如何通过配置、日志和结果文件保证一次运行可追溯、可复现。
5. 如何验证系统的功能正确性、运行稳定性和性能表现。

### 本章应实现的工程工作量

- 设计检测器适配器和跟踪器适配器，隔离两个算法仓库的内部实现。
- 实现统一的 `FrameSource`、`PipelineRunner`、`Renderer`、`Metrics` 和 `ResultSink` 模块。
- 实现 PySide6 界面，包括输入源选择、权重加载、参数配置、播放控制和实时状态展示。
- 实现视频演示模式和摄像头实时模式，分别处理顺序消费和允许丢帧的帧调度策略。
- 实现配置文件、运行配置快照、软件环境记录、日志和异常提示。
- 实现 MP4、JSONL、CSV、截图和运行报告等结果输出。
- 实现检测模式、检测加跟踪模式和结果回放等系统功能。
- 形成可安装、可运行、可展示的 Windows 本地演示程序。

### 本章测试闭环

本章不重新做检测算法和跟踪算法的消融实验，测试重点放在系统工程质量：

1. **单元测试**。验证配置解析、坐标转换、结果映射、轨迹 ID 解析、计数和渲染逻辑。
2. **模块测试**。使用固定图片、固定检测结果和固定轨迹结果测试各个适配器与输出模块。
3. **集成测试**。验证视频从读取、检测、跟踪、绘制到导出的完整链路，检查帧数、结果字段和文件完整性。
4. **实时性测试**。分别记录视频模式和摄像头模式的处理 FPS、端到端延迟、丢帧数量、队列长度和显存占用。
5. **稳定性测试**。测试空检测、短视频、长视频、摄像头断开、错误权重、切换输入源、暂停恢复和 tracker 重置。
6. **可复现性测试**。使用同一权重、同一配置和同一输入重复运行，确认配置快照、结果格式和统计信息完整可追溯。

前置章节给出的算法指标可以在本章作为输入模型的说明，不在本章再次扩展为算法改进实验。

### 本章验收产物

```text
runs/demo/<run_id>/
├─ config.yaml
├─ environment.json
├─ system_metrics.json
├─ timings.csv
├─ detections.jsonl
├─ tracks.jsonl
├─ result.mp4
├─ screenshots/
└─ run.log
```

这些产物用于证明系统完成了算法集成、可视化、运行监控、结果留存和复现实验流程。
## 4. 分层结构

```text
PySide6 界面层
  ├─ 输入源选择、参数面板、播放控制
  ├─ 画布与统计面板
  └─ 导出任务与日志
          │ 只依赖 SessionController
会话控制层
  ├─ 生命周期管理：load/start/pause/seek/reset/stop
  ├─ 配置校验与运行状态
  └─ 将帧任务提交给推理核心
          │
推理核心
  ├─ FrameSource        统一读取视频、图片序列、摄像头
  ├─ DetectorAdapter    Ultralytics RTDETR 适配器
  ├─ TrackerAdapter     BoxMOT 改进 ByteTrack 适配器
  ├─ PipelineRunner     检测→跟踪→指标→结果事件
  ├─ Renderer           框、ID、轨迹、计数叠加
  └─ ResultSink         视频、JSONL、CSV、截图输出
          │
模型与算法仓库
  ├─ E:\Experiment\RTDETR-main
  └─ E:\Experiment\boxmot
```

核心模块之间通过小接口连接，界面不直接访问 `Results`、PyTorch Tensor 或 tracker 内部状态。

## 5. 核心接口设计

### Detection

```python
@dataclass
class Detection:
    xyxy: tuple[float, float, float, float]
    confidence: float
    class_id: int
    class_name: str
```

### Track

```python
@dataclass
class Track:
    xyxy: tuple[float, float, float, float]
    track_id: int
    confidence: float
    class_id: int
    detection_index: int
    state: str  # tracked/lost/removed，首版至少保留 tracked
```

### FrameResult

```python
@dataclass
class FrameResult:
    frame_index: int
    timestamp_ms: float
    frame_bgr: "np.ndarray"
    detections: list[Detection]
    tracks: list[Track]
    rendered_bgr: "np.ndarray | None"
    timings_ms: dict[str, float]
    stats: dict[str, float | int]
```

### 适配器接口

```python
class DetectorAdapter:
    def load(self, weight_path: str, device: str, imgsz: int) -> None: ...
    def predict(self, frame_bgr: "np.ndarray", conf: float, classes: list[int] | None) -> list[Detection]: ...

class TrackerAdapter:
    def reset(self) -> None: ...
    def update(self, detections: list[Detection], frame_bgr: "np.ndarray") -> list[Track]: ...
```

`DetectorAdapter` 内部负责 `Results.boxes.data` 到 `Detection` 的转换。`TrackerAdapter` 内部负责 `Detection` 到 `[x1,y1,x2,y2,conf,cls]` 的转换，以及 ByteTrack 输出到 `Track` 的转换。UI 不感知两边的原始格式。

## 6. 逐帧数据流

```text
FrameSource.read()
  → DetectorAdapter.predict()
  → Detection[]
  → TrackerAdapter.update()
  → Track[]
  → MetricsCollector.update()
  → Renderer.render()
  → FrameResult
  → UI 展示 / ResultSink 保存
```

检测阈值和跟踪阈值要分开。检测阈值控制送入 tracker 的候选集合，ByteTrack 的 `min_conf`、`track_thresh` 和 `match_thresh` 控制关联与轨迹生命周期。系统配置中明确区分这些参数，避免一个滑块同时改变两个语义不同的阈值。

## 7. 配置策略

使用一个 YAML 配置文件描述一次运行，界面编辑后生成内存中的配置对象。建议字段包括：

```yaml
model:
  weight: E:/Experiment/RTDETR-main/runs/train/rtdetr-r18/weight/best.pt
  device: cuda:0
  imgsz: 640
  conf: 0.25
  classes: null
source:
  type: video
  path: E:/Experiment/RTDETR-main/video.mp4
tracker:
  name: bytetrack
  config: E:/Experiment/boxmot/boxmot/configs/trackers/bytetrack.yaml
  min_conf: 0.10
  track_thresh: 0.45
  match_thresh: 0.80
  track_buffer: 25
  frame_rate: 30
  cmc_method: null
  mdrm_history: true
  low_half_update: true
  lifecycle_side: false
  pakf_s1: true
  xywh_pakf: true
  pixel_geometry: true
  mdrm_enabled: true
  output_bound: false
visual:
  show_labels: true
  show_confidence: true
  show_track_id: true
  show_trails: true
  trail_length: 30
output:
  save_video: true
  save_jsonl: true
  directory: runs/demo
```

ByteTrack 构造函数默认值、YAML 默认值和界面初始值目前存在潜在差异。实现时选择 YAML 作为唯一配置来源，并在启动时打印最终生效参数。

## 8. 界面布局

- 左侧为输入源、权重、设备和推理参数。
- 中间为视频画布，支持播放、暂停、单帧前进和重置。
- 右侧为跟踪器参数、显示开关和实时统计。
- 底部为日志、耗时分解和导出状态。
- 画面叠加内容至少包括 `class`, `conf`, `ID`, 当前帧目标数和 FPS。
- 提供“仅检测”和“检测+跟踪”两种模式，便于演示算法改进前后的差异。

推理循环放入 `QThread` 或 worker 线程，UI 线程只处理信号和绘制。暂停、停止和重置通过线程安全控制信号实现，不能在 UI 线程中直接调用模型。

帧调度分为两种明确模式：

- **演示模式**。视频文件和图片序列使用有界队列，队列容量可以设为 1 或 2，但生产者不覆盖未处理帧。每一帧按顺序经过检测、跟踪和渲染。播放速度由实际处理 FPS 决定，界面显示处理速度，不强行补齐原视频帧率。
- **实时模式**。摄像头采集线程持续写入最新帧槽位，推理线程取走当前最新帧。推理繁忙时覆盖旧帧，允许丢帧。跟踪器只接收实际处理到的帧，因此 `frame_rate` 应使用摄像头实际采集帧率或配置的近似值，不能把显示刷新率当作输入帧率。

两种模式共享同一套 `PipelineRunner`，只替换 `FrameSource` 的调度策略。切换输入源时必须调用 tracker `reset()`，避免不同视频或摄像头会话之间复用轨迹 ID。

## 9. 推荐目录结构

```text
E:\Experiment\detection-and-tracking-system\
├─ app/
│  ├─ main.py
│  ├─ ui/
│  └─ workers/
├─ vision_demo/
│  ├─ config.py
│  ├─ schemas.py
│  ├─ sources.py
│  ├─ detector_rtdetr.py
│  ├─ tracker_bytetrack.py
│  ├─ pipeline.py
│  ├─ renderer.py
│  ├─ metrics.py
│  └─ sinks.py
├─ configs/
│  └─ demo.yaml
├─ tests/
│  ├─ test_adapters.py
│  ├─ test_pipeline.py
│  └─ test_renderer.py
├─ runs/
└─ README.md
```

该目录只放系统编排和适配器，不复制 RT-DETR 或 ByteTrack 的算法实现。算法改动继续保留在各自仓库，通过路径依赖或 editable install 使用。

## 10. 开发阶段

### 阶段 0：接口冻结与环境基线

- 固定 `detr` 环境、CUDA、PyTorch、Ultralytics 和 BoxMOT 版本。
- 完成权重加载、单帧检测、单帧跟踪的 smoke test。
- 记录模型类别名、输入尺寸和 GPU 显存占用。

### 阶段 1：无界面推理核心

- 实现 `DetectorAdapter`、`TrackerAdapter`、`PipelineRunner`。
- 支持视频逐帧处理、结构化结果、JSONL 和标注视频导出。
- 增加空检测、尺寸变化、摄像头断流和 tracker reset 测试。

### 阶段 2：PySide6 演示界面

- 完成文件选择、摄像头选择、参数面板和视频画布。
- 推理放到 worker 线程。
- 支持暂停、单帧、实时统计和轨迹显示。

### 阶段 3：系统验证与演示能力

- 增加“仅检测/检测+跟踪”切换。
- 增加完整运行配置快照和环境信息记录。
- 支持同一视频的结果回放、截图和标注视频导出。
- 增加系统级测试报告，包含帧数一致性、处理 FPS、端到端延迟、丢帧数量、异常恢复和显存占用。
- 保留跟踪参数分组配置，便于复现前置章节已经确定的算法方案。

### 阶段 4：演示打包与论文材料

- 增加配置校验、模型版本信息、错误提示和日志文件。
- 打包为 Windows 演示应用，保存运行配置和模型信息。
- 增加实验截图、演示视频和逐帧结果导出。
- 记录论文所需的模型版本、ByteTrack 参数、设备、输入视频和运行指标。

## 11. 关键风险与处理

1. **Ultralytics 版本冲突**。两个仓库都提供 `ultralytics`，必须从 `RTDETR-main` 加载同一份源码，启动时记录 `ultralytics.__file__`。
2. **BoxMOT CLI 的模型路由依赖文件名标记**。自定义权重可能不含 `rtdetr` 字样，系统不依赖 CLI 路由，直接注入检测器适配器。
3. **类别 ID 与类别名称不一致**。以检测模型的 `names` 为准，所有输出同时保存 `class_id` 和 `class_name`。
4. **检测框坐标与图像尺寸不一致**。统一在原始帧坐标系中传递，适配器负责确认 `Results.boxes.xyxy` 已映射回原图。
5. **暂停后 tracker 状态处理**。暂停不重置状态，重新开始继续处理。切换视频、权重或关键 tracker 参数时强制 reset。
6. **实时性**。首版使用单 worker 顺序处理，先测量 preprocess、inference、postprocess、tracking、render 各阶段耗时，再决定是否引入帧丢弃或批处理。
7. **许可证**。BoxMOT 为 AGPL-3.0。若系统要对外分发或提供网络服务，应在开发早期确认许可证义务和发布方式。

## 12. 首个可验收版本

给定一个 `.pt` 权重和一个视频，用户能够在界面中选择文件并启动运行，画面显示检测框、类别、置信度、稳定 ID 和轨迹线，右侧显示 FPS、检测耗时、跟踪耗时与目标数，点击停止后生成标注视频和逐帧 JSONL。整个流程不修改两个算法仓库的核心实现，切换权重和 ByteTrack 参数只通过配置完成。


# 04 真实模型与跟踪适配器

Status: ready-for-agent
Type: task
Blocked by: 03

## 实施范围

使用设计中的联调素材，加载 .pt 和 YAML default，验证 GPU 以及模拟 CUDA 不可用时的 CPU 路径。

## 验收标准

核对原图坐标、类别映射、低分候选、空检测和重置。记录实际设备，CPU 算子不兼容时给出具体错误并列为未通过。

参见[开发计划](../spec.md)与[系统设计](../../../SYSTEM_DESIGN.md)。

## Comments

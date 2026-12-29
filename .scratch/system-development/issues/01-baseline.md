# 01 本机环境与依赖基线

Status: ready-for-agent
Type: task
Blocked by: 无

## 实施范围

核对 detr 解释器、PySide6、MySQL 客户端、GPU、权重、样例和两个算法仓库，记录依赖版本与本地配置方法。

## 验收标准

从非仓库目录启动检查脚本，确认 Ultralytics 来自 RTDETR-main，BoxMOT 来自本地仓库。缺失项逐一提示，凭据不进入版本库。

参见[开发计划](../spec.md)与[系统设计](../../../SYSTEM_DESIGN.md)。

## Comments

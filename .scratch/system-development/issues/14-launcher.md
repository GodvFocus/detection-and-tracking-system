# 14 本机轻量 VisionTrack.exe

Status: ready-for-agent
Type: task
Blocked by: 13

## 实施范围

生成轻量启动器，直接调用 D:/anaconda3/envs/detr/python.exe 和本机项目入口，解析项目路径，复用应用的 MySQL 检查。

## 验收标准

从资源管理器双击和不同工作目录启动，验证含空格路径和完整视频流程。解释器、项目入口缺失或数据库不可用时显示可读错误。无需激活环境，不打包模型或 Python。

参见[开发计划](../spec.md)与[系统设计](../../../SYSTEM_DESIGN.md)。

## Comments

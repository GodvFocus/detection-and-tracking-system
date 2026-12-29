# 02 MySQL 启动检查与日志

Status: ready-for-agent
Type: task
Blocked by: 01

## 实施范围

提供 visiontrack 建库脚本和本机连接配置，建立 runs、run_logs、run_events、run_metrics。启动、开始任务前验证可写，检查失败阻止运行。

## 验收标准

隔离测试库验证正常写入、错密码、无写权限、服务不可达。失败时提示原因和恢复步骤，检测器调用次数为零，无日志文件回退。

参见[开发计划](../spec.md)与[系统设计](../../../SYSTEM_DESIGN.md)。

## Comments

# 领域文档

探索代码前，读取根目录的 `GLOSSARY.md`，以及 `docs/adr/` 中与当前任务
相关的 ADR。采用 single-context 布局：

- 领域术语：`GLOSSARY.md`
- 架构决策：`docs/adr/`

这些文件不存在时直接继续，不必提示或预先创建；领域术语或决策明确后，
由 `domain-modeling` 技能按需创建。

输出中涉及领域概念时，使用术语表定义的名称。缺少术语时，考虑是否存在
领域语言缺口，并交由 `domain-modeling` 处理。

如果建议与已有 ADR 冲突，应明确指出冲突及重新讨论的原因。

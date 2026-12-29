# Issue tracker：本地 Markdown

Issue 和 spec 保存在 `.scratch/` 下。

## 约定

- 每个功能使用独立目录：`.scratch/<feature-slug>/`。
- Spec 使用 `.scratch/<feature-slug>/spec.md`。
- 每个实现 issue 独立存放于
  `.scratch/<feature-slug>/issues/<NN>-<slug>.md`，从 `01` 开始编号。
- Issue 顶部附近使用 `Status:` 记录 triage 状态；标签见 `triage-labels.md`。
- 评论和讨论历史追加在文件末尾的 `## Comments` 下。

## 发布和读取

需要发布时，在对应 `.scratch/<feature-slug>/` 下创建文件；
需要读取 ticket 时，读取用户给出的路径或编号对应的文件。

## Wayfinding

- Map：`.scratch/<effort>/map.md`，包含 Notes、Decisions so far 和 Fog。
- 子 ticket：`.scratch/<effort>/issues/NN-<slug>.md`，从 `01` 开始编号，
  正文记录问题；`Type:` 使用 `research`、`prototype`、`grilling` 或 `task`，
  `Status:` 使用 `claimed` 或 `resolved`。
- 依赖：顶部附近使用 `Blocked by: NN, NN`；所列 ticket 全部解决后解除阻塞。
- Frontier：按编号查找开放、未阻塞且未认领的首个 ticket。
- 认领：开始工作前设置 `Status: claimed` 并保存。
- 解决：在 `## Answer` 下追加答案，设置 `Status: resolved`，并在
  `map.md` 的 `## Decisions so far` 下添加摘要和链接。

# Issue tracker

问题和规格以 Markdown 文件保存在 `.scratch/` 下。

## 文件约定

- 每项功能使用一个 `.scratch/<feature-slug>/` 目录，规格写在 `spec.md`。
- 每个工单独立保存为 `issues/<NN>-<slug>.md`，编号从 `01` 开始。
- 在工单顶部附近用 `Status:` 记录分流状态，取值见 `triage-labels.md`。
- 在工单末尾的 `## Comments` 下追加讨论记录。

## 发布与查找

- 发布时，在相应的功能目录中创建文件，按需创建目录。
- 查找时，使用用户给出的文件路径或工单编号读取对应文件。

## Wayfinding

- 将路线图保存在 `.scratch/<effort>/map.md`，将子工单保存在同级的 `issues/` 下。
- 子工单正文写明待解答的问题，`Type:` 取 `research`、`prototype`、`grilling` 或 `task`。
- 用 `Blocked by: NN, NN` 记录依赖。列出的工单均为 `resolved` 后，当前工单才可领取。
- 按编号领取第一个开放、无阻塞且尚未领取的工单，开始前保存 `Status: claimed`。
- 完成时，在 `## Answer` 下记录答案，设为 `Status: resolved`，并在 `map.md` 的 `## Decisions so far` 下补充摘要和链接。

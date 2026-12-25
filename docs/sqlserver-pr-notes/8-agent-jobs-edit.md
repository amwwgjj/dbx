# feat(sqlserver): 启动、停止、修改和删除代理作业

分支：[`feat/sqlserver-agent-jobs-edit`](https://github.com/amwwgjj/dbx/tree/feat/sqlserver-agent-jobs-edit) · [查看改动](https://github.com/amwwgjj/dbx/compare/claude/sqlserver-agent-jobs-fb3afd...feat/sqlserver-agent-jobs-edit)

## 变更说明 / Change Description

在对象树和作业页面上可以直接管理作业。

**运行**
- 开始作业，可以选择从哪一步开始；停止作业。
- 作业开始后，页面自动跟踪到结束，左侧树同步显示“正在运行”和最后的结果。
- 作业还在运行时，历史记录里就能看到已经完成的步骤。
- 代理服务已停止、作业没在运行时，按钮不可用并说明原因。

**修改**
- 启用和禁用。
- 作业属性：常规、步骤、计划。步骤可以新增、删除和调整顺序，跳转关系和起始步骤会跟着调整。
- 只保存有变化的部分，放在一个事务里，失败时作业不变、输入保留。
- 窗口里不能编辑的设置保持原样，例如通知、警报、目标服务器和步骤的输出文件。
- 计划被其他作业共用时，保存前要求确认。

**删除**
- 同时删除历史记录；可以选择是否删除没有其他作业使用的计划。

**保护**
- 来自主服务器的作业，以及当前登录无权修改的作业，都是只读。

## 变更类型 / Change Type

- [x] 新功能 / New feature
- [ ] Bug 修复 / Bug fix
- [ ] 性能优化 / Performance improvement
- [ ] 代码重构 / Code refactoring
- [ ] 文档更新 / Documentation
- [ ] CI / 构建 / CI or build

## 涉及前端 / Frontend Changes

- [x] 本 PR 涉及前端改动，已附截图

**作业菜单**

![作业菜单](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/agent-menu.png)

**选择从哪一步开始**

![选择从哪一步开始](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/agent-start-job.png)

**作业正在运行**

![作业正在运行](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/agent-running.png)

**运行中查看历史记录：已完成的步骤先显示出来**

![运行中查看历史记录](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/agent-history-live.png)

**修改步骤**

![修改步骤](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/agent-edit-steps.png)

**修改计划**

![修改计划](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/agent-edit-schedule.png)

**共享计划的确认**

![共享计划的确认](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/agent-shared-schedule.png)

**删除作业**

![删除作业](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/agent-delete-job.png)

## 验证 / Validation

- 本分支：类型检查通过；SQL Server 相关的前端测试 384 项全部通过。
- 在本机 SQL Server 2022 上开启代理服务后实测：
  - 开始、停止、从第 2 步开始。约 2 秒后左侧树显示“正在运行”，停止后约 1 秒显示“已取消”。
  - 修改属性、调整步骤顺序、共享计划、启用和禁用、删除。
  - 作业重名时保存失败，作业不变，输入保留。
- 没有实测：主服务器下发的作业；由计划自动触发的运行。
- 合并后的整体测试结果见 [总说明](https://github.com/amwwgjj/dbx/blob/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/README.md#整体测试)。

- [ ] `make check` 通过：在 Windows 上运行过（`ba20f9799`），没有全部通过。格式、lint、类型检查通过；前端 19118 项通过，5 项失败，其中 3 项在上游基准 `6a43a6930` 上同样失败；另外 2 项是全量运行时超时，单独重跑通过。连接类型检查因脚本的 Windows 问题没能启动，直接运行该脚本通过。详见[提交前检查](https://github.com/amwwgjj/dbx/blob/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/README.md#提交前检查)。
- [x] `make cargo-check-fast` 通过（`ba20f9799`）
- [x] 相关测试通过

## 关联 Issue / Related Issue

Close https://github.com/t8y2/dbx/issues/4720 （列出作业、作业状态，并可以手动执行）
Close https://github.com/t8y2/dbx/issues/17315 （定时作业的增删改查）

| 要求 | 来源 | 状态 |
| --- | --- | --- |
| 列出作业、作业状态 | [#4720](https://github.com/t8y2/dbx/issues/4720) | ✅ 查看分支 |
| 手动执行 | [#4720](https://github.com/t8y2/dbx/issues/4720) | ✅ 本分支 |
| 查看、新建作业 | [#17315](https://github.com/t8y2/dbx/issues/17315) | ✅ 查看分支 |
| 修改、删除作业 | [#17315](https://github.com/t8y2/dbx/issues/17315) | ✅ 本分支 |

[#4720](https://github.com/t8y2/dbx/issues/4720) 还提到 PostgreSQL、MySQL 等数据库的作业，这里只做了 SQL Server。维护者如果想保留它跟踪其他数据库，把 `Close` 改成 `Related`。

## 已知限制和合并说明

- 依赖 [`claude/sqlserver-agent-jobs-fb3afd`](4-agent-jobs.md)，要在它之后合入。
- 移动过的步骤会重新创建，它的上次运行结果和日志表会丢失，作业历史记录保留。窗口里有提示。
- 已有步骤的类型不能修改。
- 与 2026-12-23 的上游 `main`（`f72df0ab4`）没有冲突；与另外两个编辑分支在公共文件上有冲突，要依次合入。
- 改动里包含公共部分的界面修正 `898807eb8`。它也在 `feat/sqlserver-create-dialog-base` 上，那个分支先合入后就不再重复。

# feat(sqlserver): SQL Server 代理作业

分支：[`claude/sqlserver-agent-jobs-fb3afd`](https://github.com/amwwgjj/dbx/tree/claude/sqlserver-agent-jobs-fb3afd) · [查看改动](https://github.com/amwwgjj/dbx/compare/feat/sqlserver-create-dialog-base...claude/sqlserver-agent-jobs-fb3afd)

> 这个分支负责查看和新建。启动、停止、修改和删除在后续分支 [`feat/sqlserver-agent-jobs-edit`](8-agent-jobs-edit.md)。

## 变更说明 / Change Description

增加“SQL Server 代理”目录和作业页面。

- **作业列表**：名称、是否启用、上次运行结果和时间。
- **作业详情**：常规、步骤、计划、历史记录。
- **作业活动监视器**：所有作业一张表，可以排序和筛选。
- **作业历史记录**：所有作业的运行记录，按作业、结果、日期筛选，分页加载；展开一条才读取它的步骤。
- **新建作业**：常规、步骤、计划三页。所有 `sp_add_*` 调用放在一个事务里，失败时不留下半成品；可以先打开脚本。

**权限和版本**
- 优先读 `msdb` 的表；只有 `SQLAgent*Role` 的登录改用 `sp_help_job*` 存储过程，历史最多查到最新的 5000 条，页面上会说明。
- 没有 `msdb` 权限或代理服务已停止时，页面给出说明。
- Express、Azure SQL Database、旧版驱动和简洁模式下隐藏。

## 变更类型 / Change Type

- [x] 新功能 / New feature
- [ ] Bug 修复 / Bug fix
- [ ] 性能优化 / Performance improvement
- [ ] 代码重构 / Code refactoring
- [ ] 文档更新 / Documentation
- [ ] CI / 构建 / CI or build

## 涉及前端 / Frontend Changes

- [x] 本 PR 涉及前端改动，已附截图

**作业活动监视器**

![作业活动监视器](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/agent-activity.png)

**作业历史记录**

![作业历史记录](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/agent-history.png)

**作业步骤**

![作业步骤](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/agent-job-steps.png)

**新建作业**

![新建作业](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/agent-new-job.png)

## 验证 / Validation

- 本分支：类型检查通过；相关前端测试 341 项全部通过。
- 在本机 SQL Server 2022 上用 2 个临时作业、133 次运行记录实测了列表、筛选、分页和展开步骤，测试后已删除。
- 附带默认跳过的真库测试 `live_sqlserver_agent_jobs.rs`。
- 没有测到：下次运行时间、数据量很大的历史记录。“正在运行”状态是在[编辑分支](8-agent-jobs-edit.md)上测的。
- 合并五个分支后的整体测试结果见 [总说明](https://github.com/amwwgjj/dbx/blob/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/README.md#整体测试)。

- [ ] `make check` 通过：在 Windows 上运行过（`ec959c6d7`），没有全部通过。格式、lint、类型检查通过；前端 19050 项通过，4 项失败，其中 3 项在上游基准 `6a43a6930` 上同样失败；另外 1 项是全量运行时超时，单独重跑通过。连接类型检查因脚本的 Windows 问题没能启动，直接运行该脚本通过。详见[提交前检查](https://github.com/amwwgjj/dbx/blob/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/README.md#提交前检查)。
- [x] `make cargo-check-fast` 通过（`ec959c6d7`）
- [x] 相关测试通过

## 关联 Issue / Related Issue

Close https://github.com/t8y2/dbx/issues/17282 （希望新增代理任务列表）
Related [#4720](https://github.com/t8y2/dbx/issues/4720)、[#17315](https://github.com/t8y2/dbx/issues/17315)

维护者在 [#5125](https://github.com/t8y2/dbx/issues/5125) 里说明，作业管理的需求（列出作业、查看状态、手动执行）记录在 [#4720](https://github.com/t8y2/dbx/issues/4720)，所以以 [#4720](https://github.com/t8y2/dbx/issues/4720) 为主。

| 要求 | 来源 | 本分支 |
| --- | --- | --- |
| 列出作业 | [#17282](https://github.com/t8y2/dbx/issues/17282)、[#4720](https://github.com/t8y2/dbx/issues/4720) | ✅ |
| 作业状态、上次运行结果、历史和步骤 | [#4720](https://github.com/t8y2/dbx/issues/4720) | ✅ |
| 新建作业 | [#17315](https://github.com/t8y2/dbx/issues/17315) | ✅ |
| 手动执行作业 | [#4720](https://github.com/t8y2/dbx/issues/4720) | ➡️ [编辑分支](8-agent-jobs-edit.md) |
| 修改、删除作业 | [#17315](https://github.com/t8y2/dbx/issues/17315) | ➡️ [编辑分支](8-agent-jobs-edit.md) |

讨论区还有同样的需求：[#17122](https://github.com/t8y2/dbx/discussions/17122)。

## 已知限制和合并说明

- 依赖 [`feat/sqlserver-create-dialog-base`](1-create-dialog-base.md)，要在它之后合入。
- 与上游 `main`（`f72df0ab4`）没有冲突；与安全性、服务器对象分支在公共文件上有冲突，要依次合入。

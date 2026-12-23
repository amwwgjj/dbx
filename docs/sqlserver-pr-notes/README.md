# SQL Server 功能增强：分支说明

这一组改动把 SSMS 里常用的 SQL Server 管理功能加到 DBX。为了便于审查，按功能分成八个分支，每个分支一份说明，按上游的 PR 模板编写。

| 顺序 | 分支 | 内容 | 对应的上游需求 |
| --- | --- | --- | --- |
| 1 | [`feat/sqlserver-create-dialog-base`](1-create-dialog-base.md) | 创建和属性窗口的公共部分 | 无，是 2～4 的基础 |
| 2 | [`claude/sqlserver-security-52e3bd`](2-security.md) | 登录名、用户、角色、凭据、架构 | [#17580](https://github.com/t8y2/dbx/issues/17580)（部分完成） |
| 3 | [`claude/sqlserver-server-objects-7d9852`](3-server-objects.md) | 链接服务器、服务器触发器 | 没有找到 |
| 4 | [`claude/sqlserver-agent-jobs-fb3afd`](4-agent-jobs.md) | 代理作业 | [#17282](https://github.com/t8y2/dbx/issues/17282)；[#4720](https://github.com/t8y2/dbx/issues/4720)、[#17315](https://github.com/t8y2/dbx/issues/17315)（部分完成） |
| 5 | [`feat/sqlserver-security-edit`](6-security-edit.md) | 修改和删除登录名、用户、角色、架构，授予和撤销权限 | [#17580](https://github.com/t8y2/dbx/issues/17580)（部分完成）；[#10645](https://github.com/t8y2/dbx/issues/10645) |
| 6 | [`feat/sqlserver-server-objects-edit`](7-server-objects-edit.md) | 修改、测试和删除链接服务器，管理服务器触发器 | 没有找到 |
| 7 | [`feat/sqlserver-agent-jobs-edit`](8-agent-jobs-edit.md) | 启动、停止、修改和删除作业 | [#4720](https://github.com/t8y2/dbx/issues/4720)、[#17315](https://github.com/t8y2/dbx/issues/17315) |
| 任意 | [`feat/sqlserver-function-groups`](5-function-groups.md) | 函数分类、GO 脚本执行和保存 | 没有找到 |

2～4 都依赖 1。5～7 是编辑功能，分别依赖 2、3、4。功能之间彼此独立，但都改了命令注册、多语言等公共文件，需要一个一个合入。

## 上游有没有对应的计划

2026-12-23 查了 `t8y2/dbx` 的 issue、PR、讨论区、里程碑和仓库文档：

- 没有里程碑，也没有找到公开的路线图。
- 最接近“计划”的是 [#4720](https://github.com/t8y2/dbx/issues/4720)：维护者在 [#5125](https://github.com/t8y2/dbx/issues/5125) 里说明，SQL Server 作业管理的需求记录在那里。
- [#17580](https://github.com/t8y2/dbx/issues/17580) 是用户提的需求，标为 P1，还没有人认领。
- 链接服务器、服务器触发器和函数分类，没有找到对应的 issue。

相关但还没合入的 PR：[#16053](https://github.com/t8y2/dbx/pull/16053)（批次和结果来源，与函数分支重叠）、[#16468](https://github.com/t8y2/dbx/pull/16468)（数据库备份、还原和附加，也改了 SQL Server 右键菜单）。

## 整体测试

八个分支在本地合并后（2026-12-23）：

- 前端全量：第一次运行有 10 项失败。单独重跑这些文件后还剩 3 项，改动前就有：Redis 删除分组 2 项，更新下载地址 1 项。
- 全量运行之后又修了左侧树的作业状态，修复后只重跑了相关的 397 项测试和类型检查，全部通过。后来放开 `sa` 时，在安全性编辑分支上重跑了相关测试。
- `dbx-core` 单元测试：4656 项通过，4 项失败。3 项改动前就有；另 1 项是 `pl_debug` 的超时测试，只在机器负载高时失败，单独跑 3 次都通过。
- SQL Server 驱动单元测试 236 项、`dbx-sql-core` 单元测试 852 项通过。
- 类型检查和 lint 通过。
- 在本机 SQL Server 2022 上实测，临时对象已全部删除。

## 还没做

- 查看服务器级权限，接入“显示用户管理”开关。
- 新建服务器触发器，修改凭据。
- 实测对 `sa` 启用、禁用和改密码，一次映射多个数据库，以及 SQL Server 2012 以前的版本。
- 提 PR 前运行 `make check` 和 `make cargo-check-fast`。

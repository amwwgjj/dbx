# feat(sqlserver): 修改、测试和删除链接服务器，管理服务器触发器

分支：[`feat/sqlserver-server-objects-edit`](https://github.com/amwwgjj/dbx/tree/feat/sqlserver-server-objects-edit) · [查看改动](https://github.com/amwwgjj/dbx/compare/claude/sqlserver-server-objects-7d9852...feat/sqlserver-server-objects-edit)

## 变更说明 / Change Description

**链接服务器**
- 属性窗口可以修改登录映射、未列出登录的连接方式和服务器选项。
- 只写入有变化的部分。SQL Server 改写映射时会清掉原密码，而原密码又读不出来，所以没有改动的映射不会被重写；改过的映射要求重新输入密码。
- “测试连接”使用单独的连接，不影响其他操作，只读连接也能用。连不上时显示错误信息和错误号。
- 右键删除，同时删除它的登录映射。

**中途失败**
- 链接服务器的系统存储过程不能放在事务里。中途失败时，窗口列出已生效、失败和未执行的项目，重新读取当前设置，并保留还没生效的输入。

**服务器触发器**
- 右键启用、禁用和删除。

## 变更类型 / Change Type

- [x] 新功能 / New feature
- [ ] Bug 修复 / Bug fix
- [ ] 性能优化 / Performance improvement
- [ ] 代码重构 / Code refactoring
- [ ] 文档更新 / Documentation
- [ ] CI / 构建 / CI or build

## 涉及前端 / Frontend Changes

- [x] 本 PR 涉及前端改动，已附截图

**修改登录映射：要求重新输入密码**

![修改登录映射：要求重新输入密码](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/linked-server-edit-security.png)

**修改服务器选项**

![修改服务器选项](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/linked-server-edit-options.png)

**测试连接**

![测试连接](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/linked-server-test.png)

**服务器触发器菜单**

![服务器触发器菜单](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/server-trigger-menu.png)

**删除服务器触发器**

![删除服务器触发器](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/server-trigger-delete.png)

## 验证 / Validation

- 本分支：类型检查通过；SQL Server 相关的前端测试 317 项全部通过。
- 在本机 SQL Server 2022 上实测：
  - 修改选项和排序规则，修改映射，切换未列出登录的连接方式。
  - 只改选项时，原来的密码仍然有效。
  - 中途失败时的说明。
  - 测试连接：能连上和连不上两种情况。
  - 删除链接服务器；启用、禁用和删除服务器触发器。
- 链接服务器都指向本机，没有测过连接其他服务器或其他类型的数据源。
- 合并后的整体测试结果见 [总说明](https://github.com/amwwgjj/dbx/blob/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/README.md#整体测试)。

- [ ] `make check` 通过：在 Windows 上运行过（`8319a9e76`），没有全部通过。格式、lint、类型检查通过；前端 19059 项通过，5 项失败，其中 3 项在上游基准 `6a43a6930` 上同样失败；另外 2 项是全量运行时超时，单独重跑通过。连接类型检查因脚本的 Windows 问题没能启动，直接运行该脚本通过。详见[提交前检查](https://github.com/amwwgjj/dbx/blob/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/README.md#提交前检查)。
- [x] `make cargo-check-fast` 通过（`8319a9e76`）
- [x] 相关测试通过

## 关联 Issue / Related Issue

没有找到对应的计划或需求 issue。

## 已知限制和合并说明

- 依赖 [`claude/sqlserver-server-objects-7d9852`](3-server-objects.md)，要在它之后合入。
- 数据源、访问接口等“常规”页的内容不能修改，需要删除后重建。
- 不能新建服务器触发器，也不能修改它的定义。
- 与 2026-12-23 的上游 `main`（`f72df0ab4`）没有冲突；与另外两个编辑分支在公共文件上有冲突，要依次合入。
- 改动里包含公共部分的界面修正 `898807eb8`。它也在 `feat/sqlserver-create-dialog-base` 上，那个分支先合入后就不再重复。

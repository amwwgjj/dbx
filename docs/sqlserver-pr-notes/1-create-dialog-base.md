# feat(sqlserver): 创建和属性窗口的公共部分

分支：[`feat/sqlserver-create-dialog-base`](https://github.com/amwwgjj/dbx/tree/feat/sqlserver-create-dialog-base) · [查看改动](https://github.com/amwwgjj/dbx/compare/main...feat/sqlserver-create-dialog-base)

## 变更说明 / Change Description

给 SQL Server 的“新建…”和“属性”窗口提供公共部分。安全性、服务器对象和代理作业三个分支都建立在它上面，单独合入时界面没有可见变化。

- **窗口外框** `SqlServerCreateDialog`：左侧分页导航，底部有“脚本”按钮；只读模式用于查看属性，不能提交。正文 12px，与现有多数对话框一致。一页里只有一个滚动区域。
- **表单行、下拉框、属性列表**：`SqlServerFormRow`、`SqlServerSelect`、`SqlServerPropertyList`。只读内容和输入框左对齐。
- **执行创建语句** `executeSqlServerCreate`：
  - 沿用现有的只读连接和生产库确认。
  - 确认文字、生成的脚本和错误信息里的密码都会遮住。
  - 含密码的语句不写入查询历史。
  - 服务器报错只显示错误信息和错误号。
- 批次执行后恢复 `XACT_ABORT`，不影响连接池里后续的会话。
- 文案覆盖 15 种语言。

## 变更类型 / Change Type

- [x] 新功能 / New feature
- [ ] Bug 修复 / Bug fix
- [ ] 性能优化 / Performance improvement
- [ ] 代码重构 / Code refactoring
- [ ] 文档更新 / Documentation
- [ ] CI / 构建 / CI or build

## 涉及前端 / Frontend Changes

这个分支只提供公共组件，效果见其他 SQL Server 分支的截图。

## 验证 / Validation

- 组件和脚本生成都有自动测试（`SqlServerCreateDialog`、`SqlServerSelect`、`executeSqlServerCreate`、`sqlServerCreateScript`），在依赖它的三个分支上都已通过。
- 合并五个分支后的整体测试结果见 [总说明](https://github.com/amwwgjj/dbx/blob/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/README.md#整体测试)。

- [ ] `make check` 通过：在 Windows 上运行过（`898807eb8`），没有全部通过。格式、lint、类型检查通过；前端 18924 项通过，4 项失败，其中 3 项在上游基准 `6a43a6930` 上同样失败；另外 1 项是全量运行时超时，单独重跑通过。连接类型检查因脚本的 Windows 问题没能启动，直接运行该脚本通过。详见[提交前检查](https://github.com/amwwgjj/dbx/blob/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/README.md#提交前检查)。
- [x] `make cargo-check-fast` 通过（`898807eb8`）
- [x] 相关测试通过

## 关联 Issue / Related Issue

没有单独对应的 issue。它是下面几条需求的基础：[#17580](https://github.com/t8y2/dbx/issues/17580)（安全性）、[#4720](https://github.com/t8y2/dbx/issues/4720)、[#17315](https://github.com/t8y2/dbx/issues/17315)、[#17282](https://github.com/t8y2/dbx/issues/17282)（代理作业）。

## 已知限制和合并说明

- 需要最先合入。
- 与 2026-12-23 的上游 `main`（`f72df0ab4`）没有冲突。

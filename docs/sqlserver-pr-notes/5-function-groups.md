# feat(sqlserver): 函数分类、GO 脚本执行和保存

分支：[`feat/sqlserver-function-groups`](https://github.com/amwwgjj/dbx/tree/feat/sqlserver-function-groups) · [查看改动](https://github.com/amwwgjj/dbx/compare/main...feat/sqlserver-function-groups)

## 变更说明 / Change Description

**函数分类和模板**
- “函数”目录分成表值函数和标量值函数，和 SSMS 一致。
- 右键可以用模板新建内联表值函数、多语句表值函数和标量函数。
- 支持 SSMS 的 `<名称, 类型, 默认值>` 模板参数。
- 链接服务器、旧版驱动和简洁模式保持不分类。

**按 SSMS 的方式执行脚本**
- 支持 `GO n`、`GO 0`、`GO -- 注释`，重复执行的结果能对应到原语句。
- `USE` 对 `GO` 之后的批次有效，执行完恢复连接池会话原来的数据库。
- 只含 `SET` 选项的批次真正生效，并保留到后面的批次。修复前，`SET ANSI_NULLS OFF` 加 `GO` 显示成功，实际没有生效。
- 新增“SQL Server 执行模式”设置，可以让“执行”运行全部批次。
- 没有分号的危险语句也会要求确认，例如 `IF OBJECT_ID(...) DROP TABLE`。

**保存到数据库**
- 一个脚本里有多个函数、存储过程、建表和数据语句时，按顺序全部执行，不再只保存第一个定义。
- 开启了 `NOEXEC` 或 `PARSEONLY` 的脚本不会执行。

## 变更类型 / Change Type

- [x] 新功能 / New feature
- [x] Bug 修复 / Bug fix
- [ ] 性能优化 / Performance improvement
- [ ] 代码重构 / Code refactoring
- [ ] 文档更新 / Documentation
- [ ] CI / 构建 / CI or build

## 涉及前端 / Frontend Changes

- [ ] 本 PR 涉及前端改动，截图还没有补，提 PR 前需要补上

## 验证 / Validation

- 本分支：类型检查通过；SQL Server 相关前端测试 182 项全部通过。
- 在本机 SQL Server 2022 上实测过函数分类、模板、多批次执行和保存。
- 合并五个分支后的整体测试结果见 [总说明](https://github.com/amwwgjj/dbx/blob/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/README.md#整体测试)。

- [ ] `make check` 通过（没有直接运行这个命令，提 PR 前要补）
- [ ] `make cargo-check-fast` 通过（没有直接运行这个命令，提 PR 前要补）
- [x] 相关测试通过

## 关联 Issue / Related Issue

没有找到对应的计划或需求 issue。

需要留意还没合入的 [#16053](https://github.com/t8y2/dbx/pull/16053)（对应 [#15977](https://github.com/t8y2/dbx/issues/15977)，已有人认领）：它也改 SQL Server 批次识别和结果来源，和本分支的执行部分有重叠。提 PR 前要先看它有没有合入。

## 已知限制和合并说明

- 不依赖其他分支，可以单独合入。
- 与上游 `main`（`7d86175a8`）在 `apps/desktop/src/App.vue` 有一处冲突，提 PR 前要合并 `main` 解决。
- 查看改动时会看到 4 个 CI 和 Kingbase 的提交，它们来自上游 `main`，不属于这个功能；向上游提 PR 时不会出现。

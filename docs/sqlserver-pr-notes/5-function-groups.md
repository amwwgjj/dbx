# feat(sqlserver): 函数分类、GO 脚本执行和保存

分支：[`feat/sqlserver-function-groups`](https://github.com/amwwgjj/dbx/tree/feat/sqlserver-function-groups) · [查看改动](https://github.com/t8y2/dbx/compare/main...amwwgjj:dbx:feat/sqlserver-function-groups)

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

- [x] 本 PR 涉及前端改动，已附截图

**函数分类和右键菜单**

![函数分类和右键菜单](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/function-groups-menu.png)

**用模板新建并保存到数据库**

![用模板新建并保存到数据库](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/function-template-saved.png)

**填写 SSMS 模板参数**

![填写 SSMS 模板参数](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/function-template-params.png)

**执行带 GO 2 的脚本，返回 4 个结果**

![执行带 GO 2 的脚本，返回 4 个结果](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/function-go-results.png)

**SQL Server 执行模式设置**

![SQL Server 执行模式设置](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/function-exec-setting.png)

## 验证 / Validation

- 合并上游 `main`（`7d86175a8`）后重跑：类型检查、lint、连接类型检查通过；前端全量 19106 项通过，3 项失败（Redis 删除分组 2 项、更新下载地址 1 项，改动前就有）。
- Rust 单元测试（合并后重跑）：SQL Server 驱动 191 项、`dbx-sql-core` 852 项全部通过；`dbx-core` 4654 项通过，4 项失败。其中 3 项（ClickHouse 代理、ZooKeeper 取消、密钥迁移）改动前就有；1 项是 Consul 测试受测试机的 HTTP 代理影响，去掉代理后通过。
- 合并后又在本机 SQL Server 2022 上实测了函数分类、模板参数、`GO 2` 多批次执行和保存。
- 合并五个分支后的整体测试结果见 [总说明](https://github.com/amwwgjj/dbx/blob/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/README.md#整体测试)。

- [ ] `make check` 通过：在 Windows 上运行过（`2c16ee0ba`），没有全部通过。格式、lint、类型检查通过；前端 19104 项通过，5 项失败，其中 3 项在上游基准 `7d86175a8` 上同样失败；另外 2 项是全量运行时超时，单独重跑通过。连接类型检查因脚本的 Windows 问题没能启动，直接运行该脚本通过。详见[提交前检查](https://github.com/amwwgjj/dbx/blob/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/README.md#提交前检查)。
- [x] `make cargo-check-fast` 通过（`2c16ee0ba`）
- [x] 相关测试通过

## 关联 Issue / Related Issue

没有找到对应的计划或需求 issue。

需要留意还没合入的 [#16053](https://github.com/t8y2/dbx/pull/16053)（对应 [#15977](https://github.com/t8y2/dbx/issues/15977)，已有人认领）：它也改 SQL Server 批次识别和结果来源，和本分支的执行部分有重叠。提 PR 前要先看它有没有合入。

## 已知限制和合并说明

- 不依赖其他分支，可以单独合入。
- 已合并上游 `main`（`7d86175a8`），没有冲突。原来在 `App.vue` 的一处冲突已解决。
- 上面的“查看改动”是和上游 `main` 比较，只显示这个功能的改动。

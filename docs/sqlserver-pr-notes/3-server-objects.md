# feat(sqlserver): 服务器对象：链接服务器和服务器触发器

分支：[`claude/sqlserver-server-objects-7d9852`](https://github.com/amwwgjj/dbx/tree/claude/sqlserver-server-objects-7d9852) · [查看改动](https://github.com/amwwgjj/dbx/compare/feat/sqlserver-create-dialog-base...claude/sqlserver-server-objects-7d9852)

> 这个分支负责查看和新建。修改、测试连接和删除在后续分支 [`feat/sqlserver-server-objects-edit`](7-server-objects-edit.md)。

## 变更说明 / Change Description

增加“服务器对象”目录，下面是链接服务器和服务器触发器，层级参考 SSMS。

**链接服务器**
- 右键新建，分常规、安全性、服务器选项三页，可以直接创建或打开脚本。
- 右键属性，只读显示全部设置，并能生成脚本。
- 创建中途失败时，删除这次刚加上的服务器；原来就存在的同名服务器不会被删除。
- 密码读不出来，界面写“无法读取”；访问接口字符串里的密码会遮住。
- 权限不够时说明哪些内容看不到，并禁用脚本，避免得到不完整的脚本。

**服务器触发器（只读）**
- 显示启用状态、事件、创建和修改时间、定义。
- 定义被加密或没有权限时，给出明确说明。

**兼容**
- 链接服务器的节点 ID 不变，已有的置顶、展开状态和搜索索引继续有效。
- Azure SQL Database 隐藏这个目录；旧版驱动和简洁模式保持原来的布局。

**修复**
- 连接空闲断开后，读取服务器对象会自动重连，不再提示 “SQL Server connection is not open”。

## 变更类型 / Change Type

- [x] 新功能 / New feature
- [x] Bug 修复 / Bug fix
- [ ] 性能优化 / Performance improvement
- [ ] 代码重构 / Code refactoring
- [ ] 文档更新 / Documentation
- [ ] CI / 构建 / CI or build

## 涉及前端 / Frontend Changes

- [x] 本 PR 涉及前端改动，已附截图

**链接服务器属性：常规**

![链接服务器属性：常规](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/linked-server-general.png)

**链接服务器属性：安全性**

![链接服务器属性：安全性](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/linked-server-security.png)

**链接服务器属性：服务器选项**

![链接服务器属性：服务器选项](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/linked-server-options.png)

**深色主题**

![深色主题](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/linked-server-security-dark.png)

**新建链接服务器**

![新建链接服务器](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/linked-server-new.png)

## 验证 / Validation

- 本分支：类型检查通过；相关前端测试 302 项全部通过。
- 在本机 SQL Server 2022 上实测四种默认登录方式。用生成的脚本重建后逐项对比，只有遮住的密码不同。
- 重连：有回归测试 `linked_server_properties_reopen_a_closed_connection`，也在应用里关闭连接后重新读取过。
- 服务器触发器窗口最后一次样式调整后只跑了自动测试，没有再截图。
- 合并五个分支后的整体测试结果见 [总说明](https://github.com/amwwgjj/dbx/blob/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/README.md#整体测试)。

- [ ] `make check` 通过：在 Windows 上运行过（`dead530d0`），没有全部通过。格式、lint、类型检查通过；前端 19018 项通过，3 项失败，其中 3 项在上游基准 `6a43a6930` 上同样失败。连接类型检查因脚本的 Windows 问题没能启动，直接运行该脚本通过。详见[提交前检查](https://github.com/amwwgjj/dbx/blob/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/README.md#提交前检查)。
- [x] `make cargo-check-fast` 通过（`dead530d0`）
- [x] 相关测试通过

## 关联 Issue / Related Issue

没有找到对应的计划或需求 issue。相关的已有工作：
- [#16750](https://github.com/t8y2/dbx/pull/16750)（已合并）：把预加载链接服务器改为可选。
- [#16164](https://github.com/t8y2/dbx/issues/16164)（已关闭）：跳过链接服务器枚举。

## 已知限制和合并说明

- 依赖 [`feat/sqlserver-create-dialog-base`](1-create-dialog-base.md)，要在它之后合入。
- 修改和删除在[编辑分支](7-server-objects-edit.md)；不能新建触发器。
- 与上游 `main`（`f72df0ab4`）没有冲突；与安全性、代理作业分支在公共文件上有冲突，要依次合入。

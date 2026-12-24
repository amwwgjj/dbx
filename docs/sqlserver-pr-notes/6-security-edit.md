# feat(sqlserver): 修改和删除登录名、用户、角色、架构

分支：[`feat/sqlserver-security-edit`](https://github.com/amwwgjj/dbx/tree/feat/sqlserver-security-edit) · [查看改动](https://github.com/amwwgjj/dbx/compare/claude/sqlserver-security-52e3bd...feat/sqlserver-security-edit)

## 变更说明 / Change Description

“安全性”的属性窗口从只读改为可以修改，并增加右键删除。

**修改**
- 登录名：新密码和密码策略、默认数据库、默认语言、服务器角色、在各数据库的用户映射和角色、允许或拒绝连接、启用或禁用。
- 用户和角色：默认架构、拥有的架构、角色成员、角色所有者。
- 权限：对数据库、架构、对象和列执行授予、授予并允许转授、拒绝、撤销；可以添加新的安全对象。

**怎样保存**
- 只执行有变化的语句，保存前可以先打开脚本。
- 拒绝或撤销权限、取消用户映射、转移所有权，都会先列出语句并要求确认。
- 所有语句放在一个事务里，失败时全部回滚，已填的内容保留。
- SQL Server 2012 以前的版本不能在事务里改角色成员，会逐条执行；失败时列出已经生效的语句。
- 修改整个对象的权限时，保留原来的列级权限。

**删除**
- 支持登录名、服务器角色、凭据、用户、数据库角色、应用程序角色和架构。
- 执行前先检查障碍，例如拥有的架构、角色成员、正在使用的会话，并列出名称。

**保护**
- 当前登录没有权限修改的项目显示为只读。
- 不能禁用当前连接正在使用的登录名，也不能拒绝它连接。
- `sa` 可以启用、禁用和改密码，其他内容只读，也不能删除。
- 其他内置对象保持只读。
- 密码在脚本、确认文字和错误信息里都会遮住。

## 变更类型 / Change Type

- [x] 新功能 / New feature
- [ ] Bug 修复 / Bug fix
- [ ] 性能优化 / Performance improvement
- [ ] 代码重构 / Code refactoring
- [ ] 文档更新 / Documentation
- [ ] CI / 构建 / CI or build

## 涉及前端 / Frontend Changes

- [x] 本 PR 涉及前端改动，已附截图

**登录名属性：可以修改**

![登录名属性：可以修改](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/security-edit-login.png)

**`sa` 的属性：可以改密码（当前连接就是 `sa`，所以不能禁用）**

![sa 的属性](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/security-edit-sa.png)

**登录名属性：用户映射和角色**

![登录名属性：用户映射和角色](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/security-edit-login-mappings.png)

**用户属性：修改权限**

![用户属性：修改权限](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/security-edit-permissions.png)

**撤销权限前确认**

![撤销权限前确认](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/security-edit-confirm.png)

**删除前说明障碍**

![删除前说明障碍](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/security-delete-blocked.png)

## 验证 / Validation

- 本分支：类型检查通过；SQL Server 相关的前端测试 263 项、SQL Server 驱动单元测试 205 项全部通过。
- 在本机 SQL Server 2022 上实测：
  - 登录名的密码、策略、默认数据库、服务器角色、启用和禁用。
  - 用户映射、默认架构、拥有的架构、角色成员和所有者。
  - 授予和撤销权限，以及列级权限保留。
  - 保存失败时回滚并保留输入。
  - 删除，以及有障碍时不能删除。
- 没有实测：对 `sa` 真正执行启用、禁用和改密码（测试连接用的就是 `sa`，只有自动测试覆盖）；一次映射多个数据库；SQL Server 2012 以前的版本。
- 合并后的整体测试结果见 [总说明](https://github.com/amwwgjj/dbx/blob/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/README.md#整体测试)。

- [ ] `make check` 通过：在 Windows 上运行过（`77093f508`），没有全部通过。格式、lint、类型检查通过；前端 18996 项通过，5 项失败，其中 3 项在上游基准 `6a43a6930` 上同样失败；另外 2 项是全量运行时超时，单独重跑通过。连接类型检查因脚本的 Windows 问题没能启动，直接运行该脚本通过。详见[提交前检查](https://github.com/amwwgjj/dbx/blob/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/README.md#提交前检查)。
- [x] `make cargo-check-fast` 通过（`77093f508`）
- [x] 相关测试通过

## 关联 Issue / Related Issue

Related [#17580](https://github.com/t8y2/dbx/issues/17580)（P1，“SQL Server 缺少用户管理菜单，希望支持登录名/用户/角色与权限管理”）

| [#17580](https://github.com/t8y2/dbx/issues/17580) 的要求 | 查看分支加本分支 |
| --- | --- |
| 列出、创建登录名 | ✅ 查看分支 |
| 删除、启用/禁用登录名，重置密码，修改默认数据库 | ✅ 本分支，`sa` 可以启用/禁用和改密码 |
| 列出用户和角色，创建映射到登录名的用户 | ✅ 查看分支 |
| 加入/移出角色、删除用户 | ✅ 本分支 |
| 数据库、架构和对象级的 `GRANT` / `REVOKE` | ✅ 本分支 |
| 查看服务器级权限 | ❌ 未做 |
| “显示用户管理”开关（`show_user_admin`） | ❌ 未接入 |
| 只读连接保护 | ✅ 沿用现有确认 |

还有两项没做，所以用 `Related`，不用 `Close`。

Close https://github.com/t8y2/dbx/issues/10645 （启用 `sa` 账号）

在 `sa` 的属性里填新密码，在“状态”页选“已启用”，一次保存。需要用另一个有权限的登录连接，例如 Windows 管理员。

## 已知限制和合并说明

- 依赖 [`claude/sqlserver-security-52e3bd`](2-security.md)，要在它之后合入。
- 凭据只能新建和删除，不能修改。
- 与 2026-12-23 的上游 `main`（`f72df0ab4`）没有冲突；与另外两个编辑分支在公共文件上有冲突，要依次合入。
- 改动里包含公共部分的界面修正 `898807eb8`。它也在 `feat/sqlserver-create-dialog-base` 上，那个分支先合入后就不再重复。

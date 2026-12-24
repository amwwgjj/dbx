# feat(sqlserver): 安全性：登录名、用户、角色、凭据和架构

分支：[`claude/sqlserver-security-52e3bd`](https://github.com/amwwgjj/dbx/tree/claude/sqlserver-security-52e3bd) · [查看改动](https://github.com/amwwgjj/dbx/compare/feat/sqlserver-create-dialog-base...claude/sqlserver-security-52e3bd)

> 这个分支负责查看和新建。修改和删除在后续分支 [`feat/sqlserver-security-edit`](6-security-edit.md)。

## 变更说明 / Change Description

在对象树里增加“安全性”目录，层级参考 SSMS。

**浏览**
- 连接下：登录名、服务器角色、凭据。
- 每个数据库下：用户、数据库角色、应用程序角色、架构。

**属性（双击或右键，只读）**
- 登录名：常规、服务器角色、在各数据库的用户映射、状态。
- 用户和角色：拥有的架构、成员关系，以及被授予的权限，包括列级权限和“授予并允许转授”。
- 可以生成脚本。

**新建（右键）**
- 登录名、服务器角色、凭据、用户、数据库角色、应用程序角色、架构。
- 可以直接创建，也可以先打开脚本再执行。

**安全处理**
- 不查询密码哈希和密钥，脚本里只放占位符。
- 登录权限不够，或版本不支持时，显示说明而不是报错。
- 权限在服务器端搜索，最多显示 500 个对象。
- 主体名称不写入本地持久化的树缓存。

## 变更类型 / Change Type

- [x] 新功能 / New feature
- [ ] Bug 修复 / Bug fix
- [ ] 性能优化 / Performance improvement
- [ ] 代码重构 / Code refactoring
- [ ] 文档更新 / Documentation
- [ ] CI / 构建 / CI or build

## 涉及前端 / Frontend Changes

- [x] 本 PR 涉及前端改动，已附截图

**登录名属性**

![登录名属性](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/security-login-general.png)

**用户属性：安全对象和权限**

![用户属性：安全对象和权限](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/security-user-securables.png)

**数据库角色成员**

![数据库角色成员](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/security-role-members.png)

**新建登录名**

![新建登录名](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/security-new-login.png)

**新建用户**

![新建用户](https://raw.githubusercontent.com/amwwgjj/dbx/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/images/security-new-user.png)

## 验证 / Validation

- 本分支：类型检查通过；SQL Server 和对象树相关的前端测试 257 项全部通过。
- 在本机 SQL Server 2022 上实测：属性各页数据、列级权限、用户映射、状态、低权限登录、深色主题。
- 附带默认跳过的真库测试 `live_sqlserver_security.rs`，需要设置 `DBX_LIVE_SQLSERVER_*` 环境变量才会运行。
- 合并五个分支后的整体测试结果见 [总说明](https://github.com/amwwgjj/dbx/blob/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/README.md#整体测试)。

- [ ] `make check` 通过：在 Windows 上运行过（`4a24a780b`），没有全部通过。格式、lint、类型检查通过；前端 18964 项通过，5 项失败，其中 3 项在上游基准 `6a43a6930` 上同样失败；另外 2 项是全量运行时超时，单独重跑通过。连接类型检查因脚本的 Windows 问题没能启动，直接运行该脚本通过。详见[提交前检查](https://github.com/amwwgjj/dbx/blob/docs/sqlserver-pr-notes/docs/sqlserver-pr-notes/README.md#提交前检查)。
- [x] `make cargo-check-fast` 通过（`4a24a780b`）
- [x] 相关测试通过

## 关联 Issue / Related Issue

Related [#17580](https://github.com/t8y2/dbx/issues/17580)（P1，“SQL Server 缺少用户管理菜单，希望支持登录名/用户/角色与权限管理”）

| [#17580](https://github.com/t8y2/dbx/issues/17580) 的要求 | 本分支 |
| --- | --- |
| 列出登录名、类型、是否禁用 | ✅ |
| 创建登录名 | ✅ |
| 删除、启用/禁用登录名，重置密码，修改默认数据库 | ➡️ [编辑分支](6-security-edit.md) |
| 列出数据库用户和角色 | ✅ |
| 创建映射到登录名的用户 | ✅ 创建时可以同时选择角色 |
| 对已有用户加入/移出角色、删除用户 | ➡️ [编辑分支](6-security-edit.md) |
| 查看权限 | 部分：数据库、架构和对象级（含列级）；服务器级未做 |
| `GRANT` / `REVOKE` | ➡️ [编辑分支](6-security-edit.md) |
| “显示用户管理”开关（`show_user_admin`） | ❌ 未接入 |
| 只读连接保护 | ✅ 沿用现有确认 |

只完成了一部分，所以用 `Related`，不用 `Close`。[#10645](https://github.com/t8y2/dbx/issues/10645)（启用 `sa` 账号）也还没有做。

## 已知限制和合并说明

- 依赖 [`feat/sqlserver-create-dialog-base`](1-create-dialog-base.md)，要在它之后合入。
- 与上游 `main`（`f72df0ab4`）没有冲突；与服务器对象、代理作业分支都改了命令注册和多语言等公共文件，先合入一个后，其他分支要重新合并 `main`。

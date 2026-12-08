# 熊猫电商 ORCA

面向多店运营团队的独立开源版本。工作台承接商品、订单、库存、售后、任务与审批。真实平台数据和写入由获得授权的连接器与审批流程处理。

[改造方案](docs/ORCA.md) · [源码基线](https://github.com/geniusdapeng-collab/panda-cineforge/tree/ebc8516e935b7d3a34517145f35331b67bc04145) · [Apache-2.0](LICENSE)

## 首次开通

1. 使用 `package.json` 指定的 Node.js 和 pnpm，执行 `pnpm install --frozen-lockfile`。配置独立 PostgreSQL + pgvector，将 `.env.example` 复制为 `.env` 并填写数据库连接。本机 Docker 方式可执行 `docker compose up -d postgres`。
2. 运行 `pnpm db:migrate`。向当前终端注入 `WORKLOOM_ORCA_OWNER_PASSWORD`，执行 `pnpm orca:owner <工作区识别码> <管理员邮箱> <工作区名称>`。完成后清除初始密码变量。
3. 运行 `pnpm preview:all`。PC、移动工作台、买家前台分别使用 4430、4431、4432，服务端使用 9490。PC 和移动端支持工作区识别码及邮箱密码登录。

启用买家前台时，配置 `SERVICE_C_WORKSPACE_ID`、`SERVICE_C_WORKSPACE_KEY` 和强随机的 `SERVICE_C_H5_ENTRY_SECRET`。由可信接入方签发短效 H5 令牌。订单、商品和会员查询在缺少实际平台数据源时显示未接入。首启只迁移结构，开通工作区只创建真实账号。

## Orca 验证

在 Orca 打开仓库。新工作树只安装锁定依赖。为每个同时运行的工作树分配自己的数据库、端口和运行配置。

运行 `pnpm typecheck` 和 `pnpm -r --if-present build` 核对源码。运行 `pnpm test` 前，将三个数据库角色指向同一个回环地址的 `panda_orca_test_*` 数据库，设置 `WORKLOOM_TEST_FIXTURES=1`，执行 `pnpm db:migrate` 和 `pnpm db:seed`，并让 `SERVICE_C_WORKSPACE_ID` 指向其中的夹具工作区。正式部署按实际平台和权限配置订单、库存与售后连接器。

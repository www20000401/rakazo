# Linux 服务端开发指南

在 `codex/server` 工作树操作。先读[宪法](../../CONSTITUTION.md)、[接口](interfaces.md)、[术语表](glossary.md)和[兼容清单](../fork-mobile-compatibility.md)。本端新增需求在 `server/<主题>.md` 写需求、设计、接口影响与验收，先提交文档。

## 需求

同时服务官方 iOS、官方及定制 Android、桌面端。保留原有认证、实时更新和历史数据读取。服务内部优化不要求客户端更改。

## 设计与定位

- HTTP 入口从 `apps/api/src/index.ts` 到 `app.ts`。RPC 路由看 `apps/api/src/http/rpc-route.ts`，认证看 `packages/auth`，错误看 `apps/api/src/rpc-errors.ts`。从 `packages/contracts/src/rpc/app-contract.ts` 追踪领域定义，再找处理函数。
- 后台任务从 `apps/worker/src/index.ts` 查起。公共逻辑、模型适配、记忆分别在 `packages/core`、`packages/adapters`、`packages/memory`。按共享文件规则协调。
- Web 资源和转发查 `apps/web/server/standalone-server.ts`、`api-proxy.ts`。转发行为变化同样要审查协议。数据库迁移看 `packages/db/prisma/migrations`，先扩展、再迁移，保留旧版本读写与回滚条件。

## 验收

对涉及的包运行 `pnpm --filter @rakazo/api check`、`pnpm --filter @rakazo/worker check` 或 `pnpm --filter @rakazo/web check`，并执行对应包的相关测试。使用隔离测试数据。验证旧请求回放、响应解码、权限拒绝、断线恢复、配置关闭与迁移回退。涉及线上操作须另有部署授权。

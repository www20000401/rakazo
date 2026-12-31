# Android 开发指南

在 `codex/android` 工作树操作。先读[宪法](../../CONSTITUTION.md)、[接口](interfaces.md)、[术语表](glossary.md)和[兼容清单](../fork-mobile-compatibility.md)。本端新增需求在 `android/<主题>.md` 写需求、设计、接口影响与验收，先提交文档。

## 需求

允许自签 APK，保持自定义服务器、登录、消息收发和断线恢复。不得依赖修改或发行 iOS。官方 Android 仍能连接服务。

## 设计与定位

- 从 `apps/mobile/app` 的路由进入 `apps/mobile/components` 的组件。优先用 Android 专属文件和平台判断，确保共享文件在其他平台保持原行为。不得修改 iOS 专属实现。
- 在 `apps/mobile/lib/api` 中按职责查找。探测看 `endpoint.ts`，请求头看 `server-headers.ts`，登录看 `session.ts`，请求与订阅看 `api.ts` 和 `api-live.ts`。契约从 `packages/contracts/src/rpc/app-contract.ts` 查起。
- 构建查 `apps/mobile/app.config.ts` 和 `apps/mobile/eas.json` 的 `android-apk` 配置。自签前确认独立包名、签名保管、更新来源及回调地址。不得覆盖官方安装或把签名材料写入仓库。构建配置存在不等于已成功签名安装。

## 验收

运行 `pnpm --filter @rakazo/mobile check` 和相关测试（`pnpm --filter @rakazo/mobile test`）。检查探测、切换服务器不串用凭据、前后台恢复、新旧服务降级及与官方端互读。打包任务另验安装与同签名升级。

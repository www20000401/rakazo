# PC 开发指南

在 `codex/pc` 工作树操作。先读[宪法](../../CONSTITUTION.md)、[接口](interfaces.md)、[术语表](glossary.md)和[兼容清单](../fork-mobile-compatibility.md)。本端新增需求在 `pc/<主题>.md` 写需求、设计、接口影响与验收，先提交文档。

## 需求

桌面端独立开发、测试和打包。服务器连接、认证和聊天兼容既有配置。仅桌面可用的功能不要求浏览器或手机同步升级。

## 设计与定位

- 启动与窗口从 `apps/desktop/src/main/main.ts` 和 `launch.ts` 查起。服务器探测、配置、请求头分别看该目录下 `setup/probe-server.ts`、`setup/setup-config.ts`、`setup/server-request-headers.ts`。
- 桌面权限与主进程操作看 `apps/desktop/src/main/ipc` 和 `apps/desktop/src/preload`。调整 IPC 先记录消息、权限和错误处理，避免向网页暴露通用系统权限。
- 业务界面从 `apps/web/src/pages` 和 `apps/web/src/lib/query/rpc.ts` 查起。先判断界面是内置还是来自服务器。远程页面的变更需协调 Web 发布。桌面专属行为按能力开启，浏览器保持原样。转发服务由服务端负责。

## 验收

运行 `pnpm --filter @rakazo/desktop check`、`pnpm --filter @rakazo/desktop test`。改 Web 时加跑 `pnpm --filter @rakazo/web check` 及相关测试。验证首次设置、重启恢复、切换服务器、登录和会话更新。需要打包时检查 `pack:dir` 脚本，测试产物与日常安装分离。

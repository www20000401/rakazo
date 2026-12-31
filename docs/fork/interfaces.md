# 公共接口与代码边界

遵循[项目宪法](../../CONSTITUTION.md)。本页是 release 的跨端约定。现有上游接口以本页规则及下表引用的同一版本定义为基线。未逐项列出的旧行为也要保留。没有已批准的定制接口。不得从某端的临时代码推导新约定。

## 现有接口

| 边界 | 保留行为 | 定位路径 |
| --- | --- | --- |
| 服务器探测 | `POST /rpc/health`，`Origin: rakazo://`，JSON 请求体 `{"json":{}}`，成功响应须满足 `json.ok === true` 且没有 error。移动端限 8 秒、64 KiB，携带自定义头时拒绝重定向 | `apps/mobile/lib/api/endpoint.ts`、`apps/desktop/src/main/setup/probe-server.ts` |
| 认证和会话 | 保持 `GET`、`POST /api/auth/*` 既有路由、登录、会话恢复、退出和错误语义。保留无构建号路径。自定义头只随指定服务器请求发送，切换服务器必须隔离 | `apps/api/src/app.ts`、`packages/auth`、移动端 `session.ts` 与 `server-headers.ts`、桌面端 `server-request-headers.ts` |
| 业务 RPC | `/rpc/*` 的过程名、方法、编码、权限、默认值、可空性、错误码均保持。发送消息从 `threads/send` 跟踪 | `packages/contracts/src/rpc/app-contract.ts` 及其导入的各领域定义、`apps/api/src/http/rpc-route.ts`、`apps/api/src/threads/thread-send.ts` |
| 实时更新 | `notifications/subscribe` 保留首次连接、事件顺序、游标恢复、断线补读和去重语义。不得用轮询代替。新事件必须明确协商 | `apps/mobile/lib/api/api-live.ts`、`packages/contracts/src`、`apps/api/src` |
| Web 转发与附件 | 保留地址、方法、认证、响应状态、流式传输、上传下载及取消行为。不得向其他来源转发私密头 | `apps/web/server/api-proxy.ts`、`apps/web/server/standalone-server.ts`、`apps/api/src/app.ts` |

## 新接口如何生效

1. 提出方先写本端需求与设计。任何跨端可观察的变化，包括默认值、权限、错误、共享数据格式、跨进程消息、共享包导出及配置语义，先在本页补齐约定。篇幅长时拆到 `interfaces/<主题>.md` 并从本页链接。
2. 每项写明调用方与提供方、触发条件、路径与方法、认证和请求头、输入输出类型与例子、缺省和空值、错误及重试、事件顺序及恢复、能力判断、旧端行为、验收与回退。不适用项略去。例子只用虚构数据。
3. 集成负责人核对受影响各端和官方 iOS，先将文档单独合入 release。三端合入该提交并核对内容后才可实现。未解决的分歧保持在讨论材料中。只改一端样式或内部算法无需改本页。
4. 先让服务端兼容旧请求，再让定制客户端按能力启用。未声明能力走旧路径。新增输入可选且省略时语义不变。未知响应字段必须验证旧端容忍，新增枚举、内容类型和事件须明确选择启用。不能兼容就保留旧接口并新增独立入口。
5. 验证旧端对新服务、新端对旧服务、新端对新服务和关闭配置后的行为。包含定制端写入、官方端读取及再次编辑。测试结果按[兼容清单](../fork-mobile-compatibility.md)记录。

## 写入范围

| 负责人 | 默认可改范围 |
| --- | --- |
| Android | `apps/mobile` 内的 Android 专属实现、[Android 指南](android.md)和 `docs/fork/android/` |
| PC | `apps/desktop`、[PC 指南](pc.md)和 `docs/fork/pc/`。涉及 Web 的界面见下文 |
| Linux 服务端 | `apps/api`、`apps/worker`、`apps/web/server`、[服务端指南](server.md)和 `docs/fork/server/` |
| 集成负责人 | 宪法、公共文档、分支集成、共享文件分工与冲突裁决 |

`apps/mobile` 的通用文件同时影响 iOS。`apps/web/src` 同时用于浏览器与桌面端。`packages/*`、根配置、依赖锁文件、生成物和构建脚本按共享文件管理。先查引用方，在本端设计里写明文件、唯一写入方和验证范围，跨端时按上方流程办理。默认由服务端维护契约实现、数据库和服务包，PC 维护 Web 界面，涉及多方时由集成负责人确认。其余端只读，等待合入 release 后再同步。不得各自复制协议类型。

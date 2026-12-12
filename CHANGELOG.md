# 更新日志 / Changelog

本项目遵循 [语义化版本 2.0.0](https://semver.org/lang/zh-CN/) 与 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/) 约定。每个版本条目包含中英文概述与按类别整理的变化一览；「新增」对应新能力，「优化」对应行为或体验改进，「修复」对应缺陷修正，「配置」对应配置项变化，「安全」对应权限、鉴权与数据保护相关改动，「文档」对应文档变更。

版本基线说明：`v1.0.0` 标签（2026-11-01）标记首个正式发布版本。其后所有已合并的工作统一列在 **Unreleased（未发布）** 下；当前构建脚本与插件描述符中的版本号亦为 `1.0.0`，因此未发布内容与已发布版本共用同一版本号，直到下一次正式发版切分。

## Unreleased（未发布）

ReportDesk 在 1.0.0 正式发布之后，围绕「可扩展、可运维、跨核心」三条主线进行了系统性增强。本周期新增了官方 Java 集成 API（查询、写入、12 个生命周期事件与 6 类 SPI）、内置浏览器管理控制台（REST API、SSE、多语言与可视化配置中心）、多服务端核心支持（Spigot / Paper / Purpur / Leaves / Folia）以及 Geyser/Floodgate 基岩版原生表单；同时引入了多管理员协作、智能优先级、批量操作、统计趋势、SLA 报告与结案后处理等管理能力。本周期还修复了 Paper 1.21 兼容性、Folia 区域线程调度、Web 控制台鉴权与限流、跨版本颜色渲染等一系列问题，并对 GUI 视觉、缓存路径与本地化体验进行了持续优化。

Since the 1.0.0 release, ReportDesk has been systematically extended along three axes: extensibility, operability and cross-core compatibility. This cycle introduces an official Java integration API (queries, actions, 12 lifecycle events and 6 SPIs), a built-in browser admin console with a REST API, SSE, multi-language support and a visual config center, multi-server-core support (Spigot / Paper / Purpur / Leaves / Folia), and native Bedrock forms via Geyser/Floodgate. It also adds multi-admin collaboration, smart priority, bulk operations, statistics trends, SLA reporting and post-closure action panels. The cycle further fixes Paper 1.21 compatibility, Folia region-thread routing, web console authorization and rate limiting, and cross-version colour rendering, while continuously improving GUI visuals, caching paths and localisation.

### 未发布更新一览（截至 2026-12-12）

**新增**

- 官方 Java 集成 API：稳定接口 `com.reportdesk.api`，通过 Bukkit `ServicesManager` 获取；提供 `queries()` 只读快照查询、`actions()` 异步写入操作（`CompletableFuture<ActionResult>`）、`extensions()` 扩展点注册表与 `API_VERSION = 1.0` 契约版本。
- 12 个生命周期事件：`ReportPreSubmitEvent`、`ReportSubmittedEvent`、`ReportClaimedEvent`、`ReportClosedEvent`、`ReportReopenedEvent`、`ReportDeletedEvent`、`ReportNoteAddedEvent`、`ReportReplyAddedEvent`、`ReportEvidenceCapturedEvent`、`ReportStatusChangedEvent`、`ReportBulkClosedEvent`、`ReportPreCloseEvent`；其中提交前与结案前事件可取消，监听器异常被隔离。
- 6 类扩展点 SPI：`SubmitInterceptor`、`CategoryProvider`、`EvidenceProvider`、`VerdictAdvisor`、`NotificationChannel`、`PunishmentChannel`；按 `id()` 去重，异常 provider 被记录并跳过，不影响插件主体。
- 内置浏览器管理控制台：单页应用与插件同 Jar 分发，提供总览、举报队列、玩家目录、关注列表、数据分析、审计、配置、维护与账号页面；支持浅色/深色主题、实时 SSE 推送与 12 种界面语言。
- Web 控制台 HTTP API：Bearer token 鉴权，覆盖登录/登出、快照与举报查询、认领/释放/重开/删除/结案/指派/转派/备注/回复、批量结案、玩家与关注列表、审计、配置、维护、导出、健康检查与语言资源等端点。
- Web 控制台可选 Cloudflare Turnstile 登录保护，配套 site-key / secret-key 配置。
- 可选 bStats 匿名遥测，客户端已重定位；`metrics.id` 为 0 时不上报。
- 开服自动更新检查与 `/reports update` 手动触发：仅对 GitHub Releases 接口做只读 GET 版本比较，不下载、不安装、不阻塞主线程。
- 多服务端核心支持：单个 Jar 可运行于 Spigot、Paper、Purpur、Leaves 与 Folia；`paper-plugin.yml` 标记 `folia-supported: true`，Spigot 侧通过 `plugin.yml` 与运行时 CommandMap 回退注册命令。
- Geyser/Floodgate 基岩版原生表单：举报状态与历史查询、管理员详情与操作表单、结案裁决下拉框与备注输入、操作后返回队列/详情；Java 玩家行为不受影响。
- 多管理员协作：`/reports assign <id> <管理员>` 与 `transfer`，Web 控制台同步提供指派/转派。
- 智能优先级：五维加权评分、按智能分排序的队列视图与 `smart review` 准确率复盘（需开启增强层）。
- 管理能力扩展：批量结案/导出（单次上限由 `reports.bulk-max` 控制）、统计趋势（每日新建/结案与分类占比）、举报人与被举报人排行榜。
- Webhook 能力扩展：按事件拆分推送地址，新增 `sla_breach` 事件类型与失败告警；SLA 报告与周期周报（默认关闭）。
- 结案后处理面板：人工确认的处罚/奖励模板，与自动联动处罚相互独立。
- 举报关注列表：`/reports watch`、`unwatch`、`watching`，被关注玩家的新举报会提醒关注者。
- 结案后通知被举报人（默认关闭）：离线队列暂存，不向被举报人泄露举报人身份。
- 通知与处罚通道 SPI：显式注册、异常隔离，支持第三方插件接入自定义通道。
- 完整的 API 文档体系：`docs/` 下 12 篇技术手册，覆盖总览、入门、架构、领域模型、命令权限、配置、存储、Web 控制台、API 事件扩展、国际化、增强层与开发指南。

**优化**

- 游戏内 GUI 视觉重构：双色卡片边框、高亮角切斜面、统一卡片内布局、可配置边框/面板材质、队列工具栏与详情行、基于上下文的动作状态。
- Web 控制台配置中心重设计：本地化标签、响应式卡片；`web-api` 配置项暴露给在线编辑器与热重载监听器，修改后重建 HTTP 服务且不使已登录会话失效。
- GUI 与命令按每位玩家的客户端语言渲染；语言检测在语言延迟加载或切换后具备自愈能力。
- 临时管理员凭据提醒强化：控制台 ACTION REQUIRED 横幅、管理员进服聊天提醒与异步写入的凭据文件三渠道并行；临时密码提示更醒目。
- 颜色渲染跨版本稳定：`stripColors` 同时移除旧式 `§x` 与现代 `§#` 十六进制标记；MiniMessage 渐变标签在旧式字符串边界降级为纯色；内置前缀改用跨版本稳定的 16 色，Java 客户端中不受支持的 `light_blue` 前缀标签替换为 `aqua`。
- 配置分类顺序在重启后保持稳定；`ConfigKeys` 采用 O(1) 索引，统计结果缓存，静态 MiniMessage 渲染与打开举报计数均改为缓存路径。
- 版本基线对齐：构建脚本与插件描述符统一为 `1.0.0`，保持与已发布标签一致。

**修复**

- Paper 1.21 兼容性：统一使用 `InventoryEvent#getInventory`，避免 `InventoryView` 由抽象类变为接口后产生的调用不兼容。
- Folia 区域线程路由：GUI 传送、通知发送、聊天输入超时清理、标签补全、证据采集竞争与任务调度均改走区域线程适配器。
- Web 控制台鉴权与稳定性：隔离权限受限读取使受限账号可加载控制台、修复审计/导出授权与 CSV 公式注入、修复陈旧快照、限流泄漏、绑定页面路径与缺失页面占位缓存，支持 Jar 热替换后自愈。
- 修复 Web 清理操作阻塞主线程、无界冷却 Map、控制台冷却缺失、基岩版空指针与玩家回复冷却问题。
- 修复审计清理计数未累加按时间与按大小删除量、审计导出双重冷却与 SLA 报表维度标签错误。
- 修复 1.21 举报流程中发光附魔解析失败、配置分类顺序重启后漂移、下一待办为空队列时面板被关闭、玩家目录返回按钮未回到主界面。
- 修复拖拽时面板被外部插件重新打开、结案后处理面板重复执行、命令级审计缺失。
- 修复分类禁用占位符传入 ID 而非显示值、证据监听器开关判断顺序、失效常量残留。

**配置**

- 新增 Web 控制台端口、SSE、会话、账号、Turnstile、限流等 `web-api` 配置项；新增 `metrics`、`update-check`、`bulk-max`、`smart-priority`、`sla`、`post-process`、`bedrock-forms` 等分区。
- 所有业务阈值集中在 `config.yml`，缺失或非法值回退到默认值并告警；结构类配置在重启后生效。

**安全**

- Web 控制台审计与导出端点增加权限校验，受限账号只能访问被授权的数据。
- CSV 导出对公式注入字符进行转义，防止表格软件执行注入内容。
- 修复限流泄漏与重复冷却问题，补充控制台操作冷却。
- 可选 Cloudflare Turnstile 登录保护与按权限隔离的只读访问。
- 许可证明确为 **GPL-3.0-only**，源码 SPDX 头与 README 同步。

**文档**

- 从当前源码全面重写 README，统一安装、命令、权限、配置、Web 控制台、开发者 API 与常见问题说明。
- 新增 `docs/` 技术文档手册，并完善 `.gitignore` 对本地助手数据与构建输出文件的忽略规则。

## Release 1.0.0

ReportDesk 1.0.0 是首个正式发布版本，提供玩家举报、管理员受理、证据留存与现代化管理流程的一体化实现。该版本建立了举报 GUI 与命令双通道、可配置分类、状态流转、异步持久化与审计、统计与 CSV 导出、Discord Webhook 推送、默认关闭的证据采集增强层，以及基于配置驱动的限流与输入校验体系。插件以 GPL-3.0-only 许可证发布，依赖经重定位后与服务端及第三方插件隔离，单个 Jar 即可部署。

ReportDesk 1.0.0 is the first official release, delivering an all-in-one implementation of player reporting, staff handling, evidence retention and a modern management workflow. It establishes the report GUI and command channels, configurable categories, status transitions, asynchronous persistence and auditing, statistics with CSV export, Discord webhook delivery, a default-off evidence layer, and configuration-driven rate limiting and input validation. The plugin is released under the GPL-3.0-only licence, with relocated dependencies isolated from server and third-party classes, and ships as a single deployable jar.

### 1.0.0 更新一览（2026-11-01）

**新增**

- 玩家举报 GUI 与命令双通道：`/report <玩家> <分类> <详情>` 快捷提交，支持聊天输入与取消。
- 管理员受理流程：认领/释放、结案（成立/不成立/重复）、备注、回复、证据查看、重开与删除。
- 举报状态流转：OPEN → CLAIMED → RESOLVED / REJECTED / DUPLICATE / AUTO-CLOSED。
- 可配置举报分类：内置作弊、聊天违规、破坏/偷窃、广告、漏洞利用、不当内容、其它 7 类，支持别名、图标与严重度。
- 限流与校验：举报冷却、每日上限、同目标间隔、重复窗口、最短详情长度与屏蔽词。
- 异步持久化：增量追加 `reports.log` 并按条数/时间合并回 `reports.json`，保存前可备份并限制备份数量。
- 异步审计日志：管理操作记录按天保留并可限制总大小。
- 统计与 CSV 导出、Discord Webhook 异步推送（支持重试与失败告警）。
- 默认关闭的增强层：证据采集、方块破坏采样、轨迹采样、自动检测与联动处罚，关闭时入口处一次判断即返回。
- 优先级与 SLA 超时提醒、11 个权限节点、国际化语言包与官方图标。

**优化**

- 全部源码使用 google-java-format 1.19.1 统一格式。
- 分类名称与描述通过语言文件本地化，缺失时回退到配置。
- 预发布审计统一描述符描述并校验语言文件一致性与权限检查。

**修复**

- 分类禁用占位符传入显示值而非 ID。
- 证据监听器总开关判断前置，移除失效的常量。

**安全**

- 采用 GPL-3.0-only 许可证，源码头文件标注 SPDX 标识。
- 权限、限流与输入校验覆盖举报提交与管理操作。

**配置**

- 举报冷却、每日上限、同目标间隔、重复窗口、保留天数、分页大小、自动关闭天数等阈值统一由 `config.yml` 驱动。

[Unreleased]: https://github.com/WilliamNexus/ReportDesk/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/WilliamNexus/ReportDesk/releases/tag/v1.0.0

# 更新日志 / Changelog

All notable changes to this project are documented in this file. The format is based on [Keep a Changelog 1.1.0](https://keepachangelog.com/zh-CN/1.1.0/), and this project adheres to [Semantic Versioning 2.0.0](https://semver.org/lang/zh-CN/).

本文件记录本项目所有值得注意的变更，格式遵循 [Keep a Changelog 1.1.0](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [语义化版本 2.0.0](https://semver.org/lang/zh-CN/)。分类采用 Keep a Changelog 标准类型：`Added`（新增）、`Changed`（变更）、`Deprecated`（弃用）、`Removed`（移除）、`Fixed`（修复）、`Security`（安全）。每条记录的版本号以 `build.gradle.kts` 与 `paper-plugin.yml` / `plugin.yml` 为准，开发者 API 契约版本见 `ReportDeskAPI.API_VERSION`。

## [Unreleased]

本节汇总 `v1.0.0` 标签之后、截至 2026-12-12 已合并但尚未正式发版的全部变更。

ReportDesk 在首个正式版本之后围绕「可扩展、可运维、跨核心」持续演进：新增官方 Java 集成 API、内置浏览器管理控制台、多服务端核心支持与基岩版原生表单，并把多管理员协作、智能优先级、批量操作、统计趋势、SLA 报告与结案后处理纳入管理能力；同时修复 Paper 1.21、Folia 区域线程、Web 控制台鉴权与限流、跨版本颜色渲染等一系列问题，持续优化 GUI 视觉、缓存路径与本地化体验。

Since the first release, ReportDesk has evolved along three axes — extensibility, operability and cross-core support. It adds an official Java integration API, a built-in browser admin console, multi-server-core compatibility and native Bedrock forms, and brings multi-admin collaboration, smart priority, bulk operations, statistics trends, SLA reporting and post-closure actions into the management workflow. It also fixes a range of issues in Paper 1.21 compatibility, Folia region-thread routing, web console authorization and rate limiting, and cross-version colour rendering, while improving GUI visuals, caching paths and localisation.

### Added

- 官方 Java 集成 API `com.reportdesk.api`（契约版本 `API_VERSION = 1.0`）：经 Bukkit `ServicesManager` 或 `ReportDeskAPIProvider.get()` 获取，未安装时返回空而不抛异常。`queries()` 提供基于内存索引的只读快照（`findById`、`findByTarget`、`findByReporter`、`openReports`、`byStatus`、`filter`、`all`、`stats`、`categories`、`isReady`），任意线程可调用；`actions()` 的所有写入返回 `CompletableFuture<ActionResult>`，主线程内联执行、其它线程自动调度回主线程，复用既有冷却、校验、审计、通知与生命周期逻辑；`ActionResult` 提供稳定的 `ActionStatus`、`messageKey()` 与占位符。
- 12 个生命周期事件，主线程同步触发且监听器异常隔离：`ReportPreSubmitEvent`（可取消）、`ReportSubmittedEvent`、`ReportClaimedEvent`、`ReportStatusChangedEvent`、`ReportPreCloseEvent`（可取消）、`ReportClosedEvent`、`ReportReopenedEvent`、`ReportDeletedEvent`、`ReportNoteAddedEvent`、`ReportReplyAddedEvent`、`ReportEvidenceCapturedEvent`、`ReportBulkClosedEvent`。
- 6 类扩展点 SPI，按 `id()` 去重、异常 provider 记录后跳过：`SubmitInterceptor`（提交前否决或追加说明）、`CategoryProvider`（以代码注册分类）、`EvidenceProvider`（事实转证据备注）、`VerdictAdvisor`（只给建议不自动处置）、`NotificationChannel`（自定义通知通道）、`PunishmentChannel`（自定义处罚通道）。
- 内置浏览器管理控制台：单页应用 `web/index.html` 随 Jar 分发，基于 JDK 内置 `HttpServer`；含总览、举报队列、玩家目录、关注列表、数据分析、审计、配置、维护与账号分区，支持浅色/深色主题与 12 种界面语言。
- Web 控制台 HTTP API（路径前缀 `/api`，Bearer token 鉴权）：认证与运维（`/api/login`、`/api/logout`、`/api/me`、`/api/stream-token`、`/api/turnstile`、`/api/health`）、数据读取（`/api/bootstrap`、`/api/snapshot`、`/api/reports`、`/api/reports/{id}`、`/api/players`、`/api/audit`、`/api/export`）、举报操作（认领/释放/重开/删除/结案/指派/转派/备注/回复/批量结案）、关注列表、在线配置、维护操作与 SSE 事件流 `/api/events`。
- SSE 实时推送：短期只读 `stream-token` 经查询串传递（完整会话 token 不进入 URL），心跳间隔 `sse-heartbeat-seconds`（默认 25）、并发上限 `max-sse-clients`（默认 25），写入串行化到独立线程池。
- Cloudflare Turnstile 登录人机校验（`web-api.turnstile-enabled`，默认关闭）：登录页动态渲染小部件，服务端复核失败或网络异常一律 fail-closed 拒绝。
- 可选 bStats 匿名遥测（`metrics.*`，客户端已重定位）：`service-id` 默认为 0，未注册时不上报；关闭时不创建客户端、无网络请求。
- 开服自动更新检查与 `/reports update` 手动触发（`update-check.*`）：仅对版本来源做一次轻量 GET 比较，不下载、不安装、不阻塞主线程；发现新版本时管理员进服提醒一次。
- 多服务端核心支持：单个 Jar 可运行于 Spigot、Paper、Purpur、Leaves 与 Folia。`paper-plugin.yml` 标记 `folia-supported: true`，Spigot 侧由 `plugin.yml` 承载，命令另配运行时 `CommandMap` 回退；`TaskScheduler` 通过反射探测区域调度器，实体任务路由到所属区域线程，探测失败安全降级。
- Geyser/Floodgate 基岩版原生表单（`bedrock-forms.enabled`，默认关闭）：`BedrockFormBridge` 启动时反射探测后端，未安装时报告不可用并保持 no-op，不影响 Java 玩家；基岩玩家可用原生表单提交举报、查看历史与操作管理队列。
- 多管理员协作：`/reports assign <id> <管理员>` 与 `/reports transfer <id> <管理员>`（`ReportAssignmentService`，权限 `reportdesk.admin.assign`）；转派保留原认领时间以维持 SLA 时间线，并支持关闭权限覆盖与定向提醒 `assign-notify-enabled`。
- 智能优先级增强层（`smart-priority.*`，默认关闭）：`SmartPriorityPolicy` 按举报人信誉、目标历史、详情质量、聊天证据、分类严重度五维加权计算 0–100 分，配置 `garbage-action` 可标记、降级或按证据不足自动关闭；`/reports smart review [天数]` 输出精确率、召回率、标记率与分数桶。
- 批量操作：`/reports bulk close <结论> <id...>` 与 `/reports bulk export`，单次上限由 `reports.bulk-max`（默认 50）控制，结案前生成 `BulkClosePlan` 预计算计划。
- 统计与趋势：`TrendStats` 按天统计新建/结案走势（`reports.stats-trend-days`）、`SlaStats` 按优先级/分类/管理员维度汇总超时并含平均时长、`PlayerSummary` 玩家目录、热门目标与处理量 Top 管理员排行榜。
- Webhook 增强：按事件（`created` / `claimed` / `closed`）分流推送、指数退避重试 `retry-count` / `retry-base-seconds`、失败告警 `failure-alert-enabled`、第二地址 `secondary-url` 分流 SLA 摘要与告警，以及 `sla_breach` 事件推送。
- SLA 周报（`notifications.sla.weekly-enabled`，默认关闭）：按 `interval-hours`（默认 168）周期推送超时统计摘要到 Webhook。
- 结案后处理面板（`post-process.*`，默认关闭，`PostProcessService`）：举报判定为 `RESOLVED` 后弹出，含对被举报玩家的处罚区、对举报人的奖励区与跳过选项；与自动联动处罚相互独立，命令列表为结构项，仅总开关可热切换。
- 举报关注列表：`/reports watch` / `unwatch` / `watching`（`WatchlistService`，持久化到 `watchlist.json`），被关注玩家的新举报提醒关注者。
- 结案后通知被举报人（`notifications.reporter.notify-target-on-close`）：离线通知队列暂存、上线补发，不向被举报人泄露举报人身份。
- 聊天违规多选举报（`reports.chat-report.*`，默认关闭）：使用指定分类举报时可勾选多条聊天记录一并提交，勾选内容存入 `Report.chatSelections` 并参与聊天证据维度评分。
- IP 加盐哈希溯源（`security.ip-hash-enabled`，默认关闭，`IpHasher`）：只存哈希、绝不落明文 IP，随 CSV 导出（因此 `/api/export` 需 `maintenance` 权限）。
- 审计增强：`/reports audit search <关键字>` 搜索、`/reports audit export` 导出 CSV、`audit.max-size-mb` 按总大小清理。
- 在线配置编辑与热重载：`/reports config list|get|set|reset`（`ConfigKeys` 注册约 170 个可编辑标量键），Web 配置中心支持可视化编辑、搜索、备份与热应用；`web-api.*` 编辑会延迟重建 HTTP 监听器但不使会话失效，`WebAuth` 实例在监听器重建间复用。
- 按玩家客户端语言逐人渲染（`language-detection.*`，`PlayerLanguageResolver`）：优先 Floodgate locale，其次 `Player#getLocale()`，失败时反射探测并安全回退；`zh` 繁体变体映射 `zh_TW`；探测结果按玩家缓存并约 2 秒节流，语言切换后下一次操作即纠正。
- 语言包扩充为 12 种：`zh_CN`、`zh_TW`、`en_US`、`pt_BR`、`es_ES`、`ru_RU`、`de_DE`、`fr_FR`、`tr_TR`、`pl_PL`、`ja_JP`、`ko_KR`；启动时后台预热全部语言缓存，玩家首次操作不触发文件 IO。
- Web 字典国际化（`WebI18n`）：`web.*` 前缀字典从 Jar 内语言文件加载，`/api/i18n/languages` 与 `/api/i18n/{code}` 在登录前可用并校验 code 防目录穿越。
- 技术文档手册 `docs/`：12 篇章节覆盖概览、上手、架构、领域模型、命令权限、配置、存储、Web 控制台、API 事件扩展、国际化、增强层与开发指南；README 亦基于当前源码全面重写。
- 兼容守护测试：`GuiBinaryCompatibilityTest` 守护 Paper 1.21 的 `InventoryView` 二进制兼容坑，`ApiSurfaceGuardTest` 守护 API 表面。

### Changed

- 游戏内 GUI 视觉重构：双色卡片边框与高亮角切斜面，边框/面板/四角材质分别由 `gui.frame-border-material`、`frame-panel-material`、`frame-corner-material` 配置；队列工具栏与详情行、基于上下文的动作状态；配置分类顺序在重启后保持稳定。
- Web 控制台配置中心重设计：本地化标签、响应式卡片，`web-api` 配置项暴露给在线编辑器与热重载监听器。
- 颜色渲染跨版本稳定：`stripColors` 同时移除旧式 `§x` 与现代 `§#` 十六进制标记，MiniMessage 渐变标签在旧式字符串边界降级为纯色，内置前缀改用跨版本稳定的 16 色，Java 客户端不支持的 `light_blue` 前缀标签替换为 `aqua`。
- 临时管理员凭据提醒强化：控制台 `ACTION REQUIRED` 横幅、管理员进服聊天提醒与异步写入的 `web-console-credentials.txt` 三渠道并行，临时密码提示更醒目；切换为固定账号时主动撤销临时全权会话并删除明文凭据文件。
- Web 会话与临时密码在配置重载后保持有效：监听器延迟 20 tick 重建以让在途 HTTP 响应完成，`WebAuth` 复用使已登录会话不失效。
- 性能：`ConfigKeys` 改为 O(1) 索引，统计聚合基于单次仓库快照，静态 MiniMessage 渲染与打开举报计数改为缓存，文本查询字段按 `updatedAt` 缓存以避免重复小写化。
- 报告优先级随举报一并持久化，配置变更后排序不漂移；转派保留原 `claimedAt` 以维持 SLA 时间线。
- 版本基线对齐：构建脚本与两个插件描述符统一为 `1.0.0`，与已发布标签一致（开发过程中的 `1.3.0` 已重置）。
- 普通 jar 被禁用，发布产物为无 classifier 的 shaded jar；Adventure、Gson、bStats 重定位到 `com.reportdesk.libs.*` 以避免与服务器或其它插件冲突。

### Deprecated

- 无。

### Removed

- 移除开发期 TODO 说明文件（Leaves、post-process、preset）。
- 移除审计临时文件 `bug.txt`，以及临时脚本 `fix-icon.ps1`、`fix_icon.py`；`build-out.txt` 与本地助手数据目录纳入 `.gitignore`。
- 移除失效常量 `TASK_TICK_MILLIS`。

### Fixed

- Paper 1.21 将 `InventoryView` 从抽象类改为接口，统一改用 `InventoryEvent#getInventory()`，避免对旧签名生成 `invokevirtual` 导致的兼容问题。
- Folia 区域线程合规：GUI 传送、通知发送、聊天输入超时清理、Tab 补全、任务调度与证据采集竞争均路由到正确线程；`TaskScheduler` 匹配三参数 `runTaskForEntity` 重载，避免整条 Folia 路径静默降级。
- Web 控制台稳定性：内嵌页面资源路径去除前导斜杠、缺失页面占位不再缓存（Jar 热替换后自愈）、权限受限读取隔离使受限账号可加载控制台、修正指派/转派路由与 `mine` 筛选、修复陈旧快照与限流泄漏、将 Web 清理移出主线程。
- 审计与导出：审计清理计数同时累计按时间与按大小删除的量，修复审计导出双重冷却与 SLA 报表维度值标签错误。
- 审计与导出端点增加权限校验，CSV 写入前对公式注入字符转义，防止表格软件执行注入内容。
- 无界冷却 Map 增长（`RateLimiter.prune()`）、控制台冷却缺失、基岩版空指针异常与玩家回复冷却问题。
- 1.21 举报流程中发光附魔按 key 解析失败、配置分类顺序重启后漂移、下一待办为空队列时面板被关闭、玩家目录返回按钮未回到主界面。
- 拖拽时面板被外部插件重新打开、结案后处理面板重复执行、命令级审计缺失。
- 分类禁用占位符传入 ID 而非显示值、证据监听器总开关判断顺序、客户端语言在延迟加载或切换后未能自愈。
- 证据快照缺失或损坏时有回归测试覆盖；Web 页面缺失占位不再被缓存。

### Security

- 许可证明确为 GPL-3.0-only，源码文件头标注 SPDX 标识，README 与描述符同步。
- Web 控制台采用 Bearer token 鉴权与按端点权限校验：审计、导出等高敏端点要求更高权限，受限账号的无权接口返回 403 且界面自动降级而不阻断控制台。
- CSV 导出对首字符为 `=` / `+` / `-` / `@` / tab 的单元格前置单引号并压平 CR/LF，防止公式注入。
- 修复限流泄漏与重复冷却，补充控制台操作冷却，限制单会话每分钟请求数、单 IP 登录失败数、请求体大小与并发 SSE 连接数。
- Cloudflare Turnstile 采用 fail-closed 人机校验；Web 账号密码仅保存 SHA-256 摘要、不保存明文，账号白名单外的权限被忽略。
- IP 采集采用加盐哈希、只存哈希不存明文，含哈希的导出端点需 `maintenance` 权限；语言资源端点校验 code 防目录穿越。

## [1.0.0] - 2026-11-01

首个正式发布版本，提供玩家举报、管理员受理、证据留存与现代化管理流程的一体化实现。

The first official release, delivering an all-in-one implementation of player reporting, staff handling, evidence retention and a modern management workflow.

### Added

- 玩家举报 GUI 与命令双通道：`/report`（别名 `/rdreport`、`/jb`）打开面板或快捷提交 `/report <玩家> <分类> <详情...>`，支持聊天输入与取消。
- 管理员受理命令 `/reports`（别名 `/reportdesk`、`/rd`）：认领/释放、结案（成立/不成立/重复/证据不足）、重开、删除、备注、回复、证据查看与传送。
- 举报状态机：OPEN → CLAIMED → RESOLVED / REJECTED / DUPLICATE / AUTO_CLOSED，支持重开与自动关闭。
- 7 个可配置分类（作弊、聊天违规、破坏/偷窃、广告、漏洞利用、不当内容、其它），支持别名、图标、优先级与严重度。
- 限流与输入校验：命令冷却、举报冷却、每日上限、同目标间隔、重复窗口、单目标未结上限、账号最低注册时长、禁止自报、玩家名正则、详情长度与屏蔽词。
- 异步持久化：`reports.log` 写前日志追加 + `reports.json` 快照（schema v2），按条数或时间合并、原子落盘、保存前备份并轮转。
- 异步审计日志：按天分文件 `audit-YYYY-MM-DD.log`，按天保留并可限制总大小。
- 统计 `ReportStats` 与 CSV 导出（带 UTF-8 BOM、公式注入防护）、Discord Webhook 异步推送（重试与失败告警）。
- 优先级与 SLA 超时提醒：按分类严重度与重复违规目标提升优先级，超时提醒在线管理员（每条举报仅一次）。
- 默认关闭的增强层：证据采集、方块破坏采样、轨迹采样、自动检测与联动处罚，关闭时入口一次判断即返回。
- 11 个权限节点（`reportdesk.report`、`admin`、`admin.close`、`admin.delete`、`notify`、`evidence`、`reload`、`config`、`watch`、`bypass.limits`、`bypass.evidence`）。
- 国际化语言包（初始含 `zh_CN`、`en_US`）与官方图标。
- Java 17、`api-version: '1.20'`、Spigot 1.20.1 仅编译期依赖、Shadow 重定位依赖、单 Jar 分发；约 70 个 JUnit 5 测试类。

### Changed

- 全部源码使用 google-java-format 1.19.1 统一格式。
- 分类名称与描述通过语言文件本地化，缺失时回退到 `config.yml`。
- 预发布审计统一描述符描述，并校验语言文件一致性与权限检查。

### Deprecated

- 无。

### Removed

- 清理临时脚本与构建输出文件。

### Fixed

- 分类禁用占位符传入显示值而非 ID。
- 证据监听器总开关判断前置，移除失效常量。

### Security

- 采用 GPL-3.0-only 许可证，源码文件头标注 SPDX 标识。
- 权限、限流与输入校验覆盖举报提交与管理操作，管理操作写入异步审计日志。

[Unreleased]: https://github.com/WilliamNexus/ReportDesk/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/WilliamNexus/ReportDesk/releases/tag/v1.0.0

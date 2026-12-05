# Project Iteration Log

每次有长期价值的变化，在顶部追加一行。稳定背景写入 `PROJECT_OVERVIEW.md`，具体项目细节写入 `records/` 或 `reference/`。

---

- 2026-12-05 — 更新 [Jira 问题类型约定](wms-db/jira-service/ISSUE_TYPES.md)：任务（新项目、新功能、大的逻辑变动）、新开发故障、改进、线上故障；提交前匹配项目 metadata，不改写历史问题或报表脚本。
- 2026-12-03 — [jenkins-service](jenkins-service/FLUTTER_WEB_DEPLOY.md) 新增 Flutter Web 部署工作流；CCSL 工作台 APP 已建 Jenkins 任务 `ccsl/{uat,prod}/ccsl-workbench-app-*`，Nginx 配置待 23:00 后启用，仓库尚无代码。
- 2026-11-28 — 新增 [api_google_geo](api_google_geo/README.md) 子项目，从 `/Users/lingang/work/api_google_geo` 复制（文档和 `schema.sql`，尚无代码）。
- 2026-11-28 — 新增 [wms-db/bitbucket-service](wms-db/bitbucket-service/README.md) Bitbucket REST 只读脚本（sens 账号，凭据在 Git 忽略的 .local）；匿名连通已验证，认证接口待用户填写密码后验证。
- 2026-11-28 — [wms-db](wms-db/BITBUCKET_USER_CLEANUP_2026-11-28.md) 2026 年前创建的未解决问题 55 个关闭为 Won't Do；CE-2140 无可用工作流操作，待处理。
- 2026-11-28 — [wms-db](wms-db/BITBUCKET_USER_CLEANUP_2026-11-28.md) 全部 22 个未分配未解决问题关闭为 Won't Do（TOUCHA 14 个转完成并备注）。
- 2026-11-28 — [wms-db](wms-db/BITBUCKET_USER_CLEANUP_2026-11-28.md) sens 名下 10 月 1 日前创建的 32 个未解决问题关闭为 Won't Do（3 个简化工作流转完成并备注）。
- 2026-11-28 — [wms-db](wms-db/BITBUCKET_USER_CLEANUP_2026-11-28.md) 原 scott 的 83 个问题全部关闭：81 个 Won't Do，TOUCHA 2 个转完成并备注。
- 2026-11-28 — [wms-db RUNBOOK](wms-db/RUNBOOK.md) 新增 Jira/Bitbucket 账号停用方法；账号清理记录压缩为当前状态；tsw、mark 停用后从经办人约定中注明。
- 2026-11-28 — [wms-db](wms-db/BITBUCKET_USER_CLEANUP_2026-11-28.md) 按白名单在 Jira 停用 9 个账号并同步 Bitbucket；scott 的 4 个组件负责人改为 huzw、83 个未解决问题改派 sens 后停用，其余停用账号 8 个未解决问题也改派 sens；jenkins 保留（32 个构建任务依赖）。
- 2026-11-28 — [wms-db](wms-db/BITBUCKET_USER_CLEANUP_2026-11-28.md) 按授权把 Jira 改为私有模式（关闭自助注册，已验证）；Bitbucket 本身无匿名访问，用户全部来自 Jira；记录 Jira/Bitbucket 最高权限持有人。
- 2026-11-28 — [wms-db](wms-db/BITBUCKET_USER_CLEANUP_2026-11-28.md) Bitbucket 移除 CE Probe（Jira 已删，手动同步后消失）；Jira 开放注册导致陌生账号进 Bitbucket，待决定是否关闭；Jenkins 所有登录用户均为管理员已记入 jenkins-service。
- 2026-11-27 — 目录 `mallgogo-sever` 更正为 [mallgogo-server](mallgogo-server/README.md) 并同步引用；[ali_oss](ali_oss/README.md) 创建只读 OSS 账号 `ali-oss-ops`，API 脚本真实调用验证通过。
- 2026-11-27 — [ali_oss](ali_oss/README.md) 采集 OSS 控制台信息，新增 OSS API 脚本（默认 dry-run）与不影响业务的分阶段加固方案；`uat-mallgogo` 流量异常待查。
- 2026-11-27 — 新增 [ali_oss](ali_oss/README.md) 子项目（阿里云 OSS 管理），按框架 v0.3.1 落地规则并汇总既有 Bucket 记录；Chrome 未登录，控制台信息待采集。
- 2026-11-26 — [sms_service](sms_service/README.md) 统一使用 sender 称呼；获授权用 MallGoGo/CE Express 向两个号码各发一条链接短信，四条均获 HTTP 200、queue_id 及 message_count=1，终端接收/点击待确认。
- 2026-11-26 — [sms_service](sms_service/README.md) 记录用户确认的商城 `MallGoGo`、物流 `CE Express` sender，新增 `--business` 选择及更新单发/批发示例；本轮未发送短信。
- 2026-11-26 — [sms_service](sms_service/README.md) 获授权向两个号码各尝试一条 Mall 链接短信，均返回 HTTP 400 / `Invalid Sender`，待提供有效 sender，未验证手机点击行为。
- 2026-11-25 — OTWMS CE-2641 J&T 字段改为 `expressTypeCode`，生产部署 #201（`54cf8310d`），TC 下单验证通过；CE-2641/CE-2644 首次生产部署为 11-24 #200，见 [记录](otwms-server/FEATURE_2026-11-24_CE-2641_WHJT02_JT_PUSH.md)。

- 2026-11-24 — OTWMS CE-2641（WHJT02 推 J&T 规则）UAT 验收通过，与 CE-2644 一起合入 master，待生产部署；补充 UAT 浏览器测试要点，见 [记录](otwms-server/FEATURE_2026-11-24_CE-2641_WHJT02_JT_PUSH.md)。

- 2026-11-21 — 用户决定 TMS/OTWMS 不迁阿里云，本土业务在新系统重做后退役；降本方案改为退役前低风险优化（约 -24–27%）加退役后释放（约 -79–84%），补充 `wms-db`/`wms-server` 服务归属与退役依赖，见 [方案评估](gcp-cost-optimization/SQL_COMPUTE_50PCT_PLAN_2026-11-21.md)。

- 2026-11-21 — 评估 SQL+Compute 降 50%：只读采集 30 天数据，发现 `tms-db` 自动扩至 1,303 GB、OTWMS 30 天换过 5 个实例、`toucha-backend` 磁盘显示 100%；TMS/OTWMS 约占 79%，补读 10 月账单（税前 $3,446.41），形成留在 GCP（降 33–36%）与迁阿里云（降 79–84%）两方案（待决定），`wms-db` 保留在 GCP，见 [方案评估](gcp-cost-optimization/SQL_COMPUTE_50PCT_PLAN_2026-11-21.md)。

- 2026-11-20 — 提交 Jira 服务 Windows 适配：共用私有配置加载、NTFS ACL 检查、UTF-8 BOM 与时区依赖，补充独立 Windows 操作说明；保留 macOS 流程与本机凭据隔离，见 [说明](wms-db/jira-service/WINDOWS.md)。

- 2026-11-19 — 新增 [jenkins-service](jenkins-service/README.md)：Jenkins 位于 `wms-db` 容器，记录 CCSL 任务路径与 IAP 只读查询脚本 `jenkins_builds.py`（jobs/list/log 已实测）；定位后端 UAT #2345 失败为 CCSL-2859 测试编译歧义。

- 2026-11-19 — [telegram-CCSL-Service](telegram-CCSL-Service/README.md) 升至 0.1.1：自动加载 macOS 系统 CA，统一 CLI/Python 调用；6 项离线测试与只读 HTTPS 验证通过。

- 2026-11-19 — [telegram-CCSL-Service](telegram-CCSL-Service/PROJECT_OVERVIEW.md) 首次获授权单条测试发送成功；记录 Python 使用系统 CA 的 TLS 验证方式。

- 2026-11-19 — 新增 [telegram-CCSL-Service](telegram-CCSL-Service/README.md)，复制私密凭据并提供跨项目调用脚本；配置、权限及子项目文档校验通过，未发送通知。

- 2026-11-19 — [sms_service](sms_service/README.md) 首次获授权单条测试返回 HTTP 403 / `Untrusted Token`；未获受理，保留私有响应并记录 Python TLS 信任问题。
- 2026-11-19 — 新增 [sms_service](sms_service/README.md)：整理 PlasGate REST 单发/批发规范，提供默认预览、凭据脱敏的 Python 脚本；5 项离线测试通过，未实际发送短信。
- 2026-11-18 — [jira-service Runbook](wms-db/jira-service/RUNBOOK.md#用完即停2026-11-18-起强制) 增加「用完即停」规则：按需启动、操作后停止本服务进程并确认端口释放，8765 被他人占用时换端口而不停别人的进程。
- 2026-11-18 — 将 D-Mall 原运维目录更名为 [sens-server/d-mall-server](sens-server/d-mall-server/README.md)，同步文档与本地后台引用，移除根目录重复资料；未连接或变更服务器。

- 2026-10-31 — OTWMS 新实例满盘后获批保留尾部并截断 34.6 GiB stdout，恢复至 30.6%，写入/HTTP 通过，未重启或动 POI；修复仍未合并最新 master，核实 Jenkins 已至 #195，补充代码/启动配置/模板联合治理顺序，见 [恢复记录](otwms-server/INCIDENT_2026-10-31_DISK_FULL_CHECK.md)
- 2026-10-26 — 核验用户追加到 Anytype 原 Task 底部的 28 项工作清单，记录后续按块同步的授权与范围，保留折叠结构及原始需求，见 [同步规则](gcp-cost-optimization/WORKING_RULES.md)。

- 2026-10-26 — 读取 Anytype sens「Google Cloud 成本优化清单」Task，建立独立[降本实施子项目](gcp-cost-optimization/README.md)，整理全部 28 项、执行约束、复用需求与两个账期审核标准；未执行本轮云变更。

- 2026-10-24 — 完成 Google Cloud 全面成本审查与 28 项待办/入口：核实 TMS VM 低 CPU、SQL 峰值/内存风险及 ce-tms 两年前约 2,537 GiB；保存脱敏证据和只读采集流程，未调整云资源或删除数据，见 [清单](google-cloud/COST_OPTIMIZATION_CHECKLIST_2026-10-24.md)
- 2026-10-24 — 核实 TMS 生产两条转发规则及 Cloud Armor 两规则/CDN：入口和防护固定约税后 $23.76/月，变量尚未按资源归属；WMS 迁移不能取消该共享入口，见 [补充估算](otwms-wms-server/MIGRATION_COST_ESTIMATE_2026-10-24.md)
- 2026-10-24 — 登录账单并核实 WMS 资源，全部迁走且释放 E2 small/600 GB 标准盘预计省税后约 $45–47/月；共享入口和保留快照不计入，未迁移或删除资源，见 [估算](otwms-wms-server/MIGRATION_COST_ESTIMATE_2026-10-24.md)
- 2026-10-23 — 按授权将 Bitbucket 4.0.2 JVM 时区改为 Asia/Phnom_Penh，备份并同步持久启动脚本；仅重启 Bitbucket，公网状态/登录页与 Git SSH 验证通过，见 [配置与回滚](wms-db/BITBUCKET_TIMEZONE.md)

- 2026-10-19 — static 自动同步接通：ce-lb正式续期入口串接CAS上传及CDN绑定；V3 API上传/部署权限与公网TLS用相同正式证书验收，CDN当前绑定611941、原611857保留回滚；首次真实续期待观察，见 [专项记录](otwms-ce-lb/STATIC_OSS_SSL.md)
- 2026-10-19 — Cloudflare Token/API通过，ce-lb部署经16项测试的DNS hook并完成staging续期、独立Cron启用；首次CAA SERVFAIL经一次重试通过，原TXT/CNAME/正式证书/官网任务未变；当时CDN自动部署仍待阿里云凭据
- 2026-10-19 — 按用户要求独立创建 cloudflare_cambodianexpress_com 私有资料、0600 Token 空模板、Agent Skill 与通过 10 项离线测试的只读预检；阿里云凭据索引/预检统一引用新路径，实际 Token 和 ce-lb 自动续期仍未配置
- 2026-10-19 — 创建用户指定的 internationl_ali_cloud 私有资料入口、无密钥 Markdown、Agent Skill 和通过 8 项离线测试的凭据预检；明确优先在 ce-lb 接通 static 自动 DNS 续期，再接 CDN，实际 Token/AccessKey 仍未取得
- 2026-10-19 — static 独立证书签发至 2027-01-17；用户配置 CDN CNAME 并上传后公网同证书 TLS 验证通过。固化 GoDaddy/Cloudflare/CDN/OSS 职责，将自动部署目标更正为 CDN；根路径 403、实际文件及自动续期仍待验收，见 [专项记录](otwms-ce-lb/STATIC_OSS_SSL.md)
- 2026-10-17 — 完成 Google Cloud 账单与资源只读降本审查：9 月税后 `$4,075.25`，目标税后 `$2,000`；确认 Cloud SQL、Compute、Geocoding、Translate 和 Networking 为主要费用，形成 UAT 停用、API 限额、数据库回收/降配及负载均衡清理路线，未变更云资源，见 [降本计划](google-cloud/COST_REDUCTION_PLAN_2026-10-17.md)
- 2026-10-17 — 按用户要求停止 `wms-server` 的 `cewms.service`，确认 80 停止监听、公网 WMS 502；cp 仍运行，实例/磁盘继续计费，开机自启未关闭，见 [当前状态](otwms-wms-server/PROJECT_OVERVIEW.md)
- 2026-10-17 — 只读核实 `wms.cambodianexpress.com` 经 `tms-lb`、`wms-backend` 与 NEG 落到 `wms-server:80`，补齐 [WMS 域名映射](otwms-wms-server/SERVICE_INVENTORY.md)
- 2026-10-16 — OTWMS 同一实例再次满盘：39.9 GiB stdout 保留尾部后截断，根盘恢复至 19.8%，写入/HTTP 通过；生产仍为 DEBUG 且 JAR 无前次修复标记，新增默认只读的手动止血脚本，未部署或安装自动清理，见 [事故记录](otwms-server/INCIDENT_2026-10-16_DISK_FULL_RECURRENCE.md)
- 2026-10-03 — 补齐 OTWMS 磁盘修复分支的最新源码基线、日志/导出/并发影响及上线验收边界；沿用现有巡检与专项回归脚本，不新增重复 Skill 或自动删除任务
- 2026-10-03 — Jira 服务 0.3.0 新增按解决日期的周报/月报 8 列 CSV，核对原生导出字段与用户名格式、统一 UTC+7 时间；通过 API 导出 2026 年九月 152 条，新增可复用 export_report.py、18 项测试通过，暂不生成独立 Skill；见 [报表操作](wms-db/jira-service/RUNBOOK.md)
- 2026-10-03 — Jira 接入与本机服务 0.2.0：验证 Server 7.12.0 认证、API 创建 CE-2629 分配 sens、查询和全部 API 字段 CSV；14 项测试及关闭/不做真实预检查通过，尚未取消需求或部署生产。整理服务概览/Runbook，同步 wms-db 边界；真实转换与后台全域 CSV 对齐待验证，见 [评估记录](wms-db/jira-service/PROJECT_OVERVIEW.md)
- **v0.18.1** 2026-10-03 — 确认 `jenkins.cambodianexpress.com` 经 `dev-lb` 落到 `wms-db` Nginx 与 Jenkins 容器；记录 Jenkins 2.503、数据卷、403 在线响应及未登录检查边界
- **v0.18.0** 2026-10-03 — 新增 `wms-db` 独立子项目；核实 `issue`/`code`/`yapi` 经 `dev-lb` 落到本机 Nginx 和 Jira/Bitbucket/YApi 容器，并建立当前基线、服务清单与只读 Runbook
- **v0.17.7** 2026-10-03 — OTWMS 50 GB 新实例再次满载，获批保留尾部并截断 38.9 GiB 日志恢复至 22%；保留期/POI/轮转修复通过专项回归，获批提交 `a5cc1f94e` 并推送独立公司分支，生产部署与配置固化尚未完成
- **v0.17.6** 2026-10-01 — 在 Windows 工作机拉取 OTWMS 前后端源码并新增源码导读；更正分批查询修复已合并 `master`（PR #2976），确认 09-21 的 XXL-JOB 保留期与 POI 两项根因仍未修复，记录明文凭据风险和 Bitbucket 需用 RSA 密钥
- **v0.17.5** 2026-10-01 — 补齐 TMS 服务器基础信息与事件索引，记录 CPU Idle 和本地密码判断边界；保留未确认根因及管理员访问障碍，不宣称修复
- **v0.17.4** 2026-10-01 — 再次捕捉 TMS 本机 HTTP 阻塞与 LB backend_timeout；确认 Java FD 软/硬上限均为 4096，记录软上限试验未执行的权限与硬上限障碍，未宣称修复
- **v0.17.3** 2026-09-30 — ce-lb 官网恢复：完整隔离保留 5.2 GB 日志缓存、获批补齐共享账号日志/指标写入权限并限制采集资源；官网及云端日志/指标验收通过，记录 FD 试验 OOM 与回滚边界
- **v0.17.2** 2026-09-30 — ce-lb 官网本机 HTTPS 超时，确认 Fluent Bit FD 耗尽、5.2 GB 缓存和日志风暴；记录待授权的最小修复与回滚边界，TMS 间歇阻塞仍单独排查
- **v0.17.1** 2026-09-28 — 只读审查 Cloud SQL `tms-db`：实际磁盘使用约 94.7%，TMS 接口日志物理表空间约 714 GiB，形成日志精简、分级归档、克隆回收与容量告警方案
- **v0.17.0** 2026-09-21 — OTWMS 通过保留证据并原位截断 42.2 GB 日志恢复容量/inode 与导出打印业务，确认 XXL-JOB 保留期失效和 POI 临时文件泄漏，并新增只读磁盘压力巡检流程
- **v0.16.3** 2026-09-21 — OTWMS Daily Report 导出与 Order Print 故障定位为 50 GB 根盘及 inode 同时满载，主因为 42.2 GB 单日志和约 27 万个 `/tmp` 文件；尚待授权恢复与长期治理
- **v0.16.2** 2026-09-19 — 确认办公网网关为 RB3011UiAS / RouterOS 6.49.1，当前 `admin` 具备 WebFig NAT/Firewall 写权限，并记录 HTTP 管理与现有 SIP/RTP 动态映射边界
- **v0.16.1** 2026-09-19 — 为 `office-network` 建立 MikroTik 公网端口映射 Runbook 和只读预检查脚本，固化预检、最小规则、外网验证与回滚边界
- **v0.16.0** 2026-09-18 — 新增 `tms-server` 子项目，固化 TMS 域名到实例、Bitbucket/Jenkins 发布链路及 OOM 恢复主记录；OTWMS 保留跨系统影响索引
- **v0.15.5** 2026-09-18 — TMS Java 因 OOM 中断；Jenkins #456 发布后应用延迟就绪，公网登录页与本机 HTTP 已恢复，仍需排查内存根因和改进 HTTP 就绪检查
- **v0.15.4** 2026-09-18 — 用户将 `wms-server` 启动盘扩至 600 GB 后受控 Reset；XFS 自动增长、SSH 与 CEWMS/`cp` 恢复，临时救援资源已清理，需处理历史大文件和容量告警
- **v0.15.3** 2026-09-17 — `wms-server` 快照副本只读检查确认根分区 500 GB 用满、余 33 MB；用户决定先自行扩容原盘，救援机暂停并保留恢复资源
- **v0.15.2** 2026-09-17 — 为 `wms-server` 建立启动盘恢复快照并受控 Reset；新串口确认 XFS 根文件系统挂载失败、进入 emergency mode，SSH 仍不可达
- **v0.15.1** 2026-09-17 — 复核 `wms-server` 失联：最近一小时 CPU 约 98%–99%，串口仍以 OOM/soft lockup 结束，启动盘 READY 且未找到该盘快照；待确认恢复点与受控重启
- **v0.15.0** 2026-09-17 — 新增 `google-cloud` 项目级管理子项目；核实 `cambodian-express` 的 Compute Engine 基础资源，建立资源快照、只读检查与变更管理规则
- **v0.14.0** 2026-09-17 — 新增 `otwms-wms-server` 子项目；确认 `cp` 超时发生在连接后端阶段，实例虽显示运行但 IAP SSH 和内网端口均超时，串口出现 OOM/soft lockup
- **v0.13.3** 2026-09-17 — 恢复 `cambodianexpress.com`、`www`、`cp` 的 HTTPS 证书并修复 Certbot Cron PATH，公网及官网 dry-run 验收通过
- **v0.13.2** 2026-09-17 — 确认 `cambodianexpress.com`、`www`、`cp` 证书已于 9 月 13 日过期，Certbot Cron 的 Nginx 路径故障持续导致自动续期失败
- **v0.13.1** 2026-08-17 — 将 OTWMS 后端与前端仓库作为独立 Git checkout 克隆到 `otwms-server`，确认后端当前提交与生产构建映射一致，并为两个仓库设置局部 `ssh-rsa` 兼容
- **v0.13.0** 2026-08-17 — 新增 `otwms-server` 子项目，确认 OTWMS 源码、Jenkins 与生产 `BladeX.jar` 的精确映射，归档任务 13 大型 `IN` 查询退化事故，并明确完成后由助手评估 Skill/Python 脚本沉淀价值
- **v0.12.0** 2026-08-17 — 建立 `ce-lb`、GCP `dev-lb`、`wms-db` 与 `wms-server` 的完整定位图，确认 XXL-JOB/Bitbucket/Jenkins/CEWMS 角色，并记录 `wms-server` 磁盘 100% 事故
- **v0.11.4** 2026-08-16 — 确认 `cambodianexpress.com` 到期未续费导致 GoDaddy 停放官网入口，原 `ce-lb` WordPress 源站仍可正常响应
- **v0.11.3** 2026-08-10 — 确认 `ce-lb` Certbot Cron 虽每日触发但因找不到 Nginx 而续期失败，当前有效证书来自非计划时刻的二次运行
- **v0.11.2** 2026-08-10 — 补充 `ce-lb` 域名路由与服务组件清单，明确其为单机边缘反向代理和官网源站，并区分 MySQL/GCS Fuse 的已确认状态与业务依赖推断
- **v0.11.1** 2026-08-10 — 确认 `ce-lb` 承担 TLS、反向代理与 WordPress/MySQL 多角色，核对主域名证书有效并识别多个过期证书与续期风险
- **v0.11.0** 2026-08-10 — 新增 `otwms-ce-lb` 子项目，完成 `ce-lb` 首次只读基线并记录 CPU、内存、系统生命周期和端口暴露风险
- **v0.10.0** 2026-08-08 — 新增 `office-network` 子项目，建立 MikroTik 网络管理框架，识别两台 VMware ESXi 主机并完成其中一台的只读基线
- **v0.9.0** 2026-08-08 — 新增 `office-server` 子项目，完成办公室 iMac 脱敏基线检查和 SSH Key 登录验证，并记录防火墙、磁盘加密、备份与远程服务风险
- **v0.8.0** 2026-08-06 — 新增 `cngg-project` 子项目，基于 Anytype `sens` 空间「菜鸟裹裹项目开发需求」task 整理接口规格、业务流程和待确认事项，并生成对应的 PlantUML 接口/业务对象关系图
- **v0.7.9** 2026-07-31 — 为 `admin_portal` 的 `sens-server` 服务卡片增加基础健康检查项，并用高亮状态块区分健康、关注和异常
- **v0.7.8** 2026-07-31 — 为 `admin_portal` 的 `sens-server` 服务卡片补充结构化设备信息展示，从 `SERVER_INFO.md` 提取 SSH、主机名、OS、CPU、内存等字段
- **v0.7.7** 2026-07-31 — 将本地管理后台数据库从 `ce` 迁移到 `sens`，删除旧库并同步更新项目默认连接与初始化脚本
- **v0.7.6** 2026-07-31 — 将本地管理后台默认数据库迁移到 MySQL 8.4，保留 5.6 独立共存，并修正 portal 重启为 `nohup` 后台启动以稳定切换 socket
- **v0.7.5** 2026-07-31 — 为 `admin_portal` 接入基于本地 MySQL `ce.admin_users` 的登录用户 CRUD、密码重置、停用与删除流程，并把烟雾脚本升级为覆盖账号管理闭环
- **v0.7.4** 2026-07-31 — 修复本地 MySQL 残留进程、socket 丢失、状态查询误判和重启竞争问题，并将 MySQL 与管理后台统一接入 macOS `launchctl` 持久托管
- **v0.7.3** 2026-07-31 — 为 `admin_portal` 补充本地 MySQL、后台启动、自检和设备记录刷新脚本，固化 socket-only MySQL、后台登录和 dashboard 验证流程
- **v0.7.0** 2026-07-22 — 新增 `ce-finance` 子项目，建立账户索引、账目记录规则、月度对账关账流程和分阶段财务管理路线图
- **v0.6.0** 2026-07-22 — 将重复运维检查确立为项目级 Python 自动化能力，为 `new-ccsl-server` 增加默认只读、脱敏、支持 SSH/JSON/退出码的服务器基线与 Jenkins 发布验证脚本
- **v0.5.2** 2026-07-22 — 更新本地 Mac 设备与开发环境快照，记录 M1 Pro/16 GB/macOS 26.2、约 60 GB 可用磁盘、主要开发工具版本和当前缺失的完整 Xcode/ADB PATH
- **v0.5.1** 2026-07-21 — 整理 CCSL 生产数据库连接池耗尽事故，将 Redis Cache 锁竞争与事务连接持有记录为当前主要根因判断，并更新新服务器资产、事故 Runbook 和分级修复路线图
- **v0.5.0** 2026-07-21 — 新增 `new-ccsl-server` 子项目，建立新 CCSL 服务器的项目总览、资产清单、运维 Runbook 和分阶段路线图
- **v0.4.7** 2026-07-15 — 完成香港 ECS 与本地淘宝/1688 基础链路对照：淘宝约 0.17–0.21 秒且与本地相近，1688 约 0.15–0.18 秒并快于本地，排除基础跨境链路为首要瓶颈
- **v0.4.6** 2026-07-15 — 测量 MallGoGo 开发 Mac 的网络基线：约 316 Mbps 下行、43 Mbps 上行，本地到淘宝约 0.19–0.21 秒、1688 约 0.27–0.31 秒，并建立香港 ECS 对照标准
- **v0.4.5** 2026-07-15 — 澄清香港 ECS 到淘宝/1688 的跨境链路可能影响接口效率，但 3 Mbps 主要约束 ECS 出方向；补充 DNS、TCP、TLS、TTFB 与真实 API 处理时间的分层判断方法
- **v0.4.4** 2026-07-15 — 明确 MallGoGo 淘宝/1688 上游接口可能拖慢 SSR 与搜索响应，记录无缓存、无统一超时、全供应商等待和图片双段中转证据，并补充分层测量与缓存降级建议
- **v0.4.3** 2026-07-15 — 补充 MallGoGo 带宽之外的加强项：部署一致性、压缩与 HTTP/2、CDN、外部 API 降级、可观测性、发布回滚、Ubuntu 20.04 ESM 与凭证安全
- **v0.4.2** 2026-07-15 — 为 MallGoGo 增加公网带宽容量方案：先以 10 Mbps 临时 A/B 验证，无 CDN 时从 20 Mbps 起步，并建立 CDN 后源站带宽与扩容判断标准
- **v0.4.1** 2026-07-15 — 确认 MallGoGo 线上域名为 `www.cel-mall.com`，识别线上 Nuxt 与本地 Next.js 构建不一致，并补充静态资源未压缩、HTTP/1.1 与 3 Mbps 带宽的实测结论
- **v0.4.0** 2026-07-15 — 新增 `mallgogo-server` 子项目，完成 MallGoGo 本地快、ECS 线上慢的首轮性能分析，并建立分层诊断 Runbook 与优化路线图
- **v0.3.0** 2026-07-15 — 新增 `ssl` 子项目，整理 `ceccsl.com` 通配符双证书、自动续期、Nginx 站点、DNS 状态边界和新子域名部署流程
- **v0.2.1** 2026-07-15 — 将公开共享对话“服务器硬盘清理建议”精简并归档到 `google-otwms`，补充 UAT 磁盘监控解释、SSH 公钥认证诊断和安全排查流程
- **v0.2.0** 2026-07-15 — 新增 `google-otwms` 子项目，整理 GCP 环境总览、生产/UAT SSH 与巡检手册、磁盘事故记录及巡检工具路线图
- **v0.1.0** 2026-07-15 — 建立个人工作管理与长期协作记录体系，包含入口、总览、迭代日志、开始前规则、运行手册、流程索引、专题规范和记录模板

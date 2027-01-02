# LmDesk 定时任务移植到 lingmeng 详细方案

> 状态：方案文档，未开工。本文基于三边代码实核：LmDesk（`~/workspace/lmdesk/`）、lingmeng 后端（`~/workspace/lingmeng-repo/`）、前端（本工程）。结论先行：**能移植，且不推翻现有调度器**。做法是给现有 111 个代码任务补一层「任务中心治理」（执行记录落库、cron、在线改配置、历史/日志/健康、通知、审批），再新增「可配置流水线任务」承接 LmDesk 的编排能力。分五批，每批可独立上线。

---

## 一、LmDesk 定时任务全功能盘点

LmDesk 的定时任务是它最强的模块之一，分两层：旧单动作任务（sql/script/transfer/check/backup/remind/sync）与主力**流水线任务**（多目标、多步骤编排）。另有无人值守 Worker 在 GUI 关闭后继续执行。

### 1.1 任务类型（35 个动作）

动作注册表逐个登记参数 schema、兼容目标、只读/危险等级、限制，执行层全有真实分支、无占位：

| 类别 | 动作 |
|---|---|
| 命令 | local_command、ssh_command（sudo）、docker_command、terminal_script、script |
| 数据库 | sql、backup_db（轮换/表选择）、sync、cleanup_data（限行删除）、slow_query |
| 文件 | transfer（SFTP/FTP/本地）、compress、decompress、cleanup_files、disk_cleanup_safe |
| 巡检 | disk_analysis、health/check、cert_check（真 TLS）、patrol、redis_bigkeys、port_probe |
| 运维/网络 | restart_service、url（断言/SSRF 拦截）、dns（变化检测） |
| 通知 | notify/remind、report |
| 流程 | approval、condition（表达式）、loop（≤100 项）、subtask（递归≤5） |
| 脚本 | js_script（node）、python（python3） |
| 备份 | backup |

### 1.2 触发方式

**时间调度**：interval（锚点网格不漂移）、daily、weekly、cron（自研解析 5/6 段，支持月份/星期英文、dom/dow 或语义、`@daily` 等别名）、once（跑完自动禁用）；IANA 时区按墙钟求解（DST 不存在时刻顺延、重复时刻取第一次）；附加生效窗口、星期过滤、确定性 jitter（重启不重复抖动）。

**事件触发器 8 类**：time / file（mtime:size 签名轮询+防抖）/ conn（连接上下线、延迟阈值回滞）/ metric（cpu/内存/磁盘阈值+持续时长）/ feed（任务失败、磁盘满、告警）/ webhook（本机监听、token 校验、event_id 去重）/ heartbeat（外部 ping 超时告警）/ manual；统一 cooldown 防抖。另有**跨任务依赖触发**（上游 success/failure/always 启动下游，保存时环检测）。

### 1.3 编排

- 线性模式：顺序执行，同 parallel_group 并发，每步 condition 按上一步成败决定跑/跳过。
- DAG 模式：边条件 success/failure/always，汇合策略 all/any，不满足节点 skipped；环/悬空边明确拒绝不降级。
- 多目标：每步对多目标独立执行独立结果，目标并发、分批、令牌桶限速。
- 回滚/补偿：失败时已完成步的 rollback 逆序串行执行。
- 资源锁 lock_key、全局并发信号量。
- 变量体系：全局 < 任务 < 触发 extra < 内置；`{{expr}}` 模板渲染、表达式、过滤器；步骤输出 extract（json_path/regex/首行/header）供后续步用；标密变量加密分离存、只留引用。

### 1.4 调度治理（核心强项）

- 每 5 秒 tick 枚举计划 slot，保留 scheduled_at 身份；**occurrence 原子登记**（主键 schedule_id+scheduled_at）防重跑，崩溃恢复未派发重派、已派发落 unknown 不重跑。
- 错过策略：skip / run_once / run_all（上限 100）；睡眠恢复、slot 陈旧都按错过策略处理。
- 防重入：skip_if_running / queue（持久化队列）/ allow_parallel；队列租约领取、ack 删行、失败 30 次进 dead-letter。
- 运行租约心跳（120s 租约、30s 心跳）。
- 启动门禁：维护窗口、安静时段、每日配额，命中落 cancelled 记录+审计；等待后复查禁用/删除状态，绝不派发第一步。

### 1.5 重试

- 步骤级自动重试：retry_count≤10、指数退避封顶 300s，只重试未成功可重试目标，每目标稳定幂等键。
- **生效分类**（安全口径）：pre_dispatch_failure / confirmed_no_effect 可重试；confirmed_applied 不重试防重复写；unknown_effect 只有只读或显式 idempotent 才重试，非幂等写停住对账。超时同理。
- 手动重试：新记录 attempt+1 parent 链；只重试失败步骤的失败目标；历史输入回放。

### 1.6 历史、日志、健康、通知、审批

- 历史：运行记录含 trigger/状态/起止/耗时/逐步逐目标 output/error（截断+脱敏）；日历视图、下次 N 次预览。
- 健康分：最近 100 条算 0–100 分（成功率+连续失败+耗时稳定性）、趋势、7 天热力图、失败聚类。
- 通知：成功/失败/连续失败 N 次，渠道 feed/toast/系统通知/webhook/email（自研 SMTP），模板变量。
- 审批步：运行暂停等审批，批准凭 resume 续跑（改过步骤拒绝按旧下标继续），拒绝整线 failed；危险动作预授权门禁；危险分级 0–3。
- 审计：保存/删除/跳过/触发/审批/执行全落 audit_log 链式哈希。
- 导入导出（剥密钥、导入落 disabled 草稿）、模板 14 个内置、dry-run（校验+变量预览+未来 5 次时间）、版本留 20 版可回滚、回收站留 50 条。
- 无人值守 Worker：独立二进制 + 系统调度单元 + 逐任务授权（绑定版本哈希、改版失效）。

关键代码：`crates/lm-core/src/task_center.rs`（模型）、`schedule_logic.rs`（cron/变量/健康）、`schedule_queue.rs`（队列租约）、`src-tauri/src/commands/schedule*.rs`（调度/执行/重试/门禁/通知/触发器）、`frontend/src/components/schedule/*`。

---

## 二、lingmeng 现有定时任务现状

### 2.1 调度机制：自研间隔调度器 + asynq 队列，两套并存

- **定时调度自研**（`src/pkg/infra/task/`）：Job 接口 `Name()/Interval()秒/Run(ctx)`，可选 CalendarJob 墙钟触发（全仓仅自动更新一个，每日凌晨 2 点）。每任务一个 goroutine + ticker。**不支持 cron 表达式**（robfig/cron 只是 asynq 间接依赖，无直接引用）。
- **注册写死代码**：`src/tasks/register.go` 共 111 处 Register，新增任务改代码重新部署，后台不能新建。
- 配置在 YAML `task:` 段：总开关、run_on_start、每任务可覆盖 enabled/interval/timeout/lock；改配置重启生效，后台无编辑接口。
- 治理已有：单次超时默认 600s、panic 恢复、同任务重入跳过、Redis 分布式锁默认开（`task:lock:<name>`）。
- **调度层无失败重试/退避**，失败记日志计数等下周期；重试靠业务自理（outbox 状态机、DLQ）。
- 暂停/恢复纯内存，重启失效；配置禁用任务不能手动触发。
- **asynq 异步队列**（Redis）：事件驱动、延迟投递、默认重试 3 次、死信归档，8 类消费者（通知/外卖/跑腿/派单/AI/推荐/智能热度/媒体解析）。不做周期调度。

### 2.2 已有任务清单（111 个，含条件注册）

系统运维/资金 27（日志清理、对账、提现同步、分账、待支付关单等）、微信 token 刷新 2、openstream 5、审核 1、用户 6、事件/流程 4、搜索/链接 3、活动 7、商城 10、通知 6、笔记/圈子 12、推荐 10、消息 2、优惠券 4、AI 8、智能热度 2、其他 2。周期从 5 秒到 30 天。另有 3 个已定义未注册的死代码任务（comment 2、groupbuy 1）。

### 2.3 执行记录与接口

- **无数据库执行记录表**：只有 Redis 累计计数器（total/success/failure/last_run_at）、进程内内存监控（最近状态/耗时/连续失败/最近错误，重启清零）、Prometheus+文件日志。看不到历史每一次明细，无法按时间查。
- admin 接口 4 个：`GET /api/system/tasks` 列表、`POST /api/system/tasks/:name/run|pause|resume`，权限码 `monitor.task:read/write`，平台级。手动触发同步阻塞执行，HTTP 超时 30 分钟。
- 缺：改周期/启停配置、执行历史、批量操作、任务详情（last_error/耗时内存里有但接口没透出）。

### 2.4 前端页现状

- 监控菜单定时任务页 `pages/monitor/tasks.uvue`（247 行）：页头统计、4 统计卡、执行次数柱状图、10 列表格，操作立即执行/暂停/恢复（挂权限码 `monitor:tasks:run/pause/resume`）。
- **全演示数据**：12 条内联写死、camelCase 自造字段（intervalSec/runCount/lastRunAt 字符串时间）、刷新是假的、写操作本地回写+toast、无 onMounted 取数、无 api 导入、无双模式分流。`api/modules/monitor.uts` 是空占位。
- 另有任务菜单 `pages/task/task.uvue`（`/scheduler/task`，带增删改）与本页数据互不相通，移植时要合并口径。
- 一处不一致：权限登记本页 platform 级，壳子菜单范围过滤口径却是 both，对接时统一。

---

## 三、差距对照（移植要补什么）

| 能力 | LmDesk | lingmeng 现状 | 移植动作 |
|---|---|---|---|
| cron 表达式 | 5/6 段+别名+时区 | 无（仅间隔+1 个墙钟） | 引入 robfig/cron（已在依赖树）或移植解析逻辑 |
| 任务定义 | 后台可建可改、版本/回收站 | 代码写死、YAML 配置 | 任务定义落库，在线改周期/启停 |
| 执行历史 | 逐步逐目标全记录 | Redis 计数+内存 | 执行记录表落库 |
| 重试 | 步骤级+生效分类+幂等键 | 调度层无 | 任务级重试策略+退避，先做整任务重试 |
| 编排 | DAG/并行/回滚/子任务/变量 | 无 | 流水线任务类型（新） |
| 事件触发 | 8 类触发器+依赖触发 | 无（asynq 事件另算） | webhook/heartbeat/依赖先行 |
| 通知 | 多渠道+连续失败 | 无 | 接现有通知中心 |
| 审批 | 审批步+预授权+危险分级 | 无 | 写操作任务审批 |
| 健康分 | 评分/趋势/热力/聚类 | 无 | 基于执行记录派生 |
| 防重 | occurrence 原子登记+租约 | Redis 锁+重入跳过 | occurrence 表补强多实例 |
| 错过策略 | skip/run_once/run_all | 启动补跑开关 | 按任务配置 |
| 导入导出/模板/dry-run | 全套 | 无 | 后期批次 |

---

## 四、移植映射设计

### 4.1 总体原则

1. **不推翻现有调度器**：111 个代码任务继续跑，新治理层包在外面（记录、配置覆盖、cron、重试、通知）；流水线是新增任务类型，与代码任务同表同中心管理。
2. **字段直接真实名不映射**（用户定版）：后端表字段与接口字段同名 snake_case，前端页面字段直接改成后端原名，演示数据同形，双模式共用一份类型；缺字段后端补返回，不写映射层。
3. **缺接口改后端**：本文接口清单即后端要新增/扩展的清单，前端缺交互前端补，不删功能。
4. 权限沿用平台级：读 `monitor.task:read`、写 `monitor.task:write`，新增审批码 `monitor.task:approve`；区域负责人不可见（与现登记一致，菜单口径同步修正）。

### 4.2 后端表结构（新增 5 表）

```text
task_schedules          任务定义（代码任务同步登记 + 流水线任务）
  id, name(唯一键, 代码任务即 Job.Name), title, kind(code|pipeline),
  cron_expr, interval_seconds, run_at, timezone,
  enabled, paused, timeout_seconds, lock_enabled, lock_ttl_seconds,
  retry_count, retry_backoff_seconds, missed_policy(skip|run_once|run_all),
  overlap_policy(skip_if_running|queue|allow_parallel),
  notify_on_failure, notify_consecutive, danger_level,
  spec_json(流水线定义, 代码任务为空), version, deleted_at(回收站),
  last_run_at, next_run_at, created_at, updated_at, created_by

task_runs               执行记录
  id, schedule_id, name, trigger(schedule|manual|webhook|heartbeat|dependency|retry),
  status(queued|running|paused|completed|partial|failed|cancelled|unknown|skipped),
  scheduled_at, started_at, finished_at, duration_ms,
  attempt, parent_run_id, error, detail_json(逐步逐目标结果), log,
  instance_id, created_at

task_occurrences        计划时刻原子登记（防多实例重跑）
  schedule_id, scheduled_at, status, run_id, owner_token, dispatch_state
  主键 (schedule_id, scheduled_at)

task_run_queue          排队（overlap=queue 时）
  id, schedule_id, occurrence_id, trigger, queued_at,
  claim_token, claimed_at, lease_until, attempts

task_schedule_versions  版本历史（留 20 版）
  id, schedule_id, version, spec_json, created_by, created_at
```

审计走现有操作审计，不新建表；密钥类变量走现有配置加密，不进 spec_json 明文（只留引用）。

### 4.3 后端调度器改造

- 现 Manager 增加：cron 触发（robfig/cron 解析，下次时间计算）、任务定义从 `task_schedules` 读配置覆盖（周期/启停/超时/锁/重试/错过策略），代码任务启动时 upsert 登记进表（name 为键，配置以表为准、YAML 作首次默认值）。
- 每次派发：occurrence 原子登记 → 写 task_runs(queued) → 执行 → 回写状态/耗时/错误/日志；崩溃恢复时已派发未完成落 unknown 不重跑（借 LmDesk 口径）。
- 重试：整任务级 retry_count+指数退避（封顶 300s），只对失败且未确认生效的重试；代码任务默认 retry_count=0 保持现行为，逐个任务评估开启（对账/分账类幂等性逐个确认，见风险）。
- 错过策略：启动/长停后按 missed_policy 处理，默认 skip（现行为），自动更新类保持墙钟。
- 通知：失败/连续失败 N 次走现有通知中心（站内+推送+邮件按现有渠道），不自研 SMTP。
- 手动触发改异步：立即返回 run_id，前端轮询/看记录，不再 HTTP 阻塞 30 分钟；保留同步等待可选参数兼容旧调用。
- 流水线执行器（新）：步骤串行/parallel_group 并发、condition、变量渲染与 extract、回滚、审批步暂停续跑；动作集按 lingmeng 业务裁剪（见 4.5），不搬 SSH/Docker/本地命令（服务器端无此场景且危险）。

### 4.4 接口清单（后端新增/扩展）

```text
GET    /api/system/tasks                 列表（扩展：cron/下次/健康分/最近错误/分页筛选）
GET    /api/system/tasks/:name           详情（含 spec、版本）
POST   /api/system/tasks                 新建流水线任务
PUT    /api/system/tasks/:name           改配置/定义（周期/启停/重试/通知/spec）
DELETE /api/system/tasks/:name           删除（流水线进回收站；代码任务只可禁用）
POST   /api/system/tasks/:name/run       手动执行（异步返回 run_id）
POST   /api/system/tasks/:name/pause|resume
GET    /api/system/tasks/:name/runs      执行历史（分页/状态筛选）
GET    /api/system/task-runs/:id         运行详情（逐步日志）
POST   /api/system/task-runs/:id/retry   重试（新记录 attempt+1）
POST   /api/system/task-runs/:id/cancel  取消
POST   /api/system/task-runs/:id/approve 审批通过/拒绝
GET    /api/system/tasks/:name/next-runs 下次 N 次预览
POST   /api/system/tasks/dry-run         校验+预览不执行
GET    /api/system/tasks/health          健康分汇总
POST   /api/system/tasks/import          导入（落 disabled 草稿）
GET    /api/system/tasks/export          导出（剥密钥）
POST   /api/system/tasks/webhook/:name   webhook 触发（token 校验）
POST   /api/system/tasks/heartbeat/:name 心跳上报
```

### 4.5 流水线动作集（按 lingmeng 裁剪）

保留与业务相关的：调用已有代码任务（subtask 语义）、HTTP 请求（url，SSRF 拦截）、SQL 只读查询、通知（notify/report）、条件（condition）、循环（loop）、审批（approval）、等待（delay）、智能热度/通知/商城等业务动作（逐个接现有 service）。不搬：本地命令、SSH、Docker、文件清理、脚本执行（服务器任意命令执行风险，且与现有运维方式冲突）；确有需要走审批+预授权单独评估。

### 4.6 前端任务中心改造

- 页面：监控菜单定时任务页升级为任务中心，与任务菜单 `/scheduler/task` 合并为一页（旧路由跳转新页），消除两页数据不通。
- 字段全改后端原名：`name/title/kind/cron_expr/interval_seconds/enabled/paused/timeout_seconds/lock_enabled/last_run_at/next_run_at/run_count/success_count/failure_count/last_error/health_score` 等，演示数据同形重写 12 条；id/雪花 ID 字符串；时间后端原始形态、展示层格式化。
- 功能补齐：状态/关键词/类型筛选（真过滤）、新建/编辑流水线（步骤编辑器：串行/并行组/条件/重试/审批）、执行历史抽屉（逐步日志）、健康分卡、失败通知配置、导入导出、dry-run 预览、下次运行预览、批量启停。
- 双模式：`api/modules/monitor.uts` 落真实方法，页面 `isApiMode()` 分流，演示模式保留同形模拟数据零请求；权限码与后端对齐（`monitor.task:read/write/approve`），菜单范围口径修正为 platform。
- 统计卡/图表保留现形态，数据改真实聚合（执行次数前 8、成功率、健康分分布）。

---

## 五、分批计划

| 批 | 内容 | 后端 | 前端 | 验收 |
|---|---|---|---|---|
| 1 治理底座 | 执行记录落库、任务定义表+代码任务登记、列表/详情/历史接口、手动触发异步 | 5 表中前 3 表、Manager 改造 | 页字段改真实名、接列表/历史、双模式 | 真实账号看 111 任务真实计数与历史 |
| 2 配置在线化 | cron、在线改周期/启停/超时/锁、错过策略、重试退避、失败通知 | cron 解析、配置覆盖、通知接通知中心 | 编辑弹窗、cron 校验与下次预览 | 改周期不重启生效、失败收到通知 |
| 3 健康与运维 | 健康分、日历、下次 N 次、批量操作、导入导出、回收站/版本 | 健康派生、导入导出 | 健康卡、日历视图、批量栏 | 健康分与历史对得上 |
| 4 流水线 | spec 定义、执行器（串/并行/条件/变量/回滚/审批）、动作集首批 | 执行器+审批续跑 | 步骤编辑器、dry-run、审批卡 | 一条真实流水线跑通含审批 |
| 5 事件触发 | webhook/heartbeat/依赖触发、dead-letter 查看 | 触发器运行时 | 触发器配置、队列查看 | 外部 webhook 触发成功 |

每批：后端先行（改 lingmeng 仓库、同步测试服验证接口真实返回、8080 不动、不打包），前端随后只推 Git；演示模式全程可用。

---

## 六、风险与兼容

1. **多实例防重**：现靠 Redis 锁，occurrence 表再加一层原子登记；两层并存，锁获取失败跳过本轮的现行为保留并在记录里落 skipped 原因（现注释与实现不符处一并修正）。
2. **重试风暴/重复写**：对账、分账、提现、关单类任务重试前逐个确认幂等性，默认 retry_count=0；退避封顶+连续失败熔断通知；unknown 状态不自动重试。
3. **长任务**：手动触发异步化后前端轮询；超时默认 600s 不变，流水线步超时单独配；取消只在步间/目标间拦截，已派发写落 unknown 供核对（借 LmDesk 口径）。
4. **时区**：cron 按任务 timezone 墙钟求解，默认 Asia/Shanghai；间隔任务保持锚点不漂移；next_run_at 统一存 UTC、展示转本地。
5. **现有任务兼容迁移**：代码任务首次启动 upsert 登记，YAML 配置作默认值种入表，之后以表为准；YAML 保留作兜底一版，下一版再议移除。暂停状态落库，重启不再失效（行为变化需知会：以前重启自动恢复的任务将保持暂停）。
6. **记录量**：高频任务（5 秒级）一天 1.7 万条记录，需保留期清理（默认成功记录留 30 天、失败留 90 天，清理本身做成代码任务）+ 按 schedule_id+started_at 索引；列表计数走聚合缓存不全表扫。
7. **安全**：流水线不开放任意命令/SQL 写；spec 里密钥只留引用；导入落 disabled 草稿剥授权；webhook token 校验+去重；审批码独立授权。
8. **asynq 不动**：事件队列与定时中心分工不变，流水线动作可投递 asynq 任务，记录里关联 job id。

---

## 七、待拍板项

1. 流水线动作集首批范围（建议：调代码任务/HTTP/通知/条件/循环/审批/等待，业务动作后加）。
2. 失败通知渠道（建议接通知中心站内+邮件，连续失败 3 次触发）。
3. 执行记录保留期（建议成功 30 天/失败 90 天）。
4. 暂停落库的行为变化是否接受（重启保持暂停）。
5. 任务菜单旧页 `/scheduler/task` 合并后是否保留入口跳转。

# AI Agent 全工具真实对话测试与后台功能覆盖矩阵

> 基线：后端 lingmeng HEAD df87deaf，前端 lingmeng-pro-x-uniappx HEAD cc009c3。
> 测试方式：测试服接口模式，SSE `POST /api/v1/admin/ai-assistant/chat/stream` 真实模型对话；
> 只读 action 合并同类提问批量触发；写 action 只验审批卡（pending_action）承接，随后调用
> cancel 取消，未真执行。账号口令不写入本文档。

## 一、现有管理员工具清单（补齐前）

10 个工具、41 个启用 action、6 个禁用 action（disabled 不发放）。

| 工具 | 启用 action | 禁用 |
|---|---|---|
| admin_overview | region、todos、coupon_stats | groupbuy_stats、lottery_stats、promotion_stats |
| admin_users | search、detail、login_logs | — |
| admin_content | notes、reports、comments、circles、topics、announcements、sensitive_words | — |
| admin_commerce | orders、merchants、coupon_logs、riders | withdraw_queue |
| admin_reviews | merchant_queue | — |
| admin_ai | usage、smartheat、call_logs | — |
| admin_system | region_config、export_tasks | health、mcp |
| admin_chart | render | — |
| admin_moderate（写） | mute、ban、review_content、note_pin、note_feature、note_offline、report_handle、circle_review、merchant_review | — |
| admin_operate（写） | send_announcement、smartheat_pause、coupon_issue、offline_announcement、topic_create、topic_rename、topic_disable、sensitive_word_add | — |

## 二、现有 action 真实对话测试统计（2027-01-02 第一批）

### 只读 24 个：24/24 工具调用成功

| 批次提问 | 触发 action | 结果 |
|---|---|---|
| 区域概览+待办+优惠券统计 | region、todos、coupon_stats（附带 chart×2） | 成功 |
| 搜用户+详情+登录日志 | search、detail、login_logs | 成功 |
| 笔记+举报+评论 | notes、reports、comments | 成功 |
| 圈子+话题+公告+违禁词 | circles、topics、announcements、sensitive_words | 工具成功；最终回复被内容安全审核拦截（违禁词原文回显触发） |
| 商城/外卖/跑腿订单 | orders×3 | 成功（外卖 0 条如实返回） |
| 商家×2+券记录+骑手 | merchants×2、coupon_logs、riders | 成功 |
| 商家审核队列+AI 用量+智能热度+调用日志 | merchant_queue、usage、smartheat、call_logs | 成功 |
| 区域配置+导出任务+柱状图 | region_config、export_tasks、render | 成功 |

### 写 17 个：12 个审批卡验证通过，4 个无队列未发起，1 个被拒

| action | 结果 |
|---|---|
| mute、ban | 审批卡正常，已取消 |
| note_feature、note_offline、report_handle、note_pin（重试后） | 审批卡正常，已取消 |
| send_announcement、topic_create、topic_rename、topic_disable、coupon_issue、sensitive_word_add（重试后） | 审批卡正常，已取消 |
| review_content、circle_review、merchant_review、smartheat_pause | 无待审队列/计划已暂停，模型正确说明未发起（预览路径未验） |
| offline_announcement | 两次被系统拒绝「没有找到这条公告」，标题正文逐字一致仍匹配失败，属 bug 待修 |

### 模型行为问题（AI 说做到但没调工具）

- note_pin 首次：口头声称已提出置顶，实际无工具调用、无审批卡；明确要求调用写工具后成功。
- sensitive_word_add 首次：只查了违禁词就声称「现在提交」，无写工具调用；重试成功。
- 缺失能力探针（发邮件/邮箱配置/上传小程序/7 天订单趋势/提现队列/系统健康/改系统配置）：
  模型如实说明无工具、拒绝编造逐日数据，符合预期；这 7 项即本次补齐重点。

## 三、后台功能全集对照与缺失矩阵（补齐前）

后台前端 259 页、后端权限目录 556 码 / 29 模块。按功能域对照：

| 功能域 | 后台页面/接口 | AI 现状 | 缺失 |
|---|---|---|---|
| 运营概览/待办 | dashboard、monitor/stats | region、todos | 按天趋势聚合（后端已有 7 天 trends，工具未返回）、自定义天数/指标趋势 |
| 商城 | mall 23 页（商品/分类/品牌/订单/售后/库存/运费/支付） | orders、merchants | 商品、分类、售后、结算、秒杀、促销、统计、商品上下架、商家暂停 |
| 外卖 | takeout 商家/商品/订单/佣金/区域配置 | orders、merchants | 商品、分类、收益、区域配置、订单退款/关闭 |
| 跑腿/自定义表单 | errand 模板/订单/区域配置 | orders | 模板列表、区域配置 |
| 区域 | region 11 页 + 各域区域配置 | region_config（仅 AI 配置） | 区域列表/新建/编辑、各域区域配置读写、换区审核、等级特权、用户标签 |
| 用户 | user 21 页 | search、detail、login_logs、mute、ban | 会员套餐、身份认证、资料审核、签到、等级、关系、拉黑、学校、强制下线、余额/积分调整 |
| 内容 | content 20+ 页 | notes、reports、comments、circles、topics、announcements、违禁词 | 闲置、组局、评选、圈子分类、入圈申请、表情包、虚拟权益、评分、匿名、话题活动/PK |
| 财务 | finance 6 页 | 无（withdraw_queue 禁用） | 提现队列/审核、余额流水、积分流水、资金交易、发票、分账 |
| 通知 | notification 16 页 | announcements、send/offline_announcement | 通知记录、事件模板、编排、链路追踪、推送配置、流配置/接入点/回调/死信 |
| 系统设置 | system 20+ 页 | sensitive_words、export_tasks | 邮箱配置读写、发邮件、测试邮件、小程序上传/状态、系统配置、网站信息、MCP、缓存、库表治理、系统更新、公众号、文件中心 |
| AI 中台 | ai 11 页 | usage、smartheat、call_logs、smartheat_pause | 供应商、模型、场景路由、Prompt、配额、风险审核、洞察、结果缓存、智能热度机器人/计划/任务明细与操作 |
| 平台推广 | promotion 4 页 + coupon 13 页 | coupon_stats、coupon_logs、coupon_issue | 推广员审核、邀请记录、推广配置、抽奖、券模板/活动/审批/漏斗、拼团 |
| 监控 | monitor 19 页 | 无（health 禁用） | 系统健康、审计日志、在线用户、定时任务、接口指标、运行时、缓存、搜索索引、对账 |
| 工具 | tools/链接解析、workflow、notice | 无 | 链接解析、导出任务创建 |

## 四、补齐计划

1. 趋势：admin_overview 增 trend action（指标×天数按天聚合）+ region 返回已有 trends。
2. 启用禁用项：withdraw_queue、health、mcp、groupbuy_stats、lottery_stats、promotion_stats。
3. 新增只读工具：admin_finance、admin_marketing、admin_region、admin_notify、admin_monitor；
   扩 admin_ai、admin_system、admin_content、admin_users、admin_commerce。
4. 新增写工具 admin_config（超管级）：发邮件、测试邮件、邮箱配置修改、小程序上传/预览、
   系统配置修改、网站信息修改等；admin_operate 扩区域/用户/商家/财务审核等业务写操作。
   全部走审批卡 pending_action，权限码与后端目录对齐，区域收敛。
5. 前端 toolCardMeta 补新工具/新 action 中文名与图标。
6. 补完逐个真实对话复测，更新本文档统计表。

## 五、补齐后复测统计（2027-01-02 第二批，测试服真实模型 SSE 对话）

补齐后管理员层共 **17 个工具、约 185 个 action**（只读 13 工具 + 写 4 工具；
原 6 个禁用项全部启用）。写操作一律只验审批卡承接后取消，未确认执行的
不产生真实变更；下表「真执行」仅指带标记数据的公告发送/下线端到端验证。

### 只读：全域覆盖成功

| 域 | 覆盖 | 结果 |
|---|---|---|
| 趋势 | 近 7 天订单/新用户逐日聚合 + 折线图渲染 | 成功，模型不再拒绝编造 |
| 财务 | 提现队列、余额/积分流水、资金交易、充值、发票、分账、提现配置、商家结算 | 成功 |
| 营销 | 券模板/活动/补贴审批/核销/券包、抽奖三件套、推广员/佣金/配置、拼团团队/套餐 | 成功 |
| 区域 | 区域列表、换区审核、等级特权、用户标签、13 类区域配置 | 成功（外卖配置表名误写已修） |
| 通知 | 记录/模板/编排/链路/移动推送/Web Push/微信模板/开放流四件套/官方机器人 | 成功 |
| 监控 | 健康、审计、动态、对账、内容链接、文件、媒体/MCP/解析任务 | 成功 |
| 系统 | 邮箱配置、小程序状态/设置、网站信息、系统配置（密钥脱敏）、MCP Key、更新、库表、授权、公众号粉丝、权限模板、富文本 | 成功 |
| AI 中台 | 供应商/模型/路由/Prompt/配额/风险/缓存/智能热度机器人计划任务/洞察 | 成功 |
| 用户体系 | 会员、认证、资料审核、签到、等级、关注、拉黑、学校、补签卡、任务、头像库、指定地址 | 成功 |
| 商城/外卖/表单 | 商品/分类/售后/秒杀/促销/卡密/运费/菜品/表单模板/统计订单 | 成功 |
| 内容社区 | 闲置、组局、评选、圈子分类成员、表情包、权益、评分、匿名身份、话题 PK/活动、会话 | 成功 |

### 写操作：审批卡验证

| 结果 | action |
|---|---|
| 审批卡通过（取消未执行） | 原 12 个 + email_config_update、mp_settings_update、mp_install_ci、site_info_update、cache_flush、system_config_update、region_create、region_update、region_toggle、user_force_logout、balance_adjust、points_adjust、smartheat_emergency_stop、export_create、offline_announcement（修复后） |
| 真执行端到端 | send_announcement 发送带标记公告 → offline_announcement 下线，整组删除 |
| 预览拒绝承接（前置未满足） | send_email、send_test_email（测试服邮箱未配置，未真发）；mp_upload、mp_preview（上传密钥/appid/CI 未就绪，未真上传） |
| 无队列未验预览 | review_content、circle_review、merchant_review、smartheat_pause、withdraw_reject、withdraw_complete、invoice_issue、invoice_reject、review_decide、dlq_replay（队列为空，模型正确未发起） |

### 本批修复的真实缺陷

1. **工具发放截断**：AdminPolicy.MaxTools=10 按注册顺序截断，超管拿不到
   监控/通知/图表/写工具，提至 20。
2. **公告下线找不到**：广播直写通知源表绕过管理索引，列表可见但下线
   计数为 0。dispatch 单发/批量补写管理索引，下线计数对存量自愈回填。
3. **region_id 参数被剥离**：引擎把 region_id 当身份参数剥离，
   region_update/region_toggle 改用 target_region_id。
4. **平台管理员公告范围**：下线按全域匹配整组，区域负责人仍强制本区。

### 模型行为问题（仍需提示词约束）

- 偶发口头声称已提交但未调用写工具（note_pin、sensitive_word_add、
  region_create、region_toggle 首轮），明确要求实际调用后均成功；
  提示词已强调不能只用文字声称已提交。

### 未开放范围（有意保留）

改账号权限授权、删数据、改价/改佣金等高危操作不开放 AI 控制；
密码/密钥/证件/支付凭证永不进工具结果，密钥类只报是否已配置。

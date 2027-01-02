# API 请求层

接口对接基础层，移植自灵萌主项目 admin 分包的请求实现（`uniapp/api/` + `uniapp/utils/network/request.uts` + `uniapp/utils/auth/`），基于官方 `uni.request` / `uni.uploadFile` / `uni.downloadFile` 封装。

## 结构

```
api/
├── config.uts        后端地址（默认测试服 80 反代 18000，storage lm_api_base 可切换）与 /api/v1 前缀拼接
├── types.uts         请求/响应/上传下载类型
├── auth.uts          token 存储（lm_token 等）、401 刷新续期、错误类型、跳登录
├── request.uts       请求核心：拦截器、超时分级、GET 重试、loading 计数、toast 去重、上传下载
├── client.uts        已装拦截器的客户端：注入 token、解包 {code,message,data}
├── session.uts       真实登录全链路，衔接 utils/scope.uts 范围框架与权限存储
├── index.uts         统一出口
└── modules/
    ├── auth.uts      验证码/登录/刷新/资料/我的权限/权限目录/退出（已对接）
    ├── region.uts    区域管理 11 页真实调用（已对接，见下）
    ├── file.uts      文件上传（已对接）
    ├── content.uts   社交圈子 13 页真实调用（已对接，见下）
    ├── user.uts      用户体系 20 页真实调用（已对接，见下）
    ├── system.uts    链接解析 1 页真实调用（已对接，见下）
    └── mall/finance/notice/monitor/ai.uts
                      业务域占位（待对接，文件头注明对照来源，不写假数据）
```

## 约定

- 业务路径不带前缀：`api.get('/admin/me/permissions')` 自动补 `/api/v1`。
- 响应统一解包：`code` 为 0/200 返回 `data`；401 先 refresh 续期重试，失败清登录态跳登录页；403 由页面承接提示，请求层不重复弹。
- 错误 toast 只弹一处：默认请求层弹，页面要自己弹传 `showError: false`。
- 雪花 ID 全程字符串，不要转 `number`（scope 区域 id 的 number 限制见 `session.uts` 文件头）。
- 长任务（AI、导出）传 `timeoutTier: 'long'`，上传自动 120s。
- 换后端地址：`setHttpBaseUrl('http://...')` 或写 storage `lm_api_base`，传空恢复默认测试服。注意测试服 IP:80 是静态站不是后端，8080 不要动。
- 登录页按模式分流（见下）。

## 双模式（演示 / 接口）

同一份代码两种部署，切换不改页面代码：

| | 演示模式 demo（默认） | 接口模式 api |
|---|---|---|
| 数据 | 全模拟数据 | 已对接走真实接口，未对接页仍演示数据 |
| 请求 | 零请求（请求层硬拦截） | 真实请求（baseURL/token/401 刷新/统一解包） |
| 登录 | 演示账号预填（super/123456 等） | 真实账号+后端验证码，可切演示账号兜底 |

切换方式（优先级 URL > storage > 配置默认值）：
1. 部署定版：改 `api/config.uts` 的 `DEFAULT_APP_MODE` 为 `'demo'` 或 `'api'` 后重新部署（GitHub Pages 现为 demo）。
2. 运行时覆盖：URL 加 `?mode=api` / `?mode=demo`，或 storage 写 `lm_app_mode`（`setAppMode('api')`），刷新生效，联调免改代码。模式参数会写入 storage 保留，登录 `reLaunch` 丢查询串也不回落。
3. 开发直达（仅本地/内网预览主机，生产域名无效）：`?dev=1` 演示免登录直达，可带 `&page=/pages/xxx` 指定目标页；`?mode=api&token=<令牌>` 携带 token 直接进入走真实接口，token 无效 401 回登录页。详见根 README「开发直达参数」。
4. 后端地址：默认测试服 80 反代 18000，storage `lm_api_base` 覆盖（见 config.uts）。

已对接范围（如实）：登录主链路（验证码/登录/刷新/资料/我的权限/退出）、文件上传、区域管理 11 页（区域管理/地址区域配置/用户区域配置/闲置区域配置/等级特权/登录轮播/换区审核/评分区域设置/用户标签/AI 区域配置/服务表单区域配置，配置页按已配置行与区域全集拼行、未配置即内置默认关不回退平台，含从平台复制/删除区域配置/批量操作）、工具链接解析 1 页（解析/服务状态启停/依赖安装/抖音凭证/电报配置/缓存/用量/激励广告）、社交圈子 13 页（笔记/热度日志/圈子分类/入圈申请/话题/话题 PK/话题活动/评选活动/匿名管理/表情包/虚拟权益/评分分类/评分管理，列表/详情/写操作/批量/删除，字段直接用后端真实名、演示数据同结构）、用户体系 20 页（用户管理/关系/拉黑/签到/补签卡/用户任务/任务定义/等级/资料审核/身份认证/会员套餐/学校名录/随机头像/群聊私信/官方机器人/指定地址/收货地址/课程表开通/学期节次/班级课表，同口径）。其余业务域 modules 为占位，未对接页面接口模式下保持演示数据，不要当已接接口。

并行开发规范：新接口先在 `api/modules/` 对应域加方法（业务路径不带 /api/v1 前缀）；页面取数按 `isApiMode()` 分流——接口模式调 api、演示模式用现有模拟数据，两条路都保留；禁止页面直调 uni.request；雪花 ID 全程字符串。

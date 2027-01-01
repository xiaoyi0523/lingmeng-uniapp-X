<div align="center">

# Lingmeng Pro X

**基于 uni-app x 蒸汽模式的现代化后台管理平台**

一套代码，Web / App / 小程序多端运行 · 259 个页面全部落地 · 134 个自研组件

### 🌐 在线站点：[https://xiaoyi0523.github.io/lingmeng-uniapp-X/](https://xiaoyi0523.github.io/lingmeng-uniapp-X/)

[快速开始](#快速开始) · [核心亮点](#核心亮点) · [页面全景](#页面全景) · [组件库](#组件库) · [主题与响应式](#主题与响应式) · [部署](#部署)

![uni-app x](https://img.shields.io/badge/uni--app%20x-蒸汽模式-377DFF)
![UTS](https://img.shields.io/badge/UTS-类型安全-13DEB9)
![HBuilderX](https://img.shields.io/badge/HBuilderX-5.42-FFAE1F)

![Pages](https://img.shields.io/badge/页面-259-377DFF)
![Components](https://img.shields.io/badge/组件-134-13DEB9)
![Charts](https://img.shields.io/badge/图表-21类-FFAE1F)
![Responsive](https://img.shields.io/badge/响应式-手机%20%2F%20平板%20%2F%20桌面-377DFF)

</div>

---

## 项目介绍

**Lingmeng Pro X** 是一套完整的现代化后台管理平台前端实现，采用 **uni-app x 蒸汽模式（Vapor）** 开发：脚本语言 UTS，样式 ucss（rpx 单位），字节码渲染目标。同一套代码可编译为 Web、App（Android / iOS）与小程序，一套工程覆盖多端后台场景。

**在线演示站点**：https://xiaoyi0523.github.io/lingmeng-uniapp-X/ （推送 `main` 分支后由 GitHub Actions 自动编译部署，手机与桌面浏览器均可直接打开体验）

项目包含 AI Agent、仪表盘、系统管理、监控、商城、审批、通知、任务、内容等完整业务模块，共 **259 个页面，全部真实落地、无占位页**；内置主题系统（深浅色、19 种主题色、六种菜单布局、圆角档位）、**134 个自研 `lm-*` 组件**与 **21 类图表**。所有页面适配手机、平板、桌面三档布局，拖动浏览器窗口实时切换；弹窗、抽屉、表格、图表等交互均完整实现展开与关闭动画、内部滚动与点外部关闭。

## 核心亮点

| 能力 | 说明 |
| --- | --- |
| **蒸汽模式** | `vapor: true` + UTS + 字节码渲染目标，接近原生的运行性能 |
| **259 页全量** | 登录注册、AI Agent、仪表盘 12 页、系统 13 页、商城 22 页、组件菜单 52 页、业务模块 116 页（区域管理/内容治理/活动配置/AI中台/工具/财务管理/社交圈子/用户体系/通知中心/系统设置/平台推广，均为独立一级模块）、监控 20 页全部落地，无占位页 |
| **平台+多区域双模式** | 登录查权限决定范围：超级管理员/管理员平台级可看全部数据（混排可按区域筛选）/仅平台/自由进入任意区域并可直接修改；区域负责人只能进入自己管的区域，管多个时登录后弹窗选择、只管一个直接进入；切范围清页签 |
| **三档权限框架** | 超级管理员全放行、管理员无系统设置与系统更新、区域负责人无平台专属页且系统类无删除/导出/授权；`utils/permission.uts` 注册表登记 256 页 969 个操作权限，按钮逐页适配（显式 perm 标注 + 文字推断 + 行操作键归一 + 状态开关守卫），菜单/守卫/按钮/表格行操作自动识别（`lm-btn perm`），菜单管理与角色权限树同源派生，接接口换后端权限返回即可 |
| **134 个组件** | 壳子、表格、图表、弹窗、抽屉、富文本、表单控件统一组件库，页面只拼装、不自写卡片 |
| **主题系统** | 浅色 / 深色 / 跟随系统、19 种主题色、16 种整体风格、六种菜单布局、圆角六档全局生效，设置持久化 |
| **三端响应式** | 手机抽屉菜单与单栏、平板折叠侧栏、桌面完整双栏；窗口缩放实时切档 |
| **完整交互** | 展开 / 关闭动画、页签横滑与右键菜单、弹窗内部滚动、表格全功能、图表悬停与触摸提示、AI 流式输出模拟 |
| **自动部署** | 推送 `main` 分支后 GitHub Actions 自动编译并部署到 GitHub Pages |

## 页面全景

```
AI Agent ── 仪表盘(12) ── 商城(22) ── 系统管理(13) ── 监控(5)
    │           │            │             │             │
 组件菜单(20)  模板(5)    审批(4)       内容(4)       通知(2)
    └────────── 任务/日志(3) ── 结果(2) ── 登录注册(2) ──┘
```

| 模块 | 页数 | 说明 |
| --- | ---: | --- |
| AI Agent | 1 | 标准导航壳内的一级页面，会话栏默认收起，工具调用过程展示、流式输出 |
| 登录 / 注册 | 2 | 品牌视觉区 + 表单，验证码展示刷新 |
| 仪表盘 | 12 | 分析看板、运营、销售、CRM、加密货币等数据大屏 |
| 模板 | 5 | 卡片、横幅、图表、聊天、联系人日历 |
| 组件菜单 | 20 | 按钮、表单、数据展示、反馈、导航、图标库、图像裁剪、Excel、视频、富文本、二维码、拖拽等 |
| 组件总览 | 1 | 全部组件分类索引 |
| 系统管理 | 13 | 用户、角色、部门、岗位、字典、参数、文件中心、菜单、日志、意见反馈、网站配置、系统更新 |
| 监控 | 20 | 监控总览、在线用户、服务器、缓存、安全审计 + 系统监控移植 15 页（数据统计/系统状态/健康中心/运行时/接口/数据库/定时任务/搜索索引/推荐评估/对账/审计/链接巡检/联动/导出/系统动态） |
| 商城 | 22 | 商品、订单、库存、运营全链路 |
| 审批 | 4 | 待办、已办、我发起的、审批详情 |
| 通知 | 2 | 收件箱、通知中心 |
| 任务 / 日志 | 3 | 定时任务、任务日志、更新日志 |
| 内容 | 4 | 文章、分类、标签、评论 |
| 结果 | 2 | 成功、失败 |
| 区域管理 / 内容治理 / 社交圈子 | 11 / 8 / 13 | lingmeng admin 移植，模拟数据、平台/区域双模式收敛 |
| 活动配置 / AI中台 / 工具 | 2 / 11 / 1 | 投票评选、模型供应商与智能热度、链接解析 |
| 财务管理 / 用户体系 | 6 / 20 | 流水提现分账、用户与任务等级体系 |
| 通知中心 / 系统设置 | 16 / 12 | 含机器人推送 7 页；系统配置/公众号/库表治理等 12 页 |
| 平台推广 | 16 | 推广员审核/邀请记录/推广配置、抽奖管理、平台营销券中心 12 页（区域配置/看板/漏斗/活动/营销配置/券包/补贴审批/实验/模板/券列表/发放/核销） |

## 组件库

134 个 `lm-*` 组件经 easycom 自动注册，页面统一拼装、不自写：

| 类别 | 代表组件 |
| --- | --- |
| 壳子与导航 | `lm-shell`（侧边栏 / 顶栏 / 页签条 / 主题面板）、菜单、面包屑、页签、回到顶部 `lm-back-top`、固钉 `lm-affix`、锚点 `lm-anchor`、分割面板 `lm-split-pane` |
| 数据展示 | `lm-table`（勾选 / 排序 / 筛选 / 列设置 / 密度 / 全屏 / 导出 / 分页）、`lm-base-chart`（21 类图表）/ `lm-chart`（8 类）、卡片、统计块 |
| 表单控件 | 输入、下拉 `lm-select`（可搜索 / 多选 / 远程搜索）、数字输入 `lm-number-input`（步进 / 千分位 / 金额）、树选择 `lm-tree-select`（父子联动）、省市区 `lm-region-picker`（内置数据 / 常用城市）、日期选择 `lm-date-picker`（单日 / 范围快捷项 / 日期时间 / 时间）、开关、单选多选、资源选择器 `lm-asset-picker`（图片/视频/文件/通用，全站选图选文件统一入口）、富文本编辑器 |
| 通用组件 | 页签 `lm-tabs`（线条/卡片/胶囊、徽标、横滚）、下拉菜单 `lm-dropdown`（分组/危险项/悬停触发）、悬停提示 `lm-tooltip`（四方向）、角标 `lm-badge`（99+ 溢出/小红点）、头像组 `lm-avatar-group`（堆叠/+N 展开）、骨架屏 `lm-skeleton`（五模板/闪烁）、图片预览 `lm-image-preview`（全局单例挂壳子容器，一行调用） |
| 反馈浮层 | `lm-form-dialog`（含 variant=dialog 原普通弹窗，Teleport 宿主，移动端全宽贴底）、抽屉、确认框、上下文菜单、提示 |
| 高级组件 | 代码编辑器 `lm-code-editor`（五语言高亮 / Tab 缩进 / 深浅主题）、JSON 查看器 `lm-json-viewer`（树形 / 搜索高亮 / 复制路径）、差异对比 `lm-diff-viewer`（并排与统一 / 折叠未变更）、终端 `lm-terminal`（模拟文件系统命令）、音频播放器 `lm-audio-player`（波形 / 播放列表 / 循环模式，本地合成演示音频） |
| AI 与媒体 | `lm-agent-process`（工具调用过程）、聊天面板、图标 `lm-icon`（127 个 SVG 路径） |

通用逻辑沉淀在 `utils/` 20 个文件：类型、选项、提示反馈、格式化、日期、SVG、校验、窗口响应式、分页、确认框、平台+多区域数据范围、三档权限注册表、图表提示全局收起（点任何空白处消失）、资源选择选中项取用、移动端表格模式（主题设置可选卡片/表格，默认卡片）、省市区演示数据、全局图片预览单例、品牌 Logo 页面加载动画单例（主题可关）。

系统 Logo 为 `static/logo.png`（透明底）；区域 Logo 与用户头像暂用系统 Logo 占位（区域带首字徽标区分），接接口后分别换区域 logo 与用户 avatar 地址。

## 组件与统一 CSS 使用口径（防复发规矩）

- **新移植页禁止自写方言类**做统计卡、标签、标题行、按钮行、提示文字、人物行、头像占位等重复样式，必须用现有 `lm-*` 组件 + `styles/lm-common.css` 统一语义类拼装；缺皮肤给组件加 `variant`、缺数值档给统一类加修饰类（如 `lm-hint--mt16`），不要在页面里复制一份规则改个前缀名。
- **统一类清单**在 `styles/lm-common.css`（85 个）：文字（`lm-hint` / `lm-meta` / `lm-card-title` / `lm-sec-title` / `lm-person-name` / `lm-block-label` / `lm-block-value` / `lm-desc` / `lm-kv*` / `lm-status-*`）、布局行（`lm-head-row` / `lm-card-head` / `lm-btn-row` / `lm-pill-row` / `lm-wrap-row` / `lm-row-center` / `lm-row-between`）、人物与头像（`lm-person` / `lm-person-body` / `lm-avatar` / `lm-avatar-ph` / `lm-thumb`）、小节与内距（`lm-sec` / `lm-block` / `lm-pad-card`）、芯片与灰底盒（`lm-chip` / `lm-sec-box` / `lm-step-box`）、间距（`lm-ml16` / `lm-ml24` / `lm-mt*` / `lm-mb*`）。数值与现行口径一致：间距 20/24rpx、内距 `var(--lm-pad)`、字号色阶原样。
- **引入方式**：页面 `<style>` 内 `@import` 本文件，放在领域共享 css（`content.css` / `system.css` 等）之后、页面自有规则之前。统一类胜过共享 css、负于页面自有规则，页面微调用自有类叠加覆盖。注意 `App.uvue` 全局样式会被编译器加作用域属性、页面元素不带该属性，全局类在页面内不生效，所以统一类必须逐页 `@import`，不能只挂 App 全局。
- **领域共享 css**（`pages/*/*.css`）只保留该领域专属骨架（栅格列宽、筛选表单、抽屉、预览等），与统一类重复的定义已合并删除；新页面的领域专属样式仍可进共享 css，通用重复样式进 `lm-common.css`。
- **近似件边界（第四批逐件核对，防误并）**：图表 `lm-base-chart`（21 类多系列 BcSeries+卡壳+图例显隐+K线缩放）≠ `lm-chart`（8 类 data/data2+逐图形入场）≠ `lm-chart-card`（lm-chart 卡片包装）≠ `lm-dashboard-bars/donut/heat/kline`（仪表盘专用小图）；表格 `lm-table`（PtCell 全功能，variant=sub/items 为原商城子表/明细表）≠ `lm-rich-table`（RtCell flowinfo/pills/ibtns）≠ `lm-content-table`（CcRow 封面富行）≠ `lm-dashboard-table`（DashCell 简表），`lm-table-cell` 是 lm-table 共用单元格渲染器；编辑器 `lm-rich-editor` variant=full/simple（块模型 HTML）/markdown（原 lm-editor 标记追加）/mall（原商城简化版+计数）；弹窗统一 `lm-form-dialog` variant=dialog（原 lm-dialog）/legacy/u；`lm-date-picker`（表单选日期弹层）≠ `lm-calendar`（整月事件视图）。硬并上述保留件会丢单元格形态/数据模型/原皮肤，不要再提合并。
- **状态色/选中底等单属性修饰类**（`lm-status-*`、`lm-chip-on-*`、`lm-ph`）与基础类同元素叠加时，统一类负于页面自有规则：若基础类是页面自写且自带颜色/底色，修饰类会被盖住，这类组合保留页面原类或把基础类也换成统一类，不要强行替换。

## 主题与响应式

- **深浅色**：浅色 / 深色 / 跟随系统，切换带圆形扩散动画
- **主题色与风格**：19 种主题色、16 种整体风格，设计令牌统一驱动（`styles/lm-tokens.css`）
- **菜单布局**：双列 / 垂直 / 水平 / 混合 / 悬浮 / 侧边栏六种，手机端同样全支持
- **圆角与细项**：圆角六档全局生效，布局与界面显示细项可调，全部设置持久化，侧边栏状态切页不丢失
- **三档响应式**：手机（<768）抽屉菜单与单栏布局、平板（768–1180）折叠侧栏、桌面（>1180）完整双栏；拖动窗口实时切档，弹窗与表格在窄屏有专门适配

## 技术栈

| 层 | 选型 |
| --- | --- |
| 框架 | uni-app x（蒸汽模式 Vapor） |
| 脚本 | UTS |
| 样式 | ucss，rpx 单位（750 基准，1 设计 px = 2rpx） |
| 组件 | 自研 `lm-*` 组件库（134 件，easycom 自动注册） |
| 图表 | 自研 SVG / Canvas 图表组件（21 类） |
| 图标 | 自研 `lm-icon`（127 个 SVG 路径，data-URI 渲染） |
| 构建 | HBuilderX 5.42 uni 编译器 |
| 部署 | GitHub Actions → GitHub Pages |

工程配置要点：

- 蒸汽模式：`uni-app-x.vapor = true`、`vapor-render-target = bytecode`、`vapor-default-script-lang = uts`、`styleIsolationVersion = "2"`
- H5 路由：history 模式，base `/`
- easycom：`^lm-(.*)$` → `@/components/lm-$1/lm-$1.uvue`
- Web 端 rpx 适配：蒸汽模式 Web 把 rpx 直转 vw，`index.html` 内置探针自校准脚本，把 750rpx 恒定校准为 375px，手机、桌面与开发版尺寸一致；App 端 rpx 按屏宽原生换算

## 快速开始

### 环境要求

- [HBuilderX](https://www.dcloud.io/hbuilderx.html) 5.41 或更高版本（Web 蒸汽模式需要 5.41）

### 运行

```bash
git clone https://github.com/xiaoyi0523/lingmeng-uniapp-X.git
```

用 HBuilderX 打开工程目录，运行到浏览器即可预览 Web 版；运行到手机或模拟器可体验 App 端。

> **appid 说明**：`manifest.json` 中的 appid 为占位值 `__UNI__LM001`，正式打包发行前请在 HBuilderX 的 manifest 可视化界面重新获取正式 appid。

### 开发直达参数（仅开发模式）

本地/内网预览时可用 URL 参数免登录直达，方便自动化测试与联调，不用每次找登录按钮：

| 参数 | 效果 |
| --- | --- |
| `?dev=1` | 演示模式免登录，预置超级管理员演示态直达 Agent 页 |
| `?dev=1&page=/pages/mall/order` | 演示直达指定页（`page` 只接受 `/pages/` 开头的站内路径） |
| `?mode=api&token=<令牌>` | 接口模式携带 token 直接进入，token 写入会话存储走真实接口，随后拉资料/权限校正身份；token 无效时 401 清态回登录页 |
| `?mode=api` / `?mode=demo` | 切换双模式并写入 storage 保留，登录跳转丢查询串也不回落 |

**生效范围（防后门）**：仅开发主机生效——`localhost`、`127.0.0.1`、`::1`、`*.local`、私有网段 IP（`10.*`、`172.16–31.*`、`192.168.*`）。生产域名（如 GitHub Pages）带参数一律无效。token 读完立即从地址栏抹掉，只进本地 storage，不进日志与仓库。

### 使用壳子组件

业务页统一引入 `lm-shell`（侧边栏 + 顶栏 + 页签条），页面内容放默认插槽：

```vue
<template>
	<lm-shell title="监控总览" crumb="监控" active-module="monitor" active-page="/monitor/overview">
		<!-- 页面内容 -->
	</lm-shell>
</template>
```

### 全局图片预览（一行调用）

图片预览器 `lm-image-preview` 是全局单例，挂在容器组件 `lm-shell` 内（z-index 20000，盖过弹窗），每页基于壳子即自带。任意页面/组件一行打开，不用再挂组件：

```ts
import { previewImage } from '../../utils/preview.uts'

previewImage(url)                                // 单图（字符串）
previewImage([url1, url2, url3], 1)              // 多图数组 + 起始下标
previewImage([{ url: url1, title: '举证图 1' }]) // 带标题（顶栏显示、下载作文件名）
previewImage({ url: url1, title: '头像' })       // 单个对象
```

字符串与 `{ url, title }` 可混排，空 url 自动过滤。预览支持左右滑动/箭头/键盘切换、双击/按钮/滚轮缩放、放大后拖动平移、缩略图条、计数、下载（H5 直接下载/跨域新开），点背景或 Esc 关闭。表格图片单元格、资源选择器、头像（`lm-avatar` 的 `preview` 属性）已接入统一调用。

## 部署

### GitHub Pages（自动）

推送到 `main` 分支即触发 `.github/workflows/deploy-pages.yml`：

```
push main ──▶ 下载 HBuilderX 5.42 编译器（SHA256 校验，缓存复用）
          ──▶ CI 内改 h5 base 为 /lingmeng-uniapp-X/（仓库内保持 /）
          ──▶ uni 编译器 production 编译 Web 版 + 404.html 子路由回退
          ──▶ 部署 GitHub Pages
```

1. 下载官方 HBuilderX 5.42 编译器（仅 node + uniapp-cli-vite + uniapp-uts-v1 三个插件，SHA256 校验，Actions 缓存复用）
2. CI 内临时把 `manifest.json` 的 h5 router base 改为 `/lingmeng-uniapp-X/`（项目站子路径），仓库内保持 `/`，本地开发不受影响
3. uni 编译器 production 编译 Web 版，产物复制 `404.html` 做 history 子路由刷新回退
4. 部署到 GitHub Pages：https://xiaoyi0523.github.io/lingmeng-uniapp-X/

编译 Web 版不需要登录 DCloud 账号。

### 自有服务器

本地用 HBuilderX 编译 Web 版（或 uni 编译器 production build），把产物 `unpackage/dist/build/web` 上传到任意静态服务器；history 路由需配置回退到 `index.html`，例如 Nginx：

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

## 目录结构

```
├── .github/workflows/     GitHub Actions 自动部署
├── components/            lm-* 组件库（134 件）
│   ├── lm-shell/        壳子（侧边栏 / 顶栏 / 页签条 / 主题面板）
│   ├── lm-table/        表格（勾选 / 排序 / 筛选 / 列设置 / 导出 / 分页）
│   ├── lm-chart/        图表
│   ├── lm-form-dialog/  弹窗（variant dialog/legacy/u，Teleport 宿主，移动端全宽贴底）
│   └── ...
├── pages/                 234 个业务页面
│   ├── agent/             AI Agent
│   ├── auth/              登录 / 注册
│   ├── dashboard/         仪表盘（12 页）
│   ├── system/            系统管理（13 页，含系统更新）
│   ├── monitor/           监控（20 页）
│   ├── mall/              商城（22 页）
│   ├── widgets/           组件菜单（20 页）
│   ├── region/ content/ activity/ ai/ tools/ finance/ user/ notification/ system/   业务模块（100 页，各自独立一级目录与一级菜单模块）
│   └── ...
├── utils/                 通用工具 16 文件（类型 / 选项 / 提示 / 格式化 / 日期 / SVG / 校验 / 响应式 / 分页 / 确认框 / 数据范围 / 权限 / 图表提示收起 / 移动端表格模式 / 资源选择）
├── styles/                设计令牌与动画
│   ├── lm-tokens.css
│   └── lm-anim.css
├── App.uvue               应用入口
├── main.uts               启动脚本
├── index.html             Web 入口（rpx 自校准、Teleport 宿主、滚动条隐藏）
├── manifest.json          应用配置
└── pages.json             页面注册（234 页）
```

## 说明

- 双模式：默认演示模式（全模拟数据、零请求、演示账号登录）；接口模式走真实请求层与真实登录。切换只改 `api/config.uts` 的 `DEFAULT_APP_MODE` 重新部署，或运行时 URL `?mode=api` / storage `lm_app_mode` 覆盖，详见 `api/README.md`
- 已对接：登录主链路、区域列表/详情、文件上传；其余页面接口模式下仍为演示数据，逐页对接中
- AI Agent 的流式输出为前端模拟，未接真实模型
- 已验证 Web 蒸汽模式手机与桌面视口；App 真机字节码、小程序端未经完整验证

<div align="center">

**[在线站点](https://xiaoyi0523.github.io/lingmeng-uniapp-X/)** · 推送 `main` 自动部署

</div>

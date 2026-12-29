# Lingmeng Pro X（uni-app x 蒸汽模式）

把复刻版 Lingmeng Pro X（`~/workspace/Lingmeng-Pro-X-Vue/`）转 uni-app x 蒸汽模式的工程。
第一批：工程骨架 + 壳子组件 + 登录/注册 + 监控 5 页。

## ⚠️ appid 占位

`manifest.json` 里 appid 为占位 `__UNI__PROX001`，正式打包/发行前必须换成在 DCloud
开发者中心申请的正式 appid（HBuilderX 里打开 manifest 可视化界面重新获取即可）。

## 工程配置

- 蒸汽模式：`uni-app-x.vapor = true`、`vapor-render-target = bytecode`、
  `vapor-default-script-lang = uts`、`styleIsolationVersion = "2"`
- H5 路由：history 模式，base `/`
- 全部 rpx 单位（750 基准，1 设计 px = 2rpx，与 lingmeng admin 一致）；
  `transformPx: false`。蒸汽模式 Web 端 rpx 直转 vw 且不支持 pages.json 的
  rpxCalc 封顶，`index.html` 内置宽屏适配脚本把基准封在 375（zoom），
  桌面布局与原 px 版一致；App 端 rpx 按屏宽原生换算
- easycom：`^prox-(.*)$` → `@/components/prox-$1/prox-$1.uvue`

## 路由（第一批，pages.json 已注册）

| 路由 | 页面 |
| --- | --- |
| `pages/auth/login` | 登录 |
| `pages/auth/register` | 注册 |
| `pages/monitor/overview` | 监控总览 |
| `pages/monitor/online` | 在线用户 |
| `pages/monitor/server` | 服务器监控 |
| `pages/monitor/cache` | 缓存监控 |
| `pages/monitor/security` | 安全审计 |

全部 `navigationStyle: custom`、`backgroundColor: #FAFBFC`，导航由壳子组件承担。

## 壳子组件 prox-shell

业务页用法（监控页示例）：

```vue
<template>
	<prox-shell title="监控总览" crumb="监控" active-module="monitor" active-page="/monitor/overview">
		<!-- 页面内容放默认插槽 -->
	</prox-shell>
</template>
```

- props：`title`（页签/面包屑当前页）、`crumb`（面包屑前段）、
  `activeModule`（模块 id，如 `monitor`）、`activePage`（复刻版 path，如 `/monitor/overview`）
- 菜单数据内置复刻版全部 13 个模块（仪表盘/模板/组件/系统/监控/商城/审批/通知/任务/
  内容/结果/异常/日志），二级菜单与复刻版 `core/state.js` 的 MODULES 逐项对应
- 监控 5 页点击真跳转（`uni.redirectTo`），其余菜单项 toast「后续批次开放」
- 顶栏搜索真过滤全部菜单，点击跳转/toast 规则同上
- 页签 chip 显示当前页，点 × 回监控总览
- 顶栏 ☰ 折叠侧栏（230 ↔ 64），状态持久化

## 主题设置

顶栏调色板按钮（或 rail 底部按钮）打开抽屉，实时生效于壳子并持久化
（`uni.setStorageSync`，键名 `prox_dark/prox_brand/prox_brand_soft/prox_layout/prox_radius/prox_collapsed`）：

- 外观模式：浅色 / 深色（深色令牌对照复刻版 `html.dark`）
- 主色：复刻版 19 色预设，默认经典蓝 `#377DFF`，选中底 `#E3EEFF`
- 菜单布局：双栏（rail + 侧栏）/ 单栏（仅侧栏，全部模块分组展示）
- 圆角档位：极小 2 / 小 5 / 中 12（默认）/ 大 16 / 超大 20

注意：主题只作用于壳子本身；业务页内容区如需跟随深色/主色，需自行读同样的
storage 键（后续批次可抽公共主题模块）。

## 图标 prox-icon

`<prox-icon name="grid" :size="20" color="#4D5875"></prox-icon>`
图标名沿用复刻版图标键名，用 unicode/文本符号实现，不依赖 CDN iconfont，保证真显示。

## 数值对照（复刻版 03-shell.css + 32-calibrate.css 校准层）

- rail：宽 80、内距 16/8；项 64×60、圆角 5、图标 20、文字 12、间距 8、选中 `#E3EEFF` 蓝字
- 侧栏：宽 230（折叠 64）；品牌头高 60、品牌名 18/600；菜单项高 44、圆角 12、图标 20、字 14；
  分组标题 12 灰字
- 顶栏：高 60、内距 0/20；工具钮 36；搜索框 170×36；面包屑 14
- 页签条：高 48、内距 0/20；chip 高 32、圆角 9、白底边框、选中品牌蓝边框
- 内容区：内距 20、背景 `#FAFBFC`；主色 `#377DFF`
- 主题抽屉：宽 344、距右 16 上下 12、圆角 16（05-theme-panel.css）

## 目录

```
manifest.json / pages.json / main.uts / App.uvue / index.html
styles/prox-tokens.css          设计令牌与工具类
components/prox-shell/          壳子组件
components/prox-icon/           图标组件
pages/                          业务页（第一批由其他路负责）
```

## 响应式（手机/平板/桌面）

断点：phone 窗口宽 <768、tablet 768–1180、desktop >1180。ucss 无 @media，
壳子 `prox-shell` 用 `uni.onWindowResize` 监听窗口变化实时切档（拖动浏览器
窗口跨断点即时变布局，不只首次加载），并向页面注入变量
`--prox-pad/--prox-gap`（40/32/24rpx）与列宽
`--prox-w2/w2t/w3/w4/w4p/w-main/w-side`，页面与组件用变量适配、回退值=桌面原值。
phone：抽屉菜单、顶栏精简、页签横滑、表格横滑操作列固定右、弹窗全宽底部、
筛选单列；tablet：rail+折叠侧栏、两列栅格；desktop 原样。

## GitHub Pages 自动部署

推送到 `main` 分支后，GitHub Actions（`.github/workflows/deploy-pages.yml`）会用
HBuilderX 5.41 的 uni 编译器编译 Web 版并部署到 GitHub Pages：
https://xiaoyi0523.github.io/lingmeng-uniapp-X/

- CI 里把 `manifest.json` 的 h5 router base 临时改成 `/lingmeng-uniapp-X/`
  （项目站子路径），仓库内仍为 `/`，本地开发与服务器部署不受影响
- history 路由刷新子页面靠产物里的 `404.html`（index.html 副本）回退

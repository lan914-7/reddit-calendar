# Reddit 发帖日历

Tony 的 Reddit 发帖日历（2026-12-28 → 2027-01-17，三周 20 篇），交互版单页应用，纯静态、无依赖。

**线上地址**：https://lan914-7.github.io/reddit-calendar/

> 站点文件同时发布在 `lan914-7/lan914-7.github.io` 仓库的 `reddit-calendar/` 目录下（GitHub Pages 自动部署）。本仓库保留同版本源码。

## 它能做什么

- 按周查看每天发哪个版、哪篇帖子、什么状态、当天要注意什么
- 按产品（OWT / KBD / CoHDL / Conol）、状态筛选，支持搜索
- 点任意一天看帖子全名、注意事项、原稿笔记链接
- 「周末先办」待办可勾选；「已发」可标记（只存在本机浏览器 localStorage，不上传）
- **✎ 编辑**：点开后可直接改任意一天（板块 / 状态 / 产品 / 短标题 / 帖子全名 / 注意事项 / 链接 / Showcase），改完自动存本机；可导出 JSON、导入 JSON、恢复默认、保存为新的 HTML
- 底部有板块版规速查、版名核对、两条保险、暂不排的帖子

## 数据来源

Conol 笔记《Reddit 发帖市场日历》（2026-12-25 版）。

## 更新方式

在 Conol 里改完日历后，重新生成 `index.html`，同时更新：
- 本仓库 `index.html`
- `lan914-7/lan914-7.github.io` 仓库的 `reddit-calendar/index.html`

推送后 Pages 会自动重新部署。

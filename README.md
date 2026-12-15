# Market Research Studio V0.9.0 — 免登录个人工作台

固定网址：https://claire-13-huang.github.io/market-research-studio/

## 当前运行方式

本版本改为**免登录、本地浏览器模式**。打开网址即可进入项目总览，不再加载 Supabase 邮箱登录、团队审批、成员目录或云端同步模块。

- 项目草稿保存在当前浏览器的 `localStorage`。
- 原始 Excel 附件保存在当前浏览器的 `IndexedDB`。
- 不会自动同步到其他浏览器、电脑或团队成员。
- 清理浏览器网站数据、切换浏览器或设备前，先导出项目 JSON，并在「智能导入」中下载原始 Excel。
- GitHub Pages 是公开网页；项目数据不会因打开网页而上传 GitHub，但不要把含有敏感采购成本的项目 JSON 分享给他人。

## 功能

- 项目管理：多个产品调研项目及 SKU。
- Excel 智能导入：识别 ASIN、价格、月销量、评论、上架日期、材质、用途和分类依据；保留原始文件供下载。
- 竞品数据库：筛选、排序、材质与用途分类、排除项管理。
- Dashboard：价格带、材质分布、销量分布及疑似父子体共享销量提示。
- 利润实验室：按 SKU 计算采购、佣金、广告、FBA、头程、仓储及利润率。
- 可视化结论：生成规则分析草稿并手动编辑。
- 历史版本：保存、下载和恢复本地版本。

## 数据边界

- 网页代码托管在公开 GitHub 仓库；浏览器中的项目数据和原始 Excel 不会自动提交到仓库。
- 浏览器本地存储不是云端备份。定期导出 JSON 和原始 Excel。
- 不提供多人实时协作或跨设备自动同步。
- 本版本不调用 Supabase Auth 或团队权限服务。仓库中的旧版云同步文件和 SQL 文档仅作为历史实现留档，不会被当前页面加载。

## 部署与验证

- GitHub Pages 从 `main` 分支仓库根目录发布。
- 当前版本：`0.9.0`。
- 首次 Excel 导入需要加载 SheetJS CDN；请保持网络可访问。
- 打开网址后应直接显示「项目总览」，不应出现邮箱登录或团队审批遮罩。


## 新增：Amazon US 市场调研工作台 V1.0（独立原型）

在线体验：https://claire-13-huang.github.io/market-research-studio/research-v1/

源码目录：[`research-v1/`](https://github.com/claire-13-huang/market-research-studio/tree/main/research-v1)

V1.0 是独立静态原型，不覆盖现有 V0.9.0 工作台。支持产品信息、市场/竞品样本、关键词与 VOC、利润测算、综合决策、CSV/JSON 导入导出和 Markdown 报告。当前数据保存在浏览器 localStorage；没有接入 SellerSprite MCP 或公司云数据库。请勿把含敏感采购成本的数据发布到公开仓库。

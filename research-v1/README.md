# Amazon US 市场调研工作台 V1.0

在线入口：

https://claire-13-huang.github.io/market-research-studio/research-v1/

这是独立于仓库根目录 V0.9.0 的 V1.0 原型。GitHub Pages 从 `main` 根目录发布，因此该目录中的 `index.html` 使用项目站点子路径访问。

## 模块

- 产品信息：产品定义、规格、供应链、差异化和合规状态。
- 市场信息：市场快照、竞品样本、价格分位数、关键词、VOC。
- 利润测算：成本换汇、佣金、TACOS、FBA、头程、仓储、保本价和目标利润价。
- 综合决策：机会指数、证据完整度、风险门槛和 GO / CONDITIONAL GO / HOLD / NO-GO。

## 使用

打开网页后先点击「载入演示数据」检查流程；演示数字为虚构。然后录入实际产品和市场数据，或导入竞品 CSV。项目支持 JSON 备份和 Markdown 报告导出。

## 边界

- 当前是静态原型，不包含 SellerSprite MCP、Amazon SP-API 或 AI 自动采集。
- 数据保存在当前浏览器 localStorage，不会跨设备同步。
- 公开 GitHub Pages 页面可被任何人访问。不要在公开网页或仓库中放入公司机密、真实供应商报价、客户信息或 API 密钥。
- 利润是基于输入假设的单件贡献利润估算；FBA 费用需按当期官方费率核验。

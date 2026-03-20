# 中文版本重构计划

## 目标
将中文版本从扁平结构（13个文件）重构为与英文版一致的层级结构（约40个文件）

## 数据来源
https://xaut101.goldfin.ai/ - 中文原版

## 需要创建的目录和页面

### 1. 什么是 XAUT (02-what-is-xaut/)
- README.md - 主页面
- xaut-and-gold-relationship.md - XAUT和黄金的关系
- issuing-entity.md - 发行方
- launch-date.md - 发行时间
- token-contract.md - 代币合约
- gold-ratio.md - 兑换比例
- minimum-unit.md - 最小单位
- total-supply.md - 总供应量
- exchanges-liquidity.md - 交易所和流动性

### 2. 价格锚定机制 (03-price-pegging/)
- README.md
- why-follows-gold.md - 为什么跟随黄金价格
- premium-discount.md - 溢价和折价
- price-determination.md - 价格由谁决定

### 3. 黄金存储 (04-gold-storage/)
- README.md
- gold-bar-specs.md - 金条规格
- bar-numbering.md - 金条编号
- bars-to-tokens.md - 金条兑换
- how-to-verify.md - 如何验证

### 4. 托管方 (05-custodians/)
- README.md
- custodian-responsibilities.md - 托管方职责
- custody-model.md - 托管模式
- ownership-structure.md - 所有权结构
- ownership-equivalence.md - 所有权等价性

### 5. 审计机制 (06-audit/)
- README.md
- audit-frequency.md - 审计频率
- audit-contents.md - 审计内容
- how-to-view-reports.md - 如何查看报告

### 6. 实物赎回 (07-redemption/)
- README.md
- minimum-redemption.md - 最小赎回量
- redemption-process.md - 赎回流程
- redemption-fees.md - 赎回费用
- physical-delivery.md - 实物交割

### 7. 对比分析 (08-comparison/)
- README.md
- vs-physical-gold.md - 对比实物黄金
- vs-gold-etf.md - 对比黄金ETF
- vs-paxg.md - 对比PAXG
- vs-paper-gold.md - 对比纸黄金

### 8. 价格形成 (10-price-formation/)
- README.md
- price-factors.md - 价格因素
- spot-vs-futures.md - 现货vs期货

### 9. LBMA (11-lbma/)
- README.md
- good-delivery-standard.md - 良好交割标准

### 10. 根目录文件（保留）
- 01-what-is-digital-gold.md
- 09-gold-attributes.md
- 12-storage-countries.md
- 13-usage-restrictions.md

### 11. FAQ (faq/)
- 已更新为简洁格式

## 执行步骤
1. 创建所有目录
2. 从 xaut101.goldfin.ai 抓取每个子页面内容
3. 创建对应的 markdown 文件
4. 更新 README.md 中的中文链接
5. 删除旧的扁平文件
6. 提交到 GitHub

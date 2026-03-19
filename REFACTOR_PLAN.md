# XAUT FAQ 英文版重构计划

## 目标
将英文版从当前的扁平结构（13个文件）重构为与中文原版一致的层级结构（约40个文件），包含二级子页面。

## 中文原版结构（从 sitemap 提取）

### 1. 什么是 XAUT (what-is-xaut/)
- 主页面: what-is-xaut.md (概述)
- 子页面:
  - xaut-and-gold-relationship.md (XAUT 和黄金的关系)
  - issuing-entity.md (XAUT 的发行方)
  - launch-date.md (XAUT 的发行时间)
  - token-contract.md (XAUT 的代币符号与合约地址)
  - gold-ratio.md (1 XAUT 对应多少黄金)
  - minimum-unit.md (XAUT 的最小单位)
  - total-supply.md (XAUT 的总发行量和市值)
  - exchanges-liquidity.md (XAUT 的主要交易所和链上流动性)

### 2. XAUT 的价格锚定机制 (price-pegging/)
- 主页面: price-pegging.md
- 子页面:
  - why-follows-gold.md (XAUT 为什么跟随黄金价格波动)
  - premium-discount.md (XAUT 的溢价和折价)
  - price-determination.md (XAUT 的市场价格由谁决定)

### 3. XAUT 对应的黄金存放在哪里 (gold-storage/)
- 主页面: gold-storage.md
- 子页面:
  - gold-bar-specs.md (XAUT 对应的金条规格)
  - bar-numbering.md (XAUT 对应的金条编号机制)
  - bars-to-tokens.md (一根金条可以拆分成多少 XAUT)
  - how-to-verify.md (如何查询 XAUT 对应金条)

### 4. XAUT 的托管方是谁 (custodians/)
- 主页面: custodians.md
- 子页面:
  - custodian-responsibilities.md (托管方的职责)
  - custody-model.md (XAUT 的托管模式)
  - ownership-structure.md (XAUT 的所有权结构)
  - ownership-equivalence.md (持有 XAUT 是否等同于拥有实物黄金)

### 5. XAUT 的审计机制 (audit/)
- 主页面: audit.md
- 子页面:
  - audit-frequency.md (XAUT 的审计频率)
  - audit-contents.md (审计报告包含哪些内容)
  - how-to-view-reports.md (如何查看 XAUT 的审计报告)

### 6. XAUT 是否可以兑换实物黄金 (redemption/)
- 主页面: redemption.md
- 子页面:
  - minimum-redemption.md (XAUT 的最小赎回数量)
  - redemption-process.md (XAUT 赎回实物黄金的流程)
  - redemption-fees.md (XAUT 赎回的手续费)
  - physical-delivery.md (实物黄金的提取方式)

### 7. XAUT 和实物黄金/ETF/PAXG 的区别 (comparison/)
- 主页面: comparison.md
- 子页面:
  - vs-physical-gold.md (XAUT vs 实物黄金)
  - vs-gold-etf.md (XAUT vs 黄金 ETF)
  - vs-paxg.md (XAUT vs PAXG)
  - vs-paper-gold.md (XAUT vs 纸黄金)

### 8. 黄金的货币属性/避险属性/商品属性 (gold-attributes.md)
- 无子页面

### 9. 黄金价格如何形成 (price-formation/)
- 主页面: price-formation.md
- 子页面:
  - price-factors.md (影响黄金价格的主要因素)
  - spot-vs-futures.md (现货黄金和期货黄金的区别)

### 10. LBMA 是什么 (lbma/)
- 主页面: lbma.md
- 子页面:
  - good-delivery-standard.md (LBMA Good Delivery 金条标准)

### 11. 黄金存储的国家和地区 (storage-countries.md)
- 无子页面

### 12. 哪些国家可以使用 XAUT，哪些地区受到限制 (usage-restrictions.md)
- 无子页面

### 13. 什么是数字黄金 (what-is-digital-gold.md)
- 无子页面

### 14. 常见问题 (faq/)
- is-xaut-safe.md
- will-xaut-depeg.md
- will-xaut-go-to-zero.md
- long-term-holding.md
- suitable-for-beginners.md
- relationship-with-usdt.md

## 内容来源
1. 现有英文版文件: docs/en/*.md
2. 中文原版内容: https://xaut101.goldfin.ai/
3. 完整中文合并版: /root/.openclaw/workspace/xaut_faq_chinese.md
4. 完整英文合并版: /root/.openclaw/workspace/xaut_faq_english.md

## 执行步骤
1. 创建新的目录结构
2. 为主页面创建内容（从现有文件提取）
3. 为子页面创建内容（从合并版提取或翻译）
4. 更新 SUMMARY.md
5. 删除旧的扁平文件
6. 提交到 GitHub

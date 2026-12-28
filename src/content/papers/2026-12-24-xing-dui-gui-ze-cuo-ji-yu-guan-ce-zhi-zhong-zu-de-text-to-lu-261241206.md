---
title: Right Rows, Wrong Rule? Testing Text-to-SQL Filters by Recombining Observed
  Values
title_zh: 行对规则错？基于观测值重组的Text-to-SQL过滤条件测试方法
authors:
- Zhiyang Niu
- Shirong Cai
- Weinan Zhang
- Shuhan Qi
- Jiajia Zhang
affiliations:
- Harbin Institute of Technology, Shenzhen
- Harbin Institute of Technology, Harbin
arxiv_id: '2612.41206'
url: https://arxiv.org/abs/2612.41206
pdf_url: https://arxiv.org/pdf/2612.41206
published: '2026-12-24'
collected: '2026-12-28'
category: Eval
direction: Text-to-SQL评测 · 过滤条件错误检测
tags:
- Text-to-SQL
- Evaluation
- Filter Testing
- Benchmarking
- Rule Validation
one_liner: 通过重组列观测值生成最小测试集，检测Text-to-SQL过滤条件漏写的隐性错误
practical_value: '- 电商自然语言导购/商品库查询的Text-to-SQL模块可复用该方法，通过重组商品属性值生成最小测试用例，提前检测过滤条件漏写的隐性错误，避免返回结果看似正确实际规则错误的问题

  - 大模型生成规则类输出（SQL、人群圈选条件等）的评测环节，可借鉴边界值+重组验证的思路，同等测试量下查错效率比随机采样提升近9倍，大幅减少漏测

  - 电商搜索Query转结构化查询的逻辑校验场景，可针对属性区间过滤需求，优先测试区间边界值组合，用最少测试用例覆盖最多规则冲突场景'
score: 6
source: arxiv-cs.CL
depth: abstract
---

### 动机
Text-to-SQL系统常出现漏写查询条件但返回结果恰好匹配预期的隐性错误，原有基于原数据表的评测方案无法检出该类问题，随机采样测试的查错效率极低。
### 方法关键点
1. 通过重组各列的观测值生成测试行，针对多列区间联合过滤场景推导最小测试用例集：若存在有效组合，仅需测试原表未覆盖的区间边界；否则需覆盖所有未测试组合
2. 无需提前获取模型预测结果即可提前构造测试集
### 关键结果数字
该方法覆盖绝大多数WikiSQL问题，仅需中位数2条额外测试行；检出WikiSQL-Transformer中348个返回结果完全符合预期但规则错误的案例，其中80例为过滤条件过宽松，同等测试样本量下比随机采样漏测率低90%

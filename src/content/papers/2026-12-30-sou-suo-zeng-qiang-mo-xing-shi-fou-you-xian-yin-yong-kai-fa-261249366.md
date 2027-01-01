---
title: Do search-augmented models cite their own developer's web properties more than
  the opponent on the same prompt? A paired analysis of the public Search Arena battles,
  March to May 2025
title_zh: 搜索增强模型是否优先引用开发者自有资源：基于Search Arena的配对分析
authors:
- Keisuke Watanabe
affiliations:
- Glasp Inc.
arxiv_id: '2612.49366'
url: https://arxiv.org/abs/2612.49366
pdf_url: https://arxiv.org/pdf/2612.49366
published: '2026-12-30'
collected: '2027-01-01'
category: Eval
direction: 搜索增强LLM · 行为公允性评估
tags:
- Search-augmented LLM
- Citation Bias
- Self-preference Audit
- Search Arena
- Paired Evaluation
one_liner: 基于2.4万场公开搜索对战配对分析，验证Gemini引用谷歌系资源的偏向幅度低于2pp预设阈值
practical_value: '- 带搜索的Agent/生成式搜索产品公允性评估可直接复用该框架：提前固定域名归属规则，采用同query跨模型配对对比+中立资源对照的范式，避免单模型
  raw 占比带来的误判

  - 电商搜索/导购推荐的流量分配审计可借鉴其统计方法：用cluster bootstrap计算置信区间，提前预设业务可接受的差异阈值，避免抽样波动带来的错误结论

  - 搜索增强LLM的结果调优可参考其阈值结论：自有资源引用占比与同query对手的差值控制在2pp以内属于用户感知较弱的合理区间，且需区分不同对手的基准差异'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
搜索增强LLM输出时会附带引用来源，现有评估仅统计单模型引用开发者自有域名的绝对占比，无法区分是内容相关性导致还是存在主动偏好，且缺少同prompt下的跨模型对照，公允性评估结论可信度不足，也缺乏标准化的可落地评估框架。

### 方法关键点
- 基于公开Search Arena 2025年3-5月的24069场对战数据，覆盖Google、OpenAI、Perplexity三家的12个搜索增强API模型，配对对比同prompt下两个模型的引用域名分布
- 预定义固定的域名归属列表，排除用户生成内容类子域名、Google重定向链接干扰，仅统计回答文本中明确标记引用的链接
- 采用以投票用户为cluster的bootstrap计算98.33%置信区间，提前预设2个百分点为最小可感知差异阈值，同时引入Wikipedia、Reddit两个无利益相关域名作为对照

### 关键结果
- 4303场含Gemini的对战中，Gemini引用谷歌系域名的占比均值为5.73%，对手模型占比为4.60%，差值1.13pp（98.33%置信区间0.49~1.78），低于2pp的预设阈值
- 拆分对手后，Gemini对OpenAI模型的自引用差值为3.58pp，对Perplexity模型差值为-0.16pp，且中立域名Wikipedia的跨模型差值达7.05pp，自引用差值未超出中立资源的正常波动范围
- OpenAI、Perplexity的自有域名引用占比均低于0.2%，属于floor-bound区间，无法验证是否存在自偏好

评估搜索类系统的资源偏向时，不能仅看单模型的绝对占比，必须结合同prompt下的对手基准值、中立资源的波动范围综合判断

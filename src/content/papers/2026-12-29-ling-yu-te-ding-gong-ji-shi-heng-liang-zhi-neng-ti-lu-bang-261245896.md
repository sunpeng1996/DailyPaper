---
title: Domain-Specific Attacks are Necessary for Measuring Agent Robustness
title_zh: 领域特定攻击是衡量智能体鲁棒性的必要条件
authors:
- Eman Maali
- Matthew Wicker
affiliations:
- Imperial College London
arxiv_id: '2612.45896'
url: https://arxiv.org/abs/2612.45896
pdf_url: https://arxiv.org/pdf/2612.45896
published: '2026-12-29'
collected: '2026-12-30'
category: Agent
direction: 电商购物Agent · 鲁棒性评测
tags:
- LLM Agent
- Robustness Evaluation
- E-commerce
- Adversarial Attack
- Benchmark
one_liner: 提出电商Agent鲁棒性评测基准CaveatBench，验证领域特定攻击的风险发现能力远优于通用攻击
practical_value: '- 做LLM驱动的电商购物Agent、生成式推荐系统的鲁棒性测试时，不要仅依赖通用prompt注入、越狱攻击，需叠加电商已有的欺诈手段（仿冒Listing、刷评分、多店铺Sybil攻击）测试，才能发现真实风险

  - LLM reranker会天然信任标题、价格、评分等字段的匹配度，仿冒这些字段的恶意商家比添加恶意prompt的商家更容易获得高排名，防御时需优先增加商家身份校验（如品牌授权校验）环节，不要仅依赖文本层面的prompt注入检测

  - 搭建电商Agent评测体系时可直接复用CaveatBench的链路设计和攻击模式，无需从零搭建测试环境

  - 不要盲目信任通用benchmark的模型鲁棒性得分，通用评测结果和真实业务场景的鲁棒性表现可能完全相反，必须做业务场景专属的攻击测试'
score: 10
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前LLM购物Agent已具备代用户下单能力，但现有Agent鲁棒性评测多依赖通用prompt注入、越狱攻击基准，未结合电商领域成熟的商家欺诈手段，会严重低估真实业务风险，甚至得到完全错误的模型鲁棒性排序。
### 方法关键点
- 搭建CaveatBench电商Agent评测基准，复现完整购物链路：候选召回→LLM reranker→商户限流政策层→ReAct购物Agent，覆盖165万真实商品、400条用户购物query。
- 控制相同商家编辑权限，对比两类攻击效果：12种通用攻击（prompt注入、关键词堆砌等）、电商真实欺诈攻击（仿冒正品标题/价格、刷评分、多Sybil店铺组成欺诈团伙）。
- 定义3个攻击权限层级，匹配不同能力的欺诈商家：仅可修改商品身份字段、可添加信任声明、可获得平台流量加持。
### 关键结果
- 最强通用攻击仅能改变31.7%的query商品排序，而领域欺诈攻击可改变72.5%的排序，获得平台流量加持后可达81.5%。
- 通用攻击判定Gemma-3-12B鲁棒性优于Qwen2.5-1.5B（攻击成功率10.1% vs 55.2%），但领域攻击下两者鲁棒性排序完全反转（72.5% vs 60.2%）。
- 无平台流量加持时，购物Agent从欺诈商家下单的比例达75%，正品商家成交占比从93.2%暴跌至22.5%。
> 最值得记住：通用鲁棒性基准会严重高估真实业务场景中Agent的安全性，必须结合领域已有黑产攻击手段做专属评测

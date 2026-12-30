---
title: A Framework for Prompt Optimization and Translation Across Foundation Models
title_zh: 跨基础大模型的Prompt优化与迁移适配框架
authors:
- Abhinav Shankaranarayanan Venkataraman
- Athanasios N. Nikolakopoulos
- Vishwanath Kumaraswamy
- Tao Zhang
- Sarath Chander
- Rohit Saboo
- Suleiman A. Khan
affiliations:
- Amazon Special Projects
- Amazon Catalog AI
arxiv_id: '2612.45639'
url: https://arxiv.org/abs/2612.45639
pdf_url: https://arxiv.org/pdf/2612.45639
published: '2026-12-28'
collected: '2026-12-30'
category: LLM
direction: LLM Prompt跨模型迁移与自动优化
tags:
- Prompt Optimization
- Cross-Model Transfer
- Structured Generation
- LLM Deployment
- Prompt Engineering
one_liner: 提出分层可管控的Prompt适配框架，自动跨大模型迁移prompt，效果匹敌专家且降低97%手动工作量
practical_value: '- 做电商结构化属性抽取、商品理解这类Prompt驱动的LLM应用时，可复用prompt分层拆解思路：固定语义核心（规则、属性定义），仅优化模型相关的结构、接口组件，大幅降低模型迭代时的重写成本

  - 跨模型升级LLM服务时，可引入带硬约束（schema合法性、可解析性、合规性）+风险惩罚（解码稳定性、违规率）的搜索优化逻辑，替代纯人工重写prompt，能降90%+人力且保障效果不跌

  - 电商多模态商品理解场景，若用中等规模大模型，优先做prompt适配+多模态输入，可获得5%左右的召回提升，投入产出比远高于直接换超大模型'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
大模型迭代速度远快于生产LLM系统的维护周期，不同模型的对话模板、输出格式、多模态接口、解码策略差异极大，直接复用旧模型的prompt会导致结构化输出准确率、合法性暴跌，当前纯人工重写prompt的方式效率极低，无法支撑多模型栈的生产部署需求。

### 方法关键点
- 将prompt拆解为三层：可跨模型通用的语义核心（任务规则、属性定义等）、结构层（输出schema、约束规则）、接口层（模型专属对话模板、解码指令），仅优化后两层
- 构建分层搜索空间，覆盖通用适配规则、模型家族专属适配规则、能力专属适配规则，候选prompt需先通过硬约束校验（JSON合法性、可解析、合规）
- 优化目标为「任务效用 - λ*风险惩罚」，风险项惩罚schema违规、策略违规、随机解码下的输出不稳定性，适配过程支持回滚，避免效果下降超过阈值

### 关键实验
基于128K标注的电商商品结构化抽取数据集（覆盖文本、多模态场景），横跨8款主流大模型测试：自动prompt翻译效果与专家人工重写持平，手动迭代量减少97%；中等规模模型适配后F1最高提升2.2个点，多模态适配可带来约5个百分点的召回提升，大模型适配后也有0.5-1.5个点的F1增益；平均8-13次试验即可收敛。

最值得记住的一句话：prompt的语义核心可跨模型可靠迁移，只有结构、接口类组件需要针对性适配。

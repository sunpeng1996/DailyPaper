---
title: 'Bayesian Language Decision: Looking Back and Planning Ahead'
title_zh: 贝叶斯语言决策BLaDe：融合历史交互与未来规划的无训练决策框架
authors:
- Haicheng Huang
- Lang Lin
- Xinyang Liu
- Yanbo Wang
- Tianyu Chen
- Ruyi An
- Mingyuan Zhou
affiliations:
- The University of Texas at Austin
arxiv_id: '2611.35411'
url: https://arxiv.org/abs/2611.35411
pdf_url: https://arxiv.org/pdf/2611.35411
published: '2026-11-26'
collected: '2026-11-30'
category: Agent
direction: Agent 序列决策 · 快慢系统协同
tags:
- BLaDe
- Bayesian Inference
- System I-II
- Sequential Decision Making
- Training-Free
one_liner: 提出无训练框架BLaDe，通过贝叶斯规则融合历史交互与规划目标，提升冻结决策模型的序列任务表现
practical_value: '- 电商/推荐场景的长短兴趣协同可直接复用该架构：用低延迟排序模型（System I）做基础，定期调用大模型（System II）生成用户长期兴趣/业务目标（如大促转化、复购引导），无需微调基础模型，仅通过三次模型查询的概率加权即可平衡短期实时行为和长期目标，适合长周期转化优化场景

  - 目标引导的概率加权trick可直接落地：将历史行为对应的action概率作为先验，用(带目标的action概率/无目标的action概率)的w次方调整权重，实验显示w=2在多数场景表现最优，可快速适配不同业务的目标强需求（如搜索引导高客单价商品、推荐引导加购等）

  - 交互历史窗口可精简：实验验证最近4轮交互即可捕获80%以上的历史收益，扩展到8轮边际收益极低，业务中做上下文感知排序/推荐时无需存储过长交互序列，节省计算与存储成本'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前快慢系统协同的序列决策方案要么需要额外训练调整模型，要么每步调用System II规划模块推理成本过高，且历史交互反馈与长期规划目标的权重不可控，难以平衡短期实时体验与长期业务/用户价值。

### 方法关键点
- 基于贝叶斯推理建模决策逻辑：将历史交互对应的action概率作为先验，把规划目标的贡献转化为条件概率比值，无需显式预测每个action的未来结果，降低计算复杂度
- 完全训练-free框架：仅调用同一个冻结的System I模型三次，分别输入「仅当前观测」「观测+最近ℓ轮交互」「观测+规划目标」，得到三组action概率分布
- 可调权重平衡双目标：最终action得分公式为 `log(历史条件概率) + w*(log(目标条件概率) - log(无目标条件概率))`，w越大规划目标权重越高，可根据场景灵活调整
- 规划模块仅定期调用生成阶段性目标，无需每步触发，大幅降低System II的调用成本

### 关键实验结果
在BabyAI、MiniHack、Baba Is AI、ALFWorld四个交互基准上，覆盖API模型Jev、开源模型d3和Kev三个不同的System I决策模型，w=2时平均任务成功率从14.76%提升至40.38%；在ALFWorld家务任务上，Kev模型的成功率从24.6%提升到80.6%，环境交互步数减少52.5%，仅增加27%的推理耗时。

最值得记住的一句话：无需微调基础模型，仅通过推理阶段的多条件概率分布加权，即可让快决策模型同时兼顾实时交互反馈与长期规划目标，大幅提升序列任务表现。

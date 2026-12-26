---
title: Did Your LLM Really Forget? Measuring Factual Recall During LLM Post-Training
title_zh: LLM后训练阶段事实回忆遗忘的量化测量方法
authors:
- Thomas De Min
- Dawid J. Kopiczko
- Stéphane Lathuilière
- Elisa Ricci
- Massimiliano Mancini
- Yuki M. Asano
affiliations:
- University of Trento
- University of Technology Nuremberg
- Inria, Univ. Grenoble Alpes
- Fondazione Bruno Kessler
arxiv_id: '2612.38888'
url: https://arxiv.org/abs/2612.38888
pdf_url: https://arxiv.org/pdf/2612.38888
published: '2026-12-22'
collected: '2026-12-26'
category: Eval
direction: LLM训练 · 遗忘度量
tags:
- LLM Forgetting
- Post-training
- Factual Recall
- Evaluation Metric
- Sampling Variance
one_liner: 提出比特级认证的事实遗忘下界，解决传统方法高估LLM后训练阶段遗忘的问题
practical_value: '- 做垂直领域LLM微调（如电商商品知识库对齐、Agent技能微调）时，不要用单次采样结果判定知识遗忘，仅将采样数扩至4倍即可收回47.7%的误判遗忘，大幅降低不必要的知识重注成本

  - 训练过程中监控知识保留时，可复用论文提出的比特级下界度量，替代传统准确率差指标，减少误判带来的重训开销

  - 垂直领域SFT/DPO微调时无需过度焦虑事实遗忘：即使在完全无关数据上微调，也有大量事实的召回率会自发提升，无需重复注入已知知识'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
传统LLM后训练（SFT/DPO/RLHF）的遗忘度量方法存在三大缺陷：聚合准确率掩盖单个事实的增减波动；仅对比前后两个checkpoint无法捕捉训练过程中的召回率波动；忽略采样方差，把单次采样未召回直接判定为遗忘，严重高估真实遗忘程度，误导对齐策略、浪费训练成本。

### 方法关键点
- 跟踪全后训练轨迹的单事实召回概率：对每个事实采样128次生成结果，计算真实召回概率，而非用单次/greedy解码结果做二分类判定
- 量化采样方差的影响：用静态二项分布模拟采样波动，分离真实概率变化和采样误差带来的伪遗忘
- 提出比特级认证的遗忘下界：基于Clopper-Pearson置信区间计算基模型与后训练模型的召回概率对数比下界，保证以1-α的概率不高估遗忘，可扩展支持多checkpoint连续验证消除波动干扰

### 关键实验结果
在Olmo-3-7B、SmolLM3-3B、K2-Horizon-7B三个公开全量checkpoint序列上，用EntityQuestions、SimpleQA Verified、IKP三个事实QA数据集测试：
- 传统二分类遗忘判定误差极高：仅把后训练采样预算翻4倍，就能推翻47.7%的原遗忘判定，预算翻1024倍时推翻率达94.7%-99.5%
- 采样方差至少贡献30%以上的伪遗忘事件，部分模型的伪遗忘占比甚至超过真实波动
- 提出的下界度量一致性比传统二分类高10%以上，要求连续4个checkpoint都认证遗忘时，准确率可达92%以上

> 最值得记住的一句话：有限采样下的召回失败不能直接等同于灾难性遗忘，相当一部分“消失”的事实只要增加采样次数或等待后续训练步就能自行恢复

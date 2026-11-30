---
title: 'Beyond Post-hoc Rationales: Improving Reasoning SFT for LLM-based Recommendation'
title_zh: 脱离事后解释：面向LLM推荐系统的推理增强SFT优化方法
authors:
- Yufei Ye
- Jiaxin Deng
- Xingmei Wang
- Yingzhi He
- Jian Liang
- Ruiming Tang
- Cheng Luo
- Hao Wang
- Defu Lian
- Enhong Chen
affiliations:
- University of Science and Technology of China
- Kuaishou Technology
arxiv_id: '2611.36031'
url: https://arxiv.org/abs/2611.36031
pdf_url: https://arxiv.org/pdf/2611.36031
published: '2026-11-26'
collected: '2026-11-30'
category: GenRec
direction: 生成式推荐 · 推理SFT优化
tags:
- Generative Recommendation
- SFT
- Chain-of-Thought
- Semantic ID
- LLM4Rec
one_liner: 提出R2-SFT推理增强SFT框架，使LLM推荐的推理模式在SFT阶段超越非推理模式
practical_value: '- 训练推理式生成式推荐时，不要使用暴露目标item的CoT数据，避免模型学到不可泛化的事后解释逻辑，改用仅输入用户历史的target-blind合成方案，可大幅提升推理模式性能

  - CoT过滤不要依赖文本相似度、通用LLM打分这类文本层信号，改用目标SID的条件PPL作为过滤指标，和推荐目标对齐度更高，计算成本远低于基于NDCG的过滤方案

  - SFT阶段为带CoT的样本额外增加目标SID损失（权重0.5左右最优），可避免长推理文本稀释推荐目标的监督信号，同时不损失推理逻辑的学习效果

  - 训练数据混合加入无CoT的直接推荐样本、SID-文本双向对齐样本，可保证推理模式优化的同时，不降低原非推理模式的推荐性能'
score: 10
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
当前基于Semantic ID的生成式推荐引入CoT推理后，SFT阶段推理模式性能普遍比非推理模式低20%以上，现有解决方案要么需要RL高算力投入，要么增加推理延迟，根源有三：合成CoT时暴露目标导致事后解释泛化性差；文本层CoT过滤和推荐目标对齐度低；长推理文本稀释目标SID的监督信号。
### 方法关键点
- 数据合成：采用target-blind CoT合成方案，仅给教师模型输入用户历史行为的文本描述，不暴露目标item，避免生成不可泛化的事后解释
- CoT过滤：先用6%的无过滤混合数据热身得到PPL打分器，以目标SID的条件PPL作为过滤指标，保留50%低PPL的高质量CoT，与推荐目标直接对齐
- 训练优化：CoT样本采用双损失，常规CE损失叠加额外的目标SID损失（最优权重λ=0.5），强化最终推荐目标的监督信号；训练数据混合SID-文本对齐、无CoT推荐、带CoT推理三类数据，保留原有非推理能力
### 关键结果
在RecIF-Bench的短视频、广告、商品三个工业数据集上测试：
- 对比OpenOneRec-SFT基线，推理模式Pass@32平均提升69%，且三个域推理模式均超过非推理模式
- 推理模式Pass@32超过经RL优化的OpenOneRec基线，短视频域提升25.6%，广告域提升9.2%
- 非推理模式性能无下降，广告和短视频域反而有小幅提升
### 核心结论
文本层CoT质量与Semantic ID推荐目标几乎无相关性（Spearman相关系数仅0.07），所有CoT处理逻辑必须对齐SID层推荐目标才能真正带来收益

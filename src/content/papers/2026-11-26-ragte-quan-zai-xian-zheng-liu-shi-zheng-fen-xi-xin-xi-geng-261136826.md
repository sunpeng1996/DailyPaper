---
title: 'More Informed Teachers, Less Reliable Supervision: An Empirical Analysis of
  Privileged On-Policy Distillation for Retrieval-Augmented Generation'
title_zh: RAG特权在线蒸馏实证分析：信息更全的教师未必提供更有效监督
authors:
- Shaoping Huang
- Chenhui Hu
- Zhuoran Jin
- Jiachun Li
- Chenhao Yuan
- Tianyi Men
- Shizhu He
- Jun Zhao
affiliations:
- 中国科学院大学
- 中国科学院自动化研究所复杂系统认知与决策智能重点实验室
arxiv_id: '2611.36826'
url: https://arxiv.org/abs/2611.36826
pdf_url: https://arxiv.org/pdf/2611.36826
published: '2026-11-26'
collected: '2026-11-30'
category: RAG
direction: RAG优化 · 特权在线蒸馏机制分析
tags:
- RAG
- On-Policy Distillation
- Knowledge Distillation
- LLM Training
- Multi-hop QA
one_liner: 实证发现RAG在线蒸馏中给教师增加黄金证据反而可能降低效果，通过三要素解释机制并验证干预方案
practical_value: '- 做业务RAG蒸馏训练时不要盲目给教师加额外特权信息（如内部标注的黄金证据），优先做AB测试验证收益，避免无效投入

  - OPD优化可参考可达性-投影-兼容性三要素排查问题：先确认学生生成内容包含目标答案，再提取任务相关有效候选，最后保证Token级奖励和目标答案对齐

  - OPD训练可引入答案空间投影+双教师Token选通机制：仅保留两个教师都给正奖励的目标答案Token，能显著提升多轮推理类任务效果（如电商导购多轮问答、商品属性抽取类RAG）

  - 奖励rescaling对OPD效果提升有限，无需花过多精力在奖励数值校准上，优先优化序列和Token级的对齐'
score: 8
source: huggingface-daily
depth: full_pdf
---

# 动机
现有特权蒸馏默认给教师越多信息监督质量越高，但On-policy Distillation（OPD）是基于学生生成的内容打分而非直接模仿教师输出，特权信息能否转化为有效监督尚未验证；尤其RAG场景下多跳推理依赖证据，亟需明确特权信息的作用边界，避免无效训练投入。

# 方法关键点
- 严格控制变量实验：固定学生模型、召回文档、训练数据、优化预算，仅改变教师可访问的特权信息（仅黄金答案/黄金答案+黄金证据/可见证据+黄金答案三类）
- 提出三要素分析框架：可达性（学生生成内容是否包含可用答案）、投影（能否从生成内容中提取出任务相关候选）、兼容性（Token级权重是否支持候选答案）
- 三类干预验证：奖励重缩放、答案空间投影、答案感知Token选通（ASA-OPD，仅保留双教师均给正奖励的Token）

# 关键结果
在HotpotQA、2Wiki、MuSiQue、QASC四个多跳QA数据集上测试，学生用Qwen3-14B+LoRA，教师用Qwen3-32B：
1. 给教师加黄金证据后，HotpotQA F1降2.05，MuSiQue F1降2.72，2Wiki F1仅升0.13，无稳定收益
2. 特权教师选对正确答案的比例比随机高4.22%，但57.6%的正确答案Span获得负净权重，兼容问题是核心瓶颈
3. 让OPD和SFT打分相同的标准化答案序列，两者层间梯度一致性差距缩小93.8%~99.3%
4. ASA-OPD在HotpotQA、2Wiki、MuSiQue上比同更新率的随机选通分别高14.21、14.62、7.37 F1

# 核心结论
特权信息只有转化为和任务目标对齐的答案级、Token级监督信号时才能发挥价值，更多教师信息≠更有效监督

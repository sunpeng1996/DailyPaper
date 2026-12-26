---
title: What Drives On-Policy Self-Distillation? From Privileged Information to Epistemic
  Contrast
title_zh: 同策略自蒸馏的驱动机制探究：从特权信息到认知对比
authors:
- Yongkang Yang
- Zhezheng Hao
- Jiarui Yu
- Hong Wang
- Lixin Liu
- Qiang Lin
- Xiaoyun Liang
- Hande Dong
affiliations:
- Tencent
- Zhejiang University
- Tsinghua University
arxiv_id: '2612.40749'
url: https://arxiv.org/abs/2612.40749
pdf_url: https://arxiv.org/pdf/2612.40749
published: '2026-12-23'
collected: '2026-12-26'
category: Training
direction: LLM自蒸馏 · 推理能力优化
tags:
- Self-Distillation
- LLM Reasoning
- On-Policy Training
- Epistemic Contrast
- EpiC
one_liner: 揭示同策略自蒸馏核心驱动为认知反差，提出无参考解的EpiC方法提升LLM推理能力
practical_value: '- 做LLM/推荐模型蒸馏时可复用认知反差预判方法：蒸馏前先统计教师/学生的反思标记密度差，提前预判蒸馏增益，避免无效调参浪费算力，不要盲目给教师喂全量参考解，反而会降低反差导致效果退化

  - Agent推理模块微调可复用EpiC架构：无需额外标注数据，仅构造「鼓励反思」和「鼓励直接回答」两类提示输入冻结基座，即可蒸馏出更强的推理能力，大幅降低标注成本

  - 推荐系统蒸馏可突破单教师天花板：构造难/易两类上下文的教师输出做对比蒸馏，替代传统单教师模仿，可超越原有教师模型的效果上限'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有On-Policy Self-Distillation（OPSD）方法被认为靠特权上下文（如参考解）传递知识，但实际效果不稳定甚至出现退化，且错误/无关上下文也能带来增益，原有知识传递的机制解释完全失效，亟需明确OPSD的核心驱动因素。

### 方法关键点
- 提出**认知反差定律**：OPSD的增益由教师和学生训练前的反射水平差决定，反射水平用「wait/however/check」等反思标记的密度量化，线性回归拟合度R²达0.97以上，可提前预判蒸馏效果；参考解会让教师走后见之明捷径，反而降低认知反差。
- 提出**EpiC自蒸馏方法**：给冻结的基座模型分别输入鼓励反思的c+上下文和鼓励直接回答的c-上下文，放大两者的token分布差构造静态蒸馏目标，学生通过前向KL拟合目标，无需参考解、验证器或额外推理成本。
- 理论证明EpiC处于严格凸优化区间，唯一最优解超过单教师上限，避免迭代漂移，α参数控制反差强度和KL失真的权衡，默认α=2.0即可适配所有场景。

### 关键实验
覆盖Qwen3、SmolLM3、Olmo-3三个系列6个模型，4种自蒸馏设置共14种配置，在竞赛数学、SciBench、LogiQA、LiveCodeBench上测试：EpiC在所有配置上均超过基线，NT→NT设置下Qwen3-4B平均准确率从41%提升到71.6%，超SOTA无监督自蒸馏基线STONE 17.4个百分点，跨域推理平均提升1.2-12.9个百分点，训练全程稳定无崩溃。

### 最值得记住的一句话
OPSD的核心驱动不是教师传递的知识内容，而是师生间的认知反差，正确参考解反而会抑制反思降低蒸馏收益。

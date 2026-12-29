---
title: 'Put the Gold Labels on the Shortcut-Breaking Data: Label Allocation for Robust
  Distillation from LLM Teachers'
title_zh: 面向鲁棒LLM知识蒸馏的金标分配策略：优先标注捷径打破样本
authors:
- Seunghui Jwa
- Minsu Oh
- Chanjun Park
- Yeo-Chan Yoon
affiliations:
- Jeju National University
- Soongsil University
arxiv_id: '2612.42458'
url: https://arxiv.org/abs/2612.42458
pdf_url: https://arxiv.org/pdf/2612.42458
published: '2026-12-26'
collected: '2026-12-29'
category: Training
direction: 知识蒸馏 · 标签分配策略优化
tags:
- Knowledge-Distillation
- Label-Allocation
- OOD-Robustness
- LLM-Teacher
- Low-Resource-Training
one_liner: 提出Gold-on-Added(GoA)金标分配规则，仅给捷径打破样本打金标，用半预算实现全金标级OOD精度
practical_value: '- 做LLM蒸馏小模型时，优先把人工标注预算花在难例/反例/捷径打破样本上，不要按置信度采样，OOD精度可提升5%-20%，适合推荐意图分类、query理解、违规内容识别等对鲁棒性要求高的场景

  - 标注预算极少时，可先标注少量捷径打破样本训练辅助标注器，自动标注剩余同类型难例，仅用1/8的金标就能达到全金标99%的精度，大幅降低标注成本

  - 同时需要保障分布内和OOD精度时，可将标注预算按比例拆分给基础样本和难例，综合效果优于传统不确定性采样，适配搜索query分类既要覆盖常见场景又要处理长尾case的需求'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
LLM作为教师蒸馏得到的小模型推理成本极低，但容易学习训练数据中的表面捷径（例如语义匹配仅看词重叠、忽略语序逻辑），OOD泛化能力差；添加捷径打破样本可提升鲁棒性，但如果这类样本用LLM打标，会损失50%以上的OOD增益，全量打金标成本又过高，有限金标预算的最优分配方式是核心痛点。

### 方法关键点
- 核心策略Gold-on-Added（GoA）：将全部金标预算分配给专门的捷径打破（added）样本，基础任务样本全部用LLM教师输出的软标训练
- 低预算适配方案GoA+L：仅标注部分捷径打破样本，训练辅助标注器为剩余同类型样本打标，替换LLM教师的标签
-  checkpoint选择不需要额外金标，直接保留和LLM教师标注匹配度最高的 checkpoint 即可

### 关键实验
在3个句子对任务（自然语言推理、语义匹配、事实核验）、5个不同规模LLM教师、TinyBERT-4L学生模型的设置下：
- GoA仅用半量金标，在7个教师-任务组合上全部显著优于纯KD和反向分配策略，OOD精度比不确定性采样高0.025~0.096，达到甚至超过全量金标训练的OOD精度
- GoA+L仅用1/4金标就能达到GoA全量金标的OOD精度，平均精度差仅0.004
- 相同数量的LLM标注错误，放在捷径打破样本上造成的OOD精度损失是基础样本的1~19倍

### 最值得记住的一句话
标注预算的优先级应该按样本对泛化的贡献分配，而不是按模型置信度或者标注成本分配，难例/反例上的1个金标价值远高于普通样本的10个金标

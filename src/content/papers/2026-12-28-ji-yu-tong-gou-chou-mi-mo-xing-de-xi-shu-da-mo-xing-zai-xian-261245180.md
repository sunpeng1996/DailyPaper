---
title: 'Learn from Your Better Self: On-Policy Recovery for Sparse Language Models'
title_zh: 基于同构稠密模型的稀疏大模型在线策略恢复方法
authors:
- Zhiyi Hong
- Yi Yang
- Quantong Qiu
- Yihang Lou
- Jianye Hou
- Wenwen Xia
- Junwei Yang
- Juntao Li
affiliations:
- Soochow University
- Peking University
- The Chinese University of Hong Kong
- University of Cambridge
arxiv_id: '2612.45180'
url: https://arxiv.org/abs/2612.45180
pdf_url: https://arxiv.org/pdf/2612.45180
published: '2026-12-28'
collected: '2026-12-29'
category: Training
direction: LLM稀疏化 · 在线策略蒸馏
tags:
- Sparse Attention
- Knowledge Distillation
- On-Policy Training
- Efficient LLM
- Dense-to-Sparse
one_liner: 提出SparseOPD蒸馏框架，用原稠密checkpoint监督稀疏学生生成轨迹，恢复性能同时保留稀疏推理加速
practical_value: '- 业务中使用稀疏大模型做推荐文案生成、用户Query理解的场景，可直接复用SparseOPD做稠密到稀疏的模型转换，无需重新预训练，保留95%以上原模型性能的同时拿到1.5x以上推理加速，降低部署成本

  - 做蒸馏/微调训练时可借鉴LowP-40 trick：仅监督学生生成Token中概率最低的40%位置，覆盖99%以上有效梯度，训练速度提升1.19x且几乎无效果损失，适合大模型落地的训练提速

  - 生成式推荐/Agent场景如果采用了KV cache剪枝、滑动窗口注意力等自定义高效结构，可复用核心思路：用原高性能模型做特权老师，在新结构生成的轨迹上做在线监督，快速对齐效果，避免全量预训练'
score: 9
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
稀疏注意力可大幅降低大模型长上下文推理成本，但直接将稠密预训练模型转为稀疏结构会出现推理漂移：早期Token偏差通过自回归反馈不断放大，导致推理能力下降、生成长度冗余，抵消了稀疏的速度优势。现有稀疏恢复方法均在固定稠密轨迹上训练，覆盖不到稀疏模型实际推理时访问的状态，恢复效果有限。

### 方法关键点
- 提出SparseOPD框架：冻结原稠密checkpoint作为特权老师，稀疏副本作为学生，每轮训练先让当前稀疏学生生成轨迹，再用稠密老师在这些稀疏前缀上计算next-token分布，采用正向/反向KL做监督训练学生，每轮更新后重新生成轨迹保证状态覆盖
- 提出LowP-40优化：仅监督稀疏学生生成的Token中概率最低的40%位置，覆盖99%以上有效梯度，进一步提升训练效率

### 关键实验
在Qwen3-4B、Qwen3-14B、Ministral-3-14B三个模型上测试，对比CE恢复、固定轨迹蒸馏基线：AIME 2026数据集上，Qwen3-4B的Mean@8从稀疏基线的44.17%恢复到63.33%，接近稠密基线的63.75%；Qwen3-14B上甚至超过稠密基线2.08个百分点；Qwen3-4B在HMMT数据集上保留1.73倍请求级推理加速的同时，将Hit-cap率从45.83%降到22.35%；LowP-40把SparseOPD端到端训练速度提升1.19倍，性能几乎无损失。

最值得记住的一句话：当为了效率对预训练模型做结构改造时，可用原模型作为特权老师，在改造后模型实际访问的状态上做在线监督，既能保留改造的速度优势，又能最小化性能损失。

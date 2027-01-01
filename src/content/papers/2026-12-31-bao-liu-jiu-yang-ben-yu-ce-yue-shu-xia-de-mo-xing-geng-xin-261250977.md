---
title: Learning While Preserving Old Predictions
title_zh: 保留旧样本预测约束下的模型更新优化机制研究
authors:
- Ning Shi
- Zhanguang Xu
- Langyue Gao
- Hassan Khodaiemehr
- Chen Feng
affiliations:
- Shanghai Bohan Shu Tech Com.
- New York University
- University of British Columbia
arxiv_id: '2612.50977'
url: https://arxiv.org/abs/2612.50977
pdf_url: https://arxiv.org/pdf/2612.50977
published: '2026-12-31'
collected: '2027-01-01'
category: Training
direction: 持续学习 · 模型更新约束优化
tags:
- ContinualLearning
- ModelFineTuning
- CatastrophicForgetting
- ConvexOptimization
- LLMAdapter
one_liner: 证明单保护样本替换可反转最优更新空间排序，提出免最优计算的排序验证方法
practical_value: '- 电商/推荐模型做增量更新时，不要随机选择保护样本，优先筛选特征方向与新任务梯度重叠度低的旧样本，减少对新任务学习能力的损耗

  - 微调LLM做商品分类、文案生成等增量任务时，可复用文中的轻量排序测试，无需跑完全量训练即可提前判断不同LoRA配置、参数更新子集的收益高低，降低试错成本

  - 增量更新需要约束旧样本预测漂移时，可复用文中凸损失上界计算方法，无需遍历所有可行更新即可验证当前方案是否满足旧样本约束，提升工程校验效率'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
持续学习场景下，模型更新时需要保留旧样本预测结果以避免灾难性遗忘，但现有研究很少关注保护样本选择与更新空间的匹配关系，仅靠对比训练损失无法排除优化器差异的干扰，无法确定哪种更新方案的真实学习能力更强。

### 方法关键点
- 定义两类等维度更新空间，在相同权重位移距离、相同旧预测保留约束下，对比不同更新空间的新任务损失下降上限
- 针对仿射分数、凸损失场景，提出基于可行步增益和竞争空间上界的排序验证方法，无需计算最优更新即可判断最优更新空间
- 设计区间验证机制，仅需少量梯度评估即可验证某一距离区间内的更新空间排序是否一致

### 关键实验
- 手写数字分类任务：8960组单保护样本替换对比中，2337组在权重位移0.2时反转最优更新空间排序，中位数相对收益差9.4%；2011组反转在[0.2,1.0]区间持续存在，其中1361组在新任务验证集上保持排序一致
- Qwen3-8B增量微调任务：约束旧文章目标token对数概率漂移时，符合训练集漂移约束的更新方案仍可能在未见过的旧文章上出现漂移，直接更新路径在7/18个符合旧约束的场景下优于低秩因子更新路径

### 核心结论
保护样本的选择不是简单的采样问题，它直接决定了更新空间中被移除的梯度方向，进而决定哪种参数更新方案能获得更高的新任务学习收益

---
title: Aligning LLMs with Human Response Distributions via Energy Score Post-Training
title_zh: 基于能量分数后训练实现大模型与人类响应分布对齐
authors:
- Yu-Shiou Willy Lin
- Kaizheng Wang
- Yaqi Duan
- Garud Iyengar
affiliations:
- Columbia University, IEOR
- Columbia University, Data Science Institute
- New York University, Stern School of Business
arxiv_id: '2612.44975'
url: https://arxiv.org/abs/2612.44975
pdf_url: https://arxiv.org/pdf/2612.44975
published: '2026-12-28'
collected: '2026-12-29'
category: Training
direction: 大模型后训练 · 分布对齐
tags:
- LLM Alignment
- Energy Score
- Post-Training
- GRPO
- Distribution Alignment
- LoRA
one_liner: 提出无需额外奖励模型的ESPOT后训练方法，对齐LLM开放响应与人类分布，支持利用不完整标注数据
practical_value: '- 电商用户评论模拟、新品市场调研、用户Agent仿真等场景，可直接复用ESPOT的分布对齐思路，避免生成内容同质化，更贴合真实用户群体的分布特征

  - 业务存在大量不完整标注（如仅有评分无评论、仅有点击无反馈文案）时，可拆分多维度对齐目标，用部分标注单独监督对应特征，大幅提升标注利用率

  - 无需训练独立Reward Model，直接用能量分数+GRPO做策略优化，可减少RLHF流程中的奖励模型偏差，适配生成式推荐的商品文案、评价内容生成对齐任务

  - 能量分数目标天然平衡生成保真度与多样性，可替换现有生成式推荐的优化目标，有效缓解生成内容的mode collapse问题'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
LLM被广泛用作人类群体数字孪生，应用于市场调研、用户行为模拟、多Agent仿真等场景，但现有LLM生成的开放响应同质化严重，无法复现真实人类群体的分布多样性，RLHF等偏好对齐方法还会进一步加剧模式坍缩；同时业务中存在大量不完整标注（如电商场景下大量商品评分仅带星级无文字评论），现有SFT、RLHF方法无法有效利用这类部分标注数据。

### 方法关键点
- 基于能量分数构建优化目标，同时约束生成响应与人类样本的相似度、生成样本之间的差异性，自动平衡生成保真度和多样性
- 无需单独训练奖励模型，直接基于人类样本与生成样本的两两特征距离计算反馈信号，结合GRPO做策略梯度更新，仅需LoRA微调即可生效
- 支持拆分多维度对齐目标（如评分、评论语义、长度、情感），每个维度仅用对应有标注的样本监督，可充分利用不完整标注数据

### 关键实验
在Goodreads书评数据集上测试，对比Base LLM、SFT基线：
1. 训练用的Qwen3编码器下，ESPOT将生成与人类评论的能量距离降低11.2%，跨未参与训练的BGE-M3、E5编码器仍有7.7%~8.4%的降幅
2. 无直接优化的评论长度、情感分布偏差分别降低5.1%、6.5%
3. 大量评分+少量评论的不完整标注场景下，SFT会出现生成分布漂移，ESPOT仍能稳定提升对齐效果

### 核心结论
当需要LLM模拟人类群体分布而非输出单一最优响应时，基于能量分数的分布对齐目标比传统SFT、偏好对齐更适配，且能充分利用不完整标注数据

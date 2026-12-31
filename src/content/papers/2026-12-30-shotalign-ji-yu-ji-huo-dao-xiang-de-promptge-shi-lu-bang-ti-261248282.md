---
title: 'ShotAlign: Improving Prompt Format Robustness with Activation Steering'
title_zh: ShotAlign：基于激活导向的Prompt格式鲁棒性提升方法
authors:
- Branislav Pecher
- Jan Cegin
- Robert Belanec
- Simon Ostermann
affiliations:
- Kempelen Institute of Intelligent Technologies
- Brno University of Technology
- German Research Institute for Artificial Intelligence (DFKI)
arxiv_id: '2612.48282'
url: https://arxiv.org/abs/2612.48282
pdf_url: https://arxiv.org/pdf/2612.48282
published: '2026-12-30'
collected: '2026-12-31'
category: LLM
direction: LLM提示鲁棒性 · 激活导向对齐
tags:
- ActivationSteering
- PromptRobustness
- Zero-shot
- Few-shotAlignment
- LLMInference
one_liner: 无训练激活偏移方法对齐零样本与少样本隐态 大幅降低LLM prompt格式敏感度 推理成本接近零样本
practical_value: '- 落地LLM驱动的电商导购、智能客服、用户query理解场景时，可复用ShotAlign思路，针对业务常用的prompt模板预计算格式对齐向量，无需每次推理携带少样本示例，既降低token成本，又减少不同模板输出的一致性波动

  - 自有部署开源LLM的业务可直接复用方案：仅需10条无标注样例+50条标注dev数据即可生成某类prompt格式的steering向量，成本远低于一致性LoRA微调、多模板集成，ROI极高

  - 跨任务场景可直接复用MCQA类任务的少样本偏移向量，无需为每个小样本分类任务单独构造少样本示例，适配多类目商品分类、用户意图识别等业务场景'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
LLM对prompt的大小写、分隔符、选项布局等不影响语义的格式变化高度敏感，同一指令不同格式的准确率差可达数十点，甚至会让强模型的表现跌到随机水平。少样本提示可大幅消除这种波动，但每一次推理都需要携带示例，token成本随查询量线性增长；现有方案中，多模板集成成本过高，一致性训练需要微调，校准方法仅能消除部分敏感度，缺少成本低、效果好的落地方案。

### 方法关键点
- 完全无训练，仅需预计算每个prompt格式的steering向量，推理时在指定层的残差流最后token位置加对应向量，即可将零样本prompt的隐态对齐到同模板的少样本状态，无额外推理token，成本接近零样本
- 向量可拆解为两部分：MeanAlign部分对齐不同格式的零样本隐态均值，消除格式带来的固有偏移；少样本偏移部分统一将所有格式的隐态拉到少样本表现水平，两部分可独立复用
- 支持跨任务迁移，MCQA类任务的少样本偏移向量可直接迁移到其他MCQA任务甚至分类任务，精度损失极小

### 关键实验
覆盖8个开源指令微调LLM（参数量3B~32B）、10个数据集（6个MCQA+4个分类），便宜版ShotAlign将MCQA任务不同格式的准确率中位数差从17.4降至3.9，分类任务从16.0降至7.2，推理成本仅比零样本高不到2倍，效果超过Batch Calibration等所有同成本基线，可拿到少样本提示65%的精度收益，成本仅为少样本的1/3左右。

### 最值得记住的一句话
完整prompt下格式波动是最大的准确率干扰源，缺失信息优先补全prompt文本，格式敏感度用Activation Steering解决ROI最高

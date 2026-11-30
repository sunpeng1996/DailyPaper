---
title: 'Let Expert Confidence Guide LoRA Merging: Margin-Aware Spectral Adaptation'
title_zh: 基于专家置信度引导的LoRA合并：边距感知谱自适应方法
authors:
- Alexandre Molohio
- Gabriel Azpitarte
- Zakaria El Ouahidi
- Weiyue Li
- Yan Luo
- Mengyu Wang
affiliations:
- Harvard University
- Sorbonne Université
- École Polytechnique
- CentraleSupélec
arxiv_id: '2611.37767'
url: https://arxiv.org/abs/2611.37767
pdf_url: https://arxiv.org/pdf/2611.37767
published: '2026-11-27'
collected: '2026-11-30'
category: Training
direction: 大模型高效适配 · LoRA多专家合并
tags:
- LoRA
- Model Merging
- PEFT
- Few-shot
- Spectral Adaptation
one_liner: 提出无需标注无需训练的MASAR LoRA合并方法，单样本即可超越标注调优基线
practical_value: '- 电商多场景推荐/广告大模型可直接复用该方案合并多场景LoRA：每个场景仅需1个无标注样本即可将多个单场景LoRA合并为单模型，无需多任务联合训练，大幅降本提效

  - 可借鉴置信度自适应谱平滑思路优化现有LoRA合并方案：根据LoRA在对应场景的Top2预测得分差动态调整奇异值压缩比例，平衡跨场景干扰和单场景效果

  - 多技能Agent的LoRA合并可直接落地：将不同技能的Agent LoRA用该方法合并为单模型，无需路由模块即可同时支持多技能，降低推理时延

  - 无标注调优逻辑可直接复用：不需要标注数据和网格搜索超参，工程落地成本极低，可快速集成到现有LoRA生产管线中'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有LoRA多专家合并方案存在两大缺陷：统一平滑奇异值的方案会削弱高置信度专家的学习效果；依赖标注数据调超参的方案落地成本高，无法适配不同训练方式得到的置信度差异大的LoRA专家，任务干扰和专家能力保留的平衡问题尚未得到低成本解决。

### 方法关键点
- 以LoRA专家和预训练模型在单无标注样本上的预测边距（Top2得分差）的比值作为置信度，动态调整奇异值平滑程度：低置信度专家完全平滑抑制干扰，高置信度专家保留更多原始谱信息
- 用LoRA权重的右奇异向量补充单样本覆盖不到的输入方向，扩充合并约束空间，解决单样本输入方向覆盖不足的问题
- 闭形式合并公式，无需梯度训练、无需标注数据、无需超参搜索，可直接适配视觉、语言等多模态模型

### 关键结果数字
在CLIP ViT-B/32上，平均准确率比最优无标注基线高7.4个点，比最优标注调优基线高3.2个点；在ViT-L/14和Llama-3-8B的6个NLI任务上均为最优无标注方案，性能匹配甚至超过标注调优的基线。

### 核心结论
LoRA合并的最优奇异值平滑程度与专家预测置信度正相关，仅需1个无标注样本即可实现优于标注调优的合并效果。

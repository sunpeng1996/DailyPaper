---
title: Decision-Native Multimodal Clinical Modeling via Anatomical Grounding and Confidence
  Calibration
title_zh: 基于解剖学锚定与置信度校准的决策原生多模态临床建模
authors:
- Juntao Jiang
- Wenqi Zhong
- Guangyu Guo
- Dexia Chen
- Yilong Hu
- Yunhao Bai
- Zhenyu Yi
- Jianwei Xu
- Tony C. W. Mok
- Muxuan Gao
affiliations:
- Zhejiang University
- DAMO Academy, Alibaba Group
- Hupan Lab
- East China Normal University
- Shanghai Jiao Tong University
arxiv_id: '2611.32993'
url: https://arxiv.org/abs/2611.32993
pdf_url: https://arxiv.org/pdf/2611.32993
published: '2026-11-23'
collected: '2026-11-29'
category: Multimodal
direction: 多模态临床VLM决策优化
tags:
- Multimodal
- Confidence Calibration
- Counterfactual Training
- Vision-Language Model
- Medical AI
one_liner: 提出解剖锚定、反事实校准的多模态临床决策模型Radev及配套CT诊断基准
practical_value: '- 反事实置信度校准（CCT）思路可迁移到LLM4Rec/生成式搜索的输出置信度优化，通过干预用户历史、item核心属性等关键特征，调整模型置信度和决策依据的关联性，降低对幻觉推荐的误信任

  - Query引导的动态特征选择机制可复用在多模态推荐的特征压缩阶段，根据用户查询仅激活对应维度的视觉/文本特征，减少冗余计算，降低推理开销

  - 单次前向直接输出候选概率替代自回归解码的设计，可优化生成式推荐的推理速度，减少KV cache占用，适合高QPS的电商推荐场景'
score: 4
source: huggingface-daily
depth: abstract
---

### 动机
现有3D医疗多模态模型存在自回归解码置信度未校准、依赖无关解剖区域特征shortcut的问题，无法满足CT临床决策对可解释性、置信度可靠性的要求。
### 方法关键点
1. 提出Radev决策原生多模态模型：用冻结3D编码器提取可复用器官级特征，由query动态选择对应解剖边界内的2D切片特征，压缩为紧凑视觉token后输入语言基座，单次前向直接输出候选概率，无需自回归解码；
2. 提出反事实校准训练（CCT）：对比完整和器官干预后的表征预测结果，移除目标器官证据导致决策质量下降时鼓励置信度降低，移除无关器官时惩罚置信度过度下降；
3. 构建CT-Verdict基准，覆盖二分类病灶检测、多选问答、严重程度分级三类任务，包含分布内/外部队列。
### 关键结果
决策精度、置信度校准效果均显著优于SOTA，分布偏移场景下泛化性更强

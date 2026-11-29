---
title: 'RePace: Reasoning about Demonstration Speedup for Faster Vision-Language-Action
  Policies'
title_zh: RePace：面向视觉-语言-动作策略的演示加速推理框架
authors:
- Insup Lee
- Hojin Jeon
- Sunguk Shin
- Seoungbin Bae
- Taekwan Kim
- Jinwoo Shin
- Dongsu Han
affiliations:
- KAIST
- Korea University
- RLWRLD
arxiv_id: '2611.34864'
url: https://arxiv.org/abs/2611.34864
pdf_url: https://arxiv.org/pdf/2611.34864
published: '2026-11-25'
collected: '2026-11-29'
category: Agent
direction: 多模态Agent · 演示数据加速优化
tags:
- VLA
- LLM Reasoning
- Policy Optimization
- Offline Data Processing
- Training Speedup
one_liner: 基于LLM离线推理演示数据逐段加速系数，训练高效VLA策略，部署无需额外模块
practical_value: '- 处理人工标注/演示类序列数据时，可借鉴逐窗口动态调整压缩倍率的思路，替代固定倍率压缩，在保留有效信息的前提下降低训练数据量

  - 优化序列类训练数据时，可引入预训练大模型结合上下文语义（如用户行为序列、Agent动作序列）自动选择最优压缩策略，无需额外部署模块

  - 离线数据预处理阶段可加入不同处理方案的效果校验环节，对比特征-标签对一致性，平衡数据压缩率与下游任务效果'
score: 4
source: arxiv-cs.AI
depth: abstract
---

### 动机
VLA策略训练依赖的人类演示数据通常动作偏保守缓慢，直接微调会导致部署后策略执行效率低；现有离线加速方法为单片段分配固定加速系数，无法适配同一片段内不同动作的精度要求。
### 方法关键点
1. 提出RePace离线推理框架，针对同一动作序列先计算各候选加速系数的序列缩短效果，对比生成的观测-动作训练对质量
2. 基于预训练LM结合任务指令、连续窗口的视觉上下文与原始动作特征，推理各片段最优加速系数，生成全序列提速配置
### 关键结果
在LIBERO、RoboCasa-Kitchen数据集上整体任务执行效率优于基线；Franka机械臂三类操作任务上，成功率持平或超过现有加速基线，成功试次完成速度更快

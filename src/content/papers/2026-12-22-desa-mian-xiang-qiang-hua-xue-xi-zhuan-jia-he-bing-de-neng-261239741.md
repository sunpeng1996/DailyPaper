---
title: 'DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts'
title_zh: DESA：面向强化学习专家合并的能量分配谱方法
authors:
- Hongbo Zhao
- Fanhu Zeng
- Mingkun Yang
- Fei Zhu
- Zhibo Yang
- Shuai Bai
- Gaofeng Meng
- Zhaoxiang Zhang
affiliations:
- Institute of Automation, CAS
- University of Chinese Academy of Sciences
- Imperial College London
- Alibaba Token Hub, Alibaba Group
- CAIR, HKISI-CAS
arxiv_id: '2612.39741'
url: https://arxiv.org/abs/2612.39741
pdf_url: https://arxiv.org/pdf/2612.39741
published: '2026-12-22'
collected: '2026-12-27'
category: Training
direction: LLM 强化专家无训练合并优化
tags:
- Model Merging
- RLVR
- Spectral Merging
- LLM Post-training
- Expert Fusion
one_liner: 面向RLVR训练的多专家，提出显式能量分配的无训练谱合并方法，性能优于现有SOTA
practical_value: '- 合并多场景RL优化的LLM专家（如电商不同类目导购Agent、多品类生成式推荐专家）时，可直接复用DESA的能量分配逻辑，无需重训也不增加推理成本，避免低流量场景专家的能力被高流量场景稀释

  - RLVR训练的模型任务向量在bf16下有极高稀疏性，不要用基于坐标的稀疏化合并方法（如TIES、DARE），优先选择谱合并方案，避免量化导致的有效信号损失

  - 针对多能力Agent的模型合并，可通过β系数调整能量均衡强度、设置ϕ保留下限平衡各场景性能，适合多场景电商客服、多任务推荐Agent的能力整合'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有模型合并方法主要适配SFT训练的专家，针对RLVR（带可验证奖励的强化学习）训练的多专家时效果极差：RLVR的任务向量更新幅度仅为SFT的千分之一，bf16下平均72.48%的参数量化为零，坐标级合并信号完全失效；且不同专家的更新能量差可达7倍，传统谱合并的供给决定式能量分配会导致低能量专家的能力恢复率不足40%，无法保留各专家的互补能力。
### 方法关键点
- 对每个RLVR专家的任务向量做截断SVD，拼接所有专家的SVD因子构建共享正交谱框架，保留各专家的核心更新方向
- 设计显式能量分配规则：用β参数控制均衡强度（β=0匹配传统谱合并、β=1完全均分、β>1向低能量专家倾斜），叠加保留下限ϕ_i避免低能量专家的能量被过度削减
- 对每个专家的奇异值做块级缩放匹配目标能量预算，最后全局重归一化控制总更新幅度，全程无训练成本
### 关键实验
在两个场景验证：1）语言场景基于Qwen2.5-7B的5个RLVR专家（表格推理、工具调用、具身Agent、医疗、数学）；2）多模态场景基于OneThinker-SFT的4个RLVR专家（空间推理、视频定位、时序Grounding、数学），对比TSV、Iso-C、TIES等17种SOTA合并方法：
- 语言场景平均恢复率达82.29%，较次优方案提升7.96个百分点
- 多模态场景平均恢复率达114.70%，较次优方案提升22.57个百分点，部分场景性能超过联合RL训练的效果
### 核心结论
RL训练专家的合并质量核心不在于保留多少谱方向，而在于如何显式分配各专家的能量预算，避免低能量场景的能力被高能量场景稀释

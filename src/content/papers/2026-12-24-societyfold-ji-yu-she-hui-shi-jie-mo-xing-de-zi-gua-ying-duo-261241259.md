---
title: 'SocietyFold: Adaptive Multi-Scale Simulation with a Social World Model'
title_zh: SocietyFold：基于社会世界模型的自适应多尺度群体模拟框架
authors:
- Yuqi Chen
- Sixuan Li
- Qinglin He
- Xueai Li
- Henry Hengyuan Zhao
- Arden Sun
- Sijie Hu
- Zhan Lin
- Yunfeng Cai
- Bin Zhu
affiliations:
- The University of Hong Kong
- Peking University
- National University of Singapore
- Renmin University of China
- Tsinghua University
arxiv_id: '2612.41259'
url: https://arxiv.org/abs/2612.41259
pdf_url: https://arxiv.org/pdf/2612.41259
published: '2026-12-24'
collected: '2026-12-27'
category: Agent
direction: Agent 多智体社会模拟优化
tags:
- SocialSimulation
- MultiAgent
- CrossScaleTraining
- WorldModel
- LLM4Sim
one_liner: 提出跨尺度联合训练+自适应推理的社会模拟框架，兼顾模拟精度与推理效率
practical_value: '- 多尺度联合训练可直接迁移到推荐/广告多任务建模：用用户粒度（Micro点击/转化）、人群粒度（Group转化率）、大盘粒度（Macro流量/GMV）的对齐数据联合训练同一模型，共享底层LoRA参数，降低多任务训练成本的同时提升各粒度预估精度

  - 自适应推理方案可大幅降低大规模用户行为模拟成本：可复用在电商大促流量预测、内容种草扩散预估、营销活动效果模拟等场景，先做宏观/群体粒度预估，仅对不确定的群体做个体推理，可减少90%以上token消耗，同时提升预测精度

  - 分层特征设计可优化用户行为意愿建模：CSSR的三层心理维度（共鸣、规范、阈值）可复用在内容/商品的用户转发/购买意愿建模，微观预估侧重用户行为阈值，宏观预估侧重内容/商品的受众覆盖度，提升各维度特征的利用率

  - 真实扩散数据集构建思路可复用：Trace-Tree的级联轨迹标注方法可用于构建电商内容种草、直播传播的真实轨迹数据集，关联用户关系、历史行为与传播路径，支撑更精准的扩散预估模型训练'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前基于LLM的多Agent社会模拟普遍对每个Agent单独推理，推理成本极高，且预测精度未必最优；社会动态天然具备多尺度特性，粗粒度预测反而能更好捕捉个体间的依赖关系，现有方法缺乏跨尺度联合优化与自适应推理的统一框架，同时缺少真实大规模社交扩散轨迹的公开评估数据集。

### 方法关键点
- 跨尺度社会推理（CSSR）训练范式：对同一社会过程同时建模个体动作（Micro）、群体行为计数（Group）、大盘结果（Macro）三个尺度，共享LLM底层与LoRA参数，用对齐的三个尺度标注联合做SFT+GRPO训练，得到统一社会世界模型（SWM）
- 自适应多尺度推理：先做Macro大盘预测→Group群体计数分配，仅对参与率不确定的群体做选择性个体推理，通过Predictive Closure融合多尺度预测结果，约束个体推理范围，同时保留个体作为交互单元的属性
- 构建Trace-Tree数据集：关联2210万社交账户的关系、历史行为数据与1万条真实信息扩散级联轨迹，覆盖11个话题、45种语言，支撑跨尺度模型的训练与真实效果评估

### 关键结果
- 个体推理场景下，SocietyFold-4B的下一代分享数MAE比最优零样本基线GPT-6 Luna低29.4%；联合跨尺度SFT比单尺度训练在所有尺度表现更优，Macro级NLL降低10.75%
- 自适应推理相比全个体推理，最终级联大小MAE降低61%，token消耗降低93.4%，同时在11个话题、5个语言组上均优于APS、GASim等现有高效模拟基线

### 核心结论
即使集体行为从个体交互中涌现，交互的尺度也不需要等于预测的尺度

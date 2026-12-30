---
title: 'Toner: Improving Muon and AdamW with Input Geometry'
title_zh: Toner：利用输入几何特性优化Muon与AdamW训练优化器
authors:
- Mohamad Amin Mohamadi
- Kaiyue Wen
- Tianhao Wang
- Zhiyuan Li
affiliations:
- Toyota Technological Institute at Chicago
- Stanford University
- University of California San Diego
arxiv_id: '2612.47176'
url: https://arxiv.org/abs/2612.47176
pdf_url: https://arxiv.org/pdf/2612.47176
published: '2026-12-29'
collected: '2026-12-30'
category: Training
direction: 大模型预训练 · 优化器效率提升
tags:
- Optimizer
- Muon
- AdamW
- LLM Pretraining
- Preconditioning
- Batch Efficiency
one_liner: 提出轻量预条件框架Toner，用层输入二阶矩提升大batch下LLM预训练样本效率
practical_value: '- 训练电商/推荐场景的垂域大模型（生成式推荐基座、Agent专用大模型等）时，可直接替换现有Muon/AdamW为MuonT/AdamT，大batch下可节省13%~22.5%的训练token，训练时间仅增加不到2%，成本收益比极高

  - 若现有训练流程已用Muon作为基础优化器，可直接采用论文给出的默认超参数配置：内外指数设为(1/2, 1/8)，学习率调整为原Muon的√2倍，无需额外调参即可获得稳定的效率收益

  - 针对推荐系统的大batch召回/排序模型训练，可借鉴Toner利用层输入各向异性做预条件的思路，对现有优化器做轻量化改造，缓解大batch下的样本效率衰减问题'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
Transformer层输入存在显著各向异性：少数主导方向的分量占总输入能量的比例极高（130M Marin模型中单个主导方向占比达21%，前37个方向占比达50%）。现有Muon、AdamW等主流预训练优化器未考虑该输入几何特性，采用统一尺度更新权重，导致单学习率无法同时控制主导方向的输出波动、兼顾非主导方向的学习速度，大batch训练下样本效率瓶颈突出。
### 方法关键点
- 提出轻量预条件框架Toner，在线维护每层输入的滑动平均二阶矩，构造坐标变换矩阵将优化器更新映射到输入条件更好的空间后再映射回原权重，无需修改前向计算逻辑
- 针对Muon优化器，解耦正交化前后的预条件指数，默认采用强内预条件（指数1/2，负责更新方向重定向）和温和外预条件（指数1/8，负责更新幅度缩放），搭配与外因子绑定的塑形权重衰减，适配输入各向异性分布
- 相同逻辑可拓展到AdamW得到AdamT，整体训练时间开销低于2%
### 关键实验结果
在Marin（130M~1.2B参数）和modded-nanoGPT基准上测试，对比Muon、AdamW、KL-SOAP、Shampoo等主流优化器：
- 1.2B参数Marin模型4M token batch下，MuonT节省13.0%训练token，8M batch下节省22.5%，训练时间仅增加1.8%
- 130M参数Marin模型固定token预算下，MuonT可支持50%更大batch，减少1/3更新步数同时验证损失更低
- 大batch下增益更明显：2M batch的modded-nanoGPT上，MuonT比Muon损失低32.4 millinats，AdamT比AdamW低80.8 millinats，性能超过所有对比基线
### 核心结论
大batch LLM预训练场景下，仅需利用输入二阶矩对Muon做轻量化预条件改造，就能以极低的训练时间开销换取最高22.5%的样本效率提升，投入产出比极高

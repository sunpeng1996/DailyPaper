---
title: 'Regular-to-Singular Transfer of Statistical Models: Which Statistics Should
  a Frozen Network Receive?'
title_zh: 统计模型正则到奇异迁移：冻层网络应接收哪些统计量
authors:
- Yuyang Zhang
- Siming Zhang
- Li Wei Wang
- Chunlin Ren
- Weihan Xu
- Xuehai Zhou
- Qihuang Zhang
affiliations:
- McGill University
- Shanghai University
- The Hong Kong University of Science and Technology
- Fudan University
- Nanyang Technological University
arxiv_id: '2612.50934'
url: https://arxiv.org/abs/2612.50934
pdf_url: https://arxiv.org/pdf/2612.50934
published: '2026-12-31'
collected: '2027-01-02'
category: Training
direction: 冻层预训练模型无原始数据迁移更新
tags:
- Model Transfer
- Frozen Fine-tuning
- Statistical Summary
- PEFT
- Prediction Space
one_liner: 提出预测空间下冻层预训练网络无原始数据更新的R2S框架及最优统计量构造方法
practical_value: '- 冻结基座做小样本增量更新时，可在预测空间构造「源模型变化+接收端特征敏感度」的统计量传递，无需回传原始用户/物料数据，满足数据合规要求

  - 轻量更新冻层LLM/MoE推荐基座时，仅需少量最优摘要统计量即可达到接近全量更新的效果，大幅降低跨域更新的通信成本

  - 多团队协作训练推荐/Agent模型时，可复用R2S框架实现跨机构模型能力迁移，避免原始业务数据泄露'
score: 6
source: arxiv-cs.CL
depth: abstract
---

### 动机
预训练网络冻层更新时无法共享原始观测数据，传统参数空间迁移不兼容异构模型参数，亟需找到最少可传递的统计量实现高效无数据更新。
### 方法关键点
1. 提出正则到奇异迁移（R2S）框架，在预测空间而非参数空间实现更新，规避参数不可比问题
2. 针对岭正则化线性更新场景，构造融合源模型变化、接收端特征敏感度的r个摘要统计量，理论证明其最坏情况超额损失最优
3. 针对单调非线性解码器更新场景，推导最小范数编辑方法实现给定预测值的最优更新
### 关键结果
- scGPT冻层更新实验中，不到全量更新所需一半的统计量即可恢复近全部拟合精度
- 同一scGPT checkpoint可植入3种生存模型，外部乳腺癌队列中保留全部预后信息
- 70M~2.8B参数Pythia LLM中，仅32个粗粒度下一词计数即可填补空嵌入槽与原生词表征间的部分损失gap

---
title: AMScale-D Technical Report
title_zh: AMScale-D：面向工业广告推荐的多教师知识蒸馏技术报告
authors:
- Jiahua Luo
- Liangbo Ning
- Jushuo Chen
- Shuo Yang
- Lingyu Wu
- Feng Zhang
- Bo Fu
- Anduin Jiang
- Shijie Quan
- Yafei Wang
affiliations:
- Tencent
arxiv_id: '2612.41739'
url: https://arxiv.org/abs/2612.41739
pdf_url: https://arxiv.org/pdf/2612.41739
published: '2026-12-25'
collected: '2026-12-29'
category: RecSys
direction: 工业广告推荐 · 多教师知识蒸馏
tags:
- KnowledgeDistillation
- RecommendationSystem
- Advertising
- ModelScaling
- MultiTeacher
one_liner: 通过三类互补大教师模型与低偏差蒸馏框架，无需增加在线推理成本即可提升广告推荐性能
practical_value: '- 模型缩放ROI优化：优先缩放token维度，其次调整FFN扩张系数、token数量，避免盲目加深网络层数，实测token维度缩放的性能投入比最高

  - 多教师构建思路：可搭配三类互补教师覆盖不同知识维度：同域参数缩放教师、跨场景流式训练教师、全局打乱多epoch训练的长兴趣建模教师

  - 蒸馏工程降本：采用教师-学生训练解耦架构，提前缓存教师的logits和量化后的隐层状态，避免学生训练时重复调用大模型推理，大幅降低训练算力消耗

  - 蒸馏鲁棒性优化：为每个教师配置独立辅助塔和去偏模块，避免教师偏差直接污染在线serving塔，用自适应JSD损失替代常规KL散度提升蒸馏效果'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
LLM领域的缩放定律证实增大模型、数据规模可显著提升模型能力，但工业广告推荐系统对推理延迟、服务成本有严格约束，大参数模型无法直接上线部署；现有单教师知识蒸馏方案存在知识覆盖维度单一、易引入教师偏差等问题，无法充分迁移大模型的性能增益。
### 方法关键点
- 三类互补教师构建：①同域教师：保持在线模型架构、训练范式不变，优先缩放token维度、FFN系数、训练数据与特征规模得到；②跨场景流式教师：融合多场景训练数据，新增混合MMDL场景/任务交叉注意力模块，缓解pCVR任务标签稀疏问题；③静态长兴趣教师：采用全局打乱的2年跨场景全归因数据，移除细粒度ID特征、多epoch训练，强化长周期用户偏好建模能力。
- 蒸馏框架优化：采用教师学生训练解耦架构，提前缓存教师logits与量化后的隐层状态，降低训练算力消耗；每个教师对应独立辅助塔吸收知识，在线serving塔仅用真实标签训练避免偏差；新增教师去偏模块校准logits，结合自适应JSD损失、隐层对比蒸馏提升知识迁移效率。
### 关键结果
在腾讯5个广告场景（朋友圈、视频号、公众号等）开展实验，对比基线单教师logit蒸馏方案，知识迁移率从37%提升至73%，学生模型AUC增益从0.344pp提升至0.745pp，全场景在线A/B测试GMV提升幅度达0.6%~4.3%。
### 核心结论
工业推荐无需直接部署大模型，通过多维度互补教师搭配低偏差蒸馏框架，即可在不增加在线推理成本的前提下获取大模型的大部分性能收益。

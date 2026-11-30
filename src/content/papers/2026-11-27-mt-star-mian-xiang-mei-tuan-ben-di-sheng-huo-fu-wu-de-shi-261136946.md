---
title: 'MT-STAR: Spatio-Temporally Aware Generative Recommendation for Meituan''s
  Local-Life Services'
title_zh: MT-STAR：面向美团本地生活服务的时空感知生成式推荐框架
authors:
- Yingbin Mo
- Wenjia Yi
- Qihang Li
- Peng Zhang
- Xiuqi Zheng
- Jialu Wang
- Tao Feng
- Qingsong Hua
- Wei Lin
affiliations:
- Meituan
arxiv_id: '2611.36946'
url: https://arxiv.org/abs/2611.36946
pdf_url: https://arxiv.org/pdf/2611.36946
published: '2026-11-27'
collected: '2026-11-30'
category: GenRec
direction: 生成式推荐 · 时空感知Semantic ID
tags:
- Generative Recommendation
- Semantic ID
- Spatio-Temporal
- Local Life Service
- PPO
one_liner: 针对本地生活场景提出融合时空信息的生成式推荐框架，已落地美团酒店业务
practical_value: '- 针对酒旅、到店等带时空属性的业务，SID构造可复用CoGeo-SID设计：融合多尺度地理嵌入+协同语义对比损失，在粗粒度编码层同时保留地理邻近性和用户交互相关性，减少无效远距候选。

  - 新业务域Token适配可参考渐进式学习策略：先冻结预训练LLM参数仅训练新增业务Token嵌入，对齐领域知识后再全参数训练+引入价格/距离等辅助预测任务，降低冷启动成本。

  - 生成式推荐偏好优化可复用BGPO思路：PPO训练中加入beam搜索漏召回的正样本，叠加路径级+首次发散token级对比损失，再增加请求级地理可达性惩罚，效果优于后处理过滤。

  - 落地部署时生成式召回可直接对接最终排序，跳过预排序环节，配合KV cache共享、固定计算图编译、FP8推理等优化，可在latency可控前提下覆盖90%以上高曝光位候选，降低链路复杂度。'
score: 10
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
本地生活服务的用户需求强关联时空属性，现有生成式推荐的Semantic ID未同时兼顾地理邻近性与用户交互相关性，生成阶段也无法适配请求级的时空可达性约束，容易召回超出用户可接受范围的无效POI，难以满足酒旅、到店等场景的业务要求。

### 方法关键点
- **CoGeo-SID构造**：融合基于协同过滤的文本嵌入与多尺度傅里叶地理嵌入，在RQ-VAE量化阶段新增双向协同对比损失、距离加权地理对齐损失，确保粗粒度SID前缀同时保留POI的交互关联与地理邻近性。
- **渐进式上下文偏好学习**：先冻结预训练模型参数，仅将新增业务Token与领域知识对齐；再解冻全参数，在SID生成任务之外叠加价格、距离等辅助属性预测任务，逐步强化模型对请求上下文的感知能力。
- **Beam-guided偏好优化（BGPO）**：基于PPO框架，加入beam搜索漏召回的正样本，同时引入路径级偏好对比损失、首次发散token级对比损失，再叠加请求级地理可达性惩罚，既提升正样本排序优先级，又从生成层面降低超范围候选占比。

### 关键实验
数据集为美团酒店8天真实流量，含1500万训练请求、20万测试请求；对比基线包括DSSM、TIGER、GNPR-SID、GeoGR；离线Order-Recall@30较传统稠密检索提升35.79%，Top30中超范围候选占比从6.43%降至2.57%；线上A/B测试UV_CTCVR相对提升0.26%，订单量提升1.74%，已全量服务数千万用户。

生成式推荐落地垂直场景的核心是将领域约束从后处理前置到SID构造、模型训练、偏好优化的全链路，既提升效果又降低无效计算。

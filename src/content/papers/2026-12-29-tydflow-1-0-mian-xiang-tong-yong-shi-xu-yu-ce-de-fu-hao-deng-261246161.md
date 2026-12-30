---
title: 'TydFlow 1.0: Sign-Equivariant Multi-Resolution Causal State Models with Non-Parametric
  Series Memory for Universal Time-Series Forecasting'
title_zh: TydFlow 1.0：面向通用时序预测的符号等变多分辨率因果状态模型
authors:
- Guanqiao Chen
- Weiwei Jiang
- Yusen Zheng
- Qian Lin
- Tianyu Shi
- Chunhui Wang
arxiv_id: '2612.46161'
url: https://arxiv.org/abs/2612.46161
pdf_url: https://arxiv.org/pdf/2612.46161
published: '2026-12-29'
collected: '2026-12-30'
category: Other
direction: 通用时序预测 · 因果Transformer架构优化
tags:
- Time-Series-Forecasting
- Causal-Transformer
- Non-Parametric-Memory
- Multi-Resolution
- Pretrained-Model
one_liner: 内置时序固有先验的开源通用时序预测因果Transformer，小参数量下精度超越主流同类方案
practical_value: '- 电商流量/销量/库存等时序预测场景可复用符号等变设计，隐藏状态拆奇偶半区，天然保证分位数预测不交叉，省去后处理开销

  - 多分辨率patch（8/16/32步）读取+按预测区间宽度融合的策略，可迁移到长短周期混合的时序任务，无需单独适配不同时间粒度

  - 无参数因果记忆模块可直接复用至强周期特征的预测场景，无需额外训练即可拷贝历史周期特征，降低训练与推理成本'
score: 7
source: arxiv-stat.ML
depth: abstract
---

### 动机
现有通用时序大模型需从数据中学习符号镜像预测、分位数不交叉、适配不同时间分辨率、长周期复制等固有先验，训练成本高、泛化性受限。
### 方法关键点
1. 因果Transformer隐藏状态拆分为奇偶两半，实现预测符号等变，构造层面天然保证分位数有序无交叉；
2. 单组权重按8/16/32步多分辨率patch读取历史序列，将未来视为缺失patch，按各分辨率预测区间宽度自适应融合结果；
3. 新增无参数因果记忆模块，存储历史周期/日历关联特征，输出层可直接拷贝复用。
### 关键结果
在356亿公开观测数据上预训练18.9M~315.7M共4个尺寸模型，无合成数据、教师模型或集成；GIFT-Eval 97个配置下Base版MASE 0.6489、CRPS 0.4415，在2026年12月榜单119个可复现提交中排第4；Tiny版比Chronos-3 Tiny参数量少24%精度更高，仅为TimesFM-3参数量的1/17性能更优

---
title: BTS-Flow:Modeling Multimodal Sequences as Heterogeneous Observations of Continuous
  Latent Dynamics
title_zh: BTS-Flow：将多模态序列建模为连续潜态动态的异构观测
authors:
- Chunlei Meng
- Yiyong Xiao
- Pengbin Feng
- Jacqueline J. Pang
- Zhenyu Yu
- Chih-Ting Liao
- Chun Ouyang
- Zhongxue Gan
affiliations:
- Fudan University
- University of Southern California
- Cornell University
- University of New South Wales
arxiv_id: '2612.36274'
url: https://arxiv.org/abs/2612.36274
pdf_url: https://arxiv.org/pdf/2612.36274
published: '2026-12-22'
collected: '2026-12-28'
category: Multimodal
direction: 多模态序列 · 连续潜态动态建模
tags:
- Multimodal Sequence
- Continuous Latent Dynamics
- Temporal Modeling
- State Estimation
- Multimodal Learning
one_liner: 提出连续时间状态估计模型BTS-Flow，提升多模态序列建模对采样网格的鲁棒性
practical_value: '- 多模态用户行为序列建模可复用「共享连续潜态+模态私有残差」拆分范式，解决点击/浏览/评论/直播停留等不同行为采样频率不一致的问题

  - 电商直播/短视频多模态内容理解场景可借鉴连续时间潜态更新逻辑，降低内容采样帧率波动对特征提取效果的影响

  - 长周期稀疏用户行为建模可参考其低采样敏感度的设计思路，缓解行为数据缺失、分布不均带来的效果衰减'
score: 6
source: arxiv-cs.MM
depth: abstract
---

### 动机
现有多模态序列建模混淆了任务相关信息的时序演化规律与模态依赖的观测采样网格，无法适配采样频率不均、时序稀疏的多模态数据场景。
### 方法关键点
1. 将多模态时序数据统一建模为共享连续时间潜态过程的异构观测，观测事件间传播潜态，新观测到达时更新潜态估计
2. 设计模态专属观测函数连接共享潜态与模态表征空间，拆分共享状态分量与模态私有残差分量，仅共享分量参与全局动态演化
3. 音视频流新增局部导数约束对齐表征变化与潜态速度，文本作为事件型数据仅在观测更新时介入潜态
### 关键结果
在CMU-MOSI、CMU-MOSEI、CH-SIMS-v2三个公开多模态时序基准上全面超越现有最强基线，采样网格变动、时序稀疏场景下效果稳定性显著优于对比方案，潜态速度一致性、缺失观测推断效果均得到实验验证

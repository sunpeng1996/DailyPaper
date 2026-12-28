---
title: 'DaCapo: Unified Real-Time Character Replacement for Minute-Scale Videos'
title_zh: DaCapo：面向分钟级视频的统一实时人物替换框架
authors:
- Shengrong Gu
- Peiyan Guan
- Yequan Bie
- Duo Li
- Quande Liu
- Xi Chen
- Zili Yi
affiliations:
- Nanjing University
- Online Video BU, Tencent
- The Hong Kong University of Science and Technology
arxiv_id: '2612.41409'
url: https://arxiv.org/abs/2612.41409
pdf_url: https://arxiv.org/pdf/2612.41409
published: '2026-12-24'
collected: '2026-12-28'
category: Other
direction: 视频生成 · 实时长视频人物替换
tags:
- VideoGeneration
- LoRA
- DiT
- RealTimeGeneration
- LongVideoEditing
one_liner: 提出基于稀疏锚定与流式合成的无掩码框架，用短片段训练实现分钟级实时视频人物替换
practical_value: '- 电商短视频广告批量换角色/换代言人场景可复用IC-LoRA适配DiT的架构，无需掩码、姿态标注即可降低素材制作成本

  - 长视频流生成场景可借鉴反向配对监督+历史corruption方案，仅用短片段训练数据即可支撑长序列推理，缓解自回归暴露偏差

  - 实时生成类业务可复用四步DMD+波前调度的工程优化策略，流水线满负荷后单轮前向输出一个视频块，实现768p实时生成'
score: 6
source: arxiv-cs.CV
depth: abstract
---

### 动机
现有视频人物替换方法仅支持5~10s短片段，受双向注意力计算开销大、长视频配对训练数据稀缺、自回归生成暴露偏差三大问题限制，无法落地分钟级长视频、实时生成的业务需求。
### 方法关键点
1. 采用稀疏锚定+流式合成的端到端无掩码、无姿态框架，单DiT搭配统一IC-LoRA，关键帧生成身份锚点后逐块时序传播编辑效果，配套3D RoPE布局实现身份编辑与背景保留的协同
2. 引入反向配对真实监督、历史破坏、周期锚点刷新策略，打通短片段训练与长时序推理的gap
3. 结合四步DMD、阶段对齐历史条件、波前调度实现低延迟流式推理
### 关键结果
支持分钟级长视频人物替换，流水线满负荷后可达到实时768p生成效果

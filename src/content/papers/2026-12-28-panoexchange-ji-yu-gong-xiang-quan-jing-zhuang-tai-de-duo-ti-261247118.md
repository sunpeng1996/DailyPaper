---
title: 'PanoExchange: Consistent Multi-Agent World Modeling with a Shared Panoramic
  State'
title_zh: PanoExchange：基于共享全景状态的多智能体世界建模框架
authors:
- Haowen Sun
- Yiwei Zhang
- Ruian Zeng
- Yanran Zhang
- Wenzhao Zheng
- Jie Zhou
- Yap-Peng Tan
- Jiwen Lu
affiliations:
- Tsinghua University
- University of California, Berkeley
- VinUniversity
arxiv_id: '2612.47118'
url: https://arxiv.org/abs/2612.47118
pdf_url: https://arxiv.org/pdf/2612.47118
published: '2026-12-28'
collected: '2026-12-31'
category: MultiAgent
direction: 多智能体世界建模 · 跨视角一致性
tags:
- MultiAgent
- WorldModel
- DiffusionModel
- Attention
- Dataset
one_liner: 通过引入共享全景状态与几何引导双向注意力，实现跨视角一致的多智能体世界建模
practical_value: '- 多智能体协同场景（如电商多导购Agent服务同用户、多渠道推荐内容生成）可引入显式共享全局状态作为交互中介，替代两两智能体直接通信，既降低交互复杂度，又能避免多智能体输出冲突

  - 跨视角/跨模态特征融合时，可采用语义/几何引导的局部对应注意力替代全局注意力，仅在关联区域做特征交换，在保证融合效果的同时降低计算开销，适合线上高吞吐场景

  - 基于基座扩散/大模型扩展新功能时，可仅微调新增交互模块+LoRA适配层，无需全量微调基座，大幅降低训练成本和上线门槛'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有多智能体世界模型仅依赖智能体局部视角的交互机制，受限于单视角视野覆盖范围有限的问题，即使单视角生成结果合理，也容易出现多智能体对同一场景的预测内容冲突，无法保证全局一致性。
### 方法关键点
- 两阶段生成框架：第一阶段通过深度引导的多视角对齐，将各智能体初始观测投影为稀疏全景后补全，初始化共享全局全景状态；第二阶段联合生成全局全景视频与各智能体的视角视频
- PanoExchange Attention模块：基于几何引导的token对应关系，仅在全景流和智能体视角流的几何对应局部区域做双向特征交换，避免全局注意力的高计算开销
- 构建PanoXAgent多视角数据集，包含3种不同视角重叠度的相机运动层级，同步提供多视角视频、全景视频、相机位姿、动作与文本标注
### 关键实验结果
在PanoXAgent数据集上对比3个主流多智能体世界模型基线：双智能体场景下，L3大转角低重叠高难度级的PSNR从16.87提升至18.20，LPIPS从0.4398降至0.3056，FVD从143.75降至42.28；3/4智能体扩展场景下所有指标全面领先基线，共同可见区域的重投影MAE相对降低13%以上。
### 核心结论
多智能体系统引入统一的显式全局中间状态，能以极低的额外计算开销大幅提升跨智能体的输出一致性。

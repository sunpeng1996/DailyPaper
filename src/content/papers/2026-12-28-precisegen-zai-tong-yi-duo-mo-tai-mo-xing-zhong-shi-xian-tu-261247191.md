---
title: 'PreciseGen: Enabling Precise Image Generation and Editing in Unified Multimodal
  Models'
title_zh: PreciseGen：在统一多模态模型中实现精准图像生成与编辑
authors:
- Yawen Luo
- Nanxuan Zhao
- Ziwen Chen
- Difan Liu
- Haitian Zheng
- Krishna Kumar Singh
- Yiran Xu
- Tianfan Xue
affiliations:
- MMLab, CUHK
- Adobe Research
- CPII under InnoHK
arxiv_id: '2612.47191'
url: https://arxiv.org/abs/2612.47191
pdf_url: https://arxiv.org/pdf/2612.47191
published: '2026-12-28'
collected: '2026-12-31'
category: Multimodal
direction: 多模态可控生成 · 无参注意力优化
tags:
- Multimodal
- Controllable_Generation
- Attention_Optimization
- RoPE
- Plan_and_Execute
one_liner: 通过Plan-and-Execute框架与两个无参优化策略，实现统一多模态模型的高精度可控图像生成编辑
practical_value: '- 可控图像生成的无参优化思路可复用到电商商品图、营销素材AI生成场景，无需额外训练成本即可提升空间布局、多主体合成准确率

  - Plan-and-Execute跨塔能力传递框架可迁移至多模态Agent图文交互任务，解决理解能力与生成效果不对齐问题

  - 边界对齐RoPE的位置编码优化技巧可复用至所有需细粒度空间定位的多模态任务，提升sub-token级空间感知精度'
score: 7
source: huggingface-daily
depth: abstract
---

### 动机
现有统一多模态模型（UMM）在细粒度图像生成/编辑任务上表现不佳，多主体组合、精准空间操作能力弱，核心瓶颈是理解塔的visual grounding、规划能力无法有效传递到生成塔。
### 方法关键点
1. 采用Plan-and-Execute框架，由理解塔生成包含bounding box坐标+对象描述的显式对象级规划，引导生成塔的visual token生成
2. 设计两个无额外训练参数的优化策略：Region-Aware Routing Attention仅让对象描述与规划框内visual token做注意力，实现token级定位；Boundary-Aligned RoPE调整边界token的位置索引至框边缘，注入亚token级边界信息
3. 构建PreciseGen360K高质量数据集，标注生成任务单对象框与描述、编辑任务目标对象信息
### 关键结果
在多实例生成、原子/复合空间操作、推理驱动编辑等细粒度合成任务上效果显著提升，无需新增参数或模块。

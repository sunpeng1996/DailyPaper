---
title: 'MatDuet: Agentic Procedural Material Extraction from Generative Video Models'
title_zh: MatDuet：基于生成视频模型的智能体程序化材质提取方法
authors:
- Chong Zeng
- Xuanda Yang
- Lvmin Zhang
- Miloš Hašan
- Maneesh Agrawala
affiliations:
- Stanford University
- University of California, San Diego
- NVIDIA
arxiv_id: '2612.49288'
url: https://arxiv.org/abs/2612.49288
pdf_url: https://arxiv.org/pdf/2612.49288
published: '2026-12-29'
collected: '2027-01-02'
category: Agent
direction: Agent 程序化内容生成优化
tags:
- Agent
- Code Generation
- Generative Video
- Procedural Material
- Differentiable Rendering
one_liner: 结合微调生成视频模型与编码Agent交替优化，生成可编辑高保真Blender程序化着色器程序
practical_value: '- Agent + 可微评估模块交替优化框架可直接复用：电商广告素材、商品文案生成场景中，可将编码Agent输出的候选内容送入可微评估模块拟合业务指标，再把拟合残差反馈给Agent迭代优化，大幅提升输出匹配度

  - 生成式数据增强思路可借鉴：电商多视角/多光照素材不足时，可微调可控生成模型生成标准化多条件样本，替代高成本的真实标注数据

  - 多模态输入统一转中间表征的pipeline设计可复用：推荐/广告场景处理异构用户输入（文本+参考图）时，可先转换为标准化中间样本集再做后续处理，降低输入适配成本'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
程序化材质作为支持任意分辨率生成、可编辑的程序表示，人工创作门槛极高，自动生成需同时解决离散程序设计、连续参数拟合的双重挑战。
### 方法关键点
1. 微调视频生成器作为虚拟测角反射计，将输入的材质图像/文本提示转换为81帧指定光照、视角的序列，筛选6张正视图重光照、6张斜视图样本作为优化目标；
2. 采用离散+连续交替优化范式：编码Agent编写可执行Blender程序并标注连续参数，固定程序结构时用可微渲染器拟合目标样本，再将生成结果、匹配得分、视觉反馈回传给Agent迭代优化程序。
### 关键结果
在合成材质、人工编写的Blender/Substance材质、真实照片三类数据集上，相比各数据集最强基线，LPIPS降低9.3%~26.1%

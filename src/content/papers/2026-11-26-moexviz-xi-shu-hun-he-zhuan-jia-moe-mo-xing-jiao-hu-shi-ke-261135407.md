---
title: 'MoEXViz: Interactive Visualizations of Sparse Mixture-of-Experts'
title_zh: MoEXViz：稀疏混合专家（MoE）模型交互式可视化平台
authors:
- Chinmayee Raman
- Hazim Hasan Bajamal
- Reza Rawassizadeh
affiliations:
- Boston University
arxiv_id: '2611.35407'
url: https://arxiv.org/abs/2611.35407
pdf_url: https://arxiv.org/pdf/2611.35407
published: '2026-11-26'
collected: '2026-11-30'
category: LLM
direction: 大模型工具 · MoE可解释性分析
tags:
- MoE
- Interpretability
- Visualization
- LLM
- Sparse Routing
one_liner: 开源浏览器端MoE可视化平台，支持多架构MoE的token级、层级路由行为分析
practical_value: '- 业务侧若使用MoE架构LLM做生成式推荐、广告文案生成，可复用其三阶段离线提取+JSON序列化+浏览器回放架构，无需在线GPU即可快速排查特定类目/query下的路由异常，降低MoE调试成本

  - 可复用其领域专业化度量体系（激活率、specialization score等），给电商query、商品打类目标签后统计不同类目下的专家激活分布，优化路由策略提升垂类场景推理效果

  - 其通过模型元数据动态推导可视化布局的思路可迁移到推荐系统特征归因、模型可解释性工具开发中，无需硬编码即可适配不同版本的模型结构'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
稀疏MoE是当前LLM降本提效的核心架构，通过输入依赖的稀疏路由在提升参数容量的同时控制推理成本，但碎片化的路由路径导致模型可解释性差、难以调试审计；现有工具要么绑定单模型仅支持静态分析，要么仅适配密集Transformer，无法满足多架构MoE的细粒度分析需求。
### 方法关键点
- 采用三阶段Pipeline：离线用PyTorch forward hook提取路由数据、紧凑JSON序列化压缩存储、浏览器端低延迟回放，无需在线GPU即可分析真实前向传播的全量路由轨迹
- 内置6类联动可视化视图：专家UMAP投影、层级专家激活网格、平均激活趋势、跨领域专家排名、Prompt级细粒度检查、层间路由动画
- 无硬编码架构假设，通过模型元数据自动推导可视化布局，原生支持不同专家数、路由k值、共享专家设计的异构MoE架构
- 所有统计指标可回溯到对应输入token，支持直接验证专家领域专业化结论，避免聚合统计的误导性
### 关键结果
在3个主流开源MoE模型（OLMoE-1B-7B、JetMoE-8B、DeepSeek-MoE-16B）上完成验证，覆盖6个语义领域的30个测试Prompt；对比现有工具，首次同时支持token级审计、离线前向轨迹回放、跨架构适配、多视角联动可视化；实测生物医学、法律领域在3个模型的顶层路由专家重合度均低于50%，验证了专家领域专业化的存在。

最值得记住的一句话：MoE可视化的核心价值是把黑盒的稀疏路由行为转化为可审计、可回溯的结构化轨迹，是MoE落地业务场景下问题排查、效果优化的核心基础设施。

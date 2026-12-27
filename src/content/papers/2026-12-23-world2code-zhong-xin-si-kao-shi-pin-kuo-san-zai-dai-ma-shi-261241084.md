---
title: 'World2Code: Rethinking the Role of Video Diffusion in Code World Models'
title_zh: World2Code：重新思考视频扩散在代码世界模型中的作用
authors:
- Xuechen Wang
- Yangguang Zhang
- Yanming Yang
- Bingshan Hu
- Wenguan Wang
- Weiwei Xu
- Chi Zhang
affiliations:
- Westlake University
- Zhejiang University
arxiv_id: '2612.41084'
url: https://arxiv.org/abs/2612.41084
pdf_url: https://arxiv.org/pdf/2612.41084
published: '2026-12-23'
collected: '2026-12-27'
category: Other
direction: 代码世界模型 · 视频扩散融合
tags:
- Video Diffusion
- Code World Model
- 3D Reconstruction
- Generative World
- Causal Consistency
one_liner: 融合视频扩散与逆向代码世界建模，构建兼顾可控性与生成灵活性的交互式3D世界生成框架
practical_value: '- 虚拟场景构建链路可复用：「扩散生成粗内容+代码维护状态规则」的架构，可直接迁移到电商3D虚拟直播间、数字导购场景的快速搭建，无需全量精细建模降低成本

  - 粗粒度代理设计可迁移：推荐系统中商品动态效果、用户虚拟交互生成，可引入粗粒度事件代理，无需逐细节建模即可生成复杂交互效果，降低算力开销

  - 自改进反馈环可参考：生成内容与规则提炼的闭环机制，可用于生成式推荐的内容合规性、因果一致性校验迭代，提升生成内容的可控性'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
现有视频世界模型基于视频扩散生成虚拟世界，无法保障持久状态与因果一致性；代码世界模型（CWMs）依赖精细几何代理，复杂动态建模成本高，且视频模型沦为被动渲染器。
### 方法关键点
1. 双模块分工架构：视频扩散负责世界创建、动态事件生成，可执行代码维护持久状态、管控因果交互，输入支持真实/粗条件/自由生成的视频，通过几何重建、语义推理、物理校验恢复可编辑的可执行世界。
2. 引入粗粒度事件代理，支持视频模型生成复杂运动、交互效果无需逐细节建模。
3. 基于递归自改进（RSI）搭建视频生成与逆向世界建模的反馈环，逐步将生成内容转化为显式可控的世界状态。
### 关键结果
多场景定性验证表明，可将单目视频转化为支持自由探索、因果干预、丰富动态生成的交互式3D世界。

---
title: 'WorldShop: Training-Free Scene Editing for Interactive World Models'
title_zh: WorldShop：面向交互式世界模型的免训练场景编辑框架
authors:
- Kiymet Akdemir
- Yusuf Dalva
- Pinar Yanardag
affiliations:
- Virginia Tech
arxiv_id: '2612.41455'
url: https://arxiv.org/abs/2612.41455
pdf_url: https://arxiv.org/pdf/2612.41455
published: '2026-12-24'
collected: '2026-12-28'
category: Multimodal
direction: 交互式世界模型 · 免训练场景编辑
tags:
- World_Model
- Training_Free
- Scene_Editing
- Context_Memory
- Interactive_Generation
one_liner: 提出免训练的交互式世界模型场景编辑框架，通过修改上下文记忆实现编辑效果持久生效
practical_value: '- 可复用「修改上下文记忆替代重训/改架构」的思路，迁移到生成式推荐的实时内容调整场景，如广告素材、商品展示效果的即时修改无需重训模型

  - 多轮交互中latent历史同步更新机制，可用于电商导购Agent的会话上下文持久化修改，避免用户反复调整需求时历史信息冲突

  - 免训练编辑范式可迁移到AR/VR电商场景的实时场景修改，如用户虚拟逛店、试搭时的环境/商品调整无需离线预处理'
score: 6
source: arxiv-cs.AI
depth: abstract
---

### 动机
自回归世界模型可将单张参考图生成可探索的交互环境，但已生成内容的修改难度高，现有方案要么需专项训练，要么依赖离线编辑流程打断交互生成链路。
### 方法关键点
1. 核心思路为将模型的上下文记忆作为编辑入口，无需额外训练或修改模型架构
2. 把重叠的记忆观测投影为统一全景图，执行编辑请求后同步更新存储的latent历史
3. 更新后的记忆通过原有自回归检索机制引导后续生成，保证编辑效果在相机移动、场景重访时持续生效，支持文本/参考图引导的对象替换、插入、删除、重风格化
### 关键结果
实验效果显著优于基线，局部编辑成功率达97.0%、全局编辑成功率达99.0%，而最强基线对应指标仅为80.0%、38.0%

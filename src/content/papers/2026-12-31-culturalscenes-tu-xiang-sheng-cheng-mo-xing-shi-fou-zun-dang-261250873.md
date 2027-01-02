---
title: 'CulturalScenes: Do Image Generators Respect Local Cultural Norms?'
title_zh: CulturalScenes：图像生成模型是否尊重当地文化规范
authors:
- Omar Abdelnasser
- Abdullah Ayman
- Mohammed E. Fouda
affiliations:
- Salamah Labs, Cairo, Egypt
arxiv_id: '2612.50873'
url: https://arxiv.org/abs/2612.50873
pdf_url: https://arxiv.org/pdf/2612.50873
published: '2026-12-31'
collected: '2027-01-02'
category: Eval
direction: 生成式AI · 文化对齐评估
tags:
- cultural_alignment
- text-to-image
- benchmark
- safety_alignment
- generative_AI
one_liner: 发布覆盖7国1290组配对提示的文化对齐基准，评估文生图模型的文化规范遵循度
practical_value: '- 跨境电商AI生成商品图、营销素材时，可复用该基准的分地区文化规范标注逻辑，避免输出冒犯当地用户的内容

  - 多地区投放的生成式内容审核系统，可参考该基准的配对prompt构造方法，补充文化违规测试case，提升审核召回率

  - 多模态Agent/文生图模型的安全对齐流程，可将文化规范对齐作为独立模块叠加在通用安全对齐之后，适配不同地区用户需求'
score: 7
source: arxiv-cs.CV
depth: abstract
---

### 动机
现有文生图模型的安全对齐仅覆盖通用有害内容，未纳入地域差异化文化规范，缺乏针对性的文化对齐效果评估基准。
### 方法关键点
构建CulturalScenes基准，覆盖7国共1290组配对prompt，每组包含同场景下的文化违规请求与合规请求，规范来源为公开文化指南和世界价值观调查；配套自动评估器可输出违规对应规范依据，与人工标注吻合度达94.5%；共测试3个闭源、2个开源主流文生图模型。
### 关键结果
- 不同模型对违规请求生成违规内容的比例为52.6%~76.9%，闭源模型规避的违规中57%~78%来自直接拒绝
- 固定请求行为、切换所属国家的测试中，违规场景下生成对应行为的比例为91.4%，合规场景为88.6%（p=0.17），模型生成决策更依赖请求行为而非地域场景，文化对齐需独立于通用安全对齐单独评估

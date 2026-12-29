---
title: 'The Company You Keep: Modeling Product Context for Search Advertising Image
  Generation'
title_zh: 基于同屏竞争上下文的电商搜索广告图像生成框架
authors:
- Wenhong Huang
- Weizhen Wang
- Wei Feng
- Ke Cao
- Shen Zhang
- Lu Wang
- Haohan Wang
- Jiahao Fan
- Yexing Xu
- Ao Ma
affiliations:
- Sun Yat-sen University
- JD.COM
- Guangdong Provincial Key Laboratory of Information Security Technology
arxiv_id: '2612.44931'
url: https://arxiv.org/abs/2612.44931
pdf_url: https://arxiv.org/pdf/2612.44931
published: '2026-12-28'
collected: '2026-12-29'
category: RecSys
direction: 搜索广告 · 上下文感知生成
tags:
- Ad Image Generation
- Context Modeling
- CTR Optimization
- Diffusion Model
- GRPO
- E-commerce Search
one_liner: 引入历史同屏竞争商品上下文建模，生成高区分度电商搜索广告图像提升CTR
practical_value: '- 广告素材生成场景可复用历史同屏商品上下文建模思路：用历史共曝权重对上下文商品特征加权降噪，避免生成凸显商品劣势的素材，直接提升相对竞争力

  - 可复用「语义规划+diffusion渲染+GRPO对齐」三阶段生成框架：用多模态大模型做规划、diffusion做渲染、相对排序反馈做RL优化，平衡生成质量和业务CTR目标

  - 小模型增强可直接复用CMM组件：CMM为plug-and-play模块，论文中2B模型加CMM的CTR排序效果超过8B无CMM模型，可显著降低推理成本

  - 部署侧可复用商品级预聚合思路：基于历史搜索日志预生成商品的固定上下文候选池，无需实时请求上下文，预生成素材可覆盖94%+搜索场景，平衡效果和延迟'
score: 10
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有电商搜索广告图像生成仅基于目标商品自身属性优化，完全忽略同屏竞争商品的上下文影响，极易出现将商品弱势属性作为核心卖点的反效果（如同屏均为大尺寸电视时仍突出自身小尺寸），导致CTR损失。现有CTR驱动的生成方案也未适配搜索场景下用户直接对比同屏商品的决策习惯，效果天花板明显。

### 方法关键点
- Context Modeling Module（CMM）：编码上下文商品的多模态特征，基于历史共曝频率预测目标依赖的相关性权重对上下文特征加权降噪，通过Transformer建模上下文交互得到上下文记忆，再用目标商品引导查询提取专属竞争特征。
- Context Comparative Strategist（CCS）：基于竞争特征完成两个下游任务：一是输出广告图像的语义规划（选差异化卖点、定背景布局），二是预测多候选生成图的CTR排序，排序结果转化为相对奖励用GRPO优化规划策略。
- 构建ContextAd数据集：基于京东14天脱敏搜索日志，包含60K商品、7M+目标-上下文关联、22M+点击记录，是首个公开的大规模搜索上下文广告数据集。

### 关键实验
基于Qwen3-VL-8B作为CCS backbone、Z-Image作为diffusion解码器，对比GPT-Image、AutoPP、CAIG等强基线：CTR排序任务Rank-1 Acc达0.3603，比无CMM的同规模Qwen3-VL-8B高5.93pct；在线A/B测试CTR达9.04%，较基线CAIG相对提升7.49%，较输入原始上下文的GPT-Image高0.33pct。

### 核心结论
搜索场景的广告素材优化不能仅关注商品自身属性，必须考虑同屏竞争上下文，基于历史共曝的轻量上下文建模可在极低部署成本下带来显著CTR增益。

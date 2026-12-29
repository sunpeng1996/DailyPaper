---
title: 'GR-MARC: Group-Robust Multi-Attribution Reward Calibration for Long-Term User
  Retention in Short-Video Recommendation'
title_zh: GR-MARC：面向短视频推荐长期用户留存的群组鲁棒多归因奖励校准
authors:
- Dezhao Yang
- Jingnan Bai
- Xiping Ni
- Yinxiao Yu
- Xiaoshuang Chen
arxiv_id: '2612.41843'
url: https://arxiv.org/abs/2612.41843
pdf_url: https://arxiv.org/pdf/2612.41843
published: '2026-12-25'
collected: '2026-12-29'
category: RecSys
direction: 推荐系统 · 长期用户留存优化
tags:
- Long-term Retention
- Delayed Feedback
- Group Robust Learning
- Reward Calibration
- Short-video Recommendation
one_liner: 提出分群鲁棒的双流长短期奖励校准框架，优化短视频推荐长期用户留存
practical_value: '- 可复用双数据流设计：用7天成熟标签离线训多归因奖励模型，实时流做session级校准，平衡标签完备性和模型响应速度，适配电商/内容平台长期目标优化场景

  - 行为分群+χ2-DRO的长尾优化方案：基于用户行为倾向高斯混合分群，用χ2分布鲁棒优化给高损失小群体加权，兼顾全局效果和长尾用户体验，可直接迁移到用户分层建模任务

  - 跨群组对比知识迁移技巧：用行为匹配的正专家蒸馏知识，无关专家做负样本对比，解决稀疏群体训练不足问题，适合用户分层后小群体数据少的场景

  - session级相对优势校准方法：离线奖励在单会话内做标准化后引导实时排序，无需等待长期标签即可把长期目标信号注入在线排序，工程落地门槛低'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
短视频推荐优化长期用户留存存在两大核心痛点：一是用户行为异质性强，相同互动信号对不同群体的长期价值差异大，统一建模难以适配多元留存路径；二是留存标签有延迟，成熟7天回访标签滞后于用户兴趣变化，实时互动信号又缺乏长期价值导向，存在标签完备性和模型响应速度的固有矛盾。

### 方法关键点
- 双数据流框架：离线流用T-7天带成熟7天回访标签的样本训多归因奖励模型，实时流用新鲜会话数据优化在线排序策略
- 群组自适应奖励建模：基于用户长看、点赞、关注等行为倾向用GMM分群，通过群组专属Meta适配层建模不同群体的偏好差异，同时预测视频、作者、内容簇三个维度的回访概率作为多归因奖励
- 群组鲁棒与迁移机制：用χ2-DRO优化给高损失小群体动态加权，缩小不同群体的性能差距；引入对比师生蒸馏，让稀疏群体从行为相似的稠密群体迁移知识
- GRPO校准：离线预测的长期奖励在单会话内做Z-score标准化得到相对优势，引导实时排序策略向长期留存目标偏移，不依赖实时长期标签

### 关键实验
离线在KuaiRand-1K短视频数据集上做时序回放评估，AUC达0.7828，比最优基线READER高0.0027；线上A/B测试在生产短视频系统实现7天留存相对提升0.048%，平均使用时长提升0.08%，点赞、关注等互动指标均有显著提升。

### 核心结论
长期目标优化不需要牺牲短期实时性，通过离线成熟标签建模长期价值、在线会话级校准的双路架构，可以低成本实现长短期目标的平衡。

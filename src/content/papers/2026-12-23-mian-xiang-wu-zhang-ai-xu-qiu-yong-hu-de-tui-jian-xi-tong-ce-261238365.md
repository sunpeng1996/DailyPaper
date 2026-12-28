---
title: Do Recommender Systems Serve Users with Accessibility Needs? Introducing the
  AccessRec Benchmark
title_zh: 面向无障碍需求用户的推荐系统评测基准AccessRec
authors:
- Van Quoc Chuong Nguyen
- Tong Chen
- Hung Vinh Tran
- Shazia Sadiq
- Jie Wang
affiliations:
- The University of Queensland
arxiv_id: '2612.38365'
url: https://arxiv.org/abs/2612.38365
pdf_url: https://arxiv.org/pdf/2612.38365
published: '2026-12-23'
collected: '2026-12-28'
category: RecSys
direction: 推荐系统公平性 · 特殊用户群体评测
tags:
- Fairness
- Recommendation
- Accessibility
- Benchmark
- POI Recommendation
one_liner: 构建包含13万用户的无障碍需求推荐评测基准，验证现有算法对该群体存在性能歧视
practical_value: '- 可复用从用户评论/UGC文本中识别特殊需求用户（如无障碍、母婴、老年群体）的标注方案，补充现有用户画像维度

  - 针对小众需求用户群体，可参考该基准的评测范式，定期验证现有推荐算法对小众群体的服务性能，避免算法歧视引发舆情

  - 现有通用插件式去偏方法无法兼顾组内效用和组间公平，针对特殊需求用户需单独定制特征采样/权重调优策略，不要直接套用通用去偏方案'
score: 6
source: arxiv-cs.IR
depth: abstract
---

### 动机
现有推荐系统公平性研究多基于年龄、性别、交互频率等易获取属性划分用户组，从未覆盖无障碍需求群体；该类群体的小众需求难以被数据驱动模型捕捉，且无公开数据集支撑相关研究。

### 方法关键点
从Yelp、TripAdvisor两个平台爬取跨3个区域的130161位用户数据，通过3名标注者分析近100万条评论，识别出5522名自我披露无障碍需求的用户，构建AccessRec基准；评测17种不同范式的推荐算法及5种插件式去偏方法的效果。

### 关键结果
无障碍需求用户平均交互量更高，但获得的推荐准确率显著低于普通用户；现有去偏方法无法在所有场景下同时保障组内推荐效用和组间公平性。

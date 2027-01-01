---
title: 'From Brand Preference to Position Bias: How Marketing Claims Reshape LLM Product
  Recommendations'
title_zh: 从品牌偏好到位置偏见：营销话术如何影响大语言模型商品推荐结果
authors:
- Xi Chu
affiliations:
- Trine University
arxiv_id: '2612.49494'
url: https://arxiv.org/abs/2612.49494
pdf_url: https://arxiv.org/pdf/2612.49494
published: '2026-12-30'
collected: '2027-01-01'
category: GenRec
direction: 生成式推荐 · 位置与品牌偏差分析
tags:
- LLM4Rec
- Position Bias
- Brand Preference
- Generative Recommendation
- E-commerce
one_liner: 量化营销话术与展示顺序对LLM商品推荐的交互影响，揭示不同模型的位置偏差异质性
practical_value: '- 部署LLM电商导购/推荐引擎时，对GPT-4o-mini、Claude系列模型必须加入候选集随机打乱消偏逻辑，两类模型首位置偏好最高可达100个百分点，直接用原序推荐结果偏差极大

  - 新品牌做生成式引擎优化（GEO）时，优先使用权威认证、用户实证类营销话术，这类话术的跨位置保留率比稀缺、价格锚定类话术高60%以上

  - 做LLM推荐效果评估时，必须同时测试候选集正序、倒序两种排列下的结果，单一顺序的评估结果偏差可达50%，无法反映模型真实偏好

  - 若业务对推荐公平性要求高，可优先选择Gemini系列模型作为推理后端，其在所有测试场景下均无显著位置偏好，推荐结果不受候选集排序影响'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
当前LLM已逐步落地电商导购、生成式推荐场景，商家可通过修改商品营销话术改变推荐结果，同时已有研究证实LLM存在prompt位置偏，但二者的交互影响尚未明确：当营销话术缩小新品牌与头部知名品牌的竞争力差距时，位置偏是否会成为决定推荐结果的核心因素？这直接关系到商家投放策略的有效性与推荐系统的公平性。

### 方法关键点
- 控制变量实验：固定用户画像、成对商品（1个知名护肤品牌+1个虚构新品牌，基础参数、价格、评分完全一致），仅修改新品牌的营销话术，测试GPT-4o-mini、Claude Sonnet、Gemini Flash三款主流闭源LLM的推荐结果
- 位置偏量化：每组对比做25次重复调用，随机分配新品牌在prompt中的首/次位置，统计两个位置下的新品牌胜率pF、pS，用pF-pS衡量位置偏程度
- 跨场景验证：复用公开的中英双语护肤品类推荐数据集、多属性梯度优化数据集，总覆盖12514次有效推荐结果

### 关键结果数字
- 无额外营销话术时，知名品牌100%获得推荐；添加营销话术之后，新品牌首位置平均胜率达51.3%，次位置仅30.3%
- 新品牌首位置获胜的44组对比中，19组（43%）调换位置后输掉，其中GPT-4o-mini占13组、Claude占6组，Gemini 0组；GPT-4o-mini平均首位置优势达45.5pp，Claude为20.4pp，Gemini仅-7.1pp
- 公开数据集验证：新品牌首位置获胜的46组中，24组（52%）调换位置后输掉，权威认证、社交证明类话术的跨位置胜率是稀缺、价格锚定类话术的3倍以上

当LLM对两个商品的偏好差距足够小时，展示顺序会完全决定推荐结果，单一顺序的LLM推荐评估结果毫无参考价值

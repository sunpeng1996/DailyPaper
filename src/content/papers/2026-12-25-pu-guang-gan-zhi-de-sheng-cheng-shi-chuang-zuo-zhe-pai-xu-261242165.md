---
title: Exposure-Aware Generative Creator Ranking
title_zh: 曝光感知的生成式创作者排序框架REDS
authors:
- Niloufar Naeeni
- Shayan Alipour
- Mehdi Kargar
- Morteza Zihayat
affiliations:
- Toronto Metropolitan University
arxiv_id: '2612.42165'
url: https://arxiv.org/abs/2612.42165
pdf_url: https://arxiv.org/pdf/2612.42165
published: '2026-12-25'
collected: '2026-12-29'
category: GenRec
direction: 生成式推荐 · 曝光公平性优化
tags:
- Generative Ranking
- Exposure Fairness
- LLM4Rec
- Debiasing
- Creator Recommendation
one_liner: 提出REDS双层级KL正则框架，实现生成式创作者排序的相关性与曝光分配联合优化
practical_value: '- 训练生成式推荐/排序模型时，可复用双层级KL正则化思路：组级正则约束不同热度群体的曝光占比，个体级正则打散同组内头部个体的流量集中，适配内容/创作者/商家推荐场景的公平性需求

  - 生成式排序场景下可直接对解码第一步的候选token分布做正则，无需修改解码逻辑，训练成本低，适配LoRA/QLoRA参数高效微调，单48G GPU即可完成7B级模型微调

  - 曝光目标可灵活配置，既可以用相关性与均匀分布插值的软平衡目标，也可以用头部曝光直接削减的强压制目标，可根据业务阶段调整α、δ等超参适配不同调控需求'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
当前基于LLM的生成式排序直接生成候选ID序列，默认优化下一跳token似然，未考虑曝光分配公平性，在创作者/商家等平台场景下，容易放大马太效应，将流量过度集中于历史高曝光头部群体，挤压中长尾优质创作者的曝光机会，且现有生成式排序去偏方案多只关注组级公平，未解决组内个体流量集中问题。

### 方法关键点
- 提出REDS曝光感知分布塑造框架，在next-token prediction损失基础上加入双层级KL正则，直接约束解码第一步的候选创作者概率分布（该分布与最终排序曝光强相关）
- 组级正则：将创作者按历史曝光分为低/中/高三组，支持两类曝光目标：一是相关性分布与均匀分布插值的公平目标，二是直接削减高曝光组流量、匀给中低组的压制目标，引导组间曝光符合预期
- 个体级正则：按「相关性*历史曝光负指数」构造个体目标分布，降低高历史曝光创作者的生成概率，打散组内流量集中
- 训练时通过λg、λc两个超参控制两类正则的权重，推理阶段无需修改逻辑，无额外 overhead

### 关键实验
在Web3创作者平台Kaito（7991样本）和GiveRep（5680样本）上测试，对比基础NTP、LTRGR基线，最优的SUPPGROUP+CREATOR变体：1）在Kaito数据集Llama 1B上NDCG@10从0.3283提升到0.4199，在GiveRep数据集Llama 8B上NDCG@10从0.6372提升到0.6901；2）高曝光组的曝光占比最高降低22pct，低曝光组曝光占比最高提升21.57pct；3）高曝光组内Gini系数最高降低34%，组内流量集中显著下降。

### 核心结论
生成式排序的曝光公平性无需依赖后处理重排，训练阶段对初始生成分布做双层级正则即可同时提升相关性与公平性，且无推理额外开销。

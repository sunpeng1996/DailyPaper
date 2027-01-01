---
title: 'Token-Depth Aggregation: Reading Task Information from the Intermediate Layers
  of Frozen Language Models'
title_zh: Token深度聚合：从冻结语言模型中间层提取任务信息
authors:
- Yosef Yehoshua
- Moshe Eliasof
affiliations:
- Reichman University, Israel
- Ben-Gurion University of the Negev, Israel
arxiv_id: '2612.49469'
url: https://arxiv.org/abs/2612.49469
pdf_url: https://arxiv.org/pdf/2612.49469
published: '2026-12-30'
collected: '2027-01-01'
category: LLM
direction: 冻结LLM表征 · 跨层聚合
tags:
- Frozen LLM
- Representation Aggregation
- Intermediate Layer
- Cross-layer Attention
- Token Graph
one_liner: 提出ToDA跨层聚合方法，为每个token动态选最优层表征，大幅提升组合类任务性能
practical_value: '- 冻结LLM做文本理解（如商品评价情感分析、广告文案语义匹配、query意图识别）时，可替换原有mean/CLS pooling为ToDA方案，无需预先搜索最优中间层，参数量不随层数增加，工程改动小，对需要局部语义组合的场景精度提升显著。

  - 多单元文本聚合场景（如用户多历史评价汇总、多商品评论关联主体分析、多轮对话意图判断），可在token跨层融合后增加轻量GNN做token关系建模，对比直接pooling能大幅提升需关联局部信息的任务精度。

  - 垂域语义Embedding微调时，可直接复用ToDA作为聚合头，不微调LM主干即可提升GLUE/MTEB等基准效果，适合搜索召回、语义匹配等场景的小样本迭代。'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有冻结LM的聚合方法大多仅使用最后层输出，但需要局部语义组合（如否定词反转情感、多评价汇总关联目标主体）的任务中，关键信息往往存在于中间层，最终层反而会丢失这类信息；手动搜索最优层成本高，且不同token的信息最优层不一致，现有全局共享层权重的方案无法适配token级差异，效果受限。

### 方法关键点
- 两阶段聚合：第一阶段每个token用自身最后层表征作为query，对所有访问层的自身表征做注意力加权融合，每个token拥有独立层权重，参数量不随访问层数增长；
- 第二阶段用融合后的token表征构建相似度图，通过GNN完成token间关系传播，最后经注意力读出生成全局文本向量；
- 构造7类组合/聚合任务数据集，平衡全局shortcut（如整体情感、文本长度），确保标签仅能通过局部语义组合得到。

### 关键实验结果
- 18个受控组合任务设置下，ToDA在6个冻结骨干模型上全部超过所有基线，对比仅用最后层的GLOT最多提升31.69个百分点，9单元否定情感组合任务准确率最高达99.78%；
- 12个自然文本任务设置下全部取得最优效果，目标特定评价汇总任务上，基线接近随机水平（50%左右），ToDA准确率达92.04~94.13%；
- 通用基准上，5/6个骨干模型的GLUE+IMDB平均得分超过所有基线，MTEB上BERT/TinyLlama效果最优，检索/语义相似度指标高于mean pooling。

### 核心结论
冻结LM聚合不仅要跨token做融合，还要跨层为不同token选择最优深度的表征。

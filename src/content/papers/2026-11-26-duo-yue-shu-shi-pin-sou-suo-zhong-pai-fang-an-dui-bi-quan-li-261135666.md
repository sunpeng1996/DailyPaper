---
title: How Should We Rerank Multi-Constraint Video Search? Whole-Query Judgments,
  Frames, and Their Cost
title_zh: 多约束视频搜索重排方案对比：全query判定、帧处理与成本权衡
authors:
- Isaac Chung
- Bolin Pan
- Chen Liang
- Nawal Singh
- Anas Khan
- Daniel Del Castillo Llano
- Eran Nussinovitch
affiliations:
- Foam (foam.io)
arxiv_id: '2611.35666'
url: https://arxiv.org/abs/2611.35666
pdf_url: https://arxiv.org/pdf/2611.35666
published: '2026-11-26'
collected: '2026-11-30'
category: RecSys
direction: 多模态搜索 · 重排策略成本效果权衡
tags:
- Video Search
- Reranking
- Cross-Encoder
- Multi-constraint Retrieval
- Cost-effectiveness
one_liner: 对比多约束视频搜索重排策略，证明全query判定优于拆分查询，量化帧重排的收益与成本
practical_value: '- 电商多条件搜索（如多属性商品/短视频搜索）重排不要拆分query分别打分聚合，直接用全query喂给cross-encoder/LLM打分，可提≈0.1
  nDCG@10且成本更低

  - 对精度要求高的场景，首阶用文本描述召回后仅对Top10候选做原图/帧校验，可提≈0.08 nDCG@10，仅需承担少量多模态模型调用成本

  - 低成本优化优先选：把离线生成的商品/视频描述从平均40词拉长到200词，可拿回帧校验2/3的增益，成本仅为帧处理的1/20

  - 成本分层触发可基于首阶重排的Top2分差，仅把分差小的难分候选送帧校验，可保留90%以上帧增益，减少1/3左右token消耗'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
当前基于离线预生成文本描述的多模态搜索，当query包含多个约束时极易把仅缺1个条件的难负例排到全匹配结果前面，现有拆分query检索、全query强模型重排、帧校验三类方案的效果与成本没有明确对比结论，业务选型缺乏依据。

### 方法关键点
- 构建722条LLM生成、人工校验的多约束query（覆盖1-4个约束），对应8603条视频，每个query配套仅缺1个约束的难负例，避免结果偏误
- 控制所有策略基于同一套离线描述索引，对比7类重排方案的效果、token消耗、调用成本，变量唯一
- 额外测试零样本2B cross-encoder、离线描述长度、帧调用触发阈值的效果与成本表现

### 关键结果
- 拆分策略效果更差：拆分query检索比全query检索nDCG@10低0.03~0.09，描述上的拆分约束打分比全query打分低≈0.10 nDCG@10
- 零样本Qwen3-VL-Reranker-2B可拿回LLM全query打分3/4的增益，比拆分约束打分高0.04~0.05 nDCG@10，token消耗低30%
- 对Top10候选做帧重排比描述重排高0.08 nDCG@10，但token消耗是描述重排的8.7倍；用Top2分差≤2作为帧触发阈值，可保留98%的帧增益，仅需处理77%的query

### 核心结论
多约束搜索的瓶颈更多是离线预生成的描述缺失关键信息，而不是查询分解的方式不对，优先做全query重排和优化离线描述丰富度，收益远高于折腾查询分解。

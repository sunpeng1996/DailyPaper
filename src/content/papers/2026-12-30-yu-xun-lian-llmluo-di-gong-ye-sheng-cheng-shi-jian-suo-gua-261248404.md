---
title: 'From Pretrained LLMs to Industrial Generative Retrieval: Adaptation, Personalization,
  and Efficiency'
title_zh: 预训练LLM落地工业生成式检索：适配、个性化与效率优化
authors:
- Zida Liang
- Shuhang Chen
- Wencai Ye
- Chaoyi Wang
- Wenbin Luo
- Wenjin Wu
- Peng Jiang
affiliations:
- Kuaishou Technology
arxiv_id: '2612.48404'
url: https://arxiv.org/abs/2612.48404
pdf_url: https://arxiv.org/pdf/2612.48404
published: '2026-12-30'
collected: '2026-12-31'
category: GenRec
direction: 生成式推荐 · LLM工业落地全链路优化
tags:
- Generative Retrieval
- Semantic ID
- LLM Adaptation
- Personalization
- Inference Optimization
one_liner: 提出KAD框架解决LLM落地工业生成式检索三大挑战，快手电商广告增收2.23%，服务4亿+日活用户
practical_value: '- 域适配阶段可采用WideTuning替代LoRA/全微调：在FFN层新增可训练通道，CPT阶段冻结原预训练参数，仅训练新增通道与SID词表，既能学习域知识与SID语义，又最小化对LLM原有通用能力的损伤，训练参数仅为LoRA(r=32)的26%，效果更优

  - 长周期用户偏好建模可复用InterGate方案：将长用户Profile离线编码压缩为少量软Token，推理时通过中间层门控根据当前隐状态动态加权融合，无需将Profile加入输入Prompt，兼顾个性化效果与推理效率，较全量Profile输入方案吞吐量提升52%以上

  - 生成式检索宽波束推理可落地GRBeam优化：利用SID后缀短、前缀全共享的特性，采用无状态后缀重放替代逐波束KV缓存存储，显存占用降低30%-44%，吞吐量损失不超过2%，完全满足工业级高吞吐要求'
score: 10
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
预训练LLM为生成式检索提供了新的技术路径，但落地工业广告/推荐场景存在三大核心痛点：一是域适配阶段学习Semantic ID（SID）语义与推荐知识容易破坏LLM原有通用能力；二是长用户全局Profile引入的计算开销过高，无法有效利用长周期用户偏好；三是生成式检索需要宽波束生成大量候选，现有推理方案显存开销大、吞吐低，无法满足千万级QPS的工业级要求。

### 方法关键点
- 域适配：提出WideTuning，在预训练FFN层新增可训练通道，多任务继续预训练（CPT）阶段冻结原预训练参数，仅训练新增通道与SID词表，配合双向SID-文本对齐、邻接实体预测、域文本任务、通用能力rehearsal多任务训练，兼顾域知识学习和通用能力保留。
- 个性化：提出InterGate，离线将长用户Profile编码压缩为4个软Token，推理时通过中间层门控根据当前隐状态动态加权软Token，残差融合进隐层，不增加输入序列长度，不同候选路径可动态激活不同用户偏好。
- 推理优化：提出GRBeam，利用生成SID后缀短、前缀全共享的特性，采用无状态后缀重放机制，不存储每个波束的独立解码状态，仅保留共享的Prefill状态，配合计算共享、波束查询平铺等优化，大幅降低宽波束显存开销。

### 关键结果
离线实验：WideTuning较LoRA(r=32)的L1-2 Hit@128提升132%，通用能力保留更优；InterGate较直接输入全量Profile的Hit@128提升11.3%，吞吐量提升52.4%；GRBeam较OneLA显存降低30%-44%，吞吐量最大仅降1.2%。在线A/B测试：快手电商广告场景增收2.23%，订单支付率提升2.68%，目前已全量部署服务4亿+日活用户。

> 最值得记住：工业级LLM生成式检索落地需要协同优化域适配、个性化建模、推理效率三个环节，而非单点优化

---
title: 'ShieldRAG: A Robust RAG Defense Framework Against Complex Corpus-Poisoning
  Attacks'
title_zh: ShieldRAG：对抗复杂语料投毒攻击的鲁棒RAG防御框架
authors:
- Luping Wei
- Yamin Hu
- Sihan Shang
- Shiyin Wang
- Wenjian Luo
affiliations:
- Harbin Institute of Technology, Shenzhen
arxiv_id: '2611.36773'
url: https://arxiv.org/abs/2611.36773
pdf_url: https://arxiv.org/pdf/2611.36773
published: '2026-11-27'
collected: '2026-11-30'
category: RAG
direction: RAG防御 · 语料投毒攻击防护
tags:
- RAG
- Corpus Poisoning
- Robustness
- Defense Framework
- Retrieval Augmented Generation
one_liner: 提出三阶段ShieldRAG防御框架，适配混合投毒评估体系，大幅降低RAG系统攻击成功率
practical_value: '- RAG检索阶段可直接复用BM25双阈值过滤策略，剔除低lexical重叠的无关文档与过高重叠的query stuffing类投毒文档，无需改动现有检索架构即可提升基础鲁棒性

  - 电商商品文案生成、客服智能问答等多源内容生成场景，可复用单文档独立生成候选+跨轮排除原始候选源文档的设计，避免投毒/错误内容传导到最终输出

  - 对接公开语料的搜索推荐Agent，可引入「二次检索验证证据+LLM内部知识」交叉校验逻辑，大幅降低开放域信息获取的错误率，尤其适配UGC占比高的内容池

  - 无需针对单种投毒攻击做定制化开发，该框架天然兼容多种混合攻击场景，可减少业务侧防御逻辑的重复开发成本'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有RAG防御方案大多针对单一类型的语料投毒攻击，在混合检索导向、生成导向等多种投毒方法的复杂场景下普遍失效：仅靠语义相似度无法区分投毒文档与干净文档，且直接基于初始检索结果生成回答的模式易被投毒内容主导，严重影响RAG输出的事实准确性。
### 方法关键点
- 候选生成阶段：对初始检索Top-K文档做BM25双阈值过滤，剔除lexical重叠过低的无关文档、过高的疑似投毒文档，每个保留文档独立生成候选答案
- 证据检索阶段：将原始query与每个候选答案组合改写为候选专属query，排除第一阶段的源文档后做二次证据检索，再经一致性过滤得到验证文档集
- 答案生成阶段：用LLM过滤验证文档集的冲突、无支撑信息得到验证证据，同时显式抽取LLM内部与query相关的知识，两者结合生成最终回答
### 关键实验
在MS-MARCO、NQ、HotpotQA三个公开QA数据集上，对比Vanilla RAG、RobustRAG、TrustRAG等5种主流基线：
- 单种投毒攻击下，用GPT-4o作为生成器时ACC最高达97%，ASR最低降至0%，较Vanilla RAG的ASR最多降低98个百分点
- 混合投毒POISONED-5（每个query对应5篇投毒文档）场景下，ACC较次优基线TrustRAG高9~12个百分点，ASR低6~9个百分点
- 推理延迟为Vanilla RAG的4.6~4.9倍，为鲁棒性提升提供了可接受的trade-off
### 最值得记住的话
不要直接依赖RAG初始检索结果生成回答，通过多候选引导二次检索+内部知识交叉校验的思路，可以低成本实现对复杂投毒攻击的通用鲁棒性

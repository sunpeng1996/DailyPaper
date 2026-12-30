---
title: 'Think Long, Read Once: Reasoning Models Still Pay for the Size of Their Input'
title_zh: 长链推理中静态KV缓存的候选规模瓶颈与稀疏修复方法
authors:
- Jiwei Fang
- Zhirui Fang
- Xiu Li
affiliations:
- Tsinghua University
- Nanyang Technological University
arxiv_id: '2612.46915'
url: https://arxiv.org/abs/2612.46915
pdf_url: https://arxiv.org/pdf/2612.46915
published: '2026-12-29'
collected: '2026-12-30'
category: Reasoning
direction: 长推理优化 · 静态KV缓存修复
tags:
- KV cache
- reasoning LLM
- long context
- attention dilution
- sparse refresh
one_liner: 诊断长推理静态KV缓存的候选数依赖衰减问题，提出0.23%行全层K+V刷新修复86.6%误读
practical_value: '- 电商RAG导购/多属性商品匹配Agent场景下，优先限制召回候选条数而非仅压缩prompt总长度，可大幅降低长尾干扰导致的推理错误

  - 线上LLM推理服务可复用稀疏刷新方案：仅全层更新推理过程中提及的0.2%左右相关KV行，搭配短后缀回放即可在不增大缓存的前提下修复80%+的误读，性价比极高

  - 可复用9头检索头负margin判定规则，在线预判静态KV缓存失效风险，无需额外训练即可触发刷新

  - 长上下文商品推荐理由生成场景下，动态刷新相关商品的KV缓存，可避免属性匹配错误、提升生成内容准确率'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
长链推理（多跳QA、RAG多轮问答、多属性匹配等）场景下，现有LLM普遍采用prefill后冻结KV缓存的优化策略，存在「读一次输入、长链后续推理」的结构不对称：prefill阶段仅可见初始query，中间推理产生的桥接实体无法更新初始KV缓存，后续查询时大量无关候选分散注意力。过往研究多将性能衰减归因于上下文长度、位置偏移，未定位到候选数本身的影响，且现有logit缩放等优化方案无法解决干扰项得分超过目标后的衰减问题。
### 方法关键点
- 设计等长度、目标位置固定的对照实验，排除长度、位置偏移干扰，定位性能衰减根源为候选数量而非prompt长度
- 提出高斯缩放定律与负margin sharpening barrier，证明一旦干扰项得分超过目标，统一缩放logit的方法会指数级降低目标注意力，无法修复错误
- 提出稀疏KV刷新方案：仅全层更新推理过程中提及的0.23%相关行的K和V，搭配短后缀回放对齐跨层query和key，无缓存增长
- 提出无需训练的ShortKV路由：用9个预训练检索头打分选择top相关单元，无需实体匹配即可触发刷新
### 关键结果
实验覆盖2WikiMultiHopQA、GRAPHWALKS、MUSIQUE、维基百科散文数据集，测试QWEN3系列、MAGISTRAL-24B共4个主流推理模型：候选从60扩容到1000-2000时多跳准确率下降10.4-24.0pp，等长控制恢复9.4-15.9pp；稀疏全层K+V刷新修复86.6%的误读，零缓存增长，远优于仅更新单层/仅K/V等消融方案。

> 最值得记住的一句话：长推理的性能瓶颈本质是静态KV缓存的候选数依赖衰减，而非单纯的上下文长度限制，仅更新极少量相关KV即可修复绝大多数错误。

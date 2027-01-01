---
title: How Questions Shape the Formation and Use of Inferences in Large Language Models
title_zh: 大语言模型中问题如何影响推理的形成与使用
authors:
- Yifei Wang
- Benedictus Kent Rachmat
- Sky Chenwei Wan
- Nils Holzenberger
- Fabian M. Suchanek
- Tianjun Hou
- Zheng Zhang
affiliations:
- Sorbonne Université
- SLB AI Lab
- LISN, CNRS, Université Paris-Saclay
- LTCI, Télécom Paris, Institut Polytechnique de Paris
arxiv_id: '2612.49349'
url: https://arxiv.org/abs/2612.49349
pdf_url: https://arxiv.org/pdf/2612.49349
published: '2026-12-30'
collected: '2027-01-01'
category: LLM
direction: LLM推理机制 · 因果干预分析
tags:
- LLM Reasoning
- Causal Intervention
- Inference Formation
- Goal Dependence
- Mechanistic Interpretability
one_liner: 通过隐状态因果干预揭示LLM提前形成推理，问题仅作用于下游推理选择与输出映射
practical_value: '- 电商商品问答/规则 eligibility 类Agent可提前预计算上下文关联的所有规则推理结果存入KV cache，无需等待用户Query触发计算，降低端到端响应延迟

  - 多轮推荐/多query问答场景下，可复用同上下文预生成的多推理结果，仅根据query选择对应结果输出，减少重复推理开销

  - 规则类推荐（如满减、优惠券 eligibility 判断）场景下，不同规则对应的上下文尽量拆分到独立span存储，避免共享span带来的推理干扰，提升规则判断准确率'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有LLM推理机制研究对「推理由问题触发还是提前生成」存在分歧，明确问题在推理链路中的作用节点，对优化LLM推理效率、降低推理成本、提升规则类任务落地准确率有直接指导价值。
### 方法关键点
- 构建10类规则应用任务，覆盖单/多规则、单/多案例、问题在前/中/后等12种prompt布局，通过翻转单个规则/案例构造反事实样本对
- 选取Qwen3.5 27B、Gemma4 31B等4款开源24B-36B规模LLM，对隐状态实施span交换、activation steering、向量消融三类因果干预
- 设计极性反转、跨目标steering测试，区分推理形成、推理选择、输出映射三个阶段的因果路径
### 关键结果数字
单目标任务平均平衡准确率82.3%；问题后置时93%的场景下LLM读完前提即形成独立于问题的推理结果；问题前置时仍会编码未被询问的规则推理结果；多规则推理用独立span存储时干扰率<5%，共享span时干扰率升至36%-60%；推理选择发生在模型50%-62.5%深度层，输出映射发生在75%-87.5%深度层。
### 核心结论
LLM的推理形成不依赖查询目标，问题不触发推理，仅负责选择对应推理结果并映射为最终答案。

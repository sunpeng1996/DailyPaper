---
title: FactorLLM1.0 Technical Report
title_zh: FactorLLM1.0：面向量化因子挖掘的大语言模型技术报告
authors:
- Yuehan Jin
- Ziyang Xu
- Kaiqi Zhong
- Xiyuan Zhang
- Gaochen Wu
- Junhui Liu
- Dingbin Huang
- Hengyu Zhang
- Yu Lei
- Ze Gong
affiliations:
- Shenzhen Institutes of Advanced Technology, Chinese Academy of Sciences
- Peking University
- The Chinese University of Hong Kong, Shenzhen
- Tsinghua Shenzhen International Graduate School
- Shenzhen University of Advanced Technology
arxiv_id: '2612.41077'
url: https://arxiv.org/abs/2612.41077
pdf_url: https://arxiv.org/pdf/2612.41077
published: '2026-12-24'
collected: '2026-12-28'
category: LLM
direction: 垂直领域大模型微调 · 专用评测基准构建
tags:
- SFT
- Domain-specific LLM
- Benchmark
- Model Fine-tuning
- Vertical Evaluation
one_liner: 基于Qwen3.8-27B微调，构建三类推理训练数据与专用评测基准，面向量化因子挖掘的垂直大模型
practical_value: '- 垂直领域LLM微调可复用「公开领域文档+行业报告+强模型蒸馏+业务效果校验」的训练数据构造范式，适配推荐特征挖掘、广告定向词生成等垂直任务

  - 垂直任务评测可参考分层评估思路，同时覆盖知识正确性、输出完整性、实际业务效果三类指标，避免仅靠自动评测脱离业务需求

  - 资源有限的业务场景可优先尝试百级样本的小数据SFT，即可在垂直任务核心指标上显著超过通用基座模型，投入产出比高'
score: 7
source: arxiv-cs.CL
depth: abstract
---

### 动机
通用大模型在量化因子挖掘等高度专业化的垂直领域存在知识缺失、生成结果不符合业务规则、缺乏配套业务效果评测体系的痛点，无法直接落地。
### 方法关键点
1. 构建三类互补的推理导向训练数据：金融研究报告、带算子文档的公开因子库、经回测筛选的强LLM蒸馏数据；
2. 基于Qwen3.8-27B做SFT适配量化因子挖掘任务；
3. 发布FactorLLM-Benchmark，配套Alpha-Kernel回测引擎，从基础知识、输出可解释性、因子回测效果三个维度，开展全量/增量/独立三类评估。
### 关键结果
仅用200条样本的小数据微调变体，即可在核心评测维度超过通用基座模型，仅整体聚合指标略弱于头部闭源API大模型，同时开源微调权重与评测基准、回测引擎。

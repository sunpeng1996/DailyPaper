---
title: 'SafeJev: Toward Scalable Monitoring through Question-Conditioned Activation
  Monitoring'
title_zh: SafeJev：基于问题条件激活监测的可扩展大模型安全监控框架
authors:
- Hongjian Zhou
- Sean Wu
- Jinge Wu
- Jaewon Lee
- Junchi Yu
- Fenglin Liu
- Lei Clifton
- David A. Clifton
affiliations:
- University of Oxford
- Stanford University
- University College London
- Google
arxiv_id: '2612.37326'
url: https://arxiv.org/abs/2612.37326
pdf_url: https://arxiv.org/pdf/2612.37326
published: '2026-12-21'
collected: '2026-12-27'
category: LLM
direction: 大模型安全 · 激活值监测
tags:
- LLM Safety
- Activation Monitoring
- Scalable Inference
- Model Oversight
one_liner: 提出激活值一次压缩多问题批量打分的大模型安全监控方案，性能优且时延低
practical_value: '- Agent 业务安全监控可复用「激活值一次压缩+多规则批量打分」架构，大幅降低多维度安全校验的整体时延，适配高吞吐场景

  - 电商/广告场景的大模型生成文案合规检测，可借鉴该方案替代多次LLM-as-a-judge调用，降低推理成本的同时提升隐式违规召回率

  - 对无法从输出文本直接识别的风险（如刻意隐瞒违规意图、知识否认），可尝试基于大模型内部激活值的检测方案优化效果'
score: 7
source: huggingface-daily
depth: abstract
---

### 动机
现有大模型安全监控方案存在两类短板：基于LLM-as-a-judge的方案仅依赖文本输出，无法检测知识隐瞒、隐式违规等无法从回复推断的风险；多规则检测时多次单独调用探针/大模型时延高，难以规模化落地。
### 方法关键点
基于冻结目标大模型的内部激活值做一次性压缩，无需重复运行目标模型，即可对批量训练好的yes/no类安全检测问题统一输出风险得分，支持多规则并行检测。
### 关键结果
1. 在Llama-3.3-70B的6项检测任务上平均AUROC达0.768，优于传统提示探针的0.692，其中知识否认检测任务AUROC从0.378大幅提升至0.873
2. 5个问题批量打分耗时69.7ms，仅为单独串行调用的21.7%；激活值捕获传输仅给70B模型推理增加1.2ms额外开销
3. 90%召回率下，误报率低于同标注数据训练的线性探针

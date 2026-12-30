---
title: 'InStep: Inline Non-intrusive Step Token for Error Prediction'
title_zh: InStep：面向推理错误预测的内联非侵入式步骤令牌
authors:
- Djalil Chikhi
- Amal Zouaq
affiliations:
- Polytechnique Montréal
- Mila - Quebec AI Institute
- LAMA-WeST Lab
arxiv_id: '2612.46940'
url: https://arxiv.org/abs/2612.46940
pdf_url: https://arxiv.org/pdf/2612.46940
published: '2026-12-29'
collected: '2026-12-30'
category: Reasoning
direction: LLM推理·步骤级错误自检
tags:
- Process Reward Model
- Chain-of-Thought
- Lightweight Probe
- Error Detection
- Inference Efficiency
one_liner: 仅增0.31M参数的轻量探针，让冻结LLM边生成边自检推理步骤错误，性能超同类探针及PRM
practical_value: '- 做电商导购Agent、智能客服的回答正确性校验时，可复用非侵入式专用令牌设计：不改动LLM生成逻辑，仅新增2个训练令牌+层偏移，就能拿到步骤级置信度

  - 搜索推荐场景的query理解、多轮导购推理链路可借鉴在线打分逻辑，生成过程中实时检测错误步骤，提前终止无效推理，大幅降低Agent调用成本

  - 高吞吐业务的推理验证不需要单独部署大参数量PRM，仅新增百万级以内参数就能实现接近7B PRM的效果，大幅降低部署成本和延迟'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
Chain-of-Thought(CoT)推理是LLM解决复杂问题的核心范式，但单步错误会导致整条推理链完全失效。现有验证方案存在明显缺陷：大参数量Process Reward Model(PRM)部署成本高、延迟大；基于原生隐状态的轻量探针受限于隐状态本身是为下一词预测设计，错误识别精度不足。亟需兼顾轻量、非侵入、高精度的步骤级错误检测方案。
### 方法关键点
- 非侵入式令牌设计：每步推理新增2个专用训练令牌（步骤起始标记、步骤判错令牌），文本token无法感知这两个令牌，完全不改变原LLM的生成结果
- 极轻量训练参数：仅训练2个令牌的embedding、每层状态偏移向量、线性判错头，Qwen3-8B下仅0.31M可训练参数，基座模型完全冻结
- 高效训练推理流程：训练阶段先运行冻结基座得到KV缓存，再单独跑令牌分支计算BCE损失；推理阶段支持在线随生成逐步骤打分、离线批量验证两种模式
### 关键实验结果
在ReProbe基准（覆盖数学、规划、QA共8个跨域数据集）、ProcessBench（人工标注首错的数学推理数据集）上测试，对比SOTA轻量探针ReProbe、多个7B参数量PRM等基线：
- ReProbe基准整体PR-AUC达0.652，比ReProbe高0.048，比最强7B PRM高0.087
- 首错检测性能与7B PRM持平，首错后的错误检测领先PRM 0.06 AUROC
- 推理验证延迟仅为7B PRM的1/6，参数规模仅为ReProbe的1/26
### 最值得记住的结论
不需要改动基座LLM的任何参数和生成逻辑，仅新增极少量专用令牌和层偏移，就能让冻结LLM拥有接近独立大参数量PRM的步骤级错误检测能力，是兼顾效果和成本的推理验证方案

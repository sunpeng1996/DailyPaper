---
title: 'More Than Meets the Eye: Measuring Logical Reasoning Beyond a Single Accuracy'
title_zh: 《超越单一准确率：LLM逻辑推理能力的行为可靠性评估方法》
authors:
- Xingyi Li
- MarkX Qian
- Yiran Wang
- Junfeng Yan
- Biao Wu
- Yiheng Li
- Jin Jiang
- Wenhao Wang
affiliations:
- University of the Chinese Academy of Sciences
- Vast Intelligence Lab
- Nanyang Technological University
- University of Sydney
- University of Technology Sydney
arxiv_id: '2612.50908'
url: https://arxiv.org/abs/2612.50908
pdf_url: https://arxiv.org/pdf/2612.50908
published: '2026-12-31'
collected: '2027-01-02'
category: Eval
direction: LLM逻辑推理 · 可靠性评估
tags:
- Logical Reasoning
- LLM Evaluation
- Behavioral Evaluation
- Propositional Logic
- Reasoning Benchmark
one_liner: 提出ReliLogic行为可靠性评估框架，挖掘单准确率无法反映的LLM逻辑推理失效模式
practical_value: '- Agent推理能力选型时可复用ReliLogic的多维度评估逻辑，不要仅依赖单任务准确率，避免选中逻辑鲁棒性差的模型

  - 电商场景规则类推理任务（如优惠券凑单、合规校验）可借鉴「逻辑等价改写+逻辑变更干预」的测试集构造方法，提前挖掘推理失效点

  - 微调业务推理类LLM时，可将跨表征一致性、逻辑响应敏感度加入评估指标，提升模型推理鲁棒性'
score: 7
source: arxiv-cs.AI
depth: abstract
---

### 动机
现有LLM逻辑推理基准多以整体准确率为核心指标，即使模型答对题目也不代表其真正掌握了底层逻辑关系，仅靠准确率无法识别推理鲁棒性缺陷，无法支撑高可靠性推理场景的模型选型与优化。
### 方法关键点
提出ReliLogic行为可靠性评估框架：1. 构造包含4种逻辑等价表述的表征集，以及保留逻辑/修改逻辑两类干预的测试集；2. 从跨表征可靠性、选择性逻辑响应度、样本级预测稳定性三个维度，从行为视角全面刻画模型真实逻辑推理能力，而非仅看最终回答准确率。
### 关键结果
完成74种不同LLM配置的批量评测，挖掘到大量单一准确率指标完全无法反映的推理失效模式，验证了框架的有效性。

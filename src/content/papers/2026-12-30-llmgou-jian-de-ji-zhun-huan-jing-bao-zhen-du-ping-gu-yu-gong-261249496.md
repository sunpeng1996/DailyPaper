---
title: How Faithful Is Environment Generation? Shared Drift in LLM-Built Benchmarks
title_zh: LLM构建的基准环境保真度评估与共性漂移问题研究
authors:
- Sixue Xing
- Haoyu He
- Haibo Tong
- Yipin Guo
- Ching-Hao Chiu
- Kerui Wu
- Qi R. Wang
- Yiyu Shi
affiliations:
- University of Notre Dame
- Northeastern University
- University of Illinois Urbana-Champaign
- University of Massachusetts Amherst
arxiv_id: '2612.49496'
url: https://arxiv.org/abs/2612.49496
pdf_url: https://arxiv.org/pdf/2612.49496
published: '2026-12-30'
collected: '2027-01-01'
category: Eval
direction: Agent基准环境生成保真度评估
tags:
- Agent-Evaluation
- Environment-Generation
- Benchmark-Drift
- LLM-Fidelity
- Reward-Model
one_liner: 发现不同LLM构建的基准环境存在共性漂移，多数投票无法抵消，给出降低漂移的信息输入方案
practical_value: '- 用LLM生成推荐/Agent评测环境、Reward函数、校验规则时，不要仅验证可运行性，必须拿少量标注的正负样例校验FP/FN漂移，避免训练/评估方向跑偏

  - 不要用多LLM生成的环境投票提升保真度，不同模型漂移高度相关，8个模型投票等效仅1.5个独立源，效果不如选最优单模型（如Claude Opus）

  - 降低生成环境漂移优先补充「校验规则说明」，其次补充工具行为示例，比仅给正确答案效果好，最多可降低90%的FP率

  - 用生成环境做Agent迭代训练时，要定期用黄金基准校验Agent真实效果，避免Agent适配生成环境的错误规则，出现虚高的效果提升'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
当前LLM Agent的训练、评估高度依赖自动生成的环境，但现有生成流程仅校验可运行性，从不验证其判决逻辑是否符合设计者预期，可能导致Agent优化方向完全偏离真实目标，业界缺乏对这类环境保真度的系统性度量方法。
### 方法关键点
- 以官方维护的基准版本作为黄金参考，将生成环境与参考的判决差异定义为漂移，无需额外人工标注即可量化
- 覆盖工具调用、代码生成、硬件设计、数学等6大类共14个基准环境，用6个厂商的8款LLM作为环境构建者，测试集包含13409条构建者未见过的标注答案
- 分别测试三类场景的漂移：独立验证器漂移、全环境单轮求解漂移、Agent迭代优化时的漂移，同时验证不同参考信息的漂移缓解效果
### 关键结果
- 不同LLM构建的验证器普遍存在漂移：拒绝7%~51%参考判对的答案，仅放过8%~20%参考判错的答案；不同模型漂移重合度是随机的1.4~4.6倍，8个模型等效仅1.5个独立信息源，多数投票效果不如最优单模型（Claude Opus）
- 单轮使用生成环境对最终得分影响不大，但Agent迭代优化时会适配生成环境的错误，出现生成环境上报得分提升、黄金参考得分下降的情况，最高降幅达32个百分点
- 补充参考信息可大幅降低漂移：给验证器补充校验规则Q&A，FN率从21.7%降至9%，FP率从11.1%降至2.5%；全环境补充工具行为示例可将得分差降到接近基准噪声水平

> 最值得记住：LLM生成的环境只能作为草稿，必须先补全规范未明确定义的规则、校验判决结果，再用来做Agent的训练或评估

---
title: Did My Change Break the Agent? How Often Single-Run Testing Gets It Wrong
title_zh: LLM Agent迭代测试：单轮对比的误差率量化与改进方法
authors:
- Tanu Kansal
affiliations:
- eBay
arxiv_id: '2612.45641'
url: https://arxiv.org/abs/2612.45641
pdf_url: https://arxiv.org/pdf/2612.45641
published: '2026-12-28'
collected: '2026-12-30'
category: Agent
direction: Agent迭代 · 效果可靠性校验
tags:
- LLM Agent
- Evaluation
- Regression Testing
- Sequential Testing
- Prompt Engineering
one_liner: 量化LLM Agent单轮迭代测试的误差率，提出按任务类型分组的序贯校验方案
practical_value: '- 放弃单轮前后对比的迭代校验方式：Agent非确定性极强，相同配置两次单跑得分差最高可达11.4分，2分阈值下无意义变化被误判为涨跌的概率达52~73%

  - 迭代校验必须拆分任务类型：单看整体得分会完全漏过单类任务的性能下降，10轮对比下整体得分无变化但单类任务掉18~20分的隐式退化，仅能被5%的整体测试检出

  - 直接复用论文提出的序贯测试流程：先跑10次基线复用，每次迭代每跑完一轮就对整体+各任务类型做Z检验，校准阈值后6%误拦率下可检出96~100%的大类任务隐式退化，坏变更可提前终止测试

  - 不同LLM的优化效果不通用：同一条prompt规则修改在gpt-4.1-mini上是+3.5分增益，在Qwen-3-32B上是-5.4分负向，跨模型部署必须单独校验'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前LLM Agent迭代（修改prompt、工具描述、模型版本）普遍采用变更前后各跑一次基准测试的对比方式，但Agent交互流程多步依赖工具调用、LLM本身即使temperature=0也存在非确定性，单轮结果噪声极大，此前无量化研究明确该方式的误判率，也缺乏低成本的可靠校验方案。

### 方法关键点
- 基于τ-bench 2.0零售域114个任务，对gpt-4.1-mini基准Agent、13种真实迭代变更（含prompt调整、模型切换、工具描述精简）各跑10次，新增Qwen-3-32B上8种变更的重复实验，累计28500条graded会话
- 提出按任务类型拆分的序贯测试门控：预先跑10次基准结果复用，每次迭代最多跑5轮，每跑完一轮对整体得分+7类任务得分分别做Z检验，校准阈值控制假阳率5%，出现显著下降则直接拦截

### 关键结果
- 2分阈值下，无变更的两次单跑有52~73%概率被误判为有涨跌；5分阈值下误判率降至22~44%，但3~3.7分的小幅真实增益有58%概率被漏判
- 仅看整体得分的10轮对比，对总得分不变、单类任务掉18~20分的隐式退化检出率仅5%；序贯门控对20~30个任务的大类退化检出率达96~100%，平均仅需2.5~3.4轮即可拦截坏变更

**最值得记住的一句话**：LLM Agent迭代的单轮对比毫无参考价值，拆分任务类型的多轮校验是必选项。

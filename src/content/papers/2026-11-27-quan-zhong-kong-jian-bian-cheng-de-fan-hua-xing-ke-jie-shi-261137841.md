---
title: Generalization, Explainability and Limitation of Weight-Space Programming
title_zh: 权重空间编程的泛化性、可解释性与局限性研究
authors:
- Ali Sharifi-Zarchi
- Amir Bahmani
affiliations:
- Stanford Deep Data Research Center
- Department of Genetics, Stanford University School of Medicine
arxiv_id: '2611.37841'
url: https://arxiv.org/abs/2611.37841
pdf_url: https://arxiv.org/pdf/2611.37841
published: '2026-11-27'
collected: '2026-11-30'
category: Eval
direction: LLM 权重空间编程能力评估
tags:
- Weight-Space Programming
- WEBench
- LLM Evaluation
- Model Editing
- Generalization
- Explainability
one_liner: 提出覆盖10类权重操作的WEBench基准，明确LLM权重空间编程的泛化边界与可解释机制
practical_value: '- 可复用从BN层统计量恢复输入分布的无数据编辑技巧，用于推荐/广告模型的流量切换、场景适配，无需重新收集训练数据即可快速调整模型权重

  - 权重空间编程的精确算术、模块化证明方法可用于小流量场景的轻量模型修改，比如大促时快速调整排序/召回分支的小模型，省去训练流程

  - 阶梯式单变量难度硬化的基准设计方法可直接复用，用于业务Agent的能力边界评测，比如定位Agent在prompt工程、模型调优场景的能力上限

  - 模型权重合并/修改时不要依赖LLM的默认假设（如平均权重合并），需增加小流量校验步骤，避免未验证假设导致的效果下跌'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有权重空间编程相关研究仅在少量常见架构上做测试，缺乏分层难度设计，无法明确LLM的权重操作能力是来自架构记忆还是通用推理，也无法准确定位其能力边界、可解释性和局限性，无法支撑业务场景下的落地应用。
### 方法关键点
1. 构建WEBench基准，包含56个任务族210个任务，覆盖构造、修复、编辑、压缩、转换、合并、适配、读取、诊断、验证共10类权重操作，每个任务至少3个独立实例，避免单网络偏差
2. 设计迭代式难度硬化流程，每次仅调整一个任务设计因子（如网络规模、损坏程度、数据量），定位模型通过率下降的能力边界
3. 采用Agentic测试范式，GPT-6-Astra可编写代码、最多运行目标网络50次，禁止拟合训练，仅靠给定权重和任务描述完成任务
### 关键结果
在1461个有效实例上测试GPT-6-Astra，整体通过率83%；其中仅由权重决定答案的448个实例全部通过，包含采用罕见正弦/三角波激活单元、百万步长序列的任务；当答案依赖未见过的真实数据时，通过率降至69%，共30个任务通过率不足50%，几乎所有失败都来自LLM做出错误假设且未做校验。
### 最值得记住的一句话
LLM的权重空间编程能力在规则明确的构造类任务上完全可靠，但在依赖真实数据分布的学习权重任务上，必须增加校验步骤避免错误假设导致的失败

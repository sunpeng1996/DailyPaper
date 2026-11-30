---
title: 'REE: A Scientific Research Entrance Exam for AI Agents'
title_zh: REE：面向AI科研Agent的开放式科研能力基准测试集
authors:
- Zeqi Zhou
- Minghao Liu
- Jiarui Liu
- Qingcheng Zeng
- Rui Yang
- Tianyu Liu
- Zetao Yang
- Wenqiang Zu
- Enduo Zhao
- Heng-Jui Chang
affiliations:
- TokenWave AI
- The University of Tokyo
- Carnegie Mellon University
- Northwestern University
- Stanford University
arxiv_id: '2611.34646'
url: https://arxiv.org/abs/2611.34646
pdf_url: https://arxiv.org/pdf/2611.34646
published: '2026-11-24'
collected: '2026-11-30'
category: Agent
direction: Agent科研能力评估基准
tags:
- Agent-Evaluation
- Research-Agent
- Benchmark
- LLM-Agent
- Iterative-Optimization
one_liner: 推出覆盖5大科学领域23个方向的100个开放式迭代科研任务benchmark，可统一评估Agent科研能力
practical_value: '- 迭代优化任务的统一评估框架可复用：基线解+0-100统一刻度+同条件专家基准的模式，可直接套用到推荐系统算法迭代、广告创意优化Agent的内部评测中，解决多任务指标不可比的问题

  - 长周期Agent任务的checkpoint评测方法：按1/2/4/8/12小时不同时间点评测中间版本的思路，可用于电商导购Agent、搜索Query改写Agent的效果随运行时长变化的量化评估

  - Agent迭代优化的落地策略参考：领先Agent通过定制/组合领域现有方法、预留验证集做无偏校验的策略，可迁移到推荐召回排序策略自动迭代、商品卖点生成Agent的设计中'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有科研Agent基准多局限于特定领域、仅做单次任务对错判定，缺乏支持跨领域、开放式迭代优化能力的统一评估框架，无法量化Agent在真实科研场景中从基线方案迭代超越专家方案的能力。
### 方法关键点
- 覆盖5大科学领域（数学计算、物理工程、生命健康、地球环境、语言社科）共23个细分方向的100个专家评审的开放式科研任务，每个任务提供问题说明、基线可行解、开发数据、离线执行环境
- 采用0-100统一打分体系：0对应基线解得分，100对应指标理论上限，同时引入同条件下评测的专家方案得分作为人类基准，计算Agent方案相对专家的margin
- 支持全流程追踪：评测1/2/4/8/12小时5个checkpoint的中间方案效果，可分析Agent迭代效率与优化路径
### 关键实验
测试Claude Opus 5.5、GPT-6.1 Sol、GLM-5.3、Grok 4.7四款前沿Agent，专家方案平均得分24.4；Claude Opus 5.5平均得分39.6，超越专家方案的任务占比86%，平均领先15.2分；GPT-6.1 Sol平均得分38.2，超专家任务占比81%，平均领先13.8分；两款领先Agent平均仅需2小时即可超越专家方案得分，87%的最终得分可在前4小时达成。
### 核心结论
当前前沿科研Agent已能在多数开放式科研任务中超越人类专家方案，核心策略是定制或组合领域现有成熟方法，而非从零创新

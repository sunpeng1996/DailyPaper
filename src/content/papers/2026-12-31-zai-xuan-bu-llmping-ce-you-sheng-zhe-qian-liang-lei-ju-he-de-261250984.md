---
title: 'Before Declaring a Winner in LLM Evaluation: The Power Limits of Two Aggregate
  Scores'
title_zh: 在宣布LLM评测优胜者前：两类聚合分数的功效限制
authors:
- Hongwei Zhang
- Xixin Wu
- Helen Meng
affiliations:
- The Chinese University of Hong Kong
arxiv_id: '2612.50984'
url: https://arxiv.org/abs/2612.50984
pdf_url: https://arxiv.org/pdf/2612.50984
published: '2026-12-31'
collected: '2027-01-02'
category: Eval
direction: LLM评测 · 显著性检验优化
tags:
- LLM-Evaluation
- Statistical-Test
- Power-Analysis
- McNemar-Test
- Benchmark
one_liner: 量化仅用聚合得分判定LLM评测优胜的功效上限，提出应补充报告配对不一致计数
practical_value: '- 业务中对比两个LLM（如文案生成、推荐理由生成模型）效果时，不要仅看准确率、点击率等聚合得分，要补充统计两模型输出效果不一致的样本占比，避免误判优劣

  - 用小样本benchmark验证模型迭代效果时，优先采用配对检验（如McNemar检验）代替双独立样本得分检验，相同功效下可减少近44%的测试样本量，降低评测成本

  - 做推荐、搜索模块的AB实验效果判定时，可复用该研究的统计功效推导框架，优化小流量实验的显著性检验逻辑，降低假阳/假阴概率'
score: 7
source: arxiv-cs.AI
depth: abstract
---

## 动机
现有LLM评测仅对比两类模型的聚合总得分，忽略两个模型单任务结果的不一致情况，容易在得分接近时错误判定全基准优胜者，小样本子集评测的可靠性不足

## 方法关键点
针对不放回均匀采样的评测场景，推导仅使用两个聚合得分的任意检验的有限样本功效上界（假阳率控制在单侧2.5%），对比配对检验（精确McNemar检验、单调配对检验Mono）与双得分检验的功效差异

## 关键结果数字
三个公开评测集上，精确McNemar检验的平均功效均超过双得分检验的功效上界；SWE-bench上160个任务的Mono配对检验功效，用双得分检验需要至少287个任务才能达到，样本量需求提升79%；推荐每对模型对比都报告不一致样本计数

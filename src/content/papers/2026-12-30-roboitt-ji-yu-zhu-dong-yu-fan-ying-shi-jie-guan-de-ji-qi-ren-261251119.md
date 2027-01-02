---
title: 'It Takes Two: Learning from Replayed Robot Failures via Proactive and Reactive
  Takeovers'
title_zh: RoboITT：基于主动与反应式接管的机器人失败回放学习方法
authors:
- Zengyi Wo
- Yukang Cao
- Shiyu Zhang
- Zeyu Lou
- Chengjing Yuan
- Wende Tan
- ZY Cui
- Jingkang Yang
- Shiqi Yang
- Liang Wang
affiliations:
- Nanjing University
- Action Intelligence
- Imperial College London
- Institute of Automation, Chinese Academy of Sciences
arxiv_id: '2612.51119'
url: https://arxiv.org/abs/2612.51119
pdf_url: https://arxiv.org/pdf/2612.51119
published: '2026-12-30'
collected: '2027-01-02'
category: Training
direction: VLA策略训练 · 失败样本挖掘利用
tags:
- VLA
- Robot Learning
- Failure Replay
- Policy Optimization
- Post-training
one_liner: 提出双节点接管的失败回放后训练方法RoboITT，大幅提升VLA机器人策略的任务成功率
practical_value: '- 可复用双阶段失败样本利用思路：在电商Agent导购、推荐策略bad case优化中，对坏样本分「错误预防」「错误恢复」两个节点构造纠错样本，无需全条样本作废，提升样本利用率

  - 可借鉴mask缺陷段+复用其余有效数据的标注方法：降低bad case重新标注的人力/时间成本，提升样本迭代效率

  - 迭代式增量更新策略的流程可迁移：每轮用新增纠错样本微调后重新收集bad case，持续优化业务端效果'
score: 4
source: huggingface-daily
depth: abstract
---

### 动机
VLA机器人策略的失败样本仅能暴露缺陷，无法直接提供正确动作参考，现有方法对失败样本的利用效率低，无法同时覆盖错误预防与错误恢复两个优化场景。

### 方法关键点
1. 提出RoboITT后训练框架，对失败轨迹进行双节点回放接管：主动接管在首次可见错误发生前介入，教策略预防错误；反应式接管在错误发生瞬间介入，教策略从错误中恢复
2. 对回放过程中生成的接管动作与局部缺陷段进行mask，保留其余有效片段与原示范样本、历史纠错样本共同训练，迭代更新模型
3. 模拟环境下由冻结策略/程序提供接管动作，真实硬件场景下支持策略自动接管或人工接管

### 关键结果数字
- 50项RoboTwin 2.0模拟任务中，2轮训练后Clean场景$\pi_{0.5}$成功率从70.68%提升至83.28%，Random场景从43.74%提升至57.14%
- 5项真实物理任务中，平均成功率从基准的14%提升至第1轮的67%、第2轮的84%

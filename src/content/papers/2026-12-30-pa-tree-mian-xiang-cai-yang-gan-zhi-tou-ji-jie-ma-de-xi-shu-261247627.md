---
title: 'PA-Tree: Sparse CDF Distillation for Sampling-Aware Speculative Decoding'
title_zh: PA-Tree：面向采样感知投机解码的稀疏CDF蒸馏方法
authors:
- Runping Chen
- Zeyong Cai
- Fengrui Lei
- Jianshe Zhang
- Sijie Wang
- Zheng Bian
- Dabiao Huang
- Zhe Liu
- Yonghan Dong
- Yaoyuan Wang
affiliations:
- HUAWEI
arxiv_id: '2612.47627'
url: https://arxiv.org/abs/2612.47627
pdf_url: https://arxiv.org/pdf/2612.47627
published: '2026-12-30'
collected: '2026-12-31'
category: LLM
direction: LLM投机解码 · 推理性能优化
tags:
- Speculative Decoding
- CDF Distillation
- LLM Inference Acceleration
- Sampling-aware
- Tree Drafting
one_liner: 通过稀疏CDF蒸馏预测采样区间，提升投机解码的每轮接受token数与吞吐量
practical_value: '- 大模型服务侧落地可复用PA-Tree的稀疏CDF蒸馏思路，仅新增1.9k参数的小MLP就能提升投机解码吞吐量~10%，几乎无额外推理成本，适合电商/Agent场景的大模型推理降本

  - 多分支候选排序场景可借鉴其按父节点rank分组共享分数的设计，大幅降低多路径打分的计算量，可迁移到搜索推荐的多路召回排序、生成式推荐的多候选筛选场景

  - 概率分布匹配任务可复用其同时拟合概率质量+累积分布误差的损失函数，提升采样区间预测的准确率，适用于生成式推荐的token采样校准、Query改写的候选排序'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有并行投机解码的链式结构会因分支错配浪费计算资源，仅预测token概率无法定位逆变换采样的区间位置，导致候选分支选择准确率低，无法在固定验证节点预算下最大化每轮提交的token数。

### 方法关键点
- 稀疏CDF蒸馏：将词表划分为16个候选token+17个间隙，训练2个总参数仅1.9k的小MLP同时拟合候选概率、间隙质量及累积分布，还原采样区间边界
- 采样感知打分：结合提前生成的均匀随机采样值与预测区间，用logistic平滑边界得到分支匹配分数，再通过2个离线校准表修正系统误差
- 动态规划树构建：按父节点的原始draft rank分组共享分支分数，在7个验证节点、最多3个叶子的约束下最大化树的总价值，优先保障主路径权重

### 关键实验
在9个共3030条请求的数据集上，以Qwen3.8-27B为目标模型，对比DSpine、DFlash2原生基线：每轮提交token数分别提升14.50%、16.15%，验证轮次分别降低12.66%、13.91%，单副本吞吐量分别提升9.48%、8.53%，且输出完全一致无精度损失。

**最值得记住的一句话**：投机解码的分支选择不能只依赖token概率，只有准确预测采样区间才能在固定预算下最大化接受长度，极低参数量的蒸馏就能带来可观的吞吐量收益。

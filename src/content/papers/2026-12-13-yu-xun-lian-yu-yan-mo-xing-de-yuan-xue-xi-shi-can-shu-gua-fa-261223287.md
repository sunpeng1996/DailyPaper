---
title: Meta-Learning Adaptations for Pretrained Language Models
title_zh: 预训练语言模型的元学习式参数适配方法研究
authors:
- Mohammed Mazin
- Mishal Muneer
affiliations:
- TheWariend
arxiv_id: '2612.23287'
url: https://arxiv.org/abs/2612.23287
pdf_url: https://arxiv.org/pdf/2612.23287
published: '2026-12-13'
collected: '2026-12-26'
category: LLM
direction: LLM参数高效适配 · 元学习
tags:
- Meta-Learning
- PEFT
- Few-Shot Learning
- LoRA
- LLM Adaptation
one_liner: 训练7.9M参数的Experience Updater生成PLM层更新，少样本分类性能接近LoRA且抗噪声
practical_value: '- 少样本分类场景（如客服工单分类、商品类目归因）可参考该框架，当训练样本带噪时，其性能衰减比线性分类器低4pct左右，比直接prompt高4.7pct

  - PEFT选型可参考该对比逻辑：优先测试基于层隐特征的线性分类器，其存储成本仅0.18MB远低于Updater的94MB，32样本下准确率比Updater高2.9pct

  - 跨时间漂移的分类任务（如动态售后规则分类、用户意图识别）不要用全局固定的更新强度，硬套通用配置可能掉点18pct以上

  - 可复用工程trick：对层输入做类内协方差变换降维，能在隐藏规则类任务上提升Updater性能3.6pct左右'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
当前PLM少样本适配有prompt、LoRA、线性探针等多种方案，缺乏跨任务的统一对比和高效适配方案，且通用适配策略在实际业务中容易因分布漂移出现性能暴跌，需要更鲁棒的元学习式适配方法。

### 方法关键点
- 冻结Qwen3.5-4B底座，仅在decoder第20层的FFN输出投影层加可移除更新矩阵∆W，不同任务切换对应矩阵即可
- 训练7.9M参数的Experience Updater，根据每个标注样本的输出梯度、层输入等信息预测单样本更新方向，再通过岭回归聚合为任务级的∆W
- 训练阶段跨397个任务做episode训练，加入35%比例的带噪标签样本提升鲁棒性，推理时无需重跑支持集，直接加载∆W即可

### 关键结果
- 53个公开分类任务上，32样本下Updater准确率74.9%，比prompt高4.7pct，和同层LoRA性能基本持平（差0.03pct），但比同特征的线性分类器低2.9pct
- 20%标签噪声下Updater性能仅掉2.24pct，远低于线性分类器的6.22pct
- 企业私有 expense 分类任务上，用全局默认更新强度时性能比底座掉18.5pct，调整适配强度后可恢复甚至超过底座性能

> 最值得记住的一句话：少样本分类场景优先测试低成本的线性探针方案，内部参数更新方案仅在标签噪声高、规则隐藏的场景下有明显优势，且必须做业务特定的更新强度校准。

---
title: 'The Return of Classical Operators: Medical Image Segmentation in the LLM Era'
title_zh: 大模型时代经典算子回归：医学图像分割新框架
authors:
- Qing Xu
- Zhen Chen
affiliations:
- Department of Data Science and Artificial Intelligence, The Hong Kong Polytechnic
  University
arxiv_id: '2612.50249'
url: https://arxiv.org/abs/2612.50249
pdf_url: https://arxiv.org/pdf/2612.50249
published: '2026-12-30'
collected: '2027-01-02'
category: LLM
direction: LLM 经典算子自动搜索优化
tags:
- LLM
- Operator Search
- Medical Image Segmentation
- Lightweight Inference
- Interpretability
one_liner: 提出LLM引导的经典算子搜索框架ReClassic，实现轻量可解释且性能优于深度学习的医学图像分割
practical_value: '- 可复用LLM引导规则迭代的思路：推荐系统的召回过滤、权益发放等规则策略，可由LLM基于bad case自动定位问题、迭代规则公式，再通过数值优化拟合系数，大幅降低人工规则维护成本

  - 冷启场景可借鉴复杂度正则的规则选择策略：新类目推荐、小流量实验等小样本场景下，可基于该思路得到性能优于黑盒DNN的轻量可解释规则，推理无需调用LLM或DNN，延迟极低

  - 可解释性要求高的业务场景（如广告审核、推荐理由生成）可参考该框架逻辑，用LLM挖掘可解释的符号化规则，兼顾业务性能与决策可追溯性'
score: 4
source: huggingface-daily
depth: abstract
---

### 动机
深度学习主导医学图像分割十余年，分割知识隐式存储在百万级参数中，决策难以追溯与修正；经典算子知识显式可解释，但需人工设计，探索效率极低，长期被弃用。
### 方法关键点
将分割任务建模为经典算子的算法搜索问题，每个算法包含证据提取、区域生成、边界调整三个阶段；设计LLM引导的迭代优化流程，自动定位三阶段失败点，引导LLM修订算子与公式，系数由数值优化拟合；引入复杂度正则选择目标，平衡精度与算子复杂度，剔除精度收益低于复杂度增量的公式项，推理阶段无需调用LLM或DNN。
### 关键结果
在超声、显微、腹腔镜三类图像数据集上，Dice指标持平或优于7种深度网络，单CPU线程单图推理仅15-32ms；仅用1-5张标注图像时，在所有数据集上Dice均超过7种对比网络，平均精度为所有方法最高。

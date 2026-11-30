---
title: 'Bathys: Advancing Deep Search Agents'
title_zh: Bathys：高性能深度搜索Agent全栈训练框架
authors:
- Zixuan Chen
- Shengyou Yuan
- Nang Yuan
- Ming Ma
- Zelin Xiao
- Lin Zhou
- Siyuan Luo
- Jiaqi Su
- Chengrui Wu
- Tiankuo Yao
affiliations:
- The University of Hong Kong
- Shanghai Jiao Tong University
- Harbin Institute of Technology
- Peking University
- SenseTime Research
arxiv_id: '2611.32660'
url: https://arxiv.org/abs/2611.32660
pdf_url: https://arxiv.org/pdf/2611.32660
published: '2026-11-23'
collected: '2026-11-30'
category: Agent
direction: Agent 深度搜索能力优化
tags:
- DeepSearchAgent
- KTO
- CM-GSPO
- ToolUse
- LongContext
- RL
one_liner: 提出可验证数据+SFT/KTO/CM-GSPO全栈训练方案，开源9B/27B深度搜索Agent
practical_value: '- 训练多轮工具调用类Agent时，可复用SFT→KTO→CM-GSPO三阶训练范式，优先选择KTO而非DPO做偏好优化，同场景下KTO的性能增益更稳定

  - 长上下文Agent训练可借鉴CM-GSPO的子轨迹优势重加权方案，解决上下文压缩后策略更新的权重偏差问题

  - 构建多跳搜索类训练数据时，可复用「多约束唯一答案+证据链留存+双Agent校验」流水线，避免训练数据存在歧义或可直接回答的捷径

  - 搜索Agent推理阶段加入自校验+条件重试策略，可在不显著增加成本的前提下提升最终回答准确率'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有深度搜索Agent训练存在数据歧义多、长上下文工具调用不稳定、上下文压缩后策略优化偏差大的痛点，小参数量模型性能远落后于大模型，缺乏兼顾可验证性与性能的全栈训练方案。

### 方法关键点
- 数据层：可验证多跳问题合成流水线，反向构造3~4条多跳约束，确保任意2条约束的答案交集≥2、全约束交集唯一，经模糊化+双Agent校验后留存，每条数据附带完整证据链
- 训练层：三阶训练范式：128K上下文SFT打牢工具调用、查询改写基础；KTO基于二进制轨迹反馈优化证据落地的答案选择，效果优于同数据源的DPO；CM-GSPO实现上下文压缩下的在线RL，通过子轨迹优势重加权修正分段损失的权重偏差
- 推理层：新增轨迹自校验+条件重试机制，仅校验不通过时重试，平衡准确率与调用成本

### 关键结果
在BrowseComp、BrowseComp-ZH、Xbench、Seal-0四个基准测试上：
- Bathys 9B准确率分别达66.51%、67.82%、59.00%、61.26%，较Qwen3.5-9B基准最高提升48.18pct，为同量级开源模型最优
- Bathys 27B准确率分别达80.49%、78.20%、75.00%、65.77%，较Qwen3.6-27B基准最高提升28.52pct，性能接近千亿级闭源模型

> 最值得记住：深度搜索性能不依赖单纯堆参数，可验证数据构造、证据敏感偏好优化、上下文感知在线学习三者的协同增益远大于模型规模提升

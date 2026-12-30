---
title: Does Looping Really Reduce Chain-of-Thought Length in Reasoning LLMs?
title_zh: 循环Transformer的参数复用是否真能缩短大模型思维链长度？
authors:
- Xiaoyang Chen
- Zefeng He
- Xinyu Zhang
- Yunkai Chai
- Dehong Zheng
- Jingyi Yang
- Tong Zhu
- Yafu Li
- Yun Luo
- Yu Cheng
affiliations:
- 中国科学技术大学
- 上海人工智能实验室
- 上海交通大学
- 复旦大学
- 南洋理工大学
arxiv_id: '2612.45939'
url: https://arxiv.org/abs/2612.45939
pdf_url: https://arxiv.org/pdf/2612.45939
published: '2026-12-29'
collected: '2026-12-30'
category: LLM
direction: 大语言模型推理 · 循环Transformer优化
tags:
- Looped-Transformer
- Chain-of-Thought
- Parameter-Reuse
- Compute-Scaling
- Reasoning-LLM
one_liner: 通过受控对比实验证实循环LLM的精度提升与CoT缩短源于计算缩放而非参数复用
practical_value: '- 显存受限场景下做推理类Agent（如电商智能导购、客诉工单处理、商品属性推理）可选择循环Transformer架构，仅增加<0.5%参数就能提升有效计算深度，同时获得精度提升、输出长度缩短的收益，降低推理时延

  - 显存充足的离线复杂推理场景（如大促选品策略推导、用户行为链路分析），相同计算量下优先选择权重不绑定的深度扩展方案，可比参数复用的循环架构提升1.91%~7.19%的推理精度，输出长度更短

  - 优化推理类LLM时优先解决高错误率高频Query：CoT缩短的核心来源是长错误推理被纠正为短正确推理，该优化方向可同时提升精度、降低推理时延，性价比最高'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
近期GLM-5.4等循环Transformer模型被观测到推理精度更高、CoT输出更短，行业普遍将收益归因于参数复用的特性，但过往实验未隔离参数复用与计算量缩放的混淆变量，无法确认真实收益来源，澄清该问题对推理LLM的工程选型有重要指导价值。

### 方法关键点
- 两类受控实验设计：① 将预训练循环模型的共享层展开为权重独立的层，严格控制FLOPs完全一致；② 对普通非循环backbone分别改造为参数复用的循环版、权重独立的深度扩展版，所有变体初始权重、训练数据、超参数完全一致
- 多维度评估：同时覆盖推理精度、整体CoT长度、相同正确样本下的CoT长度，拆解长度缩短的来源构成

### 关键实验结果
在6个开源基座（Qwen3、Qwen3.5、Ouro、Inkling等）上用长CoT数学SFT数据集训练，在6个推理基准上测试：
- 相同FLOPs下，权重不绑定模型在7组对比中全部优于参数复用的循环模型，精度提升1.91%~7.19%，整体CoT长度缩短36~1005token
- 计算缩放带来的CoT缩短中，61.8%~91.9%来自错误推理被纠正为正确推理，仅7.7%~21.1%来自相同正确样本的推理压缩

### 核心结论
循环Transformer的核心价值是用参数复用换显存空间，从而在显存约束下提升有效计算深度，其精度与CoT收益均来自计算缩放而非参数复用本身

---
title: 'Democratizing AI Safety Training: A Framework for Federated Inference Guardrail
  Deployed on Language Models'
title_zh: 面向大语言模型的联邦推理安全护栏训练框架
authors:
- Akshit Srivastava
- Pin-Yu Chen
affiliations:
- Independent Researcher
- IBM Research
arxiv_id: '2612.47121'
url: https://arxiv.org/abs/2612.47121
pdf_url: https://arxiv.org/pdf/2612.47121
published: '2026-12-29'
collected: '2026-12-30'
category: LLM
direction: LLM安全 · 联邦推理护栏
tags:
- LLM Safety
- Federated Learning
- Guardrail
- Differential Privacy
- Inference Optimization
one_liner: 单轮聚合本地LLM激活统计量构建低延迟高隐私安全护栏，性能追平中心化方案
practical_value: '- 多Agent/分布式LLM部署场景（如跨店铺导购Agent集群），可复用单轮聚合本地激活统计量的思路，在不泄露用户Query/对话数据的前提下联合训练异常检测、内容安全分类器，规避跨机构数据共享风险

  - 边缘端/低算力部署的LLM服务（如端侧个性化推荐Agent），可复用基于LLM内部激活的轻量线性分类器做安全校验，相比独立部署Llama Guard等专用护栏模型节省2.5GB+显存，延迟降低40倍以上

  - 涉及用户隐私的联合建模场景，可参考在聚合统计量上加噪声实现差分隐私的方案，仅单轮通信就能达到接近DP-SGD迭代上千轮的效果，大幅降低跨节点通信开销'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
分布式LLM部署场景（如多机构Agent集群、边缘端LLM服务）下，安全护栏训练面临两个核心痛点：一是各节点的标注数据包含用户敏感信息，无法集中 pooling 训练；二是Llama Guard等专用护栏模型体积大，无法在低算力设备上与业务LLM并行部署；传统联邦学习方案需要多轮迭代通信，节点加入退出成本高。

### 方法关键点
- 每个本地LLM部署节点利用vLLM-Hook在推理时采集输入prompt对应指定层的激活值，仅上传本地正负样本的计数、激活值求和、二阶矩三类统计量，原始prompt和单样本激活值完全留存在本地
- 服务端聚合所有节点的统计量，通过LDA线性判别分析闭求解得到全局线性护栏权重，仅单轮通信即可完成训练，节点加入/退出仅需加减对应统计量重计算权重，无额外开销
- 可选择在聚合统计量上加高斯噪声实现差分隐私，无需迭代训练，兼容安全聚合机制

### 关键结果
在ToxicChat（毒性检测）、Nemotron-PII（隐私信息检测）、多语言安全三个任务上，跨Qwen 2 1.5B、Granite 3.1 2B两个模型族测试：
1. 性能追平中心化训练的激活探针，AUPRC最高仅差0.001，比单个节点单独训练的护栏最高提升2.6倍
2. 相比Llama Guard 3、Granite Guardian等专用护栏模型，AUPRC平均高0.15以上，额外显存占用从2.5GB+降至6KB，单prompt延迟降低40倍以上
3. 加差分隐私噪声的版本仅单轮通信，在ε=0.5强隐私约束下AUPRC仅比DP-SGD迭代1200轮低0.015

### 核心结论
LLM内部激活包含足够的语义信息，仅聚合跨节点的激活统计量就能构建接近中心化精度的轻量安全护栏，同时兼顾隐私、性能和部署成本。

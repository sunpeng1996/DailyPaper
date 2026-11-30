---
title: 'Ternix: Learning and Deploying Ternary Language Models with Shared Scaling'
title_zh: Ternix：支持共享缩放的三值大语言模型训练与部署方案
authors:
- Guoxiang Xu
- Guozhen Ji
- Qi Sun
- Cheng Zhuo
affiliations:
- ChipFlux
- Zhejiang University
arxiv_id: '2611.36480'
url: https://arxiv.org/abs/2611.36480
pdf_url: https://arxiv.org/pdf/2611.36480
published: '2026-11-25'
collected: '2026-11-30'
category: LLM
direction: 三值大模型 · CPU端侧部署优化
tags:
- Ternary-LLM
- Knowledge-Distillation
- CPU-Inference
- Edge-Deployment
- Model-Quantization
one_liner: 提出带共享缩放的三值9B LLM及CPU部署优化，效果达原BF16模型76.9%，推理速度超同档Q4量化模型
practical_value: '- 端侧Agent/生成式推荐团队可直接复用Ternix的三值量化+共享缩放方案，将中等规模LLM部署到无GPU的消费级CPU设备上，避免用户数据上传云端的隐私风险，适配本地个性化导购、端侧搜索query改写等场景

  - 低比特LLM蒸馏trick可迁移：在线蒸馏时同步学习三值连接、组缩放和共享源缩放参数，相比仅用三值连接降低4.8% KL散度，平均提升1.34pp任务准确率，适配垂直领域小模型蒸馏的效果与体积平衡需求

  - CPU端LLM推理工程方案可复用：3个三值权重组装为5bit编码+SIMD查表计算+依赖感知调度的组合，在Intel Ultra5笔记本上解码速度达32.19
  token/s，比同参数量Q4量化模型快230%，适配端侧推荐文案生成等低延迟场景'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
端侧运行LLM的需求持续增长，无专用GPU的CPU是最普遍的硬件载体，现有三值LLM要么因丢弃权值幅度信息效果衰减严重，要么额外引入的缩放因子增大存储和计算开销，CPU推理效率不足也限制了端侧部署落地，亟需兼顾模型效果、存储体积和CPU推理速度的方案。

### 方法关键点
- 模型结构：基于Qwen3.5-9B架构，所有427个文本张量全部采用三值连接，引入跨输出行共享的源缩放+组缩放机制，仅增加极少量参数提升三值权值表达能力
- 训练策略：采用在线蒸馏，以BF16精度的Qwen3.5-9B为教师，同步优化三值连接、组缩放和源缩放参数，损失为全词表KL散度
- 部署优化：将3个三值权重重编码为5bit，平均每个权重仅占1.67bit，适配x86 AVX2和ARM NEON指令集，采用查表计算替代逐元素乘加，结合依赖感知并行调度优化prefill和decode阶段的CPU资源利用率

### 关键实验
在GSM8K、HellaSwag、MMLU系列、代码数据集等7个基准上评测，对比MiniCPM5-2B Q4、Llama3.2-3B Q4等同体积模型，Ternix-9B平均得分50.16%，达到BF16教师模型效果的76.9%，权重文件仅2.53GB；在9款x86和ARM CPU上测试，Apple M6解码速度51.85 token/s，Intel Core Ultra 5笔记本解码速度32.19 token/s，比Q4量化的Qwen3.5-9B快230%。

### 核心结论
三值LLM通过共享缩放+软硬件协同优化，可以在消费级CPU上实现接近中等规模BF16模型的效果，是端侧Agent与生成式推荐场景的高性价比落地方向

---
title: 'LEND: Ultra-Long-Context Speculative Decoding Needs Only One Reader'
title_zh: LEND：仅需一组目标模型注意力头的超长上下文投机解码框架
authors:
- Xiaolin Lin
- Jingcun Wang
- Kai-Chiang Wu
- Bing Li
- Grace Li Zhang
affiliations:
- TU Darmstadt
- NYCU
- TU Ilmenau
arxiv_id: '2612.45079'
url: https://arxiv.org/abs/2612.45079
pdf_url: https://arxiv.org/pdf/2612.45079
published: '2026-12-28'
collected: '2026-12-29'
category: LLM
direction: LLM推理优化 · 投机解码
tags:
- Speculative Decoding
- Long Context
- KV Cache
- Inference Acceleration
- LLM
one_liner: 复用目标模型单组注意力头为阅读器，4K训练的投机解码drafter支持1M输入，解码速度提升3倍以上
practical_value: '- 长上下文电商导购/客服Agent、用户全生命周期行为分析场景可直接复用LEND框架，4K训练的drafter即可支持1M token输入，无需额外长上下文训练，大幅降低推理成本

  - 可迁移「目标模型注意力头复用」思路到LLM4Rec等轻量推理组件，无需为小模型单独训练长上下文能力，直接借用大模型的检索头降低训练成本

  - 部署侧可复用固定大小KV cache设计，drafter仅维护128 token近窗口缓存，远上下文直接读取目标模型缓存，显著降低高并发场景下的显存占用'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前投机解码方案的小型drafter在长上下文场景下接受率骤降：要么需成本极高的长上下文训练，要么drafter的KV cache随输入长度线性膨胀，而1M token级别的Agent会话、长文档推理等场景需求激增，现有方案无法兼顾精度、速度与显存成本。
### 方法关键点
- 从目标模型中筛选出一组在128K输入下注意力最集中在答案所在句的`reader`头，冻结后直接复用到所有drafter层，无需额外训练
- drafter每层仅用自身可训练注意力处理128 token固定大小的近窗口，远上下文通过冻结的`reader`头直接读取目标模型的KV cache
- 新增可训练门控控制远上下文特征的融合比例，drafter仅需4K token长度数据训练，自身KV cache固定为2.5MiB，不随输入长度增长
- 推理阶段可选择仅读取`reader`头筛选的1024个高相关位置，几乎无精度损失且远上下文读取成本固定
### 关键结果数字
基于Qwen3.5-4B的LendSpark在32K~1M token的20个长输入数据集上平均每步接受4.91个token，是基线DSpark的2.6倍，比经过长上下文训练的版本高31.6%；1M token下仍保持3.97~4.31的接受长度，SGLang中解码速度是单独目标模型的3.1~3.4倍，显存占用远低于基线。
### 核心结论
长上下文场景下轻量化子模块无需单独训练长上下文能力，直接复用大模型已有的检索类注意力头即可获得远超预期的效果

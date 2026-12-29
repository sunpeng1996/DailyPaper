---
title: Inheriting Generalizable Knowledge from LLMs to Diverse Vertical Tasks
title_zh: 从大语言模型向多垂直任务迁移可泛化知识的MASA框架
authors:
- Chang Liu
- Boyu Shi
- Xu Yang
- Qiufeng Wang
- Xin Geng
affiliations:
- 东南大学计算机科学与工程学院
- 教育部新一代人工智能技术交叉应用重点实验室（东南大学）
arxiv_id: '2612.42686'
url: https://arxiv.org/abs/2612.42686
pdf_url: https://arxiv.org/pdf/2612.42686
published: '2026-12-26'
collected: '2026-12-29'
category: LLM
direction: LLM 可泛化知识提取与迁移
tags:
- Knowledge Distillation
- Model Compression
- FFN
- MoE
- Parameter Initialization
- Generalization
one_liner: 提出MASA框架提取LLM FFN层可泛化知识，低成本初始化垂直领域小模型，效果优于蒸馏剪枝基线
practical_value: '- 垂直领域部署轻量LLM（如电商Query理解、客服、文案生成小模型）时，可复用双对齐策略，仅用占源模型0.17%参数量的gene矩阵提取FFN通用知识，无需全量蒸馏，大幅降低预训练成本

  - 轻量模型初始化可复用SVD自适应缩放方案，无需源模型与目标模型维度匹配，灵活适配不同规模的端侧/线上服务模型的初始化需求

  - 做MoE大模型知识蒸馏时，优先对齐跨任务高频激活的共享专家权重，配合对数域谱对齐损失，可避免大/小模型规模差过大导致的蒸馏失效，显著提升小模型泛化能力

  - 训练数据有限的垂直场景小模型时，采用MASA初始化可比随机初始化减少2~5倍预训练数据量，同时提升下游微调收敛速度'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
LLM蕴含的任务无关可泛化知识是其跨领域表现优异的核心，但现有蒸馏、剪枝方法在源模型与目标模型规模差距过大时易出现知识迁移失效、泛化能力下降的问题，尚无系统性方法提取、迁移这类可泛化知识到垂直领域小模型。
### 方法关键点
- 知识提取：针对LLM FFN层（通用知识核心载体）训练仅占源模型0.17%参数量的gene矩阵，采用输出对齐+对数域谱对齐双损失，前者保证功能一致性，后者保留与泛化强相关的权重谱结构，仅需4M~10M token即可收敛
- 知识迁移：对gene矩阵做SVD分解，基于行/列范数重要性得分自适应裁剪或填充，灵活匹配不同维度的目标轻量模型FFN层直接初始化
- MoE源模型优先对齐跨任务高频激活的共享专家权重，最大化提取通用知识
### 关键结果
- 源模型覆盖稠密OLMo-7B、MoE OLMoE-7B、DeepSeekMoE-16B三类架构，目标小模型规模267M~877M，在语言理解、对话生成任务及法律、医疗等垂直领域数据集测试
- 对比随机初始化、知识蒸馏、EEP剪枝基线，MASA初始化模型在所有任务上均优于基线，877M模型仅需10B token预训练即可达到源7B MoE模型85%以上性能，预训练数据需求降低2~5倍，微调收敛速度显著更快
### 核心结论
LLM FFN层的权重谱结构是可泛化知识的核心载体，仅用极小参数量矩阵对齐谱分布即可实现高效知识迁移，大幅降低垂直领域小模型训练成本

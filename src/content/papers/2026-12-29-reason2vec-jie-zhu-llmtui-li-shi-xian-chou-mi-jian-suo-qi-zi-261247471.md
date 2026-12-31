---
title: 'Reason2Vec: Dense Retrievers Can Teach Themselves with LLM Reasoning'
title_zh: Reason2Vec：借助LLM推理实现稠密检索器自训练
authors:
- Abdelrahman Abdallah
- Mohammed Ali
- Amit Agarwal
- Hitesh Laxmichand Patel
- Muhammad Abdul-Mageed
- Adam Jatowt
affiliations:
- University of Innsbruck
- Oracle AI
- University of British Columbia
arxiv_id: '2612.47471'
url: https://arxiv.org/abs/2612.47471
pdf_url: https://arxiv.org/pdf/2612.47471
published: '2026-12-29'
collected: '2026-12-31'
category: RAG
direction: RAG检索优化 · 特权信息自蒸馏
tags:
- Dense Retrieval
- Knowledge Distillation
- Privileged Information
- LLM Reasoning
- Self-Training
one_liner: 利用训练阶段LLM推理文本做特权信息自蒸馏，测试无需LLM调用即可提升推理密集型检索效果
practical_value: '- 电商搜索场景可将LLM生成的用户query隐含需求拆解、推理路径作为特权信息，蒸馏到召回/粗排模型，测试时无需额外LLM调用即可提升复杂query的召回准确率，大幅降低推理成本

  - 自蒸馏的Teacher侧采用逐token late interaction匹配推理文本与文档，比普通单向量蒸馏效果提升更显著，可直接迁移到现有检索模型的训练流程中

  - 针对训练集中的弱标注正例做分级采样，降低低相关性正例的采样权重，可稳定提升模型泛化性，适合电商/推荐场景下大量弱监督训练数据的优化

  - 做Agent搜索工具时，可基于Reason2Vec训练的检索器为底座，再融合Agent生成的多轮搜索query的排序结果，进一步提升复杂任务的检索效果'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
推理密集型检索场景（如复杂问题搜索、深度研究查询）中，query与相关文档的词汇重合度极低，现有SOTA方案需测试时每query调用LLM生成推理文本或部署Agent搜索，推理成本高、latency大，无法大规模落地。亟需让检索器在训练阶段就内化推理能力，测试时仅用原始query即可完成高精度检索。
### 方法关键点
- 基于特权信息学习框架，仅在训练阶段引入LLM为每个query生成的推理文本作为额外监督信号，无需测试时新增任何输入或开销
- 自蒸馏架构共享同一编码器：Teacher侧对推理文本做逐token late interaction计算与候选文档的匹配得分，Student侧用原始query的单向量计算匹配得分，通过KL散度对齐两者的排序分布
- 叠加分级正例采样、8B大模型蒸馏两个辅助训练信号，进一步提升4B小模型的泛化性
### 关键结果
- 在BRIGHT基准上nDCG@10达44.5，比最优的无测试时LLM调用的检索器高6.2个点，性能追平测试时调用GPT-4生成推理文本的基线
- 在TEMPO、BRIGHT-Pro两个跨域推理检索基准上均取得SOTA
- 作为Agent的搜索工具，相同开源LLM下比NVIDIA的Agent检索Pipeline高5.0个nDCG@10点
### 核心结论
把推理成本前置到训练阶段，通过特权信息自蒸馏将复杂推理能力注入轻量化检索模型，是兼顾检索效果和落地成本的可行路径。

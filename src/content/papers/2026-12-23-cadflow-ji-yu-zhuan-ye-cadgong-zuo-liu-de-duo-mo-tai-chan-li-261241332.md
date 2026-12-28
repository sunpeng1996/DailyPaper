---
title: 'CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional
  CAD Workflows'
title_zh: CADFlow：基于专业CAD工作流的多模态Agent生产力任务评估
authors:
- Yuchi Wang
- Xinyu Fang
- Rongyao Fang
- Tiancheng Gu
- Weihao Yu
- Xilin Wei
- Yizhou Wang
- Dayiheng Liu
- Hongsheng Li
- Shuai Bai
affiliations:
- MMLab, CUHK
- Alibaba Token Foundry
- Zhejiang University
- University of Sydney
- Fudan University
arxiv_id: '2612.41332'
url: https://arxiv.org/abs/2612.41332
pdf_url: https://arxiv.org/pdf/2612.41332
published: '2026-12-23'
collected: '2026-12-28'
category: Eval
direction: 多模态Agent专业任务评测基准
tags:
- Multimodal Agent
- Benchmark
- Long-horizon Reasoning
- Tool Use
- Evaluation
one_liner: 构建覆盖5大领域的130项专业CAD工作流基准，评测多模态Agent专业任务能力
practical_value: '- 长链路复杂业务任务评测可复用「规则化程序校验+独立Judge Agent打分」的组合方案，兼顾客观性和开放任务适配性，适合电商Agent售前/售后全链路、家装设计Agent的效果评估

  - 多模态Agent在跨模态长流程任务中的短板（流程连贯性差、专业约束满足度低）可作为业务Agent优化的核心靶标，尤其适用于3D商品定制、工业设计相关的垂类Agent迭代

  - 生产力场景Agent性能与token消耗的帕累托优化思路可复用在业务Agent成本控制中，在推理效果和算力成本之间找到最优平衡点'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
多模态大模型作为Agent落地专业生产力场景的需求增长，现有CAD领域评测多聚焦单步简单操作，缺乏完整专业工作流的可靠评测体系，无法验证模型完成长链路复杂专业任务的真实能力。

### 方法关键点
1. 发布CADFlow基准，包含130个覆盖机械设计、建筑、PCB设计等5大领域的专业CAD任务，配套工程说明、图纸、原生项目等异质输入，要求Agent在原生CAD环境完成多步协同操作输出完整设计；
2. 评测方案结合显式约束程序校验与独立Judge Agent检查，分别从功能正确性、工程质量、视觉质量三个维度量化打分。

### 关键结果
对12个前沿(M)LLM的评测显示，最强模型得分仅71.93/100，大部分模型得分低于50；当前模型可完成基础几何构造，但长流程连贯性差，难以满足专业装配、制造类约束要求。

---
title: 'Code2Pref: Visual Code as an Interface for Constructing Multimodal Preference'
title_zh: Code2Pref：以视觉代码为接口的多模态偏好构建方法
authors:
- Tianyi Xiong
- Chenxi Liu
- Chunyuan Deng
- Jinfa Huang
- Kaiyu Zhang
- Xiaofang Wang
- Ramani Duraiswami
- Xiaoyu Sun
- Shuyan Dong
affiliations:
- Meta Superintelligence Labs
- University of Maryland, College Park
- Rice University
- University of Rochester
arxiv_id: '2612.45136'
url: https://arxiv.org/abs/2612.45136
pdf_url: https://arxiv.org/pdf/2612.45136
published: '2026-12-27'
collected: '2026-12-30'
category: Multimodal
direction: 多模态对齐 · 偏好数据自动生成
tags:
- Reward Model
- Multimodal Preference
- SVG
- Text-to-Image
- LLM Alignment
one_liner: 用可渲染SVG视觉代码生成可控多模态偏好对，提升视觉生成奖励模型与文生图效果
practical_value: '- 电商商品图生成场景可复用可控偏好对生成逻辑，通过SVG编辑生成符合平台规范的正负样本对，低成本优化文生图奖励模型，替代高成本人工偏好标注

  - 多模态商品推荐场景可借鉴代码级约束校验思路，将商品属性（颜色、尺寸、款式等）映射为可执行约束，自动筛选符合用户偏好的候选item，降低bad case率

  - 多模态Agent的视觉内容生成模块可复用代码+视觉双重校验流程，先校验代码层属性符合度再校验视觉效果，提升生成内容的用户意图匹配率'
score: 7
source: huggingface-daily
depth: abstract
---

### 动机
奖励模型是视觉生成模型评估与对齐的核心组件，其性能高度依赖训练用偏好数据。现有方案存在三大痛点：人工偏好数据采集成本高、对特定错误模式监督不足；基于自然语言生成负样本的方法无法直接在视觉空间校验，可靠性差。
### 方法关键点
以可直接渲染为图像、支持视觉属性编辑的SVG程序为接口，从prompt中提取可执行约束；通过程序可控编辑或约束排序生成偏好对，再经代码+视觉双重校验筛除低质样本；训练时额外引入代码层差异监督奖励模型的推理过程。
### 关键结果数字
1. 作为评估器，在5个偏好基准上提升2个VLM backbone的整体准确率，优于基于人工偏好训练的同类模型，效果匹配或超过SOTA开源生成式奖励模型；
2. 作为RL奖励信号，可持续提升扩散模型的文生图效果。

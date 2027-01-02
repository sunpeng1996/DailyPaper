---
title: 'ReconViaGen-Agent: Enhancing Open-Weight VLMs for Editable Scene Reconstruction'
title_zh: ReconViaGen-Agent：增强开源VLM的可编辑场景重建能力
authors:
- Yingbo Xiao
- Zhenyu Li
- Bin Hu
- Liujia Ma
- Zhengwentai Sun
- Mutian Xu
- Yuantao Chen
- Jiahao Chang
- Xiaoguang Han
affiliations:
- GenuX
- The Chinese University of Hong Kong, Shenzhen
- Tsinghua University
arxiv_id: '2612.48539'
url: https://arxiv.org/abs/2612.48539
pdf_url: https://arxiv.org/pdf/2612.48539
published: '2026-12-29'
collected: '2027-01-02'
category: Agent
direction: Agent框架 · 开源VLM场景重建能力增强
tags:
- Agent
- VLM
- 3D Reconstruction
- Scene Understanding
- Multimodal
- Modular Design
one_liner: 提出无需微调开源VLM权重即可提升其可编辑场景重建精度的Agent框架
practical_value: '- 大模型能力补全思路：对LLM/VLM不擅长的细分垂直任务（如电商商品3D建模、场景渲染），可外接专用小模型处理，无需修改大模型权重，大幅降低落地成本

  - 模块化Agent分工：复杂生成任务（如电商3D虚拟店铺搭建、AR展示场景生成）可拆分给专用模型+通用大模型协同，专用模型处理高精度几何/属性计算，大模型处理结构、逻辑、文案类任务，提升整体效率与精度

  - 反馈闭环优化：生成流程中加入逐模块误差反馈迭代（如商品展示场景的尺寸/位置误差自动修正），可在不增加训练成本的前提下显著提升输出质量'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
开源VLM在可编辑场景重建任务上几何精度远低于闭源模型，从零编码所有物体效率极低，刚性自由物体难以用代码精确表达，需多次迭代修正才能逼近真实效果。
### 方法关键点
1. 提出ReconViaGen-Agent模块化框架，无需调整VLM权重，任务分层：专用3D模型生成刚性物体网格与位姿，VLM专注场景结构、活动部件、材质、光照编码
2. 构建ReconSceneNet数据集，覆盖1000+室内场景、61062个物体实例的RGB-D观测与标注，用于微调3D模型ReconViaGen-Occ的位姿分支
3. 新增几何对齐步骤优化物体位姿，编码Agent基于逐物体误差反馈完成剩余场景的构建与迭代
### 关键结果
在ScanNet++数据集上，DeepSeek-V4.1-Flash的PSNR提升1.1dB、D@5cm提升12.4%；Mistral 5 Flash的PSNR提升3.06dB、D@5cm提升21.5%，效果显著优于原生VLM。

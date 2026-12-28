---
title: One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction
title_zh: 统一流式空间推理与3D重建的原生多模态大模型Uspace
authors:
- Yiran Guan
- Cheng Wang
- Yuhan Liu
- Pei Fu
- Zhenbo Luo
- Jian Luan
- Dingkang Liang
- Xiang Bai
affiliations:
- Huazhong University of Science and Technology
- SeerRay-Lab, Xiaomi
arxiv_id: '2612.41456'
url: https://arxiv.org/abs/2612.41456
pdf_url: https://arxiv.org/pdf/2612.41456
published: '2026-12-24'
collected: '2026-12-28'
category: Multimodal
direction: 多模态大模型 · 空间推理与3D重建
tags:
- MLLM
- Spatial Reasoning
- 3D Reconstruction
- Streaming Perception
- Vision Encoder
one_liner: 提出原生MLLM Uspace，无需外部3D模块即可同时实现流式3D重建与空间推理
practical_value: '- 多模态任务统一架构可借鉴：将下游任务头直接接在LLM隐层输出，无需外挂独立模块，降低端到端推理链路复杂度，适合AR/VR电商导购的空间理解场景

  - StreamLink时序建模思路可复用：在视觉编码器侧提前做跨帧时序关联，提升流式视频输入的特征一致性，可用于短视频流内容理解、直播场景的实时商品空间定位

  - 多任务联合训练经验：几何标注监督能反向提升空间推理精度，可用于需空间感知的多模态推荐任务的训练数据构造，比如AR试穿效果评估'
score: 6
source: arxiv-cs.CV
depth: abstract
---

### 动机
现有3D重建模型仅能输出几何信息不支持推理，MLLM要么无法输出完整几何参数，要么依赖外挂独立3D模块，无法在单流式链路中同时完成空间推理与3D重建。

### 方法关键点
1. 原生MLLM Uspace单因果前向传播即可从LLM隐层直接解码每帧深度、相机位姿，同时基于同一隐层特征响应空间问答、判断回复时机，无需外部3D模块；
2. StreamLink模块在视觉编码器侧新增早期时序建模，输入LLM前将当前帧与历史帧特征关联，解决标准ViT独立处理帧导致的跨帧对应关系缺失问题；
3. 基于几何指令与空间指令混合数据集训练，几何监督可反向提升空间推理效果。

### 关键结果数字
Uspace-4B在Co3Dv2位姿任务上持平流式重建模型CUT3R，KITTI视频深度任务超越后者；VSI-Bench得分74.2为对比空间MLLM中最优，Stream3D-Bench回答时机准确率96.1%，单GPU单帧处理耗时约33ms。

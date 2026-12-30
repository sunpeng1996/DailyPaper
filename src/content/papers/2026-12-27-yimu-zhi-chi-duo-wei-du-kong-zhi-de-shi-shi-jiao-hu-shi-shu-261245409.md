---
title: 'YiMu: Direct Your Avatar in Real Time with Versatile Control'
title_zh: YiMu：支持多维度控制的实时交互式数字人生成模型
authors:
- Yanghao Wang
- Hongrui Wang
- Dong Liang
- Yiling Kuang
- Bowen Dong
- Rongjin Guo
- Leung Ka Chun
- Yunqiao Yang
- Jiale Yuan
- Huankang Guan
affiliations:
- Huawei Research
- HKUST
- CUHK
- CityUHK
arxiv_id: '2612.45409'
url: https://arxiv.org/abs/2612.45409
pdf_url: https://arxiv.org/pdf/2612.45409
published: '2026-12-27'
collected: '2026-12-30'
category: Multimodal
direction: 多模态生成 · 实时数字人交互
tags:
- Real-time Avatar
- Causal Diffusion
- Audiovisual Generation
- Streaming Generation
- Diffusion Distillation
one_liner: 实现支持多指令控制的实时音视频同步数字人生成，首帧延迟900ms
practical_value: '- 电商直播、智能客服Agent的实时数字人场景可直接复用双阶段因果适配+PDMD长序列训练方案，解决长时生成漂移、音画不同步问题

  - 流式生成类业务（如实时文案生成、数字人交互）可借鉴滑动上下文窗口+全局共享参考条件的设计，解决跨chunk输出一致性差、停顿突兀问题

  - 大模型生成服务的低延迟优化可复用滑动KV cache、FP8+FlashAttention-3并行计算方案，有效降低首帧延迟与吞吐成本'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有交互式数字人生成方案难以同时兼顾实时流式输出、音视频同步、多维度控制（动作/音色/场景编辑）与长序列一致性，训练-推理分布漂移问题导致长时生成易出现身份崩坏、指令跟随差等缺陷，无法满足电商直播、智能客服、虚拟主播等落地场景的高要求。
### 方法关键点
- 双阶段因果适配：先基于通用视频数据将双向MiniMax-H3 backbone适配为因果自回归结构，再用时间对齐标注的数字人音视频数据微调，支持参考图像、音色参考、文本指令多模态输入
- 流式语音优化：采用滑动文本窗口（历史分句+当前目标+前瞻分句）实现跨chunk自然韵律，全局共享音色参考latent保证长时音色统一
- 少步生成+长序列校准：通过因果ODE蒸馏实现4步少步采样，再用PDMD（投影分布匹配蒸馏）基于长rollout训练，缩小训练-推理分布差，降低误差累积
- 推理优化：滑动KV cache复用上下文，采用FP8、FlashAttention-3、8路序列并行优化降低计算延迟
### 关键实验
在50个时长1分钟的多场景测试集上对比OmniForcing、Duo v1、MiniMax-H3等6个SOTA方案，指令跟随得分78.98（超MiniMax-H3 2.42分），音画同步偏移仅14ms，Lipsync置信度4.99，768p 24fps输出首帧延迟（TTFT）仅900ms，80%+用户偏好高于同类主流方案。
### 核心洞察
对于需要长时流式交互的生成系统，仅做蒸馏提速远远不够，必须针对自生成历史的分布漂移做专门校准，才能兼顾低延迟与生成一致性

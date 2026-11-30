---
title: 'GUI-JEV: Grounded Action Selection for Fast GUI Automation'
title_zh: GUI-JEV：面向低延迟GUI自动化的落地式动作选择框架
authors:
- Shuai Dong
- Ziyue Wang
- Ji Zhao
- Yongfu Zhu
- Wenzheng Chang
- Caoyuan Ma
- Haiyuan Wan
- Taiqiang Wu
- Xuehui Wang
- Kanghui Tian
affiliations:
- Fudan University
- JD.com
- Peking University
- Tsinghua University
- Stanford University
arxiv_id: '2611.35786'
url: https://arxiv.org/abs/2611.35786
pdf_url: https://arxiv.org/pdf/2611.35786
published: '2026-11-25'
collected: '2026-11-30'
category: Agent
direction: GUI Agent · 低延迟结构化动作预测
tags:
- GUI-Agent
- Structured-Prediction
- Low-Latency
- Visual-Grounding
- Action-Selection
one_liner: 基于结构化预测的低延迟GUI Agent，单通推理即可输出精准坐标与多步动作序列
practical_value: '- 电商导购Agent、后台运营自动化Agent可复用该单通结构化预测架构，将动作选择与文本生成分离，无需生成大段推理链，交互延迟可降低数倍

  - 视觉坐标预测的「patch粗选+8×8子格细调」方法，可直接迁移到推荐系统商品热区点击预测、直播场景商品定位任务，提升小目标定位精度

  - 回放验证的数据飞轮方案适合构建运营自动化、电商客服Agent训练集，通过真实环境重放保证轨迹可复现，大幅降低标注噪声'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有GUI Agent依赖显式推理链生成，每步交互解码延迟高，且传统基于DOM索引的动作选择无法适配无结构化元数据的桌面/电商页面场景，急需低延迟、纯视觉的GUI动作预测方案。

### 方法关键点
- 架构：采用Qwen3.5-35B-A3B多模态骨干，单通前向即可输出最多4步有序动作块；共享视觉指针先选截图patch，再通过8×8子格偏移精修坐标，专用头预测动作类型与有限参数
- 训练：三阶段curriculum，先训视觉定位、再训通用GUI交互、最后用无键入场景数据适配
- 数据：搭建回放验证飞轮，采集的轨迹需在全新桌面环境精确重放成功才进入训练集，消除标注噪声
- 基准：开源OSWorld-JEV基准，覆盖129个无键入任务，含电商购物、文件管理等6大类

### 关键实验
在ScreenSpot-v2/Pro上得分97.72/79.95，超Qwen3.8-Max 4.95/6.52个点；OSWorld-JEV上得分48.84，每步延迟仅1.65s，比Qwen-CUA高5.44个点，速度快4.3×；电商购物类任务准确率达77.78%，超2.4T参数的Qwen3.8-Max。

> 最值得记住的一句话：把GUI控制从「先推理再输出动作」的生成范式改成结构化预测范式，是实现低延迟Agent交互的核心路径。

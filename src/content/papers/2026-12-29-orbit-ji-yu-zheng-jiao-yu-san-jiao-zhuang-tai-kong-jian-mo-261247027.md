---
title: 'Orbit: State Tracking with Orthogonal and Triangular State-Space Models'
title_zh: Orbit：基于正交与三角状态空间模型的状态追踪方法
authors:
- Dennis Rochau
affiliations:
- Technische Universität Berlin
arxiv_id: '2612.47027'
url: https://arxiv.org/abs/2612.47027
pdf_url: https://arxiv.org/pdf/2612.47027
published: '2026-12-29'
collected: '2026-12-30'
category: LLM
direction: 线性循环SSM · 状态追踪能力优化
tags:
- SSM
- State Tracking
- Mamba
- Language Model
- Orthogonal Matrix
one_liner: 提出正交/三角结构的Orbit SSM，状态追踪与语言建模效果优于Mamba-3等现有线性循环模型
practical_value: '- 长序列用户行为建模的推荐/广告场景，可替换现有Mamba结构为带MIMO lift的Orbit-O，正交块无衰减设计可降低长周期用户兴趣的遗忘率，提升召回/排序的长序列效果

  - 会话Agent、导购Agent的状态追踪模块，若需跟踪随会话长度线性增长的目标（累计消费、浏览路径长度、任务完成进度），可复用Orbit-T的双层三角耦合结构，解决单层级SSM跟踪误差随序列长度线性增长的问题

  - SSM落地推理优化时，优先选用带MIMO lift的交换块Orbit-O，无需使用非交换块即可达到最优效果，推理复杂度与Mamba-3持平，上线成本低'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有线性循环SSM（Mamba系列、DeltaNet系列）受限于对角/三角等价结构，仅能处理导出长度≤层数的可解群级状态追踪任务，对非可解群、随序列长度线性增长的目标跟踪能力不足，强制衰减机制还会导致长序列状态精度随长度指数下降，无法满足长周期状态追踪需求。

### 方法关键点
- 两种Orbit层结构：Orbit-O为单层正交旋转块堆叠，通过Cayley变换将参数映射到SO(k)正交群，无衰减时可稳定追踪增量度为0的目标；Orbit-T为双层耦合正交块，上层存储全局状态、下层存储增量方向，支持追踪增量度为1的线性增长目标。
- 理论边界证明：连续d层三角等价SSM仅能处理导出长度≤d的可解群，跟踪非可解群A5至少需要3维正交块，跟踪S5置换群至少需要5维SO(k)块；全局衰减的SSM无法稳定完成长序列状态追踪，状态区分度随长度指数下降。
- 工程兼容：支持Mamba-3的MIMO lift、门控、多头、归一化等设计，可直接替换现有SSM模块。

### 关键结果
- 合成任务：1层无衰减Orbit-O在块维度≥3时A5置换群任务准确率≥95%，块维度≥5时S5置换群任务准确率≥95%；Orbit-T在世界坐标系位置跟踪任务相对误差<0.05，Orbit-O完全失效。
- 语言模型实验：250M/500M参数规模下，带MIMO lift的Orbit-O测试损失比Mamba-3 MIMO分别低0.0071、0.0018 nat，效果优于Gated DeltaNet-2。

### 核心结论
线性SSM的状态追踪能力上限由正交块维度和三角层级数共同决定，无衰减正交块是长序列稳定状态跟踪的核心。

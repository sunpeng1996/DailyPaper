---
title: 'Peacodec: Automatic Compressor Discovery with AI'
title_zh: Peacodec：基于AI代理的自动压缩算法发现工具
authors:
- Dongyin Hu
- Mingmin Zhao
affiliations:
- University of Pennsylvania
arxiv_id: '2612.51042'
url: https://arxiv.org/abs/2612.51042
pdf_url: https://arxiv.org/pdf/2612.51042
published: '2026-12-31'
collected: '2027-01-02'
category: Agent
direction: Agent 自优化工作流 · 自动压缩算法发现
tags:
- AI Agent
- Self-Improvement
- Data Compression
- Workflow Optimization
- Codec Design
one_liner: 提出多会话递归自改进工作流，支撑AI Agent自动生成优于专家设计的领域专属压缩器
practical_value: '- MS-RSI多会话递归自改进工作流可直接复用在Agent自动调优场景，避免上下文无限膨胀，降低长流程Agent的token开销

  - 针对业务专属数据（比如用户行为序列、商品特征库）可借鉴框架自动生成定制化压缩器，大幅降低特征存储、跨节点传输成本

  - 限定时间/成本预算的Agent任务调度逻辑可复用在推荐系统特征工程、AB实验自动调优场景，控制落地成本'
score: 6
source: arxiv-cs.AI
depth: abstract
---

### 动机
大模型、多模态、传感数据规模爆发式增长，现有通用压缩算法未利用模态专属结构，存储传输开销高，专家设计领域压缩器时间、人力成本极高。

### 方法关键点
1. 开源Peacodec工具，输入目标模态样本、码率-保真度要求、时间预算，即可引导AI Agent自动生成专家级压缩器；
2. 提出Multi-Session Recursive Self-Improvement（MS-RSI）工作流，无需持续增长的输入上下文即可高效累积优化知识。

### 关键结果
覆盖9个数据集、5种码率-保真度要求、4种Agent的实验显示：单次3小时运行仅需约10美元，生成的压缩器在所有任务上均优于最优基线；传感数据NMSE降低6.5-27.9dB，科学数据码率降低13.5%-75.8%，性能超过JPEG XL、Opus等专家设计的媒体编码标准。

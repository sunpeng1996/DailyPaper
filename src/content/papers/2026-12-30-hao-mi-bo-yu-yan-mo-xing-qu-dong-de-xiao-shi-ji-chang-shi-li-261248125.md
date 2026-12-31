---
title: Harnessing mmWave Language Models to Reason over Long-Horizon Human Behavior
title_zh: 毫米波语言模型驱动的小时级长时人类行为推理框架mmHarness
authors:
- Duo Zhang
- Zhehui Yin
- Jianyu Sun
- Zheyan Li
- Xusheng Zhang
- Hongliu Yang
- Zhaoxin Chang
- Yaxiong Xie
- Haotong Qin
- Tommaso Polonelli
affiliations:
- ETH Zurich
- Peking University
- Institut Polytechnique de Paris
- University at Buffalo
- The Hong Kong Polytechnic University
arxiv_id: '2612.48125'
url: https://arxiv.org/abs/2612.48125
pdf_url: https://arxiv.org/pdf/2612.48125
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: Agent 毫米波传感 长时行为推理
tags:
- LLM Agent
- mmWave Sensing
- Policy Distillation
- Tool Use
- On-device Deployment
one_liner: 提出mmHarness框架，支持小参数LLM Agent本地部署，实现毫米波雷达的小时级人类行为推理
practical_value: '- 小参数Agent能力优化可直接复用：用大模型蒸馏工具调用决策策略，配合分层记忆+专用计算工具，可解决电商用户长周期行为推理中小模型长上下文处理差、计数统计不准的问题，大幅降低推理成本

  - 分层记忆架构可迁移到推荐系统：底层存原始行为、中层融合结构化状态、上层索引关键事件的设计，可用于用户行为序列存储与快速查询，降低长序列召回/推理的token消耗

  - 端侧隐私部署工程方案可复用：多LoRA适配器合并、prompt头缓存、4位量化等优化技巧，可直接用于端侧推荐Agent、隐私敏感的用户行为分析场景'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有毫米波语言模型仅能处理秒级传感数据，长时人类行为推理要么依赖云端大模型长上下文读取（隐私风险高、推理成本高），要么小参数模型准确率不足60%，无法满足智能家居、健康监测等场景的本地隐私部署需求。
### 方法关键点
1. 三层分层记忆：底层存储5s窗口的原始雷达点云、人体姿态、文本描述，中层生成每秒结构化状态（姿态、位置、动作），上层索引坐卧、摔倒等关键事件并标注精确时间戳
2. 4类接地工具：查找类定位时间/事件、计算类精准统计时长/动作次数、摘要类生成精简时序、重查类针对性调用毫米波模型补全细节，所有工具返回结构化结果避免LLM计算误差
3. 策略蒸馏：用云端大模型的正确工具调用轨迹蒸馏2B/4B/9B小参数LLM的决策能力，蒸馏数据适配对应尺寸毫米波模型的输出特征
4. 构建首个小时级毫米波推理基准mmHourQA，包含19名受试者的60小时数据、多类型问答标注
### 关键结果
在mmHourQA基准上，mmHarness比长上下文Prompt、RAG、通用Agent方案准确率高21~37个百分点；2B参数版本准确率达87.1%，和读取全量数据的云端大模型效果相当；端侧部署仅需3.2GB显存，单query响应3.6s，处理雷达数据速度是实时的6倍，24小时真实场景记录的状态准确率达95.4%。
> 最值得记住的结论：小参数LLM Agent解决长时序复杂推理问题的核心，是把LLM不擅长的精确计算、长时记忆移出模型本体，仅保留其规划决策能力，配合策略蒸馏即可媲美云端大模型

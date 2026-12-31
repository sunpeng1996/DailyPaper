---
title: 'SkyCUA: Towards Real-Time Computer-Use Agents'
title_zh: SkyCUA：面向实时计算机操作Agent的双速执行框架
authors:
- Yuhan Guo
- Pengfei Wang
- Qiankun Shi
- Feng Ji
- Wang Qi
- Yidong He
- Sicong Xie
- Guannan Zhang
- Xin Jin
- Wenjun Zeng
affiliations:
- Shanghai Jiao Tong University
- Alibaba Group Accio Team
- Eastern Institute of Technology, Ningbo
- Institute of Automation, Chinese Academy of Sciences
arxiv_id: '2612.48821'
url: https://arxiv.org/abs/2612.48821
pdf_url: https://arxiv.org/pdf/2612.48821
published: '2026-12-29'
collected: '2026-12-31'
category: Agent
direction: Agent 实时交互快慢双策略优化
tags:
- Computer-Use-Agent
- VLM
- Knowledge-Distillation
- LoRA
- Real-Time-Interaction
one_liner: 基于共享冻结VLM backbone的快慢双策略框架，兼顾推理准确率与实时动作响应速度
practical_value: '- 可复用快慢双策略架构：在生成式推荐、智能客服Agent等场景下，常规请求走轻量化LoRA微调的快路径，复杂请求调用全量模型慢路径，兼顾时延与效果

  - 预动作隐状态蒸馏技巧：不用显式生成推理文本，直接蒸馏教师模型推理完成后的预动作隐状态到学生模型，可大幅降低推理时延同时保留推理能力，适合搜索推荐的实时排序、query改写等低时延场景

  - 路径切换规则可迁移：基于动作预测熵、重复操作停滞检测的快慢路径路由逻辑，可直接复用在多模型混合部署的推荐系统、Agent系统中，降低不必要的大模型调用成本

  - 视觉特征缓存优化方法：针对多步交互的重复截图/用户特征，用LRU缓存视觉编码结果，可降低多轮交互Agent、会话推荐系统的重复计算开销，提升长会话响应速度'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
计算机操作Agent依赖VLM将截图映射为操作，每步点击前生成推理链的自回归解码时延极高，会导致错过动态目标、多步任务延迟；但直接关闭显式推理会让27B模型在WebArena-282的任务完成率从54.26%降至40.78%，现有方案无法同时兼顾推理效果与响应速度。

### 方法关键点
- 统一双速架构：共享冻结VLM backbone，快路径加LoRA适配器、8个可学习思考槽+动作槽，单前向传播即可预测操作类型与坐标；慢路径复用原VLM的自回归推理能力，用于复杂决策
- 预动作推理内化：将慢教师模型生成推理后、输出动作前的固定长度隐状态蒸馏到快路径的动作槽，快路径无需生成推理文本即可获得等价推理能力
- 快慢协作机制：当快路径动作预测熵过高、或重复操作无进展时，调用慢路径执行1步决策并输出短计划，后续步骤由快路径基于计划继续执行，无需持续调用慢路径

### 关键实验
在Aim Trainer实时任务上，SkyCUA-9B将单目标响应时延从原生推理的2091ms降至208.3ms；WebArena-282多步任务上，27B版本任务完成率从原生推理的54.26%提升至62.77%，单任务模型耗时从134s降至32.8s，提速4.09倍；ScaleWoB-162任务上完成率达84.57%，OSWorld-50达65.62%，在6个多步任务benchmarks上同时实现效果提升与3.93~6.74倍提速。

### 核心结论
大模型推理不一定需要显式生成推理文本，通过隐状态蒸馏可以将推理能力内化到轻量化快路径中，配合按需触发的慢路径推理，可以在几乎不损失效果的前提下大幅降低响应时延。

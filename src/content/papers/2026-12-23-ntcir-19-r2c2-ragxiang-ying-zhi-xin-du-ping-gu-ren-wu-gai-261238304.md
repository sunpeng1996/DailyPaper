---
title: 'Overview of the NTCIR-19 R2C2 (RAG Responses: Confident and Correct?) Task'
title_zh: NTCIR-19 R2C2（RAG响应置信度评估）任务概述
authors:
- Sijie Tao
- Hanpei Fang
- Atsuya Ishikawa
- Nuo Chen
- Ziliang Zhao
- Yujia Zhou
- Young-In Song
- Tetsuya Sakai
affiliations:
- National Institute of Informatics
- Waseda University
- The Hong Kong Polytechnic University
- Renmin University of China
- Tsinghua University
arxiv_id: '2612.38304'
url: https://arxiv.org/abs/2612.38304
pdf_url: https://arxiv.org/pdf/2612.38304
published: '2026-12-23'
collected: '2026-12-27'
category: Eval
direction: RAG评测 · 响应置信度校准
tags:
- RAG
- Evaluation
- Confidence Calibration
- Passage Retrieval
- Question Answering
one_liner: 发布首个聚焦RAG响应置信度的评测基准，含文档检索与带置信度问答两个子任务
practical_value: '- 搭建业务RAG系统时可复用该评测的置信度校准逻辑，同时惩罚过自信、欠自信偏差，显著提升回答可靠性与用户信任度

  - 复杂RAG链路可参考AC子任务设计，允许上层问答模块复用外部优秀检索结果，降低全链路优化的人力与算力成本

  - 做RAG效果评估时可参考双赛道拆解思路，分别对检索、问答置信度模块做独立评测，更精准定位链路瓶颈'
score: 7
source: arxiv-cs.IR
depth: abstract
---

### 动机
现有RAG效果评估多聚焦答案本身准确性，缺乏对回答置信度的系统性衡量，无法覆盖实际场景中RAG过自信（答错给高置信度误导用户）、欠自信（答对给低置信度浪费资源）两类核心问题。
### 方法关键点
推出NTCIR-19 R2C2评测任务，设置两个子任务：①PR（段落检索），②AC（带置信度问答）；评测核心是评估RAG回答的「谦逊度」，同时惩罚过自信和欠自信偏差，允许AC子任务参与者复用其他团队的PR结果降低优化成本。
### 关键结果数字
共8支来自7个国家的队伍参与评测，累计提交22份PR运行结果、25份AC运行结果，形成首个覆盖检索-全链路问答置信度的公开评测基准。

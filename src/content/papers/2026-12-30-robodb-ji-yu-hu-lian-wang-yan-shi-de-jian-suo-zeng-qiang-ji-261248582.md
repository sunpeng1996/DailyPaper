---
title: 'RoboDB: Retrieval-Augmented Robot In-Context Learning from Internet Demonstrations'
title_zh: RoboDB：基于互联网演示的检索增强机器人上下文学习框架
authors:
- Wenqi Jiang
- Qi Wen
affiliations:
- National University of Singapore
arxiv_id: '2612.48582'
url: https://arxiv.org/abs/2612.48582
pdf_url: https://arxiv.org/pdf/2612.48582
published: '2026-12-30'
collected: '2027-01-02'
category: Agent
direction: Agent 检索增强跨场景经验复用
tags:
- RAG
- In-Context Learning
- Agent
- Robotics
- Knowledge Base
one_liner: 构建涵盖11K+ Hugging Face机器人数据集的RoboDB，通过检索增强提升机器人复杂任务ICL表现
practical_value: '- 跨域检索增强思路可复用：电商Agent处理陌生品类操作时，可构建公域同类操作案例库做RAG，无需仅依赖同场景同设备的历史数据

  - 多模态检索（文本指令+场景图片）的query构建范式可迁移到电商多模态推荐/客服Agent召回模块，提升匹配准确率

  - 检索后先做经验适配性判断再落地的逻辑，可优化推荐系统冷启动时的异构数据复用策略，降低异源数据噪声影响'
score: 6
source: arxiv-cs.IR
depth: abstract
---

**动机**：前沿大模型可直接控制机器人完成简单任务，但复杂长 horizon 任务依赖同场景同机器人预采集演示做ICL，数据采集成本高、泛化性差。
**方法关键点**：提出Robot RAG范式，搭建RoboDB清洗并索引Hugging Face上11K+公开机器人数据集的任务片段；执行阶段机器人Agent（RUA）以任务指令+当前场景照片为query检索异源机器人历史演示，先筛选高价值片段，推理适配到当前场景后再输出动作。
**关键结果**：在SO-101机械臂的多项真实任务测试中，任务成功率从47%提升至67%，平均进度得分从70提升至84。

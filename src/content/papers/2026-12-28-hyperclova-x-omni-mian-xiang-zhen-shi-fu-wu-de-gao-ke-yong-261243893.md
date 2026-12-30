---
title: 'HyperCLOVA X OMNI: Orchestrating Helpful and Reliable Agents for Real-World
  Services'
title_zh: HyperCLOVA X OMNI：面向真实服务的高可用高可控多模态Agent系统
authors:
- NAVER CLOUD HyperCLOVA X Team
affiliations:
- NAVER CLOUD
arxiv_id: '2612.43893'
url: https://arxiv.org/abs/2612.43893
pdf_url: https://arxiv.org/pdf/2612.43893
published: '2026-12-28'
collected: '2026-12-30'
category: Agent
direction: 多模态Agent · 真实服务落地优化
tags:
- Multimodal Agent
- MoE
- Tool Use
- Controllable Agent
- Edge Agent
one_liner: 推出多模态MoE Agent架构，在韩语真实web任务中准确率达88.3%，单任务成本低至0.46美分
practical_value: '- 成本优化trick：视觉编码器输出跨任务步骤缓存、MoE混合精度训练（部分FFN用FP8，路由和LM头用FP32）可直接复用，降低电商导购Agent单任务调用成本

  - 可控Agent落地：在不可撤销操作（支付、锁库存）前强制Agent先陈述请求事实再执行，可显著提升电商场景操作合规性，从34.4%提升至47.2%

  - 长视频处理：长视频任务优先保障采样帧数而非单帧分辨率，相同token预算下检索效果提升3倍以上，可用于电商短视频/直播内容理解场景

  - 端云协同架构：核心调度用云端大模型，低延迟感知控制用轻量化Edge Decision模型，可落地于线下门店、无人配送等实体电商场景'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
工业级Agent落地存在三大核心障碍：一是本地化适配差，现有大模型在非英语区域的本土服务任务准确率低；二是调用成本高，单任务需多次调用模型导致商业化难度大；三是可控性不足，仅靠Prompt无法约束用户不合理请求对公共资源（如电商库存、稀缺服务名额）的消耗。

### 方法关键点
- 架构：采用高效MoE多模态架构，支持文本/图像/视频/音频输入，输出文本与工具调用；配套轻量化Edge端模型与仅输出决策的Edge Decision变体，支持端云协同调度
- 训练：分多阶段训练，最终通过多教师蒸馏融合文本、多模态、Agent专家能力，配合权重空间编辑直接修复训练遗留的两类缺陷
- 可控设计：执行操作前强制Agent先陈述请求事实，不可撤销操作（支付、锁库存）前拦截校验，支持多Worker任务拆分并行执行

### 关键结果
- 在韩国24个真实网站共692个web任务（K-OnlineWebArena）上，视觉模式任务完成率达88.3%，仅比最优商用API低3.9个百分点
- 单任务成本0.46美分，为参测6个模型中最低，仅为同准确率商用模型的1/2
- 同类开源模型中，在12个韩语基准的10个、10个工具使用基准的6个上得分最高
- 加入事实陈述环节后，Agent遵循运营商政策的比例从34.4%提升至47.2%

### 核心启示
Agent落地的核心评价维度依次是有用、可负担、可控，三者缺一不可

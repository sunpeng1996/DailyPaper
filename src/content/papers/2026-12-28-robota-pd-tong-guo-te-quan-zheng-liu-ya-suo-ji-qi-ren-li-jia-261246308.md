---
title: 'Robota-PD: Compressing Reasoning and Accelerating Training in Robot-Use Agents
  via Privileged Distillation'
title_zh: Robota-PD：通过特权蒸馏压缩机器人Agent推理、加速训练
authors:
- Peiran Wu
- Yunze Liu
- Jing Wang
- Haonan Ge
- Yuchao Gu
- Jin Cao
- Yunong Liu
- Zhuoyang Zhang
- Wenkun He
- Yecheng Wu
affiliations:
- NVIDIA
arxiv_id: '2612.46308'
url: https://arxiv.org/abs/2612.46308
pdf_url: https://arxiv.org/pdf/2612.46308
published: '2026-12-28'
collected: '2026-12-30'
category: Agent
direction: 机器人Agent · 特权蒸馏优化
tags:
- Agent
- Knowledge Distillation
- Reinforcement Learning
- VLM
- Inference Optimization
- Training Efficiency
one_liner: 基于纯RL的特权蒸馏框架，实现机器人Agent推理成本降2.5+倍、训练成本降2.7+倍
practical_value: '- 可复用纯RL特权蒸馏范式：用高推理成本/有特权信息的frozen大模型做teacher，仅通过reward/advantage引导小模型/低推理配置student优化，无监督匹配损失，避免教师能力天花板，适合优化推荐/搜索场景的小模型推理效率

  - CoT reward设计可直接迁移到生成式推荐、Agent工具调用场景：设置推理长度阈值，对短推理成功样本给bonus、长推理失败样本给penalty，保证效果不下降的前提下减少思考token，降低推理latency

  - 超参约束设计可复用：保证任务reward权重始终最高，避免模型为了压缩推理/降低成本牺牲核心效果，适合线上流量对效果有刚性要求的电商/广告场景'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
机器人Agent将VLM嵌入控制循环面临两大痛点：一是长CoT推理导致每步延迟过高，降低推理努力会引发效果暴跌；二是纯RL训练依赖稀疏二元奖励，训练成本高达上万GPU小时，且泛化到真实场景时感知精度差。现有蒸馏方法依赖离线教师样本或token级匹配，会限制学生能力上限，额外样本收集成本高。

### 方法关键点
- 双分支纯RL特权蒸馏框架：同模型族的frozen教师（持有高推理努力/模拟器真值特权）和可训练学生从相同状态出发，仅通过奖励、优势信号引导学生优化，无token匹配、无监督损失，学生可超越教师能力
- Robota-PD-Fast推理压缩：教师用xhigh推理配置，学生用low配置，新增CoT奖励（长推理惩罚+短成功推理奖励），保证任务奖励权重最高，不会为了简洁性牺牲效果
- Robota-PD-Lite训练加速：教师用模拟器真值输入，学生仅用RGB输入，新增轨迹奖励（对齐教师的物体运动轨迹，为稀疏奖励补稠密信号）、感知奖励（对齐3D感知结果），新增超越教师Boost机制，学生成功而教师全部失败时放大优势，避免教师天花板

### 关键实验
在LIBERO机器人操作基准、RoboDojo零样本迁移基准、BOP YCB-Video真实图像3D定位基准上对比PEAR基线：Robota-PD-Fast在LIBERO低推理配置下成功率从13.3%升至46.3%，思考token减少2.5倍；零样本RoboDojo成功率从17.7%升至29.3%，token减少2.7倍。Robota-PD-Lite在LIBERO三套件上仅用4k+ H100 GPU小时达到72.7%成功率，对标PEAR 13k+ GPU小时的73.6%，训练成本降低2.7+倍；真实图像3D定位误差从3.30cm降至2.85cm，下降13.6%。

**最值得记住的一句话**：特权蒸馏不需要让学生模仿教师的输出，仅通过基于结果的奖励和优势信号引导，就能在不牺牲效果、不损失通用能力的前提下同时压缩推理、降低训练成本。

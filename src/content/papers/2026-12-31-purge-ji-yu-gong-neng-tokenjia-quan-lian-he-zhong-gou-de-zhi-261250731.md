---
title: 'PURGE: Extreme MoE Pruning via Joint Reconstruction with Functional Token
  Weighting'
title_zh: PURGE：基于功能Token加权联合重构的MoE极端剪枝方法
authors:
- Ruslan Berdichevsky
- Oded Ovadia
- Elad Ben-Zaken
- Roei Zigelman
affiliations:
- DreamGroup
arxiv_id: '2612.50731'
url: https://arxiv.org/abs/2612.50731
pdf_url: https://arxiv.org/pdf/2612.50731
published: '2026-12-31'
collected: '2027-01-01'
category: Training
direction: MoE大模型压缩 · 极端专家剪枝
tags:
- MoE
- Pruning
- Model Compression
- Efficient Inference
- LLM Deployment
one_liner: 无需重训的MoE极端剪枝方法，75%剪枝下保留80%+原始任务性能
practical_value: '- 电商/推荐场景部署MoE大模型做生成式推荐、Agent推理时，可直接复用PURGE剪枝方案，75%剪枝率下保留80%+性能，大幅降低内存开销，适配小算力节点/端侧部署需求

  - 功能token加权思路可迁移到垂域MoE剪枝：电商场景可给商品推荐、下单引导类业务相关token分配更高权重，优先保留对核心转化指标有影响的专家

  - 垂域定制时可直接用领域校准数据运行PURGE，实验显示数学领域专属校准比通用校准在低专家保留率下性能高11%+，对应电商场景可用导购对话、商品咨询数据校准，进一步提升垂域任务保留率

  - 剪枝后无需重训即可上线，大幅降低模型迭代成本，适配推荐/广告场景快速迭代的需求'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前MoE大模型的部署瓶颈已从计算转向内存，现有专家剪枝方法仅支持≤50%的低剪枝率，在75%以上极端剪枝率下性能掉点严重，且未区分不同token的功能差异，推理类模型容易出现无法从推理阶段切换到答案输出的问题，亟需无需重训的高效极端剪枝方案。

### 方法关键点
- 分层优化剪枝目标：每层共享同一个专家存活掩码，保留原生路由逻辑，仅跳过剪枝专家，重归一化存活专家的门控权重，最小化剪枝前后层输出的重构误差
- 两阶段专家选择：第一阶段构造二次代理损失捕获单/双专家删除的精确交互，求解凸松弛得到初始掩码；第二阶段通过贪心交换在原生路由逻辑下优化精确重构损失，进一步提升性能
- 功能token加权：将token分为推理、答案、转换三类，分别分配49.5%、49.5%、1%的损失权重，平衡长推理链和短答案的重构优先级，避免转换阶段出错导致无答案输出

### 关键实验
测试4个主流开源MoE模型（Qwen3.8、GLM-5.3、DeepSeek-V4.1、Inkling-2），对比REAP、RAZOR、HOPE等6个SOTA剪枝基线，覆盖数学推理、编码、指令跟随、知识问答7类基准任务：75%剪枝率下，PURGE平均保留80.8%~83.5%的原始模型性能，比次优基线高10%~55%；仅用第一阶段初始化即可超过所有基线性能；数学领域专属校准比通用校准在64/384专家保留率下性能高11.3%。

### 核心结论
极端剪枝下，均匀重构误差和KL散度不是任务保留率的有效预测指标，针对token的功能角色分配权重能大幅提升下游任务性能。

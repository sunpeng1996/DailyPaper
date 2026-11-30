---
title: 'RTAQ: Reasoning Termination Aware Quantization for Mixture of Experts Architectures'
title_zh: 面向MoE架构的推理终止感知量化算法RTAQ
authors:
- Minjae Choi
- Seung-gyeom Kim
- Sukmin Yun
- Insu Han
affiliations:
- KAIST
- Hanyang University
arxiv_id: '2611.37751'
url: https://arxiv.org/abs/2611.37751
pdf_url: https://arxiv.org/pdf/2611.37751
published: '2026-11-27'
collected: '2026-11-30'
category: LLM
direction: LLM推理优化 · MoE低比特量化
tags:
- MoE
- Post-training Quantization
- Low-bit Compression
- Reasoning LLM
- Inference Optimization
one_liner: 针对MoE低比特量化推理终止失败问题，定向保护2%终止专家实现2bit下94~98%全精度性能
practical_value: '- 业务中部署MoE类推理大模型（用于Agent决策、生成式推荐文案/物品生成）时，可先统计仅占2%的</think>前高频激活的终止感知专家，固定分配3bit精度，其余专家压到平均2bit，可在几乎不损失推理质量的前提下将专家显存缩小6.3倍、解码吞吐量提升近2倍，适配高并发业务需求

  - 做混合精度量化时，不要仅依赖通用的重建误差、Hessian敏感度指标，可结合业务关键路径（比如推荐排序触发、Agent工具调用返回节点、推理终止节点）定向保护高频激活的小部分组件，性价比远高于全局均匀分配精度

  - 量化完成后可增加单模块级的标量增益校准，将校准参数折叠到现有仿射参数中，无需新增推理算子即可补偿量化带来的输出幅值偏差，进一步降低精度损失'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
MoE大模型已成为LLM主流架构，但其97%以上参数集中在路由专家，显存占用极高，近2bit的低比特量化是落地刚需；但现有量化方法易导致推理模型无法正常输出</think>终止符，陷入无限生成循环，GPTQ方法中47%的错误来自该类问题，而通用敏感度指标未关注仅占2%的终止相关专家。
### 方法关键点
1. 离线为每个专家构建激活加权的码本库，覆盖1.58bit到3bit的量化级别，支持不同比特预算复用
2. 统计</think>前一位置的专家激活率，筛选出仅占2%左右的终止感知专家，固定分配3bit精度；剩余比特预算通过拉格朗日松弛的背包优化，按损失敏感度分配给其余专家
3. 采用GPTQ风格的误差补偿修正码本分配，再加单专家标量增益校准，不改变存储格式和推理逻辑，无额外推理开销
### 关键实验
在Qwen3.6-35B、Nemotron-30B、Qwen-Next-80B三个MoE模型，GSM8K、AIME、GPQA、LiveCodeBench等5个推理/编程基准测试：平均2.02bit路由专家量化精度下，RTAQ比SOTA基线精度高1.38~2.74个点，保留94~98%的全精度性能，生成长度与全精度模型几乎一致；单GPU下解码吞吐量提升约2倍，专家显存缩小6.3倍。
### 核心洞察
极端低比特量化的性能损失往往不是全局知识丢失，而是极小部分负责关键功能的组件精度不足导致的雪崩式错误，定向保护这部分组件的性价比远高于全局均匀优化。

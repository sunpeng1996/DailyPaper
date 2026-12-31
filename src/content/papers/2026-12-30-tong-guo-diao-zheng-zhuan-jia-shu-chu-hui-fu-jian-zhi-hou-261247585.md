---
title: Recovering Pruned MoEs by Adapting Expert Outputs
title_zh: 通过调整专家输出恢复剪枝后MoE模型性能
authors:
- Fufang Wen
- Xiaoyu Dong
- Yujie Chen
- Zheng Fang
- Guanlin Li
- Chenbo Zeng
- Haotong Qin
affiliations:
- Columbia University
- The Hong Kong Polytechnic University
- Nanyang Technological University
arxiv_id: '2612.47585'
url: https://arxiv.org/abs/2612.47585
pdf_url: https://arxiv.org/pdf/2612.47585
published: '2026-12-30'
collected: '2026-12-31'
category: Training
direction: MoE剪枝 · 专家输出蒸馏优化
tags:
- MoE
- Model Pruning
- Knowledge Distillation
- LoRA
- Parameter Efficient Tuning
one_liner: 同等参数量下通过专家输出蒸馏大幅提升剪枝后MoE模型的算术任务性能
practical_value: '- 业务部署MoE做推荐文案生成、query理解、Agent推理时，剪枝后优先用Channel KD/Matched LoRA做性能恢复，同等参数量下比仅调路由精度高5~33pp，推理无额外开销

  - 剪枝后MoE的恢复参数预算优先分配给专家输出调整，再考虑路由权重训练，资源投入产出比更高

  - 筛选剪枝保留的专家子集时，不要仅依赖剪枝后初始精度，建议做200步左右的短恢复测试再确定最终子集，避免初始性能高的子集恢复潜力更低'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
MoE大模型剪枝可大幅降低显存占用、提升推理速度，是工业界落地大模型的核心方案，但传统仅调整路由权重的恢复方法（Router KD）精度损失严重，同等参数量下如何最大化恢复剪枝后的MoE性能是落地的核心痛点。

### 方法关键点
- 固定参数预算（与路由可调参数量完全一致），对比4种恢复方案：
  1. Router KD：仅调整路由权重
  2. Channel KD：给每个专家输出加逐通道缩放因子，训练后直接合并到专家权重，无推理开销
  3. Rank-one KD：给每个专家加固定输入方向的秩一修正项，训练后合并到权重
  4. Matched LoRA：参数量与路由匹配的低秩适配方案
- 采用next-token知识蒸馏，仅对齐教师模型top 64 token的分布，大幅降低训练开销
- 所有对比方案基于相同的剪枝后保留专家子集，控制变量确保公平

### 关键结果
- 测试覆盖3个主流开源MoE（Qwen3、OLMoE、DeepSeekMoE），算术任务数据集GSM8K、SVAMP，剪枝后每层保留16个专家
- 对比Router KD基线：Channel KD精度提升5.5~33.48pp，Rank-one KD提升5.94~33.48pp；Matched LoRA在OLMoE上GSM8K精度比Router KD高23.51pp，恢复35.5%的剪枝损失
- 所有方案训练后修正项都合并到原专家权重，推理吞吐量仅比剪枝后原生模型低4%以内

> 最值得记住的结论：MoE剪枝后性能恢复，同等参数量下调整专家输出的收益远高于调整路由权重，优先选Channel KD（简单易实现）或Matched LoRA（精度更高）

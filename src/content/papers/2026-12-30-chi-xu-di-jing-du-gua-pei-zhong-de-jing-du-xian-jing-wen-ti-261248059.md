---
title: The Precision Trap in Continual Low-Precision Adaptation
title_zh: 持续低精度适配中的精度陷阱问题与解法研究
authors:
- Igor Svoboda
affiliations:
- Igor Sikorsky Kyiv Polytechnic Institute
arxiv_id: '2612.48059'
url: https://arxiv.org/abs/2612.48059
pdf_url: https://arxiv.org/pdf/2612.48059
published: '2026-12-30'
collected: '2026-12-31'
category: Training
direction: 低精度LLM持续适配优化
tags:
- Low-Precision Training
- LoRA
- Continual Learning
- FP8
- Quantization
- QR-SVD
one_liner: 揭示低精度持续适配的精度陷阱，给出仅增1.2%显存的fp32低秩适配器解法
practical_value: '- 电商/推荐场景做多领域LLM微调（如文案生成、个性化Prompt适配）时，不要直接将LoRA权重合并到bf16/FP8量化基底，避免92%+的小更新被擦除或引入旧任务干扰噪声

  - 可直接复用固定秩fp32适配器架构：冻结量化基底，所有任务更新存于fp32低秩bank，用QR-SVD合并多任务适配器，仅增~1.2%显存即可完全规避精度陷阱，同时避免灾难性遗忘

  - 若必须合并LoRA到低精度基底，优先在任务边界合并而非逐步合并，bf16下任务级更新量更大，更容易超过半ULP阈值，大幅降低精度损失

  - FP8量化部署的持续适配任务禁用逐步最近邻rounding，否则99%的小更新会被直接归零，导致训练无收益'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
正交持续学习通过约束新权重更新与旧任务激活子空间正交，实现无遗忘的LLM多任务适配，但该正交性保障仅在全精度下成立。生产环境部署用的bf16/FP8低精度网格步长远大于典型AdamW LoRA更新步长：8B模型中LoRA单步更新比bf16网格步小41倍，比FP8小651倍，更新被折叠到基底权重量化网格时会陷入两难：要么最近邻rounding直接擦除92%+的小更新，要么随机rounding引入方差破坏正交性，导致旧任务效果退化，此前未有系统性的量化分析与低成本解法。
### 方法关键点
1. 理论层面证明低精度折叠的精度权衡：最近邻rounding的更新擦除率符合无参数Benford-Cauchy分布，随机rounding虽无偏但会向旧任务子空间注入线性增长的噪声，块关联rounding只要块宽不超过子空间秩仍存在正泄漏下界
2. 固定秩展开fp32 bank方案：冻结量化后的基底权重，所有任务的LoRA更新存储在独立的fp32低秩适配器中，每完成一个任务用QR-SVD压缩到固定秩，完全避免更新折叠到低精度基底网格
### 关键实验结果
在4个开源LLM的858个线性层、8任务Dolly-15k指令微调、4任务分类数据集上验证：
- FP8下传统折叠方案的输出KL散度是全精度基线的9.7~15.7倍，逐步随机rounding下最高达121倍
- 固定秩fp32 bank方案仅增加1.2%的bf16线性权重显存，旧任务子空间泄漏低至1e-15，多任务精度与全精度主权重方案相当
### 最值得记住的结论
持续学习的鲁棒性不仅取决于优化几何，还和数值表示强相关，低于半ULP的小更新在低精度网格下要么消失要么引入不可接受的噪声，避免折叠更新到低精度基底是性价比最高的解法。

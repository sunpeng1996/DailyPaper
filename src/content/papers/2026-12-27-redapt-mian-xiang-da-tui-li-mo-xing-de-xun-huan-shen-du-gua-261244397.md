---
title: 'ReDAPT: Recurrent Depth Adaptation for Large Reasoning Models'
title_zh: ReDAPT：面向大推理模型的循环深度适配方法
authors:
- Yecheng Wu
- Song Han
- Han Cai
affiliations:
- Massachusetts Institute of Technology
- NVIDIA
arxiv_id: '2612.44397'
url: https://arxiv.org/abs/2612.44397
pdf_url: https://arxiv.org/pdf/2612.44397
published: '2026-12-27'
collected: '2026-12-29'
category: Training
direction: 大模型训练 · 循环Transformer适配
tags:
- Looped Transformer
- SFT
- OPD
- Reasoning LLM
- Model Adaptation
one_liner: 通过两阶段SFT+OPD流水线将已训练非循环Transformer转为循环模型，提升多场景推理性能
practical_value: '- 优化电商Agent/导购大模型推理能力时，可直接复用两阶段适配思路：先SFT让模型适配循环结构，再用OPD基于自身生成轨迹蒸馏，无需从零训练循环模型，大幅降低适配成本

  - 处理高难度推理场景（复杂用户需求理解、多轮推荐决策、商品合规校验）时，可引入3次循环的Transformer中间层架构，参数量不变的前提下提升硬样本推理准确率

  - OPD阶段的倾斜目标（tilted-target）损失设计可直接复用到现有LLM微调流程，相比普通蒸馏能更好利用Teacher模型偏好信号，提升工具调用、规则校验类任务效果

  - 业务中需要用小模型跑复杂推理任务时，可基于成熟推理模型用ReDAPT适配，无需重新预训练即可获得10-20pp的性能提升，平衡效果和部署成本'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有Looped Transformer方案要么从零训练，要么在预训练阶段引入循环，无法复用已经完成全流程后训练、本身推理能力较强的成熟LLM的能力；直接给后训练模型加循环后用OPD优化会完全失效，模型无法适配循环结构，需要专门的低成本适配流程。

### 方法关键点
- 架构改造：将原Transformer前1/4层作为prelude、后1/4层作为coda，中间1/2层作为循环核心，每个token生成前循环执行3次核心层，各次循环共享权重，新增残差向量适配不同轮次的输入权重
- 两阶段训练：第一阶段SFT：在推理轨迹数据集上做next-token预测，梯度回传覆盖所有3次循环，让模型学会利用循环深度；第二阶段OPD：基于模型自身生成的轨迹，用强弱双Teacher的log概率差构造倾斜目标损失，优化循环模型的推理能力

### 关键结果
在6个不同规模、不同架构（稠密/MoE）的主流推理模型（Qwen3、OLMo3、Ministral3）上验证，平均提升竞赛数学准确率13.4pp，代码生成准确率19.3pp，Qwen3系列多轮工具调用成功率平均提升17.1pp；所有34个模型-基准对中，ReDAPT效果均超过原始模型和同训练配置的非循环模型。

最值得记住的结论：给已训练推理模型加循环深度时，必须先通过SFT让模型学会利用循环结构，再用OPD优化，才能把额外计算量转化为推理性能提升，尤其是硬样本的效果。

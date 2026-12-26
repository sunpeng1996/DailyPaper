---
title: 'Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic
  Reasoning'
title_zh: 循环权重空间编程：LLM生成权重的Transformer实现长程算法推理
authors:
- Abdelrahman Elsayed
- Ahmed Heakl
- Abdelrahman Shaker
- Fahad Khan
- Salman Khan
affiliations:
- Mohamed bin Zayed University of Artificial Intelligence
arxiv_id: '2612.41432'
url: https://arxiv.org/abs/2612.41432
pdf_url: https://arxiv.org/pdf/2612.41432
published: '2026-12-23'
collected: '2026-12-26'
category: Reasoning
direction: 长程算法推理 · 权重空间编程
tags:
- Weight-Space-Programming
- Looped-Transformer
- Algorithmic-Reasoning
- LLM
- OOD-Generalization
one_liner: 让LLM编写循环Transformer单步权重，9个算法推理基准全达100%准确率，远优于梯度训练的同结构模型
practical_value: '- 搜索推荐中规则型长链路任务（如履约路径规划、促销规则校验）可参考该方案，将固定规则写入Looped Transformer单块权重，靠动态循环次数适配不同规模输入，避免梯度训练泛化差的问题

  - 循环推理类Agent模块可复用Exact Lookup、Snapping两个trick，加入激活值边界约束，防止多步推理误差累积，提升长链路任务稳定性

  - 业务中高频重复的结构化计算任务（如优惠券核销、地址匹配），可尝试用LLM一次性生成专用小模型权重，比每次调用LLM推理成本更低、延迟更小，调用量超过几十次即可回本'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
LLM擅长描述算法但直接执行长程算法推理时容易出现步骤错误，梯度训练的循环Transformer在超分布输入上准确率骤降，且难以收敛到最优权重区域，亟需一种无需训练、泛化性强的长程推理方案。

### 方法关键点
- 提出循环权重空间编程，让LLM将算法单步执行逻辑写入Looped Transformer的单个共享权重块，推理时根据输入规模动态调整循环次数，无需为不同输入修改权重
- 加入Exact Lookup机制，让注意力头仅读取指定位置的token，避免无关信息干扰
- 用Snapping激活函数将MLP输出约束为0/1二值，防止多轮循环的误差累积
- 构建时要求模型在R、2R、4R轮循环下输出完全一致，避免依赖随机最优循环步数

### 关键实验
- 在Maze-Hard、Sudoku-Extreme、CLRS-Text等9个算法推理基准上全部达到100%准确率，单模型构建成本仅1~37美元
- 仅20K参数的LLM手写Transformer在Maze-Hard上准确率100%，同结构梯度训练的模型准确率为0%，甚至16倍宽的大模型训练后准确率仍为0%
- 仅在45×45迷宫上验证的权重，可直接泛化到100000×100000的超大迷宫，而梯度训练的模型在60×60迷宫上准确率就降到0%

### 最值得记住的一句话
小模型在算法类任务上的瓶颈往往不是容量，而是能否找到正确的权重，LLM手写权重比梯度训练更容易命中狭窄的最优解区域。

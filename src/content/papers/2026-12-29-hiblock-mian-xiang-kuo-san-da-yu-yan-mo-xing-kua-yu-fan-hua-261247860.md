---
title: 'HiBlock: Learning Hierarchical Block-Size Policy for Cross-Domain Generalisation
  in Diffusion Large Language Models'
title_zh: HiBlock：面向扩散大语言模型跨域泛化的分层块大小策略学习
authors:
- Yan Jiang
- Yanran Tang
- Ruihong Qiu
- Zi Huang
affiliations:
- The University of Queensland, Australia
arxiv_id: '2612.47860'
url: https://arxiv.org/abs/2612.47860
pdf_url: https://arxiv.org/pdf/2612.47860
published: '2026-12-29'
collected: '2027-01-01'
category: Training
direction: 扩散大语言模型 · 跨域训练优化
tags:
- dLLM
- GRPO
- Block Decoding
- Cross-domain Generalization
- Policy Learning
one_liner: 基于GRPO的分层策略让dLLM自适应学习块大小选择，提升跨域泛化性能
practical_value: '- 做生成式推荐、多场景Agent落地时，可将固定超参数（如beam size、采样温度、生成长度）转化为可学习的policy
  action，通过GRPO联合优化，解决单组超参数无法适配全业务场景的问题

  - 多域训练场景可复用平衡采样策略：按最小域样本量对各域数据采样，避免大流量域主导训练过程，有效提升跨域泛化能力

  - 落地dLLM做商品文案生成、多场景客服回复时，可参考双奖励设计，在任务效果奖励外加入效率相关奖励（如块大小、推理步数），平衡生成效果与延迟

  - 多候选策略探索阶段可采用无放回平衡采样，保证所有候选方案都被充分探索，避免策略过早收敛到局部最优'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有扩散大语言模型（dLLM）的块级并行解码普遍采用固定块大小，实证发现不同域任务（数学推理、代码生成、逻辑解谜等）的最优块大小差异极大，单一固定块大小无法适配所有域，会导致跨域性能下降；现有动态块大小方法依赖人工规则或额外特殊token，无法让dLLM自主学习任务适配的块大小选择能力，跨域泛化性差。

### 方法关键点
- 分层策略架构：高层策略根据输入任务从候选块大小集合中选择最优块大小，低层策略在选中块大小下执行块级解码生成回复，二者共享dLLM参数，无需额外独立模块
- 训练阶段采用无放回平衡块大小探索，每个GRPO rollout组覆盖所有候选块大小，避免探索不充分导致的策略偏置
- 双奖励机制：任务奖励衡量回复质量，块大小奖励优先选择更大块提升解码并行度，联合计算组相对优势同时优化高层块选择和低层生成策略
- 推理开销极低：仅在生成前增加一次块大小选择的轻量推理，不改变dLLM解码的渐近复杂度

### 关键实验
在13个跨域基准（数学推理、代码生成、解谜、通用能力等）、6种主流dLLM骨干、4种RL算法上验证效果；对比固定块大小基线，平均准确率提升最高达19.07%，对比现有启发式动态块方法平均准确率提升最高达13.92%，同时推理吞吐量仅比固定块大小基线低6.5%。

### 核心结论
把原本作为人工预设超参数的解码配置转化为可学习的策略动作，是提升大模型多场景适配性的低成本有效路径。

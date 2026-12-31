---
title: Weight-Space Programming as Compilation
title_zh: 将权重空间编程转化为编译流程的开源框架wsp-compiler
authors:
- Ahmed Bahloul
affiliations:
- Technical University of Munich
arxiv_id: '2612.46094'
url: https://arxiv.org/abs/2612.46094
pdf_url: https://arxiv.org/pdf/2612.46094
published: '2026-12-28'
collected: '2026-12-31'
category: Training
direction: 权重空间编程 · 无梯度权重编译
tags:
- Weight-Space-Programming
- WSP-Compiler
- Zero-Gradient
- LoRA
- Looped-Transformer
- PyTorch
one_liner: 提出开源wsp-compiler框架，无需梯度或LLM生成权重，确定性编译Python逻辑为PyTorch权重，性能超前沿LLM基线
practical_value: '- 可复用ZEROGRAD-LORA思路，零梯度生成业务规则类LoRA：比如给电商导购大模型做合规拒答、广告敏感词拦截，单神经元LoRA仅修改0.0035%参数，几乎不影响正常生成性能，成本远低于微调

  - 可复用权重范数指纹方法做上线模型异常检测：不用跑前向推理，直接提取首尾层权重的L2范数特征匹配基准，快速排查推荐/广告模型的后门、错误版本

  - 确定性规则可直接编译嵌入现有模型：比如推荐流量调控、广告出价硬约束，用splice方法将Python规则编译为子电路插入模型，仅修改极小比例权重，无需全量重训、不影响原有推理效果'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有Weight-Space Programming (WSP)依赖闭源前沿LLM反复rollout生成权重，过程黑盒、成本高、无形式化保证，无法落地到对可控性要求高的业务场景。

### 方法关键点
- 设计4种确定性编译原语：`wsp.compile`将Python代码转标准PyTorch权重；`wsp.splice`把编译的规则补丁并行插入现有模型，无交叉干扰；`wsp.identify`用首尾层权重范数指纹识别模型行为；`wsp.prune`基于区间边界传播剪枝死神经元，无需前置向推理
- 针对Looped Transformer建立映射规则：变量→残差通道、注意力头→内存读取、FFN激活→逻辑门、循环→CPU时钟周期，实现可验证的迭代算法编译，支持符号反编译为可读Python代码
- 提出ZEROGRAD-LORA：选取LLM中激活最低的SwiGLU神经元，闭式构造LoRA矩阵，零梯度实现规则嵌入，几乎不影响原模型生成效果

### 关键结果
8个WeightBench任务平均得分0.962，零前向、零干扰，优于GPT-6.1-sol的0.938和Claude Opus 5.5的0.764；单神经元安全LoRA在Qwen2.5-0.5B上实现99% unseen生物安全prompt拒答，WikiText-2 PPL仅上升0.00145，正常生成完全不受影响；编译的A*搜索Transformer在57个测试迷宫上100%匹配标准A*效果，比BFS少扩展1.84倍单元。

最值得记住的一句话：当算法或规则已知时，直接写代码编译为权重即可获得精确控制，梯度下降只需要用于必须从数据中学习的部分。

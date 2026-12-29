---
title: 'When Confidence Short-Circuits Exploration: Breaking the Homogenization Trap
  with Tree Search in Adaptive LLM Test-Time Scaling'
title_zh: 基于树搜索破解LLM测试时缩放同质化陷阱的无训练框架CoRe-Search
authors:
- Jiahao Yuan
- Ziyang Wang
- Chunhang Zheng
- Jinyang Wu
- Siyu Yan
- Xinglin Wang
- Zhiqing Cui
- Hanqing Wang
- Yue Wang
- Kai Ma
arxiv_id: '2612.44885'
url: https://arxiv.org/abs/2612.44885
pdf_url: https://arxiv.org/pdf/2612.44885
published: '2026-12-28'
collected: '2026-12-29'
category: Reasoning
direction: LLM测试时优化 · 模式崩溃修复
tags:
- Test-Time Scaling
- Mode Collapse
- Tree Search
- LLM Reasoning
- Training-Free
one_liner: 提出无训练框架CoRe-Search，通过双模型差异检测跳出对齐后LLM模式崩溃陷阱，兼顾推理效率与准确率
practical_value: '- 可复用「小参参考模型+大参执行模型」的分工架构：用低成本小模型检测大模型的模式崩溃点，仅在崩溃点触发分支，平衡推理效果与算力开销，适合电商Agent复杂任务推理、个性化文案生成等场景

  - 针对对齐后LLM多样性不足问题，可借鉴「局部前缀混合参考模型logits+保留主链路锚点」的trick，既恢复被对齐抹除的多样化策略，又避免参考模型拖累主链路的推理质量，可直接迁移到多候选召回、多策略文案生成场景

  - 可落地「保护期防剪枝」机制：对探索性新分支设置前N步保护期，避免排序/校验模型的典型性偏见误删有效长尾策略，适合推荐系统冷启动新内容召回、Agent探索新路径等场景'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有LLM自适应测试时缩放技术依赖模型自身置信度触发分支，经过SFT、RLHF等对齐训练的LLM会出现模式崩溃：错误的高置信度路径会被判定为可靠停止探索，盲目全分支又会浪费大量算力，最终陷入同质化陷阱，准确率和算力效率的tradeoff难以优化。
### 方法关键点
- **支持擦除门**：通过未对齐参考模型（基模型/小参模型）与主模型的floored Forward-KL差异检测，仅在主模型抹除了参考模型的有效策略时触发分支，常规步骤直接走主链节省算力
- **前缀分叉恢复**：分支仅前1~20个token混合参考模型logits生成多样化前缀，后续token仍由主模型生成，既恢复被对齐抹除的策略，又不拖累主链路推理质量
- **保护探索期**：给新分支设置1~2步剪枝保护期，避免校验模型的典型性偏见提前删除有效但不常见的分支
### 关键实验
覆盖规划（BlocksWorld）、数学（MATH/AIME）、代码（LiveCodeBench）、开放任务（WildBench）四大类基准，对比Full Tree、UAA、CiT等基线：BlocksWorld准确率比全树搜索高8pp，算力仅为全树的63%；MATH硬集Pass@64达88.0%，比SFT模型高2pp，比RLVR模型高4.7pp；商业黑盒API场景下AIME准确率比单CoT高10pp，调用量减少29%。
### 核心结论
恢复被对齐抹除的模式靠的是参考模型的覆盖广度，而不是推理模型的参数规模。

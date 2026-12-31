---
title: Block Recurrent Full-Bandwidth Transformer
title_zh: 块循环全带宽Transformer：适配投机解码的FBT优化架构
authors:
- Max Yu
- Zheyang Xiong
- Xi Wang
affiliations:
- Independent Researcher
- University of Wisconsin–Madison
- Johns Hopkins University
arxiv_id: '2612.47666'
url: https://arxiv.org/abs/2612.47666
pdf_url: https://arxiv.org/pdf/2612.47666
published: '2026-12-30'
collected: '2026-12-31'
category: LLM
direction: LLM架构优化 · 投机解码适配
tags:
- FBT
- Speculative Decoding
- Transformer
- Inference Acceleration
- Block Recurrent
one_liner: 将FBT逐token隐反馈改为块间反馈，实现与原生Transformer相当的投机解码加速比
practical_value: '- 业务中使用FBT类隐反馈LLM做生成式推荐文案、Agent工具调用推理、搜索query改写的场景，可直接复用块循环设计，在仅掉1~2个点效果的前提下获得1.6~2.9倍推理加速，大幅降低高并发场景的推理成本

  - 训练时随机块划分的策略可迁移到其他带循环依赖的LLM架构适配投机解码的场景，无需针对特定drafter定制训练，适配成本极低

  - 块间隐状态注意力的设计可复用在长序列用户行为建模：将用户行为按会话分块，块间注意力融合历史会话隐状态，平衡用户兴趣建模效果与排序/召回阶段的推理效率'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
Full-Bandwidth Transformer（FBT）通过逐token回传深层隐状态，在几乎不增加串行推理开销的前提下大幅提升生成质量，但逐token的循环依赖导致其无法支持投机解码的单前向pass批量验证草稿，现有FBT投机解码适配方案需额外校正前向，单token计算量提升70%，大batch下吞吐量损失严重。
### 方法关键点
- 序列分块设计：将序列划分为连续块，移除块内隐状态反馈，仅保留块间反馈，块内所有token共享块前全部历史隐状态，实现块内token似然的并行计算
- 隐状态注意力层：块内token的第二层残差流通过可学习交叉注意力融合所有早于当前块的隐状态，权重初始化为0，保证训练从原生Transformer平稳启动
- 动态块兼容：训练时采用匹配投机解码接受分布的随机块划分，推理时可动态根据草稿接受情况调整块边界，兼容任意drafter
### 关键实验
在196M、897M参数量下对比原生Transformer、FBT、Block FBT，验证集为GSM8K、MATH-500、OpenMathInstruct-2：
- 串行解码时，Block FBT保留FBT 84%（196M）到100%（897M）的效果增益
- 4草稿投机解码下，897M Block FBT获得1.6~2.9倍加速比（与原生Transformer相当），平均准确率仅下降1.9个百分点，比无校正FBT高5~11个百分点，比原生Transformer高0.8个百分点
### 核心结论
将循环依赖的粒度从token放大到块，是兼顾循环架构效果增益与并行推理效率的低复杂度落地方案

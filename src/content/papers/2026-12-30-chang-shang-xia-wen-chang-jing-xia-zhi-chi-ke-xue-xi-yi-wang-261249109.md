---
title: Learning When to Forget at Long Contexts
title_zh: 长上下文场景下支持可学习遗忘的查询依赖衰减位置编码
authors:
- Jatin Prakash
- Aviv Bick
- Luke McDermott
- Rajesh Ranganath
- Albert Gu
- Nimit Sohoni
affiliations:
- Cartesia
- New York University
arxiv_id: '2612.49109'
url: https://arxiv.org/abs/2612.49109
pdf_url: https://arxiv.org/pdf/2612.49109
published: '2026-12-30'
collected: '2026-12-31'
category: LLM
direction: LLM长上下文 · 位置编码优化
tags:
- Position Encoding
- Long Context
- ALiBi
- FlashAttention
- Length Extrapolation
one_liner: 提出仅增0.1%参数的查询依赖衰减位置编码，同时提升长上下文召回与长度外推能力
practical_value: '- 自研长上下文LLM做RAG/Agent时，可直接将RoPE替换为QDecay-ALiBi，仅增<0.1%参数，无需修改其他架构即可提升长上下文召回与长度外推能力，兼容FlashAttention无性能损耗

  - 超长用户行为序列建模的推荐场景，可借鉴QDecay思路，给每个用户当前请求加动态衰减控制器，按需保留/遗忘久远行为，无需手动设计滑动窗口的宽度与层分布

  - 位置编码迭代时可复用「ReLU控制器支持完全切换到NoPE」的设计trick，比Softplus更适合长召回场景，避免强制衰减导致的有用远端信息丢失'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有位置编码存在能力tradeoff：RoPE在训练长度外效果骤降；ALiBi等衰减类编码通过降低远端token权重提升外推性，但会永久遗忘有用的远端信息，召回性能差；NoPE无位置偏置保留远端信息，但语言建模效果差。三类编码均无法适配不同query对上下文的差异化需求：部分query依赖近邻上下文，部分需要召回远端信息。

### 方法关键点
- 提出Query-Dependent Decay（QDecay），作为插件可对接任意加性衰减位置编码，每个query单独预测衰减系数δᵢ，δᵢ=0时完全取消衰减等价NoPE，δᵢ=1时保留原衰减，δᵢ>1时强化衰减，实现动态切换
- 以ALiBi为基础实现QDecay-ALiBi，每个注意力头单独学习控制器参数，用ReLU激活保证可输出精确0值，初始化时δᵢ=1等价原生ALiBi，新增参数量<0.1%
- 完全兼容FlashAttention类加速算法，无需修改KV cache逻辑，推理无额外overhead

### 关键结果
- 预训练4K长度的800M参数模型，在16倍训练长度（64K）下pg19困惑度保持稳定，其他编码均出现明显退化
- RULER召回任务上，32K/64K长度下领先所有基线至少17个绝对点，微调扩展到128K后，召回率是最强基线的2倍以上
- 短上下文场景下性能与最优基线持平，优于RoPE

最值得记住的一句话：长上下文建模不需要在「外推能力」和「远端召回能力」间做取舍，通过查询维度的动态衰减控制即可同时兼得两类能力

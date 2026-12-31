---
title: Understanding Hidden-State Structure for Latent Communication in Multi-Agent
  LLMs
title_zh: 多Agent大语言模型隐通信场景下的隐状态结构探究
authors:
- Weibo Li
- Xiyang Hu
affiliations:
- Arizona State University
arxiv_id: '2612.49102'
url: https://arxiv.org/abs/2612.49102
pdf_url: https://arxiv.org/pdf/2612.49102
published: '2026-12-30'
collected: '2026-12-31'
category: MultiAgent
direction: 多智体隐态通信 · 特征可解释性
tags:
- MultiAgent
- LLM
- HiddenState
- LatentCommunication
- SparseAutoencoder
one_liner: 揭示同构多Agent LLM隐态对齐规律，证实现有私有特征标注方法不可靠
practical_value: '- 多Agent导购/客服系统设计时，可仅共享1份最优参考解答快速对齐所有Agent隐态，无需传递多份结果，降低隐通信带宽开销

  - 业务中用到隐态拆分（如区分用户专属/全局公共特征）时，不要用基于decoder Jacobian的绝对阈值标注规则，替换为相对阈值可大幅降低标注错误

  - 评估多Agent系统对齐程度时，优先采用GCCA残差、问题内隐态离散度等几何指标，避免使用受初始化/阈值影响大的私有特征占比指标'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
多Agent LLM隐通信方案普遍将隐态拆分为共享/私有特征以降低传输开销，但隐态结构的差异规律、共享上下文的对齐效果、现有私有特征标注规则的有效性均缺乏实证验证，直接影响隐通信系统的落地可靠性。
### 方法关键点
- 采用3个同构Qwen3-4B Agent，在GSM8K、MATH数据集上设置4种对照条件：独立作答、仅读自身历史答案、读1份等长共享答案、读全部3份答案，控制采样种子、prompt格式排除干扰
- 用GCCA残差（隐态能量在共享子空间外的占比）、问题内隐态离散度衡量对齐程度，采用ThoughtComm同款decoder Jacobian阈值规则标注私有特征
- 补充合成数据实验验证标注规则的鲁棒性
### 关键结果
- 对比仅读自身历史，读全部3份答案可让GSM8K、MATH的GCCA残差分别下降26.3pp、23.8pp，问题内隐态离散度下降58%、65%
- 读1份等长共享答案对齐效果更优，GCCA残差比读3份答案额外多降5.1pp、10.8pp，无需更长上下文
- 即使所有Agent最终答案完全一致，共享上下文仍能推动隐态进一步对齐
- 现有绝对阈值标注的私有特征占比完全不随对齐程度变化，9组实验配置下无1组符合预期下降≥2pp；合成数据上12个真值因子仅3个标注正确，换用相对阈值可实现100%正确标注
### 核心结论
仅靠私有特征标签无法证明其携带Agent专属信息，多Agent隐通信的特征拆分规则必须经过阈值鲁棒性校验

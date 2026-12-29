---
title: 'Mitigating Reward Hacking in LLM-based Recommendation: A Preference Optimization
  Approach'
title_zh: 缓解大语言模型推荐中奖励破解问题的偏好优化方案
authors:
- Heyu Chen
- Junkang Wu
- Guoqing Hu
- Kexin Huang
- Xiang Wang
- Jiancan Wu
affiliations:
- University of Science and Technology of China
- Shanghai Key Laboratory of Data Science
arxiv_id: '2612.43339'
url: https://arxiv.org/abs/2612.43339
pdf_url: https://arxiv.org/pdf/2612.43339
published: '2026-12-27'
collected: '2026-12-29'
category: GenRec
direction: 生成式推荐 · 偏好优化奖励破解缓解
tags:
- LLM4Rec
- DPO
- Reward Hacking
- Preference Optimization
- Sequential Recommendation
one_liner: 提出基于伪负样本的SIRIUS偏好优化框架，缓解LLM推荐场景下的奖励破解问题
practical_value: '- 训练DPO类LLM推荐模型时可直接复用SIRIUS伪负样本构造逻辑：带参考的DPO用参考模型正样本似然构造动态锚点，无参考的SimPO直接用0作为固定伪负奖励，几乎无额外计算成本即可缓解奖励破解

  - 优化LLM推荐训练时可监控ε-insensitive区域占比，当占比超过40%时优先补充伪负样本增强梯度信号，比单纯增加采样负样本数量性价比更高

  - 电商顺序推荐场景（如猜你喜欢、购物车下推）落地LLM4Rec时，优先选择SimPO+SIRIUS方案，相比多负采样的S-DPO训练更稳定，可避免训得越久效果越差的过拟合问题'
score: 10
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
当前基于DPO的偏好优化已成为LLM推荐的主流后训练范式，但存在严重的奖励破解问题：训练阶段采样正负对的reward margin持续提升，但推理时全局排序效果不升反降。本质原因是ε-insensitive区域的存在——仅占总候选池极小比例的采样负对的梯度无法传导到未采样负样本，这类区域在Bradley-Terry模型下最高可占偏好空间的63.8%，导致训练指标虚高，无法落地。

### 方法关键点
- 提出SIRIUS框架，引入虚拟伪负样本作为锚点，拓展对比信号覆盖范围，缩小ε-insensitive区域占比，理论证明对任意有界奖励的pairwise偏好模型都可构造符合要求的伪负样本
- 针对不同偏好优化方法定制伪负奖励构造规则：带参考模型的DPO基于参考模型对正样本的似然构造输入依赖的动态锚点；无参考的SimPO直接采用固定值0作为全局伪负奖励，适配其天然有界的reward结构

### 关键实验
在LastFM、Goodreads、Steam三个公开推荐基准上测试，对比传统序列推荐、LLM推荐、偏好优化三类基线：
1. 加入SIRIUS的SimPO w/o LN方案，在三个数据集上HitRatio@1分别达到0.7315、0.7857、0.8550，相对原生LLaMA2最高提升2540.79%，相对多负采样的S-DPO最高提升12.66%
2. 可将奖励破解的出现时点显著延后，在同等训练轮数下排序效果无衰减，验证了对ε-insensitive区域的抑制效果

> 最值得记住的话：LLM推荐中偏好优化的核心瓶颈不是采样负对的margin不够大，而是梯度无法传导到未采样负样本，引入伪负锚点比单纯增加采样负样本数量的性价比更高

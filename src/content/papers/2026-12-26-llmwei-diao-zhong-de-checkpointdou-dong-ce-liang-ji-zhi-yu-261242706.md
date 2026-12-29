---
title: 'Checkpoint Jitter in LLM Fine-Tuning: Measurement, Mechanisms, and Reliable
  Evaluation'
title_zh: 《LLM微调中的Checkpoint抖动：测量、机制与可靠评估》
authors:
- Shijie Dong
- Zixiang Jin
- Jiaxuan Li
- Shihao Dong
- Yan Wang
affiliations:
- Waseda University
- Dalian University of Technology
- University of Electronic Science and Technology of China
- Tsingcode
- Zhejiang University
arxiv_id: '2612.42706'
url: https://arxiv.org/abs/2612.42706
pdf_url: https://arxiv.org/pdf/2612.42706
published: '2026-12-26'
collected: '2026-12-29'
category: Training
direction: LLM微调 · 评估可靠性优化
tags:
- Fine-tuning
- Checkpoint
- Evaluation Efficiency
- State Space Filter
- Sampling
one_liner: 量化LLM微调Checkpoint抖动的特征与成因，给出SSF状态空间滤波器大幅提升评估采样效率
practical_value: '- 做LLM微调（如生成式推荐的物品文案模型、导购Agent的SFT）时，不要仅靠单个checkpoint的离线指标选最优版本，对尾部8个checkpoint做权重平均，可比选单个最优高1.06
  pass@1分，降低抖动带来的评估偏差

  - 做少样本prompt评估（如推荐场景的query改写效果、Agent工具调用成功率评估）时可复用SSF滤波器，仅需4样本/每item就能达到普通方法15.5样本的准确率，采样效率提升3.86倍，大幅降低评估成本

  - 微调超参调优时可参考抖动缩放规律：jitter方差和学习率η正相关，跨batch size缩放时遵循η/√B规则，可用来平衡训练速度和模型稳定性，避免高学习率带来的效果波动

  - 做RLHF训练的动态prompt选择时，SSF比现有基线（MoPPS、KGPS）的预测误差低22%-33%，可更准确判断prompt难度，提升RL训练效率'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前LLM微调实践普遍依赖单个checkpoint的得分判断模型状态、选择发布版本，但训练过程中checkpoint间的指标变化存在大量瞬态噪声，增加样本量也无法消除，易导致错误的模型选择、无效的训练流程优化，尤其在推荐/Agent场景下SFT模型的效果评估偏差会直接影响线上业务指标。

### 方法关键点
- 定义Checkpoint抖动的量化标准：分离指标变化中的持久学习部分和瞬态抖动部分，通过半方差、变异ogram量化抖动占比
- 给出SSF（State-Space Filter）在线状态空间滤波器：将logit通过率拆解为全局偏移、全局缩放、持久item状态漂移、瞬态抖动四部分，仅传递持久状态到下一个checkpoint，适配训练过程中抖动的动态变化
- 配套自适应采样策略：根据SSF输出的后验方差分配采样资源，进一步降低评估所需样本量

### 关键结果
在OLMo、Qwen、Llama三个模型家族的26组SFT实验、15个在线基线对比中，SSF的采样效率是普通c/n评估的3.86倍，比最强基线GLMM-AR1高2%，推理速度快3.45倍，在15/16的评估设置中排名第一；恒定学习率≥1e-5时，125步间隔的checkpoint间指标变化有85%是瞬态抖动，90%的抖动在55步内就会解相关；平均最后8个checkpoint的权重，可比选单个最优checkpoint提升1.06 pass@1分。

### 核心结论
LLM微调恒定学习率阶段不要迷信单个checkpoint的得分，平均尾部checkpoint、用SSF做少样本评估能大幅降低抖动带来的评估偏差。

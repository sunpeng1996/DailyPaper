---
title: 'LightDecision-1: An Open-Vocabulary Probabilistic Multimodal Decision Model'
title_zh: LightDecision-1：开放词汇多模态概率System-1决策模型系列
authors:
- 1 Team
- Junhao Shen
- Mingqi Gao
- Zishan Xu
- Enjun Du
- Zirong Chen
- Xinye Li
- Jinyang Huang
- Zhanqiu Zhang
- Yiwen Guo
affiliations:
- The Chinese University of Hong Kong
- Tsinghua University
- The University of Hong Kong
- Shanghai Jiao Tong University
- Central South University
arxiv_id: '2611.37375'
url: https://arxiv.org/abs/2611.37375
pdf_url: https://arxiv.org/pdf/2611.37375
published: '2026-11-26'
collected: '2026-11-30'
category: Agent
direction: 多模态Agent · System-1快速决策优化
tags:
- Multimodal Agent
- System-1 Decision
- Prefix Caching
- RL Alignment
- Permutation Invariance
one_liner: 提出带排列不变性的4B/27B多模态System-1决策模型，性能领先同时实现亚秒级推理延迟
practical_value: '- 电商多模态召回/排序场景可复用「共享前缀+并行选项分支」架构，基于KV cache复用用户/场景特征，多候选打分相比逐个编码提速2~11倍，大幅降低推理
  latency

  - 推荐排序场景可引入排列等变attention设计，彻底消除候选展示顺序对打分结果的影响，解决A/B测试中候选重排导致的指标波动问题

  - 多模态Agent工具调用/动作选择场景可复用SFT+RLCD两阶段训练范式，结合硬标签监督和软标签RL校准，既保证决策准确率，又得到可靠的置信度输出

  - 大候选集决策场景可借鉴「共享前缀+集合注意力」架构，训练时仅用≤77个候选，推理可扩展到300+候选，无需重新训练适配更大候选集'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有System-1决策模型存在三大缺陷：复用预训练词汇token预测概率会破坏预训练视觉语义表征，引入token偏差；选项编码序列存在顺序敏感性，无法捕捉候选间依赖；大候选集下长序列挤占上下文空间，推理效率低下，无法满足多模态Agent实时交互的决策需求。
### 方法关键点
- 架构：共享状态+查询前缀的KV cache，每个选项走独立并行分支编码，采用2层排列等变集合注意力建模候选间交互，无位置嵌入保证选项重排不改变对应概率，最终通过双线性读出头输出概率分布
- 训练：两阶段后训练，第一阶段SFT用交叉熵拟合硬/软标签建立决策范式；第二阶段RLCD结合严格proper评分规则，融合解析梯度与采样二元反馈的无偏估计，兼顾概率校准与训练效率
- 工程优化：推理时复用共享前缀，仅并行编码短选项分支，大幅降低计算量
### 关键结果
在GameWorld、EmbodiedBench、InfographicVQA等基准测试，对比Jev、GPT-6 Luna Decisions、WeMM-JEV等基线：27B模型GameWorld进度达41.33%，超最强基线5.3个点；Habitat成功率48.67%，超基线1.3个点；排列不变性测试零选择翻转，概率漂移<2×10^-7；可从训练时最多77个候选泛化到305个候选，P95 latency 4B为0.31s、27B为0.76s，128选项下前缀复用提速最高达2.7倍。
> 最值得记住：多候选决策场景下，候选间交互建模+前缀复用架构可同时实现决策性能、鲁棒性、推理效率三重提升

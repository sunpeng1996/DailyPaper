---
title: Verified and Learned State Writing for Few-Step Flow-Map Language Models
title_zh: 面向少步流图语言模型的可验证可学习状态写入方法
authors:
- Zhiqi Li
- Yuchen Zhu
- Fred Zhangzhi Peng
- Duowen Chen
- Molei Tao
- Bo Zhu
affiliations:
- Georgia Institute of Technology
- Duke University
arxiv_id: '2612.49495'
url: https://arxiv.org/abs/2612.49495
pdf_url: https://arxiv.org/pdf/2612.49495
published: '2026-12-30'
collected: '2027-01-01'
category: LLM
direction: 流图LLM · 投机解码加速
tags:
- Speculative Decoding
- Flow-Map LLM
- Inference Acceleration
- State Writing
- Few-step Generation
one_liner: 提出状态写入机制，无需修改模型既提升流图LLM投机解码速度，也强化少步生成效果
practical_value: '- 电商生成式推荐文案、商品标题、个性化push文案等批量生成场景，可直接复用状态写入+树验证的投机解码方案，无需修改现有LLM权重即可将8B模型生成速度提升6~7倍，大幅降低推理成本

  - 电商Agent工具调用、订单规则判断、商品合规检查等推理类场景，可复用可学习状态写入的训练思路，将少步推理准确率提升10pct左右，减少推理步数降低端到端延迟

  - 多轮生成类任务可直接复用「已确定token写入状态+其余位置重置为噪声」的trick，减少多轮生成的冗余计算，提升批量生成的throughput'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
流图语言模型（FMLM）是当前投机解码的主流drafter方案，单次调用即可生成整段token块，计算效率远高于自回归模型，但存在固有缺陷：单次调用返回各位置独立的因子化分布，无法基于已选token做条件生成，导致投机解码的验证树各分支共享子节点，大量生成目标模型不会接受的无效候选，速度天花板明显；少步生成任务里奖励训练也无法实现token间的条件依赖，准确率长期存在瓶颈。

### 方法关键点
- 核心设计状态写入机制：将已确定的token直接写入模型输入状态，其余未确定位置重置为噪声，下一次模型调用即可基于已写入token生成条件分布，理论证明最优去噪器可输出精确的条件分布，且预训练完成的流图模型无需额外训练即可适配该机制
- 可验证状态写入：投机解码场景下直接提取验证树各分支的前缀写入状态，批量调用生成各分支专属的子节点候选，无需训练drafter、完全不改变目标模型的输出结果
- 可学习状态写入：少步生成场景下用任务奖励训练写入位置的选择策略，替代传统基于置信度的固定写入规则，无需额外训练critic即可实现端到端优化

### 关键结果
- 投机解码场景：在Qwen3-8B的8个基准测试上平均提速6.5×，优于现有所有并行投机解码方案，微调32-token drafter后提速可达7.0×
- 少步生成场景：4轮调用硬数独准确率从71.8%提升至82.2%，8轮调用GSM8K准确率从19.4%提升至32.4%

最值得记住的一句话：连续扩散类流图LLM的计算过程本身就蕴含了token间的依赖关系，仅通过修改输入状态的写入方式即可释放该能力，无需额外训练即可获得显著性能收益

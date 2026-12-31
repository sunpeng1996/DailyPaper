---
title: 'CD-Spec: Lossless Cross-Block Self-Speculative Decoding for Continuous Diffusion
  Language Models'
title_zh: CD-Spec：连续扩散语言模型的无损跨块自投机解码
authors:
- Keyi Li
- Ziao Xiao
- Yufei Ma
affiliations:
- Peking University
arxiv_id: '2612.49068'
url: https://arxiv.org/abs/2612.49068
pdf_url: https://arxiv.org/pdf/2612.49068
published: '2026-12-30'
collected: '2026-12-31'
category: LLM
direction: 连续扩散LLM · 推理加速 · 投机解码
tags:
- Speculative Decoding
- Continuous Diffusion LLM
- Inference Acceleration
- KV Cache
- Lossless Acceleration
one_liner: 训练免修改的无损推理加速方案 为块因果连续扩散LM带来1.5×-4.94×解码提速
practical_value: '- 若业务侧使用扩散类LLM生成推荐文案、商品描述、Agent回复，可直接复用CD-Spec流水线，无需改模型即可拿到1.5×以上无损提速，降低推理成本

  - 自投机+热切换+轨迹缓存的设计思路可迁移到普通AR LLM的投机解码场景，块级KV缓存复用逻辑可进一步提升现有SpecDec效率

  - 硬件感知的边际成本门控方法可直接复用，根据GPU latency profiling动态调整投机深度，避免算力饱和反而降速，适配不同规格推理卡

  - 离散前缀匹配的轨迹继承思路可用于流式生成场景，提前启动下游推荐排序、商品检索任务，端到端降低用户等待时延'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
块因果连续扩散语言模型（CDLM）在推理、代码、指令遵循表现上优于同规模AR模型，但块间串行解码瓶颈严重：下一个块必须等上一个块完成全部T步降噪并提交KV后才能启动，单请求解码时GPU内存带宽利用率极低，32步Lafa-8B仅能达到4.9 tok/s；现有加速方案要么修改采样轨迹损失生成质量，要么仅能拿到<2×的小幅提速，且AR/离散扩散的投机解码方案无法直接适配CDLM的连续状态迭代逻辑。

### 方法关键点
- 利用CDLM块级离散token输出远早于连续状态收敛的特性，采用跨块自投机流水线，单轮前向同时计算当前块和多个未来块的降噪步骤，无需额外小模型生成草稿
- 设计mid-flight hot-swap机制，上游块输出更新时立刻重定向下游块的前缀条件，避免无效计算；新增bounded Vault缓存分离的部分轨迹，前缀回退时直接复用无需重跑
- 硬件感知的Auto-Roofline边际成本门控，启动时通过单卡latency profiling动态调整投机深度，避免块数过多导致GPU计算饱和反而降速
- 全程保留原生采样轨迹，算法层面无损，仅依赖块间条件仅通过离散token KV传递的原生特性，无需模型重训

### 关键实验
在4类CDLM（Lafa、LLaCO、Sigma）的6种配置、GSM8K/HumanEval/MBPP/IFEval 4个基准上测试，对比原生串行解码、DTV、NAT.-DTRV等优化基线，窄块（B=4）模型拿到2.32×-4.94×的提速，宽块（B=32）Sigma模型拿到1.50×-1.56×的提速，所有24组配置-基准对均优于基线，BF16精度下任务得分波动仅在±1pp以内。

最值得记住的一句话：块级离散输出早收敛的特性可以让跨块并行在完全不损失生成质量的前提下，大幅突破连续扩散模型的串行解码瓶颈。

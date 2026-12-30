---
title: 'Ruler-SI: Noise-Calibrated Adaptive Validation for Agent Self-Improvement'
title_zh: Ruler-SI：面向Agent自优化的噪声校准自适应验证框架
authors:
- Ziming Li
- Jiatan Huang
- Xiaoguang Guo
- Xiao-ming Wu
- Zehong Wang
- Yanfang Ye
- Chuxu Zhang
affiliations:
- University of Connecticut
- Nanyang Technological University
- University of Notre Dame
arxiv_id: '2612.43788'
url: https://arxiv.org/abs/2612.43788
pdf_url: https://arxiv.org/pdf/2612.43788
published: '2026-12-26'
collected: '2026-12-30'
category: Agent
direction: Agent自优化 · 自适应验证
tags:
- Agent
- Self-Improvement
- Adaptive Evaluation
- Noise Calibration
- Validation
one_liner: 可插拔的Agent自优化自适应验证框架，在持平效果前提下降低35%评估token消耗
practical_value: '- 做电商推荐prompt迭代、Agent工具链自优化时，可直接复用这套自适应评估逻辑，对明显优劣的候选提前终止评估，降低大模型调用成本

  - 评估不同版本的推荐策略/Agent效果时，用噪声归一化的得分差替代固定阈值，避免把评估噪声误判为真实效果提升

  - 多候选效果对比时，可采用LCB（下置信界）排序替代单纯均值排序，降低评估样本量少带来的排序误差

  - 框架为插件式设计，无需改动现有候选生成逻辑，可直接接入DSPy、Meta-Harness等主流Agent自优化pipeline'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
Agent自迭代过程中，评估噪声会导致难以区分真实提升和随机波动，现有固定预算/固定阈值的验证策略要么浪费算力，要么误判优质候选；不同模型、任务的评估噪声差异可达3倍以上，不同候选达成稳定决策需要的评估样本量最多差5倍，亟需自适应的验证方案平衡成本和决策可靠性。

### 方法关键点
- 噪声感知对比：将候选与基线的得分差除以标准误做归一化，消除不同任务/模型的噪声差异
- 自适应评估：分块执行评估，设置早期淘汰规则提前筛掉无潜力候选，用逻辑回归门控判断决策是否稳定，提前终止稳定对比，节省的预算分配给差异小的对比，通过共形风险控制校准停止阈值
- 不确定感知最终选择：用初始基线做统一参考，按得分LCB（下置信界）对候选排序，抵消不同候选评估样本量不均的误差

### 关键实验
覆盖4种Agent自优化器、4个基准任务（HotpotQA、HoVer、BFCL、WebShop）、2个骨干模型（Qwen3-14B、GPT-6 Luna），对比原验证策略、固定预算、GEPA等基线：
- 端到端自迭代中降低35%评估token，同时测试集效果与原策略持平
- 相同预算下，决策回放环节捕捉89%的潜在提升，比固定预算高21个百分点，比现有统计检验方法高至少31个百分点

### 核心结论
Agent自迭代的验证环节无需设置统一评估样本量与阈值，根据决策稳定性动态分配预算，可在不损失效果的前提下大幅降低评估成本。

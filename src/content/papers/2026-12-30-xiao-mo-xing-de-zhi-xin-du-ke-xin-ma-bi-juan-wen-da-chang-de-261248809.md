---
title: Can the Confidence of a Small Model Be Trusted? Comparing Confidence Estimators
  for Closed-Book QA
title_zh: 小模型的置信度可信吗？闭卷问答场景下的置信度估计器对比
authors:
- Robert Williams
affiliations:
- The University of Texas at Austin
arxiv_id: '2612.48809'
url: https://arxiv.org/abs/2612.48809
pdf_url: https://arxiv.org/pdf/2612.48809
published: '2026-12-30'
collected: '2026-12-31'
category: Eval
direction: 大模型评估 · 置信度估计
tags:
- Confidence Estimation
- Small LLM
- Closed-book QA
- Calibration
- ECE
- AUROC
one_liner: 对比闭卷QA场景下小模型多类置信度估计方法，验证采样一致性+全词匹配为最优方案
practical_value: '- 端侧Agent/小模型场景不要信任模型 verbalized 置信度，优先用采样一致性+全词匹配的方案，成本低效果好，无需额外模型

  - 生成式推荐/Query改写的结果校验可复用全词匹配的一致性校验逻辑，比NLI匹配成本低，效果无显著差异

  - 小模型选择性输出场景仅保留Top 50%置信度的结果即可大幅提升准确率，4B级模型可提升30个百分点左右，性价比极高

  - 不要给本来校准良好的离散置信度分数做Platt scaling，反而会降低校准效果，isotonic regression效果更稳定'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
端侧小模型部署日益普及，多数场景无大模型或搜索引擎可做结果校验，现有研究多针对大模型置信度展开，对小模型的置信度有效性、不同估计方案的效果差异缺乏系统性对比，明确低成本高收益的置信度方案能大幅提升端侧小模型的落地安全性。

### 方法关键点
- 测试集：952条去重后的闭卷TriviaQA测试集，另设489条校准集用于重校准拟合
- 测试模型：3个尺寸的本地部署Qwen3.5（2B/4B/9B），覆盖常见端侧模型规格
- 对比6类置信度估计器：verbalized置信度（baseline）、token概率几何平均、完整序列概率、3种匹配规则的采样一致性（精确匹配/全词包含/NLI双向蕴含）
- 后处理对比：Platt scaling、isotonic regression两种重校准方案，以及多信号逻辑回归融合器

### 关键结果
- verbalized置信度几乎无有效信号，所有模型ECE达0.37~0.68，AUROC仅0.59~0.67，接近随机排序
- 采样一致性+全词匹配为最优方案，所有模型尺寸下ECE仅0.041~0.055，AUROC达0.828~0.894，校准效果和排序能力均显著领先
- 仅保留Top 50%置信度的答案，4B模型准确率从46.7%提升至77.9%，9B模型从60.3%提升至91.2%
- NLI匹配仅能修复精确匹配的表面形式错误，效果和无额外成本的全词包含无显著差异

### 核心结论
小模型自报的置信度几乎不可信，无需额外模型的采样一致性+全词匹配是闭卷场景下性价比最高的置信度估计方案

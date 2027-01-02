---
title: 'Replay Boosting: Learning to Update Forecasts under Shared Shocks'
title_zh: 重放增强：共享冲击下的预测更新学习方法
authors:
- Zhiyan Wang
- Xinyi Xu
arxiv_id: '2612.49791'
url: https://arxiv.org/abs/2612.49791
pdf_url: https://arxiv.org/pdf/2612.49791
published: '2026-12-31'
collected: '2027-01-02'
category: Other
direction: 小样本面板时序预测增强
tags:
- Time-Series-Forecasting
- Panel-Data
- Small-Sample
- Boosting
- Tabular-Foundation-Model
one_liner: 提出重放增强框架，融合协方差滤波与表格大模型提升小样本面板预测精度
practical_value: '- 电商大促/季节等共享冲击场景的销量、流量预测可复用重放增强思路：先用协方差滤波做基础预测，再通过掩码历史样本学习误差修正项

  - 小样本时序预测场景可直接复用「传统统计滤波+表格大模型」融合架构，无需大量训练数据即可获得精度提升

  - 历史数据少的新类目/新站点预测任务可借鉴历史掩码构造样本的trick，降低对标注数据量的要求'
score: 7
source: arxiv-stat.ML
depth: abstract
---

**动机**：时序面板预测场景中常存在共享冲击（如大促、极端天气），且样本披露存在先后，小样本下传统滤波方法精度不足，纯大模型预测未利用冲击协方差先验，仍有优化空间。
**方法关键点**：1. 理论推导线性更新规则的最小最大风险界，量化先验规则的等效训练数据价值；2. 提出Replay Boosting框架：先基于协方差滤波输出基础预测，通过掩码历史真实值学习滤波误差修正项，预测周期临近时融合表格基础模型输出得到最终结果。
**关键结果**：在8个领域28个留验面板数据集上，相对TabICLv2降低归一化平方误差4.4%，相对TabPFN-3.5降低3.6%；使用全量训练历史时，降幅分别提升至6.7%、5.6%；仅20个训练周期时，单独滤波+重放树比SOTA表格模型误差高5.6%~8.2%，验证了融合架构的必要性。

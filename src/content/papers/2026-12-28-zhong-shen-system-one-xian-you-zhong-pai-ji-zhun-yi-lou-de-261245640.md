---
title: 'A Second Look at System One: What Reranking Benchmarks Miss'
title_zh: 重审System One：现有重排基准遗漏的评估偏差与修正框架
authors:
- Michael Iannelli
- Alan Ai
affiliations:
- Scrunch AI
arxiv_id: '2612.45640'
url: https://arxiv.org/abs/2612.45640
pdf_url: https://arxiv.org/pdf/2612.45640
published: '2026-12-28'
collected: '2026-12-30'
category: RecSys
direction: 检索重排 · 基准评估偏差修正
tags:
- reranking
- relevance judgement
- LLM-as-judge
- evaluation bias
- unjudged documents
one_liner: 揭示重排基准未标注样本带来的评估偏差，提出双维度验证的缺失标注修正框架
practical_value: '- 做检索/重排模型效果对比时，必须先统计各模型TopK结果的未标注样本占比，避免因标注池偏差误判模型优劣，比如电商搜索重排AB测时要优先校验新模型召回的冷门商品是否未被标注

  - 用LLM补全缺失标注时，不能只看标注准确率，要额外做「已知差值恢复实验」：隐藏部分已知标注模拟缺失场景，验证修正后的模型得分差是否符合真实值，避免过拟合标注分布

  - 决策类LLM做重排时，用预测的期望分数而非最大概率离散分数排序，可提升query内AUC 0.047-0.062，无需额外训练，仅改排序逻辑即可生效

  - 多跳检索/复杂query召回场景，把Prompt里的「relevant」改成「needed」（是否为推理必需信息），可提升完整链路召回率14.5个百分点，适合电商多属性搜索、导购Agent等场景'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有重排基准默认未标注样本为不相关，对召回更多未标注高相关样本的模型存在系统性不公，尤其相同参数规模的专用重排器与System One决策模型的效果对比偏差被显著放大，无法准确判断模型真实性能。
### 方法关键点
- 复现8B参数下Qwen3-Reranker-8B与决策模型Kev的对比实验，覆盖10个公开检索数据集，统计两模型Top10结果的未标注样本占比
- 设计无文本安慰剂基线：仅按样本是否出现在两模型Top10的分组，取同组已标注样本平均分数补全缺失标注，作为LLM补全方法的对照
- 提出双维度验证框架：分别验证补全标注的单样本预测准确率、隐藏已知标注后恢复模型真实得分差的准确率，避免单一指标误导
- 探索决策模型重排优化路径：对比离散分数/期望分数排序、不同Prompt wording对效果的影响
### 关键结果
- Kev的Top10未标注样本量是重排器的1.7倍，默认未标注为不相关时重排器在全部10个数据集上得分领先
- 校准后的双LLM标注面板仅缩小51%-58%的得分差，无文本安慰剂反而缩小76%-82%，但安慰剂恢复已知得分差的误差是LLM面板的8倍
- 用期望分数而非最大概率离散分数排序，可提升query内AUC 0.047-0.062；多跳检索场景将Prompt从「relevant」改为「needed」，完整链路召回率从58.7%提升至73.2%

**最值得记住的结论**：补全缺失标注时，得分差缩小幅度、单样本标注准确率都不能证明修正的准确性，必须同时验证对已知真实模型差距的恢复能力。

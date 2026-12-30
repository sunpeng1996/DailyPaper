---
title: 'Towards a Universal Sequence Embedding: A Multi-Domain, Multi-Task Benchmark
  for Self-Supervised Methods'
title_zh: 面向通用序列嵌入：自监督方法的多域多任务评测基准
authors:
- Egor Surkov
- Andrey Savochkin
- Grigorii Gulii
- Konstantin Sozykin
- Dmitry Osin
- Albert Bogdanov
- Aleksei Shestov
- Artem Sakhno
- Maksim Makarenko
- Andrey Savchenko
affiliations:
- Applied AI Institute, Moscow, Russia
- SB AI Lab, Moscow, Russia
arxiv_id: '2612.47169'
url: https://arxiv.org/abs/2612.47169
pdf_url: https://arxiv.org/pdf/2612.47169
published: '2026-12-29'
collected: '2026-12-30'
category: RecSys
direction: 自监督序列表征 · 多域多任务评测
tags:
- SSL
- Sequence Embedding
- Multi-Domain
- Multi-Task
- Benchmark
one_liner: 推出覆盖4域12数据集42任务的序列SSL基准，验证跨任务表征融合增益
practical_value: '- 不要仅靠SSL loss或无标注指标选择预训练checkpoint，需结合下游小样本验证，避免跨任务性能翻车

  - 多下游任务场景可尝试不同任务最优encoder的表征融合，无需升高嵌入维度即可提升平均性能

  - 跨域序列预训练选型可参考论文公开的7种SSL方法在42个任务上的评测结果，减少试错成本'
score: 7
source: arxiv-cs.LG
depth: abstract
---

### 动机
现有事件序列SSL基准多聚焦单域单任务，无法验证预训练encoder跨任务、跨域的泛用性，也无法公平对比不同SSL目标的实际效果。
### 方法关键点
推出覆盖4个领域、12个数据集、42个数据集-任务组合的通用序列嵌入评测基准；统一对7种主流SSL方法+2种无预训练基线做多目标超参搜索后开展公平评测；针对单任务最优encoder跨任务迁移效果差的问题，验证跨任务最优encoder表征融合方案的收益。
### 关键结果数字
1. 仅靠SSL loss或无标注指标无法可靠选出预训练最优checkpoint；2. 单任务最优encoder无法在其他下游任务上稳定保持最优表现；3. 部分encoder对的融合方案在4个任务上平均得分均高于单encoder，且未超过最大输入嵌入维度。

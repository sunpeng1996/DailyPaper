---
title: 'Presentation Moves the Judge, and Obscurity Is Not Novelty: Preregistered
  Tests of Language-Model Novelty Judges'
title_zh: 呈现形式干扰LLM评审、晦涩不等于新颖：LLM新颖性评审预注册测试
authors:
- Soroush Mehri
- Mehrdad Mehrbod
- Mojtaba Ebadi
- Maziar Gomrokchi
affiliations:
- Elementera AI
arxiv_id: '2612.45628'
url: https://arxiv.org/abs/2612.45628
pdf_url: https://arxiv.org/pdf/2612.45628
published: '2026-12-28'
collected: '2026-12-30'
category: Eval
direction: LLM评审 · 新颖性评估
tags:
- LLM-as-a-judge
- novelty_evaluation
- hallucination
- AIGC
- evaluation
one_liner: 通过十项预注册实验揭示LLM新颖性评审的适用边界与受表面线索干扰的缺陷
practical_value: '- 业务中使用LLM做UGC、商品卖点、生成式推荐文案的新颖性评审时，需先标准化待评审文本格式，去除置信区间、无意义精确数值等表面线索，避免误判

  - 不可直接复用现有LLM新颖性评审能力鉴别生成内容的真实性（如AI生成的商品效果数据、用户证言），需额外配套事实核验模块

  - 做生成式推荐的内容评估时，可复用强制选择配对的评审范式区分通用文案和个性化新颖文案，准确率可达92%以上'
score: 7
source: arxiv-cs.IR
depth: abstract
---

## 动机
当前LLM被广泛用于文本新颖性/原创性评审，但缺乏系统性可控实验验证其效果边界，无法确认其是否能区分「内容新颖」与「内容真实」。
## 方法关键点
基于构造的全网不存在的未公开真实量化结果数据集，开展10项预注册实验，对比不同评审范式、不同输入特征下的LLM新颖性评审表现。
## 关键结果数字
1. 表面特征匹配时，强制选择配对评审区分通用内容与真实新颖内容的准确率最高可达92.7%；
2. 给内容添加无实际意义的两位小数、95%置信区间等格式线索，LLM判定内容为新颖的比例从60%提升至95%；
3. 现有LLM新颖性评审完全无法区分真实新颖内容与捏造的晦涩内容，真实vs捏造分类AUC仅0.3276，仅能完成「区分通用与新颖」的任务，不具备真伪鉴别能力。

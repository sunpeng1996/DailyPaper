---
title: 'The Universal Alphabet: LLMs'' Solution to Multilinguality'
title_zh: 通用字母表：大语言模型的多语言处理解决方案
authors:
- Aadi Palnitkar
affiliations:
- University of Maryland, College Park
arxiv_id: '2612.50743'
url: https://arxiv.org/abs/2612.50743
pdf_url: https://arxiv.org/pdf/2612.50743
published: '2026-12-31'
collected: '2027-01-02'
category: LLM
direction: 大语言模型 · 多语言表征学习
tags:
- LLM
- Multilingual
- Representation Learning
- Pretraining
- Low-resource Language
one_liner: 通过字符替换实验揭示LLM跨书写系统通用字母表示的形成规律与配对数据的作用
practical_value: '- 做多语言跨境电商LLM应用时，优先选择经跨语言配对数据训练的基座，可大幅降低多语言语义对齐成本

  - 小参数多语言垂域模型训练时，加入同文本跨书写系统配对数据，可快速获得跨语字符级共享表示，提升低资源语言任务效果

  - 跨语言搜索/推荐的query理解模块，可复用该研究的字符级表征对齐方法，优化小语种query的语义匹配精度'
score: 7
source: arxiv-cs.CL
depth: abstract
---

### 动机
当前SOTA LLM在多语言基准表现优异，但跨不同书写系统的底层表征共享机制尚不明确，理解该机制对低资源语言业务落地有重要价值

### 方法关键点
1. 设计字符替换探测实验：将输入词的首个字符隐状态替换为同/跨书写系统的对应字符隐状态，观测模型输出是否匹配替换字符
2. 跟踪不同训练步数的多款7B参数模型的跨字符表征相似度，同时对比34M-104M小模型有无跨语配对数据的训练效果差异

### 关键结果数字
训练初期OLMo 3 7B同书写系统字符替换成功率43%，跨书写系统仅5%；训练后期3款7B模型跨书写系统替换成功率均超90%；仅使用跨语配对数据训练的小模型可稳定形成通用字母表表示

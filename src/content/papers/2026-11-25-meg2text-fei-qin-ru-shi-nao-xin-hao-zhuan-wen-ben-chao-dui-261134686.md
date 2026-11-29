---
title: 'Technical Report MEG2text: Beyond Alignment in Non-Invasive Brain-to-Text'
title_zh: MEG2text：非侵入式脑信号转文本超对齐解码技术报告
authors:
- Yiqian Yang
- Yiqun Duan
affiliations:
- Uploading Inc
arxiv_id: '2611.34686'
url: https://arxiv.org/abs/2611.34686
pdf_url: https://arxiv.org/pdf/2611.34686
published: '2026-11-25'
collected: '2026-11-29'
category: Other
direction: 非侵入式脑信号转文本解码优化
tags:
- Brain-to-Text
- MEG
- Decoding
- Alignment
- LM Fusion
one_liner: 提出融合类平衡读头、LM融合的MEG转文本系统，较SOTA提升16.92pp
practical_value: 主要是学术贡献，聚焦脑信号转文本领域，电商/推荐/Agent业务可借鉴点有限
score: 4
source: arxiv-cs.CL
depth: abstract
---

### 动机
非侵入式脑信号转文本核心挑战是将已对齐的脑-语言表征转化为准确词预测，现有基线仅靠特征相似度匹配，大量高区分度词无法进入排序头部。
### 方法关键点
1. 采用校正后的训练评估流程，保留脑-文本对齐模块获取表征
2. 新增类平衡可学习词读头，替代传统的表征相似度匹配规则
3. 解码阶段融合目标词的语言模型得分，优化候选排序结果
### 关键结果
LibriBrain100词排序任务Top-10平均平衡准确率达64.12%，跨4个语料较SOTA基线MEG-XL提升16.92个百分点；控制实验表明解码规则优化可在不改动表征的前提下显著提升效果

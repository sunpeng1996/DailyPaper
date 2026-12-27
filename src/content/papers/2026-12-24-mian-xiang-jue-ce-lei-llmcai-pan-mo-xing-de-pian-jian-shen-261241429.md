---
title: Auditing LLM-as-a-Judge Biases in Decision Models
title_zh: 面向决策类LLM裁判模型的偏见审计研究
authors:
- Wanqiong Deng
- Zixiang Xu
- Yue Zhao
affiliations:
- University of Southern California
arxiv_id: '2612.41429'
url: https://arxiv.org/abs/2612.41429
pdf_url: https://arxiv.org/pdf/2612.41429
published: '2026-12-24'
collected: '2026-12-27'
category: Eval
direction: LLM裁判模型 · 偏见评估审计
tags:
- LLM-as-a-Judge
- Bias Audit
- Decision Model
- Evaluation
- DECIBEL
one_liner: 审计20个决策类LLM裁判模型的7类偏见，量化训练对偏见的影响并开源DECIBEL审计工具
practical_value: '- 做LLM裁判类业务（如内容审核、推荐结果质量打分、Agent决策判优）时，必须优先审计答案顺序、权威信息偏好两类高残留偏见，避免阈值决策出错

  - 基于基座微调的决策模型，需单独做偏见审计，即使同基座的不同微调模型偏见差异也极大，不能复用同基座的偏见校验结论

  - 金融/电商合规类判分场景，需额外审计权威信息误导对准确率的影响，该场景下权威背书错误选项会导致准确率下降26pct'
score: 7
source: arxiv-cs.CL
depth: abstract
---

### 动机
基于生成式LLM微调的决策类裁判模型直接输出选项概率驱动阈值决策，可能继承基座的位置、权威、自生成内容偏好等偏见，但现有研究未量化训练对这类偏见的影响，缺乏统一审计框架。
### 方法关键点
审计20个决策模型的7类偏见，对比19个开源权重模型与其基座的偏见差异；针对6类偏见测试单细节变动前后的选项概率变化，针对基座偏好测试模型对盲选配对的基座生成答案与无关模型答案的偏好；开源DECIBEL审计数据集与工具。
### 关键结果数字
决策模型普遍偏好首个开放域答案、服从权威表述、偏好自身基座生成的答案；金融问题场景下权威背书错误选项会让准确率从79%降至53%；微调训练可降低所有偏见的影响，但答案顺序、权威偏好残留最高；同基座不同微调模型偏见差异极大，上线前必须单独审计。

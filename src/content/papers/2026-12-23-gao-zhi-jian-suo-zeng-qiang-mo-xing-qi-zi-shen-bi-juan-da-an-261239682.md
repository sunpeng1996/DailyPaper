---
title: The Hidden Cost of Telling a Retrieval-Augmented Model Its Own Answer
title_zh: 告知检索增强模型其自身闭卷答案的隐性代价
authors:
- Talal Ashraf Butt
- Muhammad Iqbal
affiliations:
- Higher Colleges of Technology, United Arab Emirates
arxiv_id: '2612.39682'
url: https://arxiv.org/abs/2612.39682
pdf_url: https://arxiv.org/pdf/2612.39682
published: '2026-12-23'
collected: '2026-12-26'
category: RAG
direction: RAG攻防 · 检索鲁棒性评估
tags:
- RAG
- Retrieval Poisoning
- LLM Evaluation
- Knowledge Conflict
- Robustness
one_liner: 揭示RAG注入模型自身闭卷答案的攻防权衡，给出部署侧盈亏平衡评估方法
practical_value: '- 部署RAG防御时不要盲目加「注入模型自身闭卷答案」的trick，先统计业务场景的未知query占比：若长尾、时效性query（如电商新货、实时活动）占比高，该trick反而会拉低整体效果

  - RAG效果评估必须拆分模型已知/未知query的准确率，不要只看整体平均：平均指标会稀释未知query的效果损失，而电商/搜索推荐场景多数长尾query属于模型未知范畴，单独评估这部分更贴合业务实际

  - 若业务面临检索语料投毒风险，可先在当前部署的LLM上跑小样本测试计算盈亏平衡投毒率c*，当实际语料投毒率高于c*时再开启自身答案防御，效果优于通用固定阈值

  - 不同LLM对自身答案的信任度、对来源标签的敏感度差异极大，不要直接复用其他基座的防御配置，必须在自有业务数据集上做AB测试适配'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有针对RAG检索投毒的防御方案普遍采用「在prompt中注入模型自身闭卷答案」的策略，过往评估仅报告全量query的平均准确率，掩盖了该策略对模型无法回答的未知query的效果损伤，无法指导实际部署时的收益判断。
### 方法关键点
- 首先对query分层：通过3次闭卷采样将query分为三类，3次全对为已知问题，3次全错为未知问题，其余为部分已知
- 控制检索语料的投毒率c（取值0~1，对应0%~100%的检索段落被注入错误答案），对比加/不加自身答案prompt的准确率差异
- 定义两个核心指标：rescue（全投毒场景下已知问题的准确率提升）、cost（全干净语料场景下未知问题的准确率下降），并结合业务未知query占比计算盈亏平衡投毒率c*
- 测试覆盖10款1B~70B参数量的开源指令微调LLM，包含qwen、llama、phi、gemma四个主流系列
### 关键结果
- 全投毒场景下，9款模型的已知问题准确率提升幅度为0.09~0.43
- 全干净语料场景下，7款模型的未知问题准确率下降幅度为0.04~0.16，而全量query平均准确率仅显示下降0.02~0.11，损失被严重稀释
- 基于单模型测得的c*预测新数据集的防御收益，准确率达91%（161/177），优于固定0.5阈值的84%（149/177），跨模型复用c*无额外收益
### 核心结论
任何依赖模型自身知识的RAG防御都存在已知/未知问题的效果权衡，不要用整体平均准确率做评估，必须结合业务的未知query占比和语料投毒风险做决策

---
title: 'Right Paper, Wrong Answer: Evidence Use and Computational Intelligence in
  Scientific Question Answering'
title_zh: 科学问答中检索到正确文献仍答错的证据利用优化与验证
authors:
- Vanessander De Matos Muinge
- Ufuk Tanrıverdi
- Maula Ahmad Syakur
affiliations:
- Hacettepe University, Türkiye
arxiv_id: '2612.38531'
url: https://arxiv.org/abs/2612.38531
pdf_url: https://arxiv.org/pdf/2612.38531
published: '2026-12-23'
collected: '2026-12-27'
category: RAG
direction: RAG证据利用优化 计算智能方法验证
tags:
- RAG
- Evidence Utilization
- LoRA
- Genetic Algorithm
- Scientific QA
- Fuzzy Aggregation
one_liner: 面向固定模型科学问答优化证据利用逻辑进入Top20，验证4类计算智能方法失效原因
practical_value: '- RAG检索阶段可新增聚焦门控逻辑：若query指定特定商品/文档，仅当对应内容的检索片段进入Top结果时才分配更高上下文权重，避免仅名称匹配导致的误召回，适合电商搜指定商品、Agent查特定知识库场景

  - 上下文组织优先保留原文档/商品详情页的天然顺序，不要盲目按检索相关性倒序排列，避免破坏内容逻辑降低LLM理解准确率

  - 复杂算法上线前先验证核心假设：比如多结果聚合先确认候选结果分歧率、置信度选答先验证置信度与准确率的相关性，避免无效投入

  - LLM微调优先使用模型自身输出的正确样本训练，不要盲目依赖第三方生成的标注数据，避免仅学到回答格式未掌握核心推理逻辑'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
RAG系统普遍存在已检索到正确参考资料、但LLM仍输出错误答案的问题；IEEE CIS科学问答挑战要求所有队伍使用固定模型Olmo-3.1-32B-Instruct，作者团队错误审计发现70%以上错误回答的对应证据已存在于prompt中，核心矛盾是证据利用能力不足而非检索能力不足。
### 方法关键点
- 检索链路：BM25关键词搜索+BGE语义搜索，RRF融合结果后用交叉编码器重排，预先修复PDF符号解析错误，切分为1000字符块
- 聚焦门控：若query指定特定文献，仅当该文献的检索片段进入Top30时才分配最多55%的上下文权重，避免仅名称匹配导致的聚焦错误
- 上下文与prompt优化：检索片段按所属文献的页码顺序排列，仅使用2句极简starter prompt，移除多余的推理引导、拒答规则等内容
- 针对4类计算智能方法逐一验证核心假设：模糊聚合、Choquet积分置信度选答、遗传算法调检索参数、LoRA微调
### 关键结果
实验基于604篇IFMIF-DONES工程、AI领域论文，基线为传统检索+复杂引导prompt的方案：
1. 提交系统公开测试集得分64.76，进入最终排名Top20，推理速度提升9%
2. 所有计算智能方法均未带来显著收益：模糊聚合的决策59%受回答顺序影响，遗传算法调参在验证集掉点2.8个百分点，LoRA微调仅学会缩短回答长度未提升证据利用能力
3. LLM自动评分存在4.4%的噪声，会掩盖10个百分点以下的小收益，小样本测试的小幅度提升可信度极低
> 最值得记住的一句话：Evidence in view is not evidence used

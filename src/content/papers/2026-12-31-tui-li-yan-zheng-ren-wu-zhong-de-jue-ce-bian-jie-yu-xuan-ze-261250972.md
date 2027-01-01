---
title: Decision Boundaries and Selective Risk in Reasoning Verification
title_zh: 推理验证任务中的决策边界与选择风险研究
authors:
- Haitian Zhong
- Ziyang Xu
affiliations:
- 中国科学院自动化研究所
- 中关村实验室
- 香港中文大学数学系
arxiv_id: '2612.50972'
url: https://arxiv.org/abs/2612.50972
pdf_url: https://arxiv.org/pdf/2612.50972
published: '2026-12-31'
collected: '2027-01-01'
category: Reasoning
direction: LLM推理验证 · 选择风险优化
tags:
- Reasoning Verification
- Selective Risk
- Decision Boundary
- AURC
- Process Reward Model
one_liner: 揭示推理验证器阈值偏移的风险规律，证明重排序贡献AURC降低的79.5%-98.3%
practical_value: '- 做Agent推理验证、生成内容审核时，可采用双尾置信度排序策略：优先审核阈值附近样本，直接采信高低分两端样本，固定预算下大幅降低错误率

  - 优化推荐/广告的打分、Reward类模型时，不要仅关注AUROC等排序指标，阈值调优的ROI远高于模型结构迭代，重排序效应贡献了70%+的风险降低收益

  - 做多步验证类模型（如PRM）时，避免盲目添加长度惩罚项，实验证明log长度修正会同时降低判决准确率和排序质量'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有推理验证、打分类模型的评估通常仅关注AUROC等排序指标，忽略决策阈值选择对实际业务风险的影响：哪怕模型能将所有正确样本排在错误样本前，若阈值落在正确样本区间内，也会导致高置信正确样本被误拒，固定审核/运营预算下的实际错误率远高于预期，亟需明确阈值偏移对选择风险的量化影响规律。
### 方法关键点
- 提出双尾置信度排序策略：按样本得分距离决策阈值的距离排序，优先审核阈值附近样本，高低分两端样本直接采信
- 理论推导阈值偏移的两类影响：判决错误带来的AURC（风险-覆盖率曲线下面积）增量为偏移量的三次方，重排序效应带来的AURC变化为偏移量的线性关系，偏移量较小时重排序效应占绝对主导
- 采用Shapley分解将AURC变化拆分为重排序贡献、判决贡献，分离两类因素的影响
- 实验基于Qwen3.5-9B、Gemma-4-12B-it，用LoRA微调ORM（结果奖励模型）、PRM（过程奖励模型），在GSM8K、MATH、OlympiadBench三个推理数据集上验证
### 关键结果
- 重排序效应占ORM模型AURC降低的79.5%~98.3%，是阈值调优收益的核心来源
- 用1024条PRM800K数据训练PRM后，Gemma的最小步AUROC提升+0.1402，Qwen提升+0.0118，调优阈值仍能进一步降低两类模型的选择风险
- 加入log长度惩罚项会使Qwen准确率从81.9%降至77.2%，Gemma从79.6%降至65.0%，无正向收益
### 核心结论
评估验证/打分类模型时不能只看排序指标，必须结合实际业务的预算/覆盖率要求，报告对应阈值下的保留错误和选择风险。

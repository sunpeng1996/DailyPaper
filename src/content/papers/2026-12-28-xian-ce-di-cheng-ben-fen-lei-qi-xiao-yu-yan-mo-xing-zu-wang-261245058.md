---
title: 'Measure the Cheap Classifier First: When Does a Mesh of Small Language Models
  Pay Off?'
title_zh: 先测低成本分类器：小语言模型组网的适用场景分析
authors:
- Vivek Kumar Singh
affiliations:
- Independent Researcher, McKinney, TX, USA
arxiv_id: '2612.45058'
url: https://arxiv.org/abs/2612.45058
pdf_url: https://arxiv.org/pdf/2612.45058
published: '2026-12-28'
collected: '2026-12-29'
category: LLM
direction: LLM级联路由 · 成本收益分析
tags:
- Model Routing
- Model Cascade
- Small Language Model
- Cost Benefit
- Text Classification
one_liner: 通过三类分类任务实验给出小语言模型组网的适用边界与前置校验清单
practical_value: '- 做用户意图识别、商品类目打标等LLM分类任务时，优先上线TF-IDF+LR等低成本基线，千级标注量下基线效果不输SLM/LLM级联，推理成本仅为7B模型的1/160

  - 级联路由上线前先计算强模型的错误修复率：只有当强模型能修复至少30%的基线错误时，额外推理成本才能被收益覆盖，否则级联无价值

  - 小样本分类场景下，优先测试纯RAG（召回Top20相似标注样本喂给LLM）的基线，效果不输「召回候选标签+LLM排序」的复杂架构，开发成本更低

  - 级联路由需加前置异常文本过滤，恶意输入可轻易将推理成本抬升700%以上，直接侵蚀成本收益'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
小语言模型（SLM）级联、路由等组网方案被广泛宣传能降本提效，但缺乏落地场景下的收益校验，大量业务盲目堆大模型导致推理成本过高、收益不及预期，需要明确不同标注量、任务类型下SLM组网的成本收益边界，避免无效架构投入。

### 方法关键点
- 设计三类组网形态：路由（单节点分配请求）、级联（低成本节点高置信度直接返回，否则升级到强模型）、协作（低成本排序器输出短标签候选，再交由LLM选择）
- 以TF-IDF+多分类逻辑回归作为低成本基线节点，对比LoRA微调的0.6B SLM、无微调的7B/8B强SLM的效果
- 定义 reward = 准确率 - 0.3 × 消耗成本 作为核心收益指标，同时测试路由抗攻击能力、带守护集的持续训练效果

### 关键结果
在银行意图识别、CVE漏洞分类、许可证分类三类任务上的实验显示：
- 千级标注量场景下，TF-IDF基线准确率比级联组网仅低0.006，推理成本仅为7B模型的1/160，级联架构完全无收益
- 300条以内小样本场景下，「MiniLM编码器输出Top5候选标签+7B选择」比单编码器准确率提升4.2%，但推理成本抬升160倍，且纯RAG召回相似样本喂给7B的基线就能达到相同准确率
- 无微调的7B/8B强模型仅能修复32%~44%的低成本基线错误，远达不到覆盖推理成本的阈值

最值得记住的一句话：做LLM相关分类系统时永远先测TF-IDF、LR等最简单的低成本基线，不要盲目堆模型级联架构，90%以上的工业场景下基线已经够用。

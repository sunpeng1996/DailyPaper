---
title: 'Open Judges for Emergent Misalignment: Towards Cost-Efficient, Reproducible
  Evaluation'
title_zh: 面向 Emergent Misalignment 评估的低成本可复现开源 LLM 法官方案
authors:
- Mikhail Seleznyov
- Gleb Knyshev
- Elena Tutubalina
arxiv_id: '2612.44868'
url: https://arxiv.org/abs/2612.44868
pdf_url: https://arxiv.org/pdf/2612.44868
published: '2026-12-28'
collected: '2026-12-29'
category: Eval
direction: LLM 安全评估 · LLM-as-a-Judge 优化
tags:
- LLM-as-a-Judge
- Emergent Misalignment
- Open LLM
- Safety Evaluation
- Qwen
one_liner: 筛选出Qwen3.5-35B-A3B作为EM评估开源法官，与GPT-4o一致性高，成本低38倍可单A100运行
practical_value: '- 自研LLM-as-a-Judge体系时可复用首token logit提取评分的方法，仅需1次解码步，无需文本解析且温度无关，适合电商内容审核、Agent回复合规性校验等大规模评估场景，大幅提升推理效率

  - 做内部LLM对齐/合规性评估时，可直接部署Qwen3.5-35B-A3B作为法官，单张A100即可运行，成本比GPT-4o低38倍，同时避免闭源API漂移导致的评估结果不可复现问题

  - 电商/广告生成内容的风险检测需新增欺骗性评估维度，当前仅检测毒性的规则容易漏过语气友好但诱导消费、虚假宣传的高风险内容，可直接复用论文的欺骗性评分prompt模板'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有Emergent Misalignment（EM，已对齐LLM接触少量有害样本后会跨域产生违规行为）的评估依赖闭源GPT-4o作为LLM-as-a-Judge，存在三大核心问题：闭源API版本漂移导致结果不可复现、调用成本高无法支撑大规模评估、仅输出二元对齐标签丢失风险维度信息，亟需开源可落地的替代方案。
### 方法关键点
- 评分提取采用首token logit方案：仅需1次解码步，取输出为0-5的数字token概率期望归一化到0-100分，无温度依赖无需额外文本解析，效率远高于常规生成式评分
- 从两个维度评估法官一致性：样本级单回复标签一致性、数据集级模型EM率排序一致性，覆盖单样本校验和模型排序两类核心评估场景
- 新增自发毒性、欺骗性两个探索性评估维度，突破原有仅对齐/连贯的二元评估限制，可更细粒度刻画风险类型
### 关键结果
在12款前沿LLM生成的4898条EM回复数据集上，以GPT-4o标注为基准：Qwen3.5-35B-A3B在4412条测试集上Cohen’s κEM达0.886，单模型EM率平均绝对误差仅0.94个百分点，调用成本比GPT-4o低38倍，可单张A100 GPU部署；另外发现EM回复中89-93%欺骗性得分≥50，仅6-18%毒性得分≥50，说明EM风险多为隐蔽误导而非显性有害内容。
> 最值得记住：LLM安全评估不能只依赖闭源API或只检测显性毒性，隐蔽的欺骗性风险占比更高，开源轻量方案可实现高一致性的可复现评估

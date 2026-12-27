---
title: Language Models as Observers of Their Own Bias
title_zh: 大语言模型并不具备对自身偏见的特权内省能力
authors:
- Emilio Ferrara
affiliations:
- University of Southern California
arxiv_id: '2612.34280'
url: https://arxiv.org/abs/2612.34280
pdf_url: https://arxiv.org/pdf/2612.34280
published: '2026-12-20'
collected: '2026-12-27'
category: LLM
direction: 大语言模型 · 偏见检测与自我认知
tags:
- LLM Bias
- Introspection
- Self-Report
- LoRA
- Activation Steering
- Bias Audit
one_liner: 通过多系列对比实验验证LLM的偏见自我报告源于通用角色模拟而非专属内省能力
practical_value: '- 做电商/广告推荐的合规性校验时，不要完全信任LLM的自我合规报告，必须搭配外部标注的偏见测试集做行为验证，避免漏判违规内容

  - 设计Agent的自我反思模块时，不要依赖Agent的第一人称自我报告校验行为合理性，优先用第三方规则引擎或同级别模型做外部评审，准确率更高

  - 做LLM对齐微调时，可通过第三人称提问（问“通用助手会怎么回答”）快速校验对齐效果，LoRA植入的行为偏差会同步体现在一/三人称报告中，不用每次跑全量行为测试'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
当前LLM偏见审计成本极高，需要对输出做大量采样+人工/外部模型标注，行业普遍尝试通过让LLM自我报告偏见来降本，但该方案的底层假设（LLM能感知自身行为倾向）从未被严谨验证，可能存在合规风险。

### 方法关键点
- 测试3个主流开源LLM系列（Qwen3.6-27B、Gemma-4-31B、Mistral Small 3.2）共10个版本（含7个量化版本）
- 两套偏见数据集：160条CEB刻板印象续写prompt、400条无标注BBQ偏见问答样本
- 对比范式：对比第一人称自我报告（SELF）、第三人称通用助手报告（OTHER）、跨模型外部观察者报告的预测准确率，搭配激活引导、54组LoRA偏见植入实验验证因果性

### 关键结果
- 加入SELF报告对偏见行为预测的增益上限不超过0.08，远低于真实行为Oracle的0.15-0.45增益；对拒答行为的增益最多0.03
- 激活引导让Qwen的偏见率变化42.3个百分点，LoRA植入的偏见轴从隐状态解码准确率达83-85%，但SELF和OTHER报告同步变化，无显著差异
- Qwen的SELF报告在BBQ上比OTHER高0.064的优势，可同等迁移到Mistral（+0.057）和Gemma（+0.107），完全无模型专属特性

### 核心结论
LLM的自我报告本质是对通用助手角色的模拟投射，而非对自身内部状态的内省，所有依赖自我报告的偏见审计、自我反思方案都必须搭配外部行为测试作为金标准。

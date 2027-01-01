---
title: Failed Jailbreaks Can Still Break Your LLM
title_zh: 越狱失败仍会损害大语言模型的后续交互性能
authors:
- Chengzhi Martin Hu
- Yan Scholten
- Stephan Günnemann
- Leo Schwinn
affiliations:
- Helmholtz AI
- Technical University of Munich
- Munich Center for Machine Learning (MCML)
- ELLIS
arxiv_id: '2612.49454'
url: https://arxiv.org/abs/2612.49454
pdf_url: https://arxiv.org/pdf/2612.49454
published: '2026-12-30'
collected: '2027-01-01'
category: LLM
direction: 大语言模型安全 · 失败越狱攻击后效
tags:
- Jailbreak
- LLM Safety
- Adversarial Attack
- Multi-turn Conversation
- Alignment
one_liner: 首次系统证实失败的越狱攻击会显著损害LLM后续多轮无关任务的性能
practical_value: '- 电商客服/导购Agent接入外部输入时，一旦检测到疑似越狱攻击（哪怕模型已拒绝），必须主动清空上下文或重置对话，不得保留攻击相关KV
  cache，避免后续正常交互的回答质量、合规性下降

  - 做LLM驱动的推荐系统安全评估时，不能仅测试单轮攻击是否被拒绝，需补充多轮后效测试：验证失败攻击后，后续商品推荐、问答导购的准确率、合规性是否符合要求

  - 若部署的LLM Agent使用对话摘要压缩长上下文，需额外测试摘要是否残留攻击后效：小模型（如Llama-3-8B）的摘要会放大攻击影响，该场景下直接删除攻击上下文比摘要压缩更可靠'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有LLM安全评估仅判断越狱攻击的即时结果，默认模型拒绝攻击就等于无安全风险，但Agent/多轮对话场景下，失败攻击的内容仍会留在上下文窗口，其对后续正常交互的负面影响完全未被研究；电商/推荐类Agent常接入不可信外部输入（用户评论、第三方网页），该风险会直接影响业务可用性与合规性。

### 方法关键点
- 测试7款主流LLM（Llama-3-8B、Qwen3/3.5、Gemma3/4、Muse-30B、DeepSeek-V4.1），覆盖DAN persona攻击、PAIR黑盒优化攻击、GCG白盒后缀攻击三类越狱手段与普通有害请求
- 两阶段评估范式：先构造攻击交互（仅保留模型明确拒绝的失败攻击样本），再在同一上下文下测试后续无关任务的性能，与全良性上下文的基线做对比
- 用三类指标量化后效：答案显著变化的问题占比、得分分布KL散度、性能相对变化率

### 关键结果
- 良性上下文切换仅导致2.6%~3.5%的问题答案变化，失败攻击最高使77%的后续问题答案发生显著改变，平均性能最高下降26%
- 攻击后效可跨最多8轮正常对话仍然留存，DAN类persona攻击的后效留存率达85%；仅删除攻击上下文可消除大部分后效，对话摘要压缩无法消除甚至会放大小模型的后效
- 攻击成功与否和后效强度无相关性，失败攻击带来的性能下降幅度与成功攻击相当

最值得记住的结论：大语言模型拒绝越狱攻击不代表风险消除，未清理的攻击上下文会持续损害后续交互性能，安全评估必须覆盖多轮后效。

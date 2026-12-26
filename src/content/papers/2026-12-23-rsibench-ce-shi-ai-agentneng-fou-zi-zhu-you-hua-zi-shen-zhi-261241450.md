---
title: 'RSIBench: Can AI Agents Improve Their Own Harnesses?'
title_zh: RSIBench：测试AI Agent能否自主优化自身执行Harness的基准
authors:
- Yuxuan Zhang
- Haoxiang Cao
- Weicheng Gu
- Weichu Xie
- Hao Zhang
- Yiwen Xie
- Zhishang Xiang
- Junwen Miao
- Dingjie Song
- Zining Huang
affiliations:
- University of British Columbia
- Vector Institute
- University of Waterloo
- Carnegie Mellon University
- Google
arxiv_id: '2612.41450'
url: https://arxiv.org/abs/2612.41450
pdf_url: https://arxiv.org/pdf/2612.41450
published: '2026-12-23'
collected: '2026-12-26'
category: Agent
direction: Agent 自迭代Harness优化基准构建
tags:
- Recursive Self-Improvement
- Agent Harness
- Benchmark
- LLM Agent
- Cross-domain Transfer
one_liner: 提出覆盖4领域100任务的RSIBench基准，验证固定权重LLM可通过优化Harness实现自提升
practical_value: '- 业务落地定制化Agent时可优先不改动模型权重，通过迭代Harness（提示词模板、工具调用逻辑、结果校验规则、上下文管理策略）提升效果，成本远低于LoRA微调或模型升级

  - Harness优化优先修改执行控制模块（任务重试、结果强校验、上下文分片），比纯Prompt修改的泛化性更稳定，可降低OOD场景下的效果下降风险

  - 跨场景复用Harness必须做小流量验证：同一份Harness在不同模型、不同业务域的效果差异极大，甚至可能出现负向收益

  - 迭代Harness可复用论文的准入规则：新Harness需满足训练任务平均得分提升、至少2个任务变好、无严重负向回归，再上线验证'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
递归自提升（RSI）是AI能力跃迁的核心潜在路径，当前LLM Agent的任务表现高度依赖Harness（管控上下文输入、工具调用、子任务调度、结果校验的整套软件栈），但现有研究未验证Agent能否使用自己迭代出的Harness开展后续优化，也未明确这类优化是否能泛化到未见过的任务，缺乏统一的评测基准。
### 方法关键点
- 基准包含100个带自动校验器的任务，覆盖Terminal、环境学习、软件工程、科学计算4个领域，均匀拆分50个训练任务、50个held-out测试任务
- 固定LLM权重，Agent可修改开源Pi Harness的18个可编辑模块（含提示词、Agent控制流、工具Runtime、技能库等）
- 迭代准入规则：新Harness仅在满足「训练任务平均得分提升、至少2个任务效果变好、无已解决任务严重负向回归」时才会被继承，用于下一轮的任务执行与迭代
- 核心评测指标为RSI lift：5轮迭代后最终Harness在held-out任务的得分减去初始Harness的得分
### 关键结果
- 测试7款主流大模型，所有模型均获得正的RSI lift，Claude Opus 5最高达+8.33pp，单领域最高提升可达12.5pp
- 执行控制类Harness修改的泛化性远好于纯Prompt修改：9组仅修改执行模块的实验平均提升+8.14pp，6组仅修改Prompt的实验平均仅提升+1.87pp
- 跨域Harness迁移效果高度依赖模型：同一份在SWE域训练的Harness，对Claude Opus 5的Science域效果提升16.67pp，对GPT-5.5却下降2.78pp
### 核心结论
固定模型权重下优化Harness是低成本提升Agent效果的可行路径，但优化收益与模型强相关，必须做OOD任务验证才能避免泛化失效

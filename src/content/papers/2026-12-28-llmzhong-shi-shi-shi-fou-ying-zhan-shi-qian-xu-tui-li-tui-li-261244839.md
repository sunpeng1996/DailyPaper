---
title: 'Showing the Reasoning Hinders Correction: What a Language Model Should See
  When It Retries'
title_zh: LLM重试时是否应展示前序推理：推理内容阻碍纠错的实证研究
authors:
- Yiderigun Borjigin
- Christian J. Cyron
- Roland Aydin
affiliations:
- Saarland University
- Hamburg University of Technology
- Helmholtz-Zentrum Hereon
- German Research Center for Artificial Intelligence (DFKI)
arxiv_id: '2612.44839'
url: https://arxiv.org/abs/2612.44839
pdf_url: https://arxiv.org/pdf/2612.44839
published: '2026-12-28'
collected: '2026-12-29'
category: Reasoning
direction: LLM自修正 · 重试Prompt设计
tags:
- Self-Correction
- Prompt Engineering
- Chain-of-Thought
- LLM Reasoning
- Agent Loop
one_liner: 实证发现LLM重试时展示前序推理会将错误修正率从27%降至8%，仅返回最终结果+错误提示效果最优
practical_value: '- 搭建Agent自纠错、LLM结果校验重试链路时，重试Prompt不要携带前序Chain-of-Thought推理内容，仅保留最终结果+错误提示，可将错误修正率提升近2倍，适配电商客服应答纠错、搜索Query理解纠错等场景

  - 若业务场景下验证器的准确率低于75%（即超过25%的正确结果会被误判为错误），可在重试Prompt中保留推理内容，将正确结果的保留率从82%提升至90%，降低误判损失

  - 多轮对话Agent、生成式推荐的LLM推理链路中，默认不要在聊天历史中保留前序轮次的推理内容，避免后续生成被错误推理锚定，提升输出稳定性'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前LLM自修正、Agent迭代、代码生成重试等场景中，普遍需要基于验证器的判断让模型重新生成结果，但业界对重试Prompt是否需要包含前序尝试的推理过程没有统一共识：推理过程既可能帮助模型定位错误，也可能锚定原有错误思路，亟需明确的实证结论指导工程实践。
### 方法关键点
- 严格控制变量实验，仅修改重试Prompt中包含的前序尝试内容，设置空重试、仅错误提示、仅答案+提示、最终响应+提示、完整推理+提示、异问题推理替换、无关文本替换等多组对照
- 测试4款带原生thinking能力的开源推理模型、3款非推理模型，覆盖7B到120B参数规模
- 核心评估指标拆分：错误尝试的修正率（越高越好）、正确尝试被误判后的保留率（越高越好）
### 关键实验
实验在997道标注准确的问题集上开展，包含333道竞赛数学题、384道研究生难度选择题、280道逻辑谜题：
1. 带错误提示时，仅展示前序最终响应的错误修正率达27%，加入前序推理后修正率骤降至8%
2. 替换为其他问题的同长度推理内容，修正率仍仅为7.7%，而同长度无关文本仅会将修正率降至19.4%，证明推理风格的内容本身就会带来锚定效应
3. 正确结果被误判时，带完整推理的结果保留率为90%，仅带最终响应为82%，仅带答案为65%
4. 当验证器的正确拒绝率≥75%时，仅展示最终响应+错误提示的整体准确率最优
### 核心结论
只要业务中验证器的错误拒绝率不超过25%，LLM重试Prompt就不要展示前序推理内容

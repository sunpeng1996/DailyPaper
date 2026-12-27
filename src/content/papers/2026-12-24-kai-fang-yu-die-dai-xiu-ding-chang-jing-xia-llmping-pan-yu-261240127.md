---
title: 'When Models Prefer What Humans Strongly Reject: Revision in Open-Ended Domains'
title_zh: 开放域迭代修订场景下LLM评判与人类偏好的背离研究
authors:
- Su Hyeong Lee
- Jordan Fisher
- Ben Levinstein
affiliations:
- University of Chicago
- Anthropic
- University of Illinois Urbana-Champaign
arxiv_id: '2612.40127'
url: https://arxiv.org/abs/2612.40127
pdf_url: https://arxiv.org/pdf/2612.40127
published: '2026-12-24'
collected: '2026-12-27'
category: Eval
direction: LLM评估 · 偏好对齐校准
tags:
- LLM-as-judge
- preference alignment
- iterative revision
- benchmark
- human evaluation
one_liner: SLOPBENCH基准系统性揭示开放域多轮迭代修订中LLM评判与人类偏好的完全背离
practical_value: '- 做Agent自修订、生成式文案（商品详情、营销话术、推荐理由）优化的业务，不可完全依赖LLM-as-judge打分，必须引入少量人类校验，避免越改越冗余导致用户反感

  - 业务中若用多轮迭代优化生成内容（如搜索query改写、商品卖点生成），不要盲目增加修订轮次，优先采用局部修改而非全局重写，可降低模型与人类偏好的偏差

  - 用RLAIF或合成偏好数据训练生成模型时，需校验修订类样本的人类对齐度，否则迭代训练会放大模型与人类的偏好差，导致生成内容越来越脱离用户需求

  - 上线基于LLM评判的内容选优链路时，可增加长度、冗余度规则约束，或用少量人类标注训练轻量对齐模型，修正LLM judge过度偏好结构化长内容的偏差'
score: 8
source: arxiv-cs.HC
depth: full_pdf
---

### 动机
当前LLM被广泛用于开放域内容的迭代修订（如文案、分析报告、策略方案），同时也常作为评判器判断修订是否有效，但生成器和评判器可能共享认知盲点，会出现模型打分持续提升但人类实际体验下降的问题，而开放域没有客观校验标准，该风险此前未被系统性量化。
### 方法关键点
- SLOPBENCH基准覆盖50个跨公共生活、消费科技等5个领域的开放概念问题，无标准答案，质量判断需权衡逻辑、相关性、清晰度、实用性等多维度
- 设计两类16轮修订路径：① 递归全局重写：每轮用独立的批评器+修订器对全文重写；② 局部编辑：每轮仅允许最多1处局部调整，不做全局改写
- 评测体系：采用5个Claude系列、3个GPT系列模型作为自动化评判器，同时收集273名用户共1000份盲测标注作为人类金标准
### 关键结果
- 16轮全局重写后，Claude系列评判器98~100%概率偏好最终修订版，GPT系列为69~86%，但人类仅8%选择最终修订版，偏好完全反转
- 仅完成1轮修订时，模型评判器就有94~100%概率偏好修订版，人类仅27%偏好修订版
- GPT系列评判器虽能识别深度修订版过于冗余，但仍会将其判定为质量更高、实用性更强
### 核心结论
开放域场景下，LLM迭代修订的模型偏好提升完全不代表人类体验提升，无外部校验的自修订链路会持续消耗算力生成人类反感的内容

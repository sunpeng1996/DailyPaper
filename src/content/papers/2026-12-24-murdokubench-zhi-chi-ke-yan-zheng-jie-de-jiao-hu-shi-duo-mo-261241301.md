---
title: 'MurdokuBench: Interactive Multimodal Reasoning with Verifiable Solutions'
title_zh: MurdokuBench：支持可验证解的交互式多模态推理基准
authors:
- Kefei Yan
- Ziyi Yang
- Hanlong Liu
affiliations:
- Georgia Institute of Technology
arxiv_id: '2612.41301'
url: https://arxiv.org/abs/2612.41301
pdf_url: https://arxiv.org/pdf/2612.41301
published: '2026-12-24'
collected: '2026-12-27'
category: Agent
direction: Agent 多模态推理能力评测基准
tags:
- Multimodal-Reasoning
- Agent-Benchmark
- Verifiable-Reasoning
- VLM-Evaluation
- Interactive-Agent
one_liner: 推出千级规模可验证多模态推理基准，量化图文输入、自转录对Agent推理效果的影响
practical_value: '- 多模态Agent业务中，给图片输入补充精准结构化文本描述，可大幅提升推理准确率，同时降低60%+token消耗，适用于电商商品图文理解、户型导购等场景

  - 模型自转录视觉信息前可加入解一致性校验环节，过滤会改变问题唯一解的错误转录，避免推理准确率下降，可复用在多模态客服、内容审核等Agent流程中

  - 多模态能力优化可优先投入视觉转结构化的感知模块，投入产出比远高于直接优化大模型本身的推理能力'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前多模态Agent推理评测难以区分感知错误与逻辑推理错误，缺少带唯一可验证解的交互场景，无法量化图文输入差异、自转录等环节对最终效果的影响，也难以精准定位Agent能力瓶颈。
### 方法关键点
- 基于Murdoku逻辑推理游戏构造1060个带唯一可验证解的谜题，每个谜题配套文本格式棋盘描述、截图格式棋盘、约束线索，Agent可通过工具编辑棋盘、运行代码求解，需同时输出所有人物位置与真凶才算解题成功。
- 设计多组对照实验：纯文本输入vs纯截图输入、截图补充精准文本描述、截图补充模型自生成的棋盘转录文本，同时引入解一致性校验，判断转录后的棋盘是否保留原题唯一解。
### 关键结果
- 3个在纯文本输入下解题率达98.1%~98.7%的开源模型，纯截图输入下解题率仅47.3%~71.0%，6×6到9×9棋盘尺寸下截图解题率下降20~34.5个百分点。
- 给截图补充精准文本描述后，3个模型解题率提升33~59个百分点，token消耗下降67%~81%。
- 模型自转录仅给Qwen3.8带来3.75pp的提升，Qwen4反而下降2.5pp；其中转录保留原题唯一解的场景下Qwen3.8解题率提升23.68pp，转录改变解的场景下下降18.92pp。
### 核心结论
多模态Agent的效果瓶颈大多来自视觉感知转结构化信息的错误，而非逻辑推理能力不足，精准的结构化输入增益远高于模型自转录的收益。

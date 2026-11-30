---
title: 'BaseRSI: Recursive Self-Improvement of a Base Vision-Language Model via Training-Free
  Harness Internalization'
title_zh: BaseRSI：通过免训练工具链内化实现多模态大模型递归自提升
authors:
- Mingda Zhang
- Yuanhao Dong
- Qiang Huang
- Rui Qian
- Yanjin Li
- Zhenyu Liu
- Xiao Huang
- Zihao Yang
- Jian Wang
- Pinjia He
affiliations:
- 香港中文大学（深圳）
- 新加坡国立大学
- 复旦大学
- 伊利诺伊大学厄巴纳-香槟分校
- 墨尔本大学
arxiv_id: '2611.24578'
url: https://arxiv.org/abs/2611.24578
pdf_url: https://arxiv.org/pdf/2611.24578
published: '2026-11-17'
collected: '2026-11-30'
category: LLM
direction: LLM自提升 · 免训练权重编辑
tags:
- RSI
- Vision-Language Model
- Training-Free
- Weight Editing
- Recursive Self-Improvement
one_liner: 提出免训练递归工具链内化框架BaseRSI，将VLM的prompt/工具增益固化到权重
practical_value: '- 可复用ReGap机制将prompt工程/工具调用的增益固化到模型权重，避免每次请求重复加载prompt/调用工具，降低大模型推荐/导购场景的推理成本

  - 可借鉴ReKey的自适应编辑位点&强度测量方法，在LLM4Rec领域进行免训练的领域知识注入，避免全量微调/LoRA微调带来的灾难性遗忘

  - 递归自提升双环架构可直接迁移到电商Agent的技能迭代场景：外层验证技能有效性，内层将技能固化到模型，无需人工标注即可持续提升Agent导购/客服能力'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有递归自提升（RSI）方案的增益都停留在prompt、工具等外层工具链，每次请求都要重复加载，推理成本高；若要将增益固化到模型权重，要么依赖梯度训练，速度慢且易引入噪声，要么预设编辑位点，精度低易损伤基础模型通用能力。
### 方法关键点
- 双环架构：外层工具链进化环，模型从自身错误生成候选prompt/工具，通过显著性检验保留泛化性好的增益；内层内化环，将验证通过的增益固化到权重
- ReGap机制：仅通过前向传播计算每个Transformer块在有/无工具链时的激活差作为监督信号，无需反向传播梯度
- ReKey算法：自适应测量编辑位点（视觉类增益修改Patch embedding，流程类增益修改KV神经元），通过岭回归将激活差写入少量KV神经元，自动搜索最优编辑强度
- 多轮编辑可在同一份checkpoint上累加，无需重新拟合，支持单个编辑单独回滚
### 关键结果
在5个分布内、5个分布外共10个视觉推理基准上测试，基于Qwen3.8-27B模型：对比prompting、工具链进化、SFT/GRPO微调等baseline，分布内平均准确率提升11.7个点，分布外平均提升6.1个点；推理token消耗降低34%，全流程仅需45.5 GPU小时，成本远低于微调方案。
### 核心结论
大模型自身的前向激活差是最精准的免训练权重编辑监督信号，无需外部标注即可将外层工具增益完全内化到模型权重。

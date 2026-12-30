---
title: Behavioral Control and Capability Transfer with Closed-Form Weight Edits in
  Language Models
title_zh: 大语言模型闭式权重编辑的行为控制与能力迁移
authors:
- Zhiyuan Ma
arxiv_id: '2612.45750'
url: https://arxiv.org/abs/2612.45750
pdf_url: https://arxiv.org/pdf/2612.45750
published: '2026-12-29'
collected: '2026-12-30'
category: LLM
direction: 大模型行为控制 · 闭式权重编辑
tags:
- Weight Editing
- Behavior Control
- Quantized LLM
- Agent Steering
- Capability Transfer
one_liner: 通过闭式秩1权重编辑实现大模型多策略行为控制，验证量化部署下的效果与能力损耗
practical_value: '- 可复用闭式秩1权重编辑方案实现电商Agent行为定向调控：比如客服Agent需要拒答违规请求、同时正常回答合规咨询时，可参考双策略共享同层输出方向的设计，用百级校准样本拟合输入权重，无需全量微调，算力成本远低于LoRA

  - 量化大模型部署可直接适配量化原生编辑方案：业务侧常用4/8位量化大模型降低部署成本，可参考论文方案直接从量化checkpoint提取激活方向计算权重更新，无需依赖全精度BF16权重，落地门槛极低

  - 多Agent角色差异化可通过权重编辑快速实现：电商多Agent协作场景（如内容生成的explorer/exploiter角色、推荐系统的冷启动探索/ exploitation角色）可通过符号相反的权重编辑快速构建不同行为模式的Agent，无需单独微调，迭代效率提升数倍'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有大模型推理侧激活steering方案需额外计算开销，权重编辑易出现策略互相干扰，且量化模型上的编辑效果、能力损耗尚不明确，难以满足业务场景对多行为定向控制、低部署成本的需求。

### 方法关键点
- 采用无反向传播的秩1权重编辑范式：每层更新为$\Delta W = \alpha u v^T$，$u$为固定输出方向，$v$为输入触发评分向量，$\alpha$控制编辑强度
- 多策略兼容设计：目标相反的两类策略（如拒答违规请求/回答合规请求）可共享同层$u$方向，仅通过差异化$v$向量区分触发条件，大幅降低策略冲突概率
- 量化原生适配：支持直接从4/8位量化checkpoint提取激活计算编辑量，无需依赖全精度BF16权重

### 关键结果
在Qwen3.8-27B上实现双策略组合，将新鲜药物剂量请求拒答率从2.3%提升至83.7%，良性请求过拒答率从68.3%降至5.5%，MMLU精度仅下降0.3pp；12种量化模型编辑方案均将JailbreakBench有害请求拒答率减半以上，MMLU精度损失0.8~5.9pp；代码生成、多Agent辩论场景下的编辑仅改变行为模式，未带来任务精度的显著提升。

### 核心结论
闭式权重编辑可低成本实现大模型定向行为控制，但行为改变必然伴随隐性能力损耗，落地时需针对性评估核心业务指标而非仅观测表面行为变化

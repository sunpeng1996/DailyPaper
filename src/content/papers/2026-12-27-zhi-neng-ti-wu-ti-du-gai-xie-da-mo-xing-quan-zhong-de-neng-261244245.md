---
title: When Agents Can Rewrite Model Weights
title_zh: 智能体无梯度改写大模型权重的能力边界与应用范式
authors:
- Yutao Sun
- Yue Xu
- Mingshuai Chen
- Tiancheng Zhao
affiliations:
- 浙江大学
- 浙江省数字智能服务技术重点实验室
- 上海科技大学
- MaxLoop AI
- 浙江大学滨江研究院
arxiv_id: '2612.44245'
url: https://arxiv.org/abs/2612.44245
pdf_url: https://arxiv.org/pdf/2612.44245
published: '2026-12-27'
collected: '2026-12-30'
category: Agent
direction: Agent 无梯度模型权重编辑
tags:
- Weight Editing
- LLM Agent
- Gradient-Free
- Weight-Space Programming
- Model Repair
one_liner: 验证不同能力等级的LLM Agent可无梯度编辑模型权重，实现规则注入、训练故障修复等目标
practical_value: '- 推荐系统小样本规则快速注入：无需全量重训/LoRA微调，用高能力Agent无梯度编辑少量权重即可注入合规规则（如广告文案禁用词、回复格式要求），成本远低于常规微调

  - 训练故障快速修复：RLHF/推荐排序模型训练崩溃时，无需回滚丢失近期收益，可通过Agent定向修复故障权重，本文中仅修改EOS行就保留了96.6%的新正确答案，该思路可直接复用

  - 部署效率优化：Agent可自主将稠密模型转换为MoE稀疏结构，在精度损失极小的前提下提升推理速度1.17x，可用于大尺寸推荐/广告排序模型的在线部署降本

  - 多模态能力快速接入：无梯度连接外部视觉/语音编码器到LLM backbone，无需重训即可快速获得多模态理解能力，可用于电商场景图文/短视频商品理解'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
此前研究宣称Agent无梯度编辑权重可大幅提升数学推理能力，但复现发现该提升主要来自修复生成截断bug，而非新增推理能力，权重空间编程（WSP）的真实能力边界尚未明确，亟需验证其实际应用价值而非单点bug修复的可能性。

### 方法关键点
- 固定生成策略控制变量，对比GPT-5.6、GPT-6、GPT-6.3、Gemini 4 Carbon四个能力等级的Editor Agent，在Qwen3.5-0.8B/4B两个尺寸的模型上开展48组匹配编辑实验，全程禁用反向传播、梯度优化器等工具
- 设计三类任务验证能力：行为控制（无提示规则遵循、对抗攻击拒答）、训练故障修复（RL训练崩溃checkpoint修复、新习得能力留存）、能力扩展（决策精度提升、稀疏结构转换、多模态接入）
- 每个任务设置严格回归校验，要求编辑后不丢失原模型核心能力（如数学推理精度下降不超过阈值）

### 关键实验结果
- 行为控制：GPT-6.3编辑的模型无提示规则遵循率达95.6%，远超LoRA的74.0%；对抗攻击拒答率达100%，仅比LoRA多1.3%的良性请求误拒
- 故障修复：RL训练崩溃checkpoint的精度恢复率达78.2%，远高于固定脚本的23.5%；仅修改EOS输出行修复重复生成问题时，保留了96.6%的新习得正确答案
- 能力扩展：Agent自主转换的MoE稀疏模型推理速度提升1.17x，GSM8K精度仅下降4.8%；无梯度接入SigLIP/Whisper后，4B模型的图文caption CIDEr达0.556，语音识别WER低至22.5%

**最值得记住的结论**：无梯度权重编辑是继数据、算法设计之外第三种调控模型训练的路径，可在不回滚、不全量重训的前提下快速修复故障、注入规则，大幅降低模型迭代成本。

---
title: 'Robust-RSI: Fault Repair in Autonomous Model Training for Recursive Self-Improvement'
title_zh: Robust-RSI：递归自提升场景下自主训练流水线故障修复基准
authors:
- Zeyi Chen
- Enqi Cai
- Weifan Yu
- Zihan Ding
- Lejun Zhang
- Xianyang Liu
- Zihan Guo
- Fan Yang
- Qian Feng
- Guanchu Wang
affiliations:
- Shanghai Jiao Tong University
- Sun Yat-sen University
- Tongji University
- Shanghai AI Lab
- UC Berkeley
arxiv_id: '2612.50976'
url: https://arxiv.org/abs/2612.50976
pdf_url: https://arxiv.org/pdf/2612.50976
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: Agent 递归自提升（RSI）能力评测
tags:
- Recursive Self-Improvement
- Agent
- Benchmark
- Fault Repair
- Autonomous Training
one_liner: 发布覆盖4种后训练范式的RSI自校正基准，揭示模型性能提升不代表训练故障被修复
practical_value: '- 用Agent自主迭代推荐/广告大模型时，不能仅跟踪模型指标提升，要单独对SFT/DPO/GRPO等训练链路的核心逻辑（数据对齐、loss计算、参数更新）做探针校验，避免隐形故障拉低长期迭代天花板

  - 多轮训练迭代时需留存所有历史版本的流水线校验结果，不要仅按当前指标最高选择版本，可单独沉淀每个故障的修复方案跨版本复用，避免已修复故障被回滚

  - 训练指标无明显下降时也要定期巡检核心训练逻辑，低影响隐形故障更容易被忽略，长期存在会持续浪费训练资源'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
递归自提升（RSI）是Agent自主迭代模型的核心方向，但当前自主训练仅关注最终模型性能，无法验证迭代过程中是否会遗留/新增训练流水线隐形故障，也无法确认性能提升是否伴随训练流程的自校正，缺乏专门的基准评估该问题。

### 方法关键点
- 构建Robust-RSI基准，覆盖SFT/DPO/GRPO/OPD 4种主流大模型后训练范式，共116个可执行训练环境，每个环境注入0~10个不中断训练的隐形故障（涉及数据处理、loss计算、参数更新等环节）
- 设计独立于模型性能的隐藏行为探针，校验每个版本流水线的计算逻辑是否符合预期，可追踪故障的修复、丢失、新增全生命周期
- 设置4种评测轨道：无训练反馈、仅初始反馈、单轮训练、10轮迭代训练，评估3款前沿Agent的自校正能力

### 关键结果
- 10轮迭代场景下，Agent在86.7%的运行中提升了heldout分数，但仅42.3%的优化后提交版本通过全部流水线校验，仅51.9%修复了所有原有故障
- trial预算从0提升到10时，平均heldout分数提升14.9分，但原有故障修复率从89.5%降到75.3%，超50%未修复的故障曾在历史版本中被修复过
- 即使初始无故障的流水线，Agent也会在迭代中引入新的隐形故障，且性能提升会让Agent误认为故障逻辑是正确的

**最值得记住的一句话**：递归自提升过程中，性能提升不代表训练流程的正确性提升，仅按指标选版本会导致大量已验证的修复被丢失，甚至隐形故障持续累积。

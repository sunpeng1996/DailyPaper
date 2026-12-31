---
title: 'EviMap: Measured Evidence as Memory for Self-Improving LLM Agent Harnesses'
title_zh: EviMap：面向自进化LLM Agent的可量化证据记忆框架
authors:
- Yan Zhan
- Ziteng Feng
- Yuxiang Xie
- Zhenyu Cui
- Mengkai Hou
- Wanting Zhang
- Tingyuan Zhu
- Xin Wang
- Yunze Song
- Shaobo Liu
affiliations:
- Peking University
- University of Science and Technology of China
- Southeast University
- Institute of Science Tokyo
- National University of Singapore
arxiv_id: '2612.48915'
url: https://arxiv.org/abs/2612.48915
pdf_url: https://arxiv.org/pdf/2612.48915
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: Agent自进化 · 记忆与信用分配
tags:
- LLM Agent
- Self-Improvement
- Memory
- Credit Assignment
- Harness Optimization
one_liner: 通过可量化证据记忆消除虚假信用，提升LLM Agent自进化的准确率
practical_value: '- 电商导购/搜索改写等业务Agent的prompt/工具链迭代时，可复用EviMap的多轮验证逻辑：不要凭单次成功判定修改有效，需对比原版本历史成功率+多次复现，避免虚假优化

  - 推荐/广告策略AB实验可直接复用任务稳定性分组逻辑：将流量划分为稳定成功/稳定失败/不稳定三类，优先验证不稳定场景的策略效果，提升实验效率

  - RAG系统的召回/排序规则迭代可复用其信用分配方法：量化每个规则修改的真实增益，排除单次实验随机性的干扰，减少误判

  - 任何迭代优化的效果评估都可直接用「首次得分+重跑得分取平均」的方法，可减半选择偏差，降低随机性对评估结果的影响'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前LLM Agent的自进化（优化prompt、工具、控制逻辑的harness）普遍依赖单次成功判定修改有效，实验验证发现：就算原harness在某任务上之前全失败，重新跑6次也有31.9%的成功率，大量虚假信用会导致后续迭代误差累积，优化效率低甚至性能下降。
### 方法关键点
- 设计共享记忆EviMap，存储每个任务的全量运行历史（版本、成败、轨迹）和每个修改的编辑记录（修改组件、解决的故障模式、得分、确认效果）
- 基于Beta后验概率计算每个任务的历史成功率，划分为稳定成功、稳定失败、不稳定三类，指导编辑生成：优先对比不稳定任务的成败轨迹找差异，针对占比最高的故障模式选择最少尝试的组件修改
- 编辑评估时以历史成功率为基线计算增益，对top候选重跑一次，两次平均得分超阈值才保留；只有原版本连续多次稳定失败、修改后连续两次成功的任务才会被记为确认修复，排除虚假信用
### 关键结果
在OfficeQA、BrowseComp-Plus、AppWorld三个基准上和Meta-Harness等5个基线对比，EviMap在OfficeQA上准确率比Meta-Harness高6.3pp，BrowseComp-Plus高8.6pp，AppWorld表现相当；固定评估规则下，仅将proposer的输入从日记替换为EviMap，OfficeQA准确率从62.6%提升到64.8%，最低分也超过日记模式的最高分。
### 核心结论
Agent自优化中单次成功的可信度极低，必须结合历史成功率和多次复现做信用分配，才能避免虚假优化的误差累积。

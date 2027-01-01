---
title: 'Reflex-RUA: Fast and Cost-Effective Robot Use Agents via Co-Evolved Wrappers
  and Mixture-of-Policies'
title_zh: Reflex-RUA：基于协同进化包装器与混合策略的低成本高效机器人Agent
authors:
- Weifeng Lin
- Xuecheng Wu
- Ruiqi Yan
- Chaojun Ni
- Haotian Hou
- Ganlong Zhao
- Yuning Zhang
- Yufei Liu
- Hao Li
- Huangxuan Lin
affiliations:
- MMLab, CUHK
- Shanghai Jiao Tong University
- Peking University
- ACE Inc.
arxiv_id: '2612.47935'
url: https://arxiv.org/abs/2612.47935
pdf_url: https://arxiv.org/pdf/2612.47935
published: '2026-12-29'
collected: '2027-01-01'
category: Agent
direction: Agent 分层决策与成本效率优化
tags:
- Hierarchical Agent
- System 1-2
- Mixture of Policies
- Cost Optimization
- Recursive Self-Improvement
one_liner: 提出快慢混合策略、轻量VLM包装器与协同进化框架的分层RUA，大幅降低推理成本与延迟
practical_value: '- 快慢混合路由思路可直接迁移到推荐/广告/客服Agent系统：高频常规请求走小模型，复杂长尾/高价值请求走大模型，平衡精度与算力成本

  - 轻量包装器设计可复用：用小模型做指令对齐（适配下游模型的输入范式）和执行状态预检，仅异常场景触发大模型调用，大幅降低大模型调用频次

  - 离线递归迭代范式可落地：线上交互的失败case回流，仅优化小模型、路由策略而非大模型本身，迭代成本低且无大模型遗忘风险

  - 双模式设计适配不同业务场景：高价值/精度敏感场景用Turbo模式（大模型控路由），高吞吐/成本敏感场景用Flash模式（默认小模型兜底）'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
当前分层机器人使用Agent（RUA）结合大VLM（System2）与快速执行策略（System1）的架构，存在指令不匹配导致执行失败、VLM频繁校验推理成本高、新场景故障恢复能力差的问题，每控制步调用大VLM的方案延迟和成本均无法满足落地要求。
### 方法关键点
- 快慢混合策略：常规操作路由到在1.56M细粒度子任务上训练的ReflexWAM（世界动作模型），错误恢复、卡顿、高精度要求步骤切换到VLM驱动的3D grounding慢分支
- 可学习轻量VLM包装器：Advisor模块（Qwen3.5-9B，LoRA微调）输出符合ReflexWAM分布的子任务表述，避免指令不匹配导致的重试；Fast Judge（Intern-Decision-4B）实时监控执行状态，仅在任务完成/失败/卡顿时唤醒S2，降低大模型调用开销
- 离线递归协同进化：外部Agent诊断故障轨迹优化调度策略，数据飞轮回流闭环执行数据重训两个包装器小模型，持续提升系统鲁棒性
- 双运行模式：Turbo模式由S2每步决策路由分支保障精度，Flash模式默认走快分支仅异常时切慢分支，适配不同的精度/成本需求
### 关键结果
在RoboDojo benchmark上，Reflex-RUA-Turbo实现80.1%成功率、83.5进度分，较RoboProbe降低API成本86.9%，较HexaShell降低成本31.9%、缩短运行时间8.8%；Reflex-RUA-Flash实现71.5%成功率、77.6进度分，较HexaShell降低成本69.7%、提速31.6%。
### 最值得记住的结论
分层Agent系统的最优迭代路径是让大模型仅处理高价值的长尾复杂任务，常规流量尽量由小模型承接，配合数据飞轮持续优化小模型能力与路由策略，以最低成本实现最大化的系统性能。

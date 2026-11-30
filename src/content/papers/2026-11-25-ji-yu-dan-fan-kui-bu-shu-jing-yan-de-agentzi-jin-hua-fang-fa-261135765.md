---
title: Agent Learning from Single-Feedback Deployment Experience
title_zh: 基于单反馈部署经验的Agent自进化方法研究
authors:
- Rong-Xi Tan
- Yizhuo Li
- Wenjie Wang
- Xiaoye Qu
- Qiwei Chen
- Tong Zhu
- Yun Luo
- Zhi Wang
- Chao Qian
- Yu Cheng
affiliations:
- Nanjing University
- Shanghai Artificial Intelligence Laboratory
- Shanghai Jiao Tong University
- Beijing Jiaotong University
- Harbin Institute of Technology
arxiv_id: '2611.35765'
url: https://arxiv.org/abs/2611.35765
pdf_url: https://arxiv.org/pdf/2611.35765
published: '2026-11-25'
collected: '2026-11-30'
category: Agent
direction: Agent部署自进化 · 单反馈学习
tags:
- Agent Adaptation
- Single Feedback
- Self-Rewarded RL
- Deployment Learning
- Testbed
one_liner: 提出自奖励探索SRE与DEAL测试集，解决部署场景下Agent单反馈学习的探索瓶颈
practical_value: '- 业务场景中用户仅提供单次反馈（如推荐点击、客服满意度评价）时，可复用SRE思路：拿到反馈后离线基于任务快照生成多轮轨迹，用反馈作为锚点做自奖励，无需用户额外标注即可异步迭代模型

  - 做Agent持续迭代评测可参考DEAL构建逻辑：构造有上下文关联的任务流，匹配真实部署下的任务复用性，比独立离散任务的评测结果更贴近业务表现

  - 基于GRPO做RL微调时，不要混合外部真实反馈和内部自奖励，两者评分分布偏移会扭曲优势估计，仅用自奖励做组内归一化更稳定，该trick可直接复用'
score: 9
source: huggingface-daily
depth: full_pdf
---

### 动机
小尺寸自托管LLM Agent作为用户助手的部署需求快速增长，部署后需要从用户交互经验中持续迭代，但实际场景下用户仅会对单次交付结果给出一次反馈，不会重复评价同个任务的多次尝试。现有单轨迹RL方法存在探索瓶颈，仅靠一条已评估轨迹无法发现更优行为，参数级的单反馈学习方案缺乏成熟方法和适配的评测基准。

### 方法关键点
- 构建DEAL测试集：覆盖通用办公助手、AI研究两个领域共4200个关联任务，支持工具调用、多文件操作，采用单反馈评估协议，适配真实部署的自进化场景
- 提出SRE方法：①离线扩展轨迹：拿到单次用户反馈后，基于保存的任务快照异步生成K条额外轨迹，不影响用户原始工作环境；②反馈锚定自奖励：用原始基模型结合任务、已评估轨迹和用户反馈构造评分rubric，给额外轨迹打自奖励，避免奖励漂移；③GRPO式更新：仅用额外轨迹的自奖励做组内归一化计算优势，不混入外部用户反馈避免分布偏移
- 理论证明当探索带来的覆盖增益超过自奖励的选择误差时，扩展轨迹就能带来性能提升

### 关键结果
在Gemma4-E4B-IT、Qwen3.5-9B两个模型上测试，SRE比单轨迹RL基线REINFORCE++在DEAL-RS的在线增益高5.03pp，在DEAL-WS高4.98pp，同时能提升OOD任务表现，不损失通用能力。

> 最值得记住的结论：用户单次反馈不代表只能学习单条轨迹，利用空闲算力异步扩展离线轨迹+反馈锚定自奖励，可以在不增加用户负担的前提下实现Agent持续迭代

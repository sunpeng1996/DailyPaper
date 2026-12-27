---
title: 'VeriWeb-RL: Agentic Reinforcement Learning for Multimodal Web Generation with
  Verifiable Rewards'
title_zh: VeriWeb-RL：基于可验证奖励的多模态网页生成智能体强化学习框架
authors:
- Xingjian Tao
- Yifan Song
- Yiwei Wang
- Yujun Cai
- Xinghua Qu
- Jing Tang
affiliations:
- The Hong Kong University of Science and Technology (Guangzhou)
- Nanyang Technological University
- Southeast University
- The Hong Kong University of Science and Technology
arxiv_id: '2612.32883'
url: https://arxiv.org/abs/2612.32883
pdf_url: https://arxiv.org/pdf/2612.32883
published: '2026-12-20'
collected: '2026-12-27'
category: Agent
direction: Agent 强化学习 · 可验证奖励设计
tags:
- Agentic RL
- GRPO
- Verifiable Reward
- Web Generation
- Multimodal
one_liner: 基于浏览器几何与截图结构的可验证奖励，结合GRPO优化多模态网页生成智能体，无需VLM奖励评判
practical_value: '- 电商生成式UI/活动页/商品详情页Agent可直接复用可验证奖励设计：训练阶段无需调用高成本VLM做美学评判，用DOM几何检测元素重叠、边距违规、布局失衡，结合截图颜色连通区对称性检测，大幅降低RL训练成本

  - 多阶段Agent（规划+生成两阶段架构）的RL优化可借鉴均等加权损失的GRPO实现：避免长输出阶段（如代码生成）主导梯度更新，两个阶段共享同一最终结果奖励，无需额外中间步骤标注

  - 可直接复用这套奖励规则做页面质量自动化质检：电商上新活动页、商品详情页的自动巡检，检测文本重叠、边距不合理、布局失衡等问题，替代人工初筛'
score: 8
source: arxiv-cs.MM
depth: full_pdf
---

### 动机
多模态网页生成是典型的智能体任务，需要协调页面结构、视觉设计与多模态元素，传统RL优化依赖VLM做奖励评判，存在成本高、噪声大、结果不可复现的问题，纯手工规则又无法覆盖视觉质量反馈，缺少低成本、可验证的训练信号，限制了网页生成Agent的规模化优化。

### 方法关键点
- 奖励设计分为两类互补的可验证信号，均无需VLM参与：1）浏览器几何奖励：从渲染后的DOM提取元素bounding box，计算碰撞（元素重叠、溢出容器/页面）、边界（内容与页边距合规性）、平衡（元素加权质心与页面中心偏差）三个维度的得分；2）截图视觉结构奖励：将截图按颜色相似度分块，计算最大连通区域在页面左右半区的分布偏差，衡量视觉对称性
- 采用GRPO联合优化规划（Planner）与代码生成（Writer）两个阶段的共享策略，两个阶段的损失均等加权，避免长代码输出主导梯度，每个完整轨迹共享同一最终页面奖励，无需中间标注
- 训练阶段用占位符替代图片/视频等多媒体资源，避免调用生成模型带来的额外成本，评估阶段再替换为真实生成资产

### 关键实验
在MM-WebGen-Bench基准上对比Qwen3.5-9B基线，6项评测指标全面提升，其中布局得分提升32.59%、风格得分提升100%，平均得分提升9.35%；在WebGen-Bench上验证无能力退化，功能成功率基本持平，美学对齐得分从3.84升至4.09，有效渲染率从99.01%升至100%； ablation证明两种奖励互补，单独使用任意一种均会导致效果下降。

### 核心结论
对于输出可渲染、可量化结构化结果的Agent任务，优先基于环境真实反馈设计可验证奖励，比依赖大模型黑盒评判的训练效率和可解释性高得多。

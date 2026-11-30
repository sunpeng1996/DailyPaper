---
title: Steering Automated Scientific Discovery via Audited Epistemic Exploration
title_zh: 基于可审计认知探索的自动化科学发现引导框架
authors:
- Fangxu Yu
- Tao Feng
- Xuying Ning
- Haolin Yang
- Jiaxuan You
- Tianyi Zhou
affiliations:
- University of Maryland, College Park
- University of Illinois at Urbana–Champaign
- Mohamed bin Zayed University of Artificial Intelligence
arxiv_id: '2611.25214'
url: https://arxiv.org/abs/2611.25214
pdf_url: https://arxiv.org/pdf/2611.25214
published: '2026-11-21'
collected: '2026-11-30'
category: Agent
direction: Agent 认知状态跟踪与探索优化
tags:
- LLM Agent
- Epistemic State
- Belief Tracking
- Exploration Guidance
- Scientific Discovery
one_liner: 提出可插拔认知罗盘框架，通过认知树跟踪信念与探索方向，提升科学发现Agent性能
practical_value: '- 可复用认知树+双状态更新（信念/探索）架构，解决推荐/广告Agent长链路决策中信念漂移、探索空间过窄的问题，适配大促选品、广告素材迭代等长期探索任务

  - 多候选生成+认知增益排序策略可直接迁移到生成式推荐候选排序阶段，同时兼顾现有匹配度与探索价值，平衡推荐精准度和新颖性

  - 提交前全链路自校验机制可用于推荐系统最终结果审计，减少无依据推荐、广告投放错误，降低合规风险'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有科学发现Agent普遍存在三类核心问题：提出无观测证据支撑的主张、探索的假设空间过窄、观测到矛盾证据后仍不修正原有信念，导致发现成功率低，亟需显式跟踪认知状态的框架同时兼顾信念更新与探索方向引导。

### 方法关键点
- 提出可插拔框架EPICOMPASS，用认知树统一存储假设、证据、信念分值、修订关系，每个节点对应一个假设，边记录修订原因与冲突解决情况
- 双更新机制：每次新增证据/假设后，先更新所有已探索假设的信念分布，再从冲突证据、未探索分支中提取新的探索方向
- 假设选择基于认知增益，同时衡量对现有信念的优化价值与假设空间的拓展价值，生成K个候选后排序选优
- 最终提交前触发自校验，基于全量认知树判断是否需要补充实验、修订假设或直接输出

### 关键实验
在3个科学发现基准（DiscoverPhysics、ActiveSciBench-Chem、NewtonBench）、3个LLM backbone上测试，对比ReAct、Hypothesis Search、Popper等基线：相比各场景最优基线，DiscoverPhysics的归一化轨迹误差最高降低94.1%，ActiveSciBench-Chem准确率最高提升21.0%，NewtonBench准确率最高提升19.9%；认知错误（矛盾证据下不修正信念）降低6.2个百分点，无依据主张错误降低5.3个百分点，同时token消耗低于部分基线。

### 核心结论
显式跟踪认知状态不仅要记录「你信什么」，更要记录「还有什么值得探索」，才能在长链路决策中同时减少错误和提升探索效率。

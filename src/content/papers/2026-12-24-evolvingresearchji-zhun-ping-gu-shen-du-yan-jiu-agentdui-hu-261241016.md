---
title: 'EvolvingResearch Benchmark: How Well Do Deep Research Agents Adapt to Evolving
  User Requirements?'
title_zh: EvolvingResearch基准：评估深度研究Agent对用户需求变更的适配能力
authors:
- Xiangjin Hu
- Shaoxiong Yang
- Yibo Fan
- Jun Xu
- Mengshu Sun
- Xingyu Lu
- Wen Zhang
- Huajun Chen
- Jun Zhou
affiliations:
- Zhejiang University
- Ant Group
- Nankai University
- ZJU-Ant Group Joint Lab of Knowledge Graph
arxiv_id: '2612.41016'
url: https://arxiv.org/abs/2612.41016
pdf_url: https://arxiv.org/pdf/2612.41016
published: '2026-12-24'
collected: '2026-12-27'
category: Agent
direction: 深度研究Agent · 多轮需求变更评测
tags:
- Research Agent
- Multi-turn Evaluation
- Benchmark
- Requirement Adaptation
- LLM Agent
one_liner: 构建覆盖4类需求变更场景的多轮研究Agent评测基准，揭示现有模型的适配短板
practical_value: '- 做电商导购Agent、商品调研Agent的多轮交互功能时，可复用这套4类需求变更场景（深化/撤回/切换方向/混合）做效果评测，提前定位用户改需求时的内容遗漏、范围越界问题

  - 多轮交互工程实现中，每轮给Agent追加包含当前所有生效需求的flat query，可将多轮最终任务完成度与单轮的差距从最高10分缩小到2分以内，效果提升显著可直接落地

  - 搭建Agent多轮效果评估体系时，可复用Q/U/P三维度指标，相比单一整体完成度更容易定位适配问题的根因（是旧需求遗忘、新需求没满足还是范围越界）

  - 现有大模型在需求切换场景的范围合规度普遍偏低，做Agent规划模块时可新增「需求状态管理」逻辑，标记已撤回/暂停的需求，避免生成超出当前范围的内容'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有深度研究Agent评测多为单轮固定需求场景，而实际用户交互中会持续调整需求（如深化分析、撤回要求、切换研究方向），现有基准无法评估Agent对动态需求的适配能力，也难以暴露多轮交互中常见的旧需求遗忘、内容遗漏、范围越界等问题。

### 方法关键点
- 基于DRACO基准的任务与评分规则，构建4类真实需求变更场景：需求深化、需求撤回、方向切换、混合变更，共150个多轮任务，覆盖543个标注轮次。
- 设计需求图结构规划各轮需求状态（激活/未来/暂停/废弃），为每轮生成对齐当前需求的评测标注：含全量有效需求的flat query、适用评分规则、范围退出规则。
- 提出三维度评测指标：Q（留存需求满足度）、U（新增需求满足度）、P（范围合规度），全面量化适配能力。

### 关键结果
基于统一ReAct框架搭载5款前沿模型测试：
- 整体得分最高为Kimi K3（78.46分），其次是GLM-5.3（77.28分）；所有模型P得分普遍低于Q/U 10分以上，方向切换场景P得分仅52~60分，范围合规是共同短板。
- 需求深化后，留存需求平均得分下降10.4~18.75分；需求恢复时，已满足的需求有12.73%~20.57%概率不再被满足。
- 多轮交互的最终任务完成度比单轮完成相同任务低5.14~10.27分，每轮追加flat query后差距缩小至0.5~2.25分。

### 核心结论
单轮评测的模型表现无法代表多轮需求变更下的真实能力，给Agent同步当前全量生效需求可大幅提升多轮适配效果。

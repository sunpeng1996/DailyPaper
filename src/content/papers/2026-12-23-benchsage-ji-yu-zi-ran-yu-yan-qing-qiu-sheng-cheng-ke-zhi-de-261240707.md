---
title: 'BenchSage: Building Executable Agent Benchmarks from Plain-Language Requests'
title_zh: BenchSage：基于自然语言请求生成可执行Agent基准的框架
authors:
- Yixuan Tang
- Yi Yang
affiliations:
- The Hong Kong University of Science and Technology
arxiv_id: '2612.40707'
url: https://arxiv.org/abs/2612.40707
pdf_url: https://arxiv.org/pdf/2612.40707
published: '2026-12-23'
collected: '2026-12-28'
category: Agent
direction: Agent 自动评测基准构建
tags:
- Agent Benchmark
- Skill Distillation
- Multi-Agent Pipeline
- Automated Evaluation
- Executable Test
one_liner: 蒸馏15领域基准构建技能，用四角色双反馈流水线生成高可靠可执行Agent评测基准
practical_value: '- 业务Agent评测可直接复用四角色（规划/评审/构建/验证）双反馈流水线，避免单Agent自验证偏差，提升评测用例区分度与可靠性

  - 可借鉴从公开基准论文/代码库蒸馏领域技能的思路，比如电商导购/推荐Agent评测，可先聚合行业已有基准的设计规则，形成可复用模板库，降低新基准构建成本

  - 评测用例必须增加执行验证环节：比如电商场景的Agent任务，需在模拟环境中跑通正/负例校验，避免出现用例可运行但评分逻辑错误的问题

  - 轨迹错误分析方法可复用：通过归类Agent交互失败根因，针对性优化推荐/导购Agent的边界case处理、结果校验等能力'
score: 8
source: huggingface-daily
depth: full_pdf
---

## 动机
AI Agent进入真实场景落地后，传统静态QA评测无法反映真实交互能力，人工构建可执行交互基准需耗费数月人力，迭代速度远跟不上Agent能力发展；现有自动构建方法要么仅能生成静态任务，要么产出的用例难度过低、模型区分度差、排名可靠性接近0，无法支撑可靠评测。

## 方法关键点
- 预蒸馏通用技能库：收集15个领域的1167篇Agent基准论文与对应代码仓库，提取结构化设计卡片与代码工作流，提炼得到269个可复用的基准设计、构建、验证子技能
- 四角色双反馈流水线：规划阶段由Planner基于技能生成基准方案，Plan Reviewer独立审核方案的合理性与可行性；构建阶段由Builder生成可执行任务包，Verifier独立在干净环境完成全流程校验，不通过则回退修复，直到所有任务满足要求

## 关键实验
在编码、科学发现两个领域对比3个基线（单Agent naive方法、AutoBencher、Benchmark-Agent）与无技能库消融版本，共构建30套基准含600个可执行任务，评测14个前沿模型：
- 基线方法的模型得分集中在81%（编码）、86%（科学发现）以上，区分度接近0，排名可靠性常为负数
- BenchSage的模型得分区间拉宽至50.0%~86.7%（编码）、41.4%~90.9%（科学发现），IRT任务区分度达1.44/1.58，split-half可靠性达0.67/0.85，LLM评审的基准有效性达83.7%/77.3%，所有指标均显著优于基线

## 核心结论
现有基准已沉淀大量可复用的设计与实现经验，结合独立角色交叉验证的流水线，可低成本生成高可靠性的可执行Agent评测基准，解决人工构建效率低、自动生成区分度差的痛点

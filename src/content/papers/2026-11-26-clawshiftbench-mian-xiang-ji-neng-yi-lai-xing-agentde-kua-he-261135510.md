---
title: 'ClawShiftBench: Measuring Cross-Contract Conclusion Portability in Skill-Dependent
  Agent Evaluation'
title_zh: ClawShiftBench：面向技能依赖型Agent的跨执行合约可迁移性评测基准
authors:
- Yang Zhao
- Zhuo Chen
- Xubo Yang
affiliations:
- Shanghai Jiao Tong University
arxiv_id: '2611.35510'
url: https://arxiv.org/abs/2611.35510
pdf_url: https://arxiv.org/pdf/2611.35510
published: '2026-11-26'
collected: '2026-11-30'
category: Agent
direction: Agent评测 · 跨执行合约可迁移性
tags:
- Agent Evaluation
- Skill Agent
- Benchmark
- Portability
- Execution Contract
one_liner: 提出技能依赖型Agent跨执行合约评测基准，验证离线Proxy评测结论难以直接迁移到真实运行环境
practical_value: '- 业务上线技能型Agent（比如电商客服Agent、运营自动化Agent）时，不要仅依赖prompt内嵌规则的低成本Proxy评测做模型/配置选型，必须在目标业务的真实Agent执行栈（harness、工具链、工作空间）做最终验证，避免上线效果远低于预期

  - 参考公开Agent评测leaderboard做模型选型时，要优先选择和自身业务执行合约一致的评测结果，相同模型在不同执行harness下的表现差异可达30%以上，盲目照搬公开排名会踩坑

  - 技能曝光配置（单技能调用、候选短名单召回、全量技能池）的最优选择和执行环境强相关，不要直接复用Proxy环境下调出的最优配置，需在目标执行环境做针对性调优'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前技能依赖型Agent的评测存在两层割裂：低成本的Proxy评测将技能直接写入prompt，无需复杂执行环境，结论常被默认可以直接迁移到带harness、工具调用、工作空间的真实Agent运行环境，该假设从未被严谨验证，一旦不成立会导致业务上线后效果大幅低于预期。
### 方法关键点
- 构建ClawShiftBench基准，包含50个可控的技能依赖型任务，覆盖收件箱、GitHub、日历、合规等10类常见工作场景，每个任务有明确的外部操作规则、工作区证据、确定性校验器，无答案泄露
- 设计配对评测协议，固定任务语义、选中技能、随机种子、校验逻辑，仅变更执行合约：对比1种Prompt可见的Proxy合约，和OpenClaw、Hermes、GenericAgent 3种真实Agent执行合约
- 覆盖7个主流大模型、3种技能曝光配置（Top1单技能、4个候选短名单、16个全量候选池），共采集12600个完全对齐的评测episode
### 关键结果
- Proxy环境下，无技能、错技能、正确技能的平均成功率分别为0.413、0.418、0.988，验证了基准对正确技能的强依赖性
- 仅用全局或单合约的加法校正Proxy分数，仍存在0.226的RMSE，不同合约间模型排序有6~8对反转，Kendall τ仅为0.238~0.429，排序一致性极低
- Proxy环境选出的最优技能曝光配置，在真实执行环境下有4/7~7/7的模型会出现最优解变更，最高带来0.167的效果 regret
### 核心记忆点
所有基于Proxy环境得到的Agent模型选型、配置优化结论，必须在业务实际使用的目标执行合约环境下做最终验证

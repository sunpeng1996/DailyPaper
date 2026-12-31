---
title: Can LLM agents collaborate rationally under a budget?
title_zh: 预算约束下LLM智能体能否实现理性协作
authors:
- Christian Poelitz
- Siân Lindley
affiliations:
- Microsoft Research, Cambridge, UK
arxiv_id: '2612.48433'
url: https://arxiv.org/abs/2612.48433
pdf_url: https://arxiv.org/pdf/2612.48433
published: '2026-12-30'
collected: '2026-12-31'
category: MultiAgent
direction: 多智能体协作 · 预算约束优化
tags:
- MultiAgent
- LLM Collaboration
- Bounded Rationality
- Budget Constraints
- Bayesian Evaluation
one_liner: 通过2160组自玩迷宫实验量化预算约束下LLM多智能体的协作行为规律
practical_value: '- 多Agent协作（如电商客服/推荐链路多Agent）资源有限时，优先传递能改变队友决策的决定性信息，无需传递仅做确认的冗余信息，可在不影响效果的前提下降低token/延迟成本

  - 长期协作的多Agent系统可保留最近5轮历史对话，能快速建立统一的信息共享约定，同时降低信息未传递的共享gap与传递后未利用的整合gap，协作成功率可提升18%以上

  - 多Agent效果评估可复用论文的误差拆分框架，将协作错误拆分为共享gap与整合gap，快速定位问题是出在通信环节还是信息处理环节

  - 资源收紧时优先对齐多Agent的初始协作规划，规划优化的投入产出比远高于执行环节优化'
score: 8
source: arxiv-cs.HC
depth: full_pdf
---

### 动机
当前LLM多智能体协作常因计划错配、信息隐瞒、输入忽略失效，但多数研究未考虑token、工具调用、时间等实际资源约束，也无法区分协作失效是来自未共享信息还是信息处理不当，缺乏可量化的理性协作基准。

### 方法关键点
- 设计双Agent自玩迷宫任务，共享移动和消息的联合预算，包含单门（固定汇合点）、双门（概率性汇合点）两种场景，双门场景提供精确的贝叶斯信念更新基准
- 提出协作误差拆分框架：总信念误差=共享gap（队友未传递的信息差值）+ 整合gap（自身未正确利用已获得信息的差值）
- 基于Grether模型量化智能体对自身观察、队友传递信息的权重，与贝叶斯最优更新（权重均为1）做对比

### 关键结果
基于GPT-6-luna的2160组自玩实验显示：
1. 预算收紧时任务成功率从预算因子f=3.0时的100%降到f=1.0时的15%，初始最优规划占比从63%提升到96%，但执行效率无变化（无意义动作占比始终为20%）
2. 预算收紧时智能体优先传递决定性线索，f=1.0时70%决定性线索被传递，仅19%确认性线索被传递，共享gap从0.42个线索提升到0.79个，整合gap稳定在0.3个线索无显著变化
3. 保留最近5轮对话历史的团队，统一信息共享约定的占比从54%提升到95%，两类gap均收窄，成功率提升18个百分点

最值得记住的结论：LLM多智能体对预算的适应能力集中在规划和通信策略层面，执行和信念更新的优化难度远更高，历史对话记忆是降低协作成本的高效手段

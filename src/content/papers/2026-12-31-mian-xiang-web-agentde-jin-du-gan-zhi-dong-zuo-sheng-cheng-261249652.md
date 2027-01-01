---
title: Progress-Aware Action Generation and Selection for Web Agents
title_zh: 面向Web Agent的进度感知动作生成与选择框架MAPLE
authors:
- Joonhyun Jeong
- Gilhyun Nam
- Yeonsung Jung
- Eunho Yang
affiliations:
- NAVER Cloud
- KAIST
- AITRICS
arxiv_id: '2612.49652'
url: https://arxiv.org/abs/2612.49652
pdf_url: https://arxiv.org/pdf/2612.49652
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: Web Agent · 进度感知规划优化
tags:
- Web Agent
- Meta-Plan
- Progress Awareness
- Action Selection
- LLM Agent
one_liner: 提出元计划引导的进度感知动作生成选择框架MAPLE，可即插即用提升Web Agent长序列任务成功率
practical_value: '- 电商导购、自动下单类Agent可直接复用MAPLE的元计划拆解逻辑，将找指定商品、筛选、加购、下单等长任务拆分为有序子任务，跟踪进度避免跳步，预计可提升长流程任务成功率10%以上

  - 现有Agent框架可将MAPLE作为即插即用模块，无需重新训练模型，仅通过提示工程新增进度感知的动作生成+多数投票选择逻辑，即可获得稳定性能提升，适配电商、办公等多GUI场景

  - 元计划粒度可采用自适应策略：简单任务拆分为4步以内避免幻觉，复杂长任务拆分为6-8步细化引导，平衡执行准确率与推理效率，适合电商搜索、商品筛选等不同复杂度的任务场景'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
现有Web Agent普遍采用贪心推理模式，无显式的任务进度跟踪能力，在需要多步操作的长序列GUI任务中，极易出现跳步、路径振荡、重复无效动作、提前终止等问题，尤其在电商购物、信息检索等实际场景下失败率极高，难以落地。

### 方法关键点
- 预先生成元计划：通过多模态LLM将用户任务拆解为有序的高粒度子任务序列，支持固定子任务数或根据任务复杂度自适应调整子任务粒度，作为全流程进度跟踪的基准
- 进度感知动作生成：策略模型结合历史轨迹、当前页面状态与元计划，自动判断已完成/待完成的子任务，生成多个符合当前进度的候选动作
- 投票式动作选择：采用无训练的多数投票机制，从候选动作中选出最能推进下一个待完成子任务的动作，解决传统粗粒度价值函数无法区分有效动作与绕路动作的缺陷

### 关键实验结果
在VWA、WebArena、AITW三个主流GUI Agent基准上测试，对比ReAct、WebDreamer、TreeSearch等SOTA基线：
1. VWA基准上总成功率达33.3%，较ReAct提升15.7个百分点，较仅用元计划做动作生成的Plan-and-Act提升8.5个百分点
2. 作为即插即用模块接入现有WebDreamer框架时，可带来9.3个百分点的成功率提升；搭配GPT-5.1使用时，中等难度任务成功率较TreeSearch提升22.3个百分点，硬任务提升14.5个百分点
3. 自适应元计划粒度策略比固定粒度最高可带来2.1个百分点的额外收益

### 核心结论
哪怕是GPT-5.1级别的大模型，贪心推理在长序列任务中依然存在明显短板，引入显式进度跟踪的结构化引导，才能充分释放大模型的推理能力，大幅降低长路径任务的失败率。

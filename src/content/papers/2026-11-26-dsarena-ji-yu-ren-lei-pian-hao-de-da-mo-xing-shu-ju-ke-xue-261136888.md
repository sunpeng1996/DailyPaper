---
title: 'DSArena: Evaluating LLMs as Data Science Agents through Human Preferences'
title_zh: DSArena：基于人类偏好的大模型数据科学Agent评估平台
authors:
- Maojun Sun
- Jian Huang
- Ruijian Han
- Yancheng Yuan
affiliations:
- The Hong Kong Polytechnic University
arxiv_id: '2611.36888'
url: https://arxiv.org/abs/2611.36888
pdf_url: https://arxiv.org/pdf/2611.36888
published: '2026-11-26'
collected: '2026-11-30'
category: Eval
direction: Agent 人类偏好评估与对齐
tags:
- Agent Evaluation
- Human Preference
- LLM Judge
- Bradley-Terry
- Data Science Agent
one_liner: 搭建盲测 pairwise 投票的数据科学Agent评估平台，量化人-LLM评判差异
practical_value: '- 生成式推荐、用户运营Agent等无标准答案的业务场景，可复用盲测pairwise投票+Bradley-Terry排序的评估方案，避免单一规则/LLM评判的偏差

  - 对齐终端用户偏好的Agent优化优先提升输出完备性、可视化丰富度（图表/表格），无需过度堆叠内部工具调用次数，可将这些特征加入Reward Model训练信号

  - 对响应延迟敏感的Agent场景可采用分阶段交付设计：先输出精简核心结果，再迭代补充深度分析，平衡用户等待意愿和输出质量

  - 用LLM做自动评判时需针对业务场景校准权重，补充小批量人类偏好数据微调Judge模型，缩小自动评判与真实用户偏好的gap'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有数据科学Agent评估依赖规则校验或LLM评判，仅能覆盖部分用户价值维度，且公开基准存在训练数据泄露风险，无法真实反映开放场景下人类对完整分析报告的偏好。
### 方法关键点
- 搭建DSArena在线平台，用户提交自定义任务和数据集，平台对两个LLM Agent的完整输出做匿名A/B展示，收集人类盲测pairwise投票
- 采用Bradley-Terry模型基于投票结果拟合模型相对能力，输出动态更新的leaderboard
- 同步采集用户主观投票原因、Agent客观执行特征（运行时长、工具调用数等）、报告特征（页数、图表数等），多维度分析偏好驱动因素
- 抽样对比人类投票与3个LLM Judge的结果，量化两类评判的优先级偏差
### 关键结果
- 4个月累计收集779位用户的2038次有效投票，覆盖12款主流LLM：Claude Opus 5位列第一（胜率88.5%），GPT-5.6 Sol、DeepSeek V4.1 Flash分列二三位
- 用户最看重输出完备性（60.9%投票提及），运行时长、图表数、表格数每提升1个标准差，胜率分别提升59%、68%、58%
- 人类选多图表、多页数报告的比例比LLM Judge均值分别高13.0%、11.3%，LLM Judge更偏好多工具调用、统计验证完备的输出，两类评判的排名相关系数仅0.46~0.64
> 最值得记住的一句话：对开放无标准答案的Agent任务，人类偏好与LLM自动评判存在系统性偏差，业务落地需结合两类信号做对齐

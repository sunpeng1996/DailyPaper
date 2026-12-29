---
title: 'Real Work Takes Time: Durable Event-Driven Continuation for AI Agents'
title_zh: 《真实任务需耗时：面向AI Agent的高可用事件驱动续跑机制》
authors:
- Mukul Singh
affiliations:
- Microsoft
arxiv_id: '2612.45175'
url: https://arxiv.org/abs/2612.45175
pdf_url: https://arxiv.org/pdf/2612.45175
published: '2026-12-28'
collected: '2026-12-29'
category: Agent
direction: AI Agent · 事件驱动高可用续跑
tags:
- Agent
- Event-Driven
- Checkpoint
- Fault-Tolerance
- Runtime
one_liner: 提出TRIGGERDSL事件触发续跑合约，让Agent无需持续运行仅满足条件时唤醒推理
practical_value: '- 长周期电商运营Agent（大促流量监控、售后工单跟进）可直接复用这套事件触发续跑架构替代定时轮询，论文实测30天周期内LLM激活次数从4320万次降至4801次，算力成本下降99.9%

  - 电商发券、营销短信推送等不可重复执行的Agent任务，可参考事务性outbox机制：将checkpoint、触发条件、幂等键原子提交，避免故障后任务丢失或重复执行

  - 评估Agent触发逻辑需同时覆盖漏唤醒、误唤醒两个指标，可复用论文96 case测试方法，比如推荐冷启动放量Agent，误唤醒会导致劣质内容提前放量，漏唤醒会错过流量红利

  - 判断事件不存在的条件必须依赖源数据水印而非本地时钟，比如用户未付款催付Agent，需确认订单系统事件流同步到当前时间再触发，避免误发催付消息'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
现有Agent基准主要评估连续推理任务，但真实场景中Agent多数时间在等待外部事件（如审批结果、流量阈值触发），持续运行或定时轮询会浪费大量算力，且故障时容易丢失任务状态，缺少标准化的休眠-唤醒续跑规则。

### 方法关键点
- 定义TRIGGERDSL受限合约，支持阈值比较、布尔组合、事件缺失、抑制、截止时间等条件，不允许调用模型或拉取任意数据，保证触发逻辑安全可控
- 架构解耦：LLM仅执行有限时长的推理片段，控制平面负责checkpoint持久化、事件观测、触发条件评估、唤醒投递
- 核心可靠性机制：事件发生次数用多集存储不合并，避免丢失重复事件；判断事件缺失必须要求源数据水印覆盖完整区间，避免误判；用事务性outbox原子提交休眠前的checkpoint、触发条件、幂等键

### 关键结果
- 语义验证：7000条差分Trace、14000次变质测试全部通过；96个Kubernetes告警规则场景下触发准确率100%，无误唤醒、漏唤醒
- 容错测试：9轮压力测试共96次进程终止，全部成功恢复，无任务丢失
- 性能：单主机10000个监控任务下吞吐量达54000~86000输入事件/秒；对比1分钟定时轮询，30天运行周期内LLM调用量下降99.9%

**最值得记住的一句话**：Agent可以停止推理，但绝不能丢失唤醒的条件和状态

---
title: Omni Agents' Last Exam
title_zh: 《OmniALE：多模态Agent专业音视频工作流能力评测基准》
authors:
- Jiahao Wang
- Yize Zhang
- Yukai Huang
- Tong Wu
- Qize Yang
- Jiafu Tang
- Zhongmou Ji
- Jiaming Wang
- An Ping
- Junxian Zhang
affiliations:
- NJU-LINK Lab, Nanjing University
- Alibaba Token Hub, Alibaba Group
arxiv_id: '2612.48994'
url: https://arxiv.org/abs/2612.48994
pdf_url: https://arxiv.org/pdf/2612.48994
published: '2026-12-29'
collected: '2026-12-31'
category: Eval
direction: 多模态Agent专业任务能力评测
tags:
- Multimodal Agent
- Benchmark
- Audio-Visual Task
- Long-Horizon Task
- Agent Evaluation
one_liner: 提出覆盖8个领域88项任务的多模态Agent专业音视频工作流评测基准
practical_value: '- 多模态Agent的任务验收可复用文中「完整性校验+确定性指标+多模态打分」的多级验证方案，适配电商短视频批量生产、广告物料自动化制作的质检流程

  - 长周期多步骤Agent任务的内部评测可参考OmniALE的统一环境+专业工具链预置思路，大幅降低环境搭建成本

  - 多模态Agent落地可优先优化感知理解模块与交付完整性校验逻辑，可解决文中提到的70%零分问题，大幅提升任务成功率'
score: 7
source: huggingface-daily
depth: abstract
---

### 动机
现有多模态Agent评测多聚焦音视频问答、无音视频强依赖的软件任务或孤立媒体编辑，无法覆盖真实专业场景中决策依赖关系、生产级交付标准要求，多模态Agent独立完成复杂音视频工作流的能力缺乏有效评估。

### 方法关键点
1. 构建OmniALE基准，覆盖8个专业领域共88项长周期音视频任务，所有任务均要求音视频双模态输入才能产出符合生产标准的交付物
2. 搭建统一GPU评测环境，预置专业媒体软件与24个本地专项模型
3. 采用「完整性校验→项目重渲染→确定性指标→多模态判断」四级逻辑对交付物打分

### 关键结果
测试17种前沿模型-调度框架配置，排名第一的Claude Opus 5.6平均得分仅62.34/100；70.5%的零分来自交付物缺失或校验不通过，感知理解能力不足是首要错误来源。

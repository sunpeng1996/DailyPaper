---
title: 'FullStackArena: Evaluating Browser Agents in Dynamic and Temporally Evolving
  Full-Stack Environments'
title_zh: FullStackArena：动态时序演化全栈环境下的浏览器Agent评测基准
authors:
- Jiaheng Lu
- Xian Wang
- Chuyue Wang
- Shrishti Roy
- Colin Zhao
- Sidharth Sankhe
- Xuting Liu
- Spyros Pavlatos
- Linh Phan
- Vincent Liu
affiliations:
- University of Pennsylvania
- NVIDIA
arxiv_id: '2612.49404'
url: https://arxiv.org/abs/2612.49404
pdf_url: https://arxiv.org/pdf/2612.49404
published: '2026-12-30'
collected: '2027-01-01'
category: Agent
direction: Agent 浏览器自动化基准评测
tags:
- Browser Agent
- Benchmark
- Temporal Reasoning
- Dynamic Environment
- Web Agent
one_liner: 提出首个适配现代动态时序网页的可复现浏览器Agent评测基准，覆盖6类真实场景781项任务
practical_value: '- 做电商/内容平台的自动化测试Agent（如抢购、价格监控、推荐效果模拟）时，可借鉴其模拟时钟+确定性环境生成方案，避免线上测试的不可复现问题

  - 开发动态环境下的Web Agent时，可参考其时间感知设计：在观察维度加入当前环境时间、步骤耗时信息，新增精准的等待/时钟查询工具，能提升10%+的时序敏感任务成功率

  - 针对电商限时秒杀、实时调价、短视频推荐这类时序依赖场景的Agent方案，可直接复用其4类时序任务的评测框架，验证方案鲁棒性'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有浏览器Agent评测基准均基于静态请求-响应的传统Web假设，完全忽略现代网页异步更新、服务端状态随时间自主演化、多用户交互影响等特性，导致评测结果与真实场景表现偏差极大，也无法暴露Agent架构在时序感知上的核心缺陷。

### 方法关键点
- 环境设计：自托管6类真实全栈网站（竞价、股票交易、网约车、地图、社交媒体、短视频），所有动态数据（价格、流量、推荐结果）都基于任务ID固定种子+模拟时钟生成，兼顾动态特性和完全可复现性
- 交互建模：采用连续时间半马尔可夫决策过程建模，明确将Agent推理耗时计入环境演化过程，新增显式wait(Δt)动作，支持精准时间控制
- 任务体系：划分4类时序约束任务（无约束/仅开始时间/仅截止时间/时间窗口），共781项任务，覆盖单站/跨站场景，评测逻辑支持接口/页面/时序多维度校验

### 关键实验
对比4款主流大模型（GPT-5.6-Sol、Gemini-3.8-Flash等），无时间信息输入下最优模型仅实现26.2%的任务成功率，加入自动时间信息后最优成功率提升至30.7%，而人类基线成功率达83.7%；52%-86%的Agent失败来自时序相关错误（推理过慢错过窗口、停留时长不符合推荐逻辑、使用过时页面信息）。

最值得记住的一句话：当前浏览器Agent的核心瓶颈不是页面交互能力，而是缺乏精准的时间感知与动态环境状态对齐能力，静态观察-推理-执行的经典架构完全不适配现代动态Web场景。

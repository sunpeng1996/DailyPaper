---
title: 'ORA: A Controlled Study of Scaffolding and Action Abstraction for Open Robot-Use
  Agents'
title_zh: ORA：开源机器人使用Agent的脚手架与动作抽象对照研究
authors:
- Yuanbo Yang
- Yulun Wu
- Shaoxiong Duan
- Quanquan Peng
- Junda Chen
- Yi Sun
- Siyi Chen
- Zhaoning Wang
- Yu-Yang Qian
- Jun Gao
affiliations:
- UC San Diego
- University of Michigan
arxiv_id: '2612.45193'
url: https://arxiv.org/abs/2612.45193
pdf_url: https://arxiv.org/pdf/2612.45193
published: '2026-12-28'
collected: '2026-12-29'
category: Agent
direction: 机器人Agent 框架设计与性能优化
tags:
- RobotAgent
- LLM4Robot
- Scaffolding
- ActionAbstraction
- OpenSource
one_liner: 开源模块化机器人Agent框架ORA，量化脚手架与动作抽象对开源模型控制效果的影响
practical_value: '- 可复用历史管理方案：滑动窗口+旧数据offload到文件的设计，可直接套用到长会话业务Agent（电商客服、全周期推荐Agent），大幅降低上下文token消耗，同时保留全量历史可查能力，还支持KV
  cache前缀复用优化推理速度

  - 工具链分层设计思路：针对不同能力的模型匹配不同动作抽象层级，小模型优先封装高抽象可组合工具，大模型可开放底层原语，平衡业务效果与研发成本，这套逻辑可复用在所有工具调用类Agent的设计中

  - Agent选型参考结论：长决策链路Agent的核心能力是编码与错误修复能力，而非通用问答/知识能力，业务Agent选型优先参考代码/终端类Benchmark分数，而非VQA/常识测试分数

  - 核心输入不可替代结论：Agent必须的底层输入（如推荐场景的用户实时行为、电商场景的商品实时库存/价格）不能省略，模型无法靠推理补全缺失的核心输入，反而会大幅升高决策失败率和成本'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
当前开源大模型实现机器人控制的效果远低于闭源前沿模型，业界缺乏对照研究明确开源模型需要的系统脚手架能力、最优动作抽象层级，也缺少可复现的模块化开源框架支撑相关优化。

### 方法关键点
- 提出模块化开源机器人Agent框架ORA，支持灵活替换三类脚手架组件：本体与任务信息、感知工具、运动规划模块，可切换三种动作抽象层级：单工具调用（tool）、工具组合编程（compose）、底层原语编程（build）
- 设计滑动窗口历史管理机制：最新k轮信息全保留，旧轮次的图片、状态数据offload到文件仅保留链接，最老轮次压缩为摘要，同时支持KV cache前缀复用，大幅降低token消耗
- 采用严格控制变量实验设计，固定模型、任务、决策预算，单独调整单个脚手架组件或动作抽象层级，量化各模块的实际贡献

### 关键结果
基于DeepSeek-V4.1-Flash测试，ORA在RoboDojo决策预算内解决率39.9%，RoboTwin 2.0达79.6%，LIBERO-Pro达87.5%，token消耗仅为基线Uni-Robot-Agent的1/7；缺失深度信息或相机标定核心输入时，解决率从74%暴跌至43%/20%；开源模型使用compose工具组合编程的解决率比单工具调用高17~30pct，而GPT-6-Astra不同抽象层级效果接近；模型机器人任务表现与Terminal-Bench编码分数相关性>0.99，与VQA分数几乎无关。

**最值得记住的一句话：对于资源受限的开源模型Agent，优先提供核心底层输入+高抽象可组合工具链，远好于让模型从头实现所有逻辑**

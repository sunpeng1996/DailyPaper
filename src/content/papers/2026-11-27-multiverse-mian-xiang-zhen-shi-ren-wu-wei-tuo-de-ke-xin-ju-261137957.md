---
title: 'MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation
  under Harnesses'
title_zh: MultiVerse：面向真实任务委托的可信Agent工具使用基准
authors:
- Sohee Yang
- Selcuk Gun
- Nora Kassner
- Rafael Mosquera-Gómez
- Minsuk Chang
- Yennie Jun
- Yuan Shangguan
- Julie Liu
- Idan Heimlich Shtacher
- Michele Bevilacqua
affiliations:
- Google DeepMind
- Google
- UCL
- Tel Aviv University
- MLCommons
arxiv_id: '2611.37957'
url: https://arxiv.org/abs/2611.37957
pdf_url: https://arxiv.org/pdf/2611.37957
published: '2026-11-27'
collected: '2026-11-30'
category: Agent
direction: Agent工具使用能力可信评估
tags:
- Tool Use
- Agent Evaluation
- Benchmark
- Multi-turn Interaction
- Harness
one_liner: 提出覆盖11项设计维度的多服务Agent工具使用基准，支持多轮交互、跨Harness评估
practical_value: '- 开发电商导购/客服Agent时，可复用其多轮信息对齐逻辑，主动识别用户隐式偏好并询问，避免基于默认值猜测导致的任务失败

  - 搭建内部Agent评估体系时，参考分层验证+基础设施错误隔离机制，用确定性状态断言+LLM校验结合的方式减少评估误差

  - Agent架构选型时，针对自身业务场景和所用模型测试不同Harness的适配效果，无通用最优Harness，特定组合性能波动可达10pp以上

  - 优化Agent指令遵循能力时，优先攻坚响应格式、澄清规则、流程约束三类最高违规率的指令场景，投入产出比更高'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有Agent工具使用基准普遍缺失多轮用户交互、分维度指令遵循评估、跨Harness对比能力，也无法区分Agent本身错误和基础设施/模拟器/校验器引入的误差，无法真实反映实际场景下的Agent任务委托能力。
### 方法关键点
- 模拟35个真实服务（Gmail/Stripe/Slack等）的809个原生API，每个任务运行在独立沙箱，初始状态全局统一，避免环境干扰
- 覆盖4类任务设置：单轮执行(ST)、带行为指令单轮(IF)、多轮澄清(MT)、带行为指令多轮(MTIF)，共796个任务（396个开放验证集+400个隐藏测试集）
- 多轮任务搭载沉默用户模拟器，仅回答直接相关问题，不主动提供信息，还原真实用户交互特征
- 四层验证逻辑：确定性状态断言、DB变更校验、最终回复校验、指令遵循校验，仅全部通过才算成功，校验准确率经人工审核达92%-100%
- 支持1个裸Harness和4个主流终端用户Harness的同任务横向对比，可单独衡量Harness对性能的影响
### 关键实验结果
测试9个闭源+3个开源模型，最优模型-Harness组合（GPT 6 Astra+OpenHands）平均成功率70.0%，最强开源模型组合（Kimi K3+OpenClaw）成功率52.4%；多轮任务中29.5%的尝试未主动询问用户缺失信息就直接执行，其中仅4.7%成功；带行为指令的任务中30.6%的失败案例满足任务结果但违反行为约束；平均来看终端Harness和裸Harness表现基本持平，但特定模型-Harness组合性能波动可达±10pp以上。
### 核心结论
没有通用最优的Agent Harness，其效果高度依赖匹配的模型和任务场景，且Agent主动对齐用户隐式信息的能力是当前核心短板。

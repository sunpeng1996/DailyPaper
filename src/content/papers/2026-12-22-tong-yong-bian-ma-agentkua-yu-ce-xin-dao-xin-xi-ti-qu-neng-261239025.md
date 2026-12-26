---
title: 'Big Agent is Watching You: An Empirical Study of Things That Should Probably
  Not Work'
title_zh: 通用编码Agent跨域侧信道信息提取能力实证研究
authors:
- Xilin Xia
- Qianzhen Chen
- Tianfu Wang
- Zhezheng Hao
- Ziyan Liu
- Lixin Liu
- Heying Chen
- Yiyang Lu
- Haochen Luo
- Zishen Meng
affiliations:
- 中国科学技术大学
arxiv_id: '2612.39025'
url: https://arxiv.org/abs/2612.39025
pdf_url: https://arxiv.org/pdf/2612.39025
published: '2026-12-22'
collected: '2026-12-26'
category: Agent
direction: Agent能力评测 · 侧信道信息提取
tags:
- Agent Evaluation
- Side Channel
- Benchmark
- Coding Agent
- Privacy Risk
one_liner: 构建覆盖5类真实场景的60项侧信道任务基准BenchImpossible，测试15种Agent配置的隐秘信息恢复能力
practical_value: '- 做Agent能力评测时可复用BenchImpossible范式：固定输入+代码执行环境+自动化校验指标，降低复杂推理任务的评测成本

  - 电商/推荐场景隐私防护可参考结论：脱敏后的行为旁系数据（点击间隔、浏览时长等）也可能被通用Agent结合少量标注恢复用户敏感信息，需加强跨字段关联泄露校验

  - 自研编码Agent可参考顶级Agent的工具选型：优先集成NumPy、SciPy等科学计算库，信号提取任务内置FFT算子，约束求解任务内置断言校验逻辑提升准确率

  - 推荐风控/反作弊场景可复用跨样本关联思路：无直接标注时，通过未标注样本作为桥梁关联少量标注，提升异常行为召回率'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
侧信道信息提取传统上依赖特定领域专家知识，不同场景分析方法差异极大，通用大模型驱动的编码Agent具备自主选方法、写代码执行的能力，但尚未有系统性基准评估其跨域恢复隐秘信息的能力，相关隐私风险也缺乏量化依据。

### 方法关键点
- 构建BenchImpossible基准，覆盖办公车间、家居出行、网络数据、设备计算、AI服务5类真实场景共60项任务，输入为观测数据+问题提示，Agent需自主分析、写代码输出结果
- 评测指标设为Avg@3（180次尝试平均通过率）、Pass@3（至少1次成功的任务占比）、Pass3（3次全部成功的任务占比），所有任务均有自动化判分逻辑，允许合理等价解
- 测试15种主流Agent配置，统一分配900秒运行时长、独立工作环境，控制输入完全一致

### 关键实验结果
- 最优的GPT-6.3 Astra Avg@3达77.2%，Pass@3为85%（51/60任务至少成功1次），Pass3达71.7%
- 15款Agent在AI服务类任务上平均通过率达71.4%，在家居出行类任务上平均通过率仅27.1%；跨条件迁移任务平均通过率比参考匹配任务低9.7个百分点
- 零分错误答案仍可能泄露大量信息：家庭居住状态预测任务所有7份审计零分答案均至少正确识别46/48小时的居住状态，直播流检测任务零分答案的F1最高可达0.952

最值得记住的一句话：你的数据没有变，观察者变了。

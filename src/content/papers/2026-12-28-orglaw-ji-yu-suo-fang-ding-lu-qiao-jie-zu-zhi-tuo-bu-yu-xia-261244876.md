---
title: 'OrgLaw: Bridging Organizational Topology and Context Representation via Scaling
  Laws'
title_zh: OrgLaw：基于缩放定律桥接组织拓扑与上下文表示
authors:
- Yuzhou Chen
- Yifan Zhu
- Yan Wang
- Yu Mi
- Xuekun Zhang
- Runze Jiang
- Shuaike Dong
- Licheng Pan
- Bingyu Zhu
- Longtao Huang
affiliations:
- Zhejiang University
- Alibaba Group
- Peking University
arxiv_id: '2612.44876'
url: https://arxiv.org/abs/2612.44876
pdf_url: https://arxiv.org/pdf/2612.44876
published: '2026-12-28'
collected: '2026-12-29'
category: Agent
direction: 企业Agent · 上下文表示与缩放定律
tags:
- LLM Agent
- Scaling Law
- Context Representation
- Enterprise AI
- Benchmark
one_liner: 提出组织上下文缩放定律OrgLaw与基准OrgGrid，实现企业Agent最优上下文表示选择
practical_value: '- 搭建电商/企业内部Agent时，可根据组织架构、任务复杂度动态切换Raw/按源分类/实体中心/关系中心/时序5种上下文表示，无需固定某一种结构，平衡准确率与token成本

  - 长上下文Agent任务的成本预估可复用Logistic-Gamma回归框架，分别拟合成功率和token消耗，拟合R2可达0.9+，比树模型外推性更强、解释性更高

  - 涉及多角色审批、多步骤流程的Agent任务，失败核心原因不是信息检索缺失，而是流程合规判断错误，优化重点应放在规则校验模块而非召回精度

  - 业务上下文预处理只需保证事实一致性，不同组织方式带来的效果差距远大于内容本身，可快速AB测试选定最优结构，无需额外做内容蒸馏'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前企业级LLM Agent的上下文普遍被当作扁平token序列处理，忽略了组织架构、任务结构对Agent效果和执行成本的影响，缺乏可量化的缩放规律指导上下文表示选型，导致要么效果差要么token成本过高，无法适配复杂的企业多场景需求。

### 方法关键点
- 构建OrgGrid可控基准，覆盖84个组织场景、2688个跨域任务，将同一上下文统一映射为Raw、按源分类、实体中心、关系中心、时序5种事实完全等价的表示形式，排除信息损失干扰
- 提出OrgLaw缩放定律，用Logistic回归拟合任务成功率、Log-Link Gamma回归拟合token成本，输入特征包含组织架构、上下文长度、涉众范围、政策数量、工作流复杂度5个核心维度
- 设计条件感知的表示选择策略，基于成功率和相对token成本的加权效用，动态适配不同业务场景的最优上下文表示

### 关键实验
在10款主流LLM上测试，OrgLaw缩放模型对任务成功率的平均R2达0.842，对token成本的平均R2达0.993；动态选择策略在未见过的组织场景下85%的情况选到最优表示，相对Raw上下文平均提升成功率3.45个百分点，相对单模型最优固定表示降低token成本5.6%，在GLM-5.3上最高节省30.9%的token。

### 核心结论
企业Agent的任务失败主要由流程复杂度驱动，而执行成本由上下文长度和表示层级驱动，没有普适最优的上下文表示，动态选择可同时提升效果降低成本。

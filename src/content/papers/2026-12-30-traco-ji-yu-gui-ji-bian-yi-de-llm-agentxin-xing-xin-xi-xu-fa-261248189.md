---
title: 'TraCo: Trajectory Compilation for Recognizing Emerging Information Needs in
  LLM Agents'
title_zh: TraCo：基于轨迹编译的LLM Agent新兴信息需求识别方法
authors:
- Qiutong Chen
- Tingjie Wu
- Xinrui Yang
- Jianing Geng
- Zheli Liu
- Carl Yang
- Qingkai Zeng
affiliations:
- Nankai University
- Emory University
arxiv_id: '2612.48189'
url: https://arxiv.org/abs/2612.48189
pdf_url: https://arxiv.org/pdf/2612.48189
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: LLM Agent · 搜索轨迹信息需求识别
tags:
- LLM Agent
- Information Need
- Trajectory Analysis
- Program Compilation
- Search Agent
one_liner: 借鉴增量编译思路设计轨迹结构化+语义分析框架，提前识别Agent搜索过程中的隐式新信息需求
practical_value: '- 电商搜索Agent场景可复用跨步骤依赖跟踪方法，识别用户搜索过程中隐含的新需求（如用户浏览连衣裙材质结果后自动识别材质筛选需求），无需等待用户显式输入即可提前召回相关内容

  - 长会话生成式推荐系统可复用结构分析的IoU匹配+关联组构建方法，聚类分散在长会话中的关联行为，避免全量上下文喂给LLM，既降低token消耗又提升关联需求识别准确率

  - Agent动态query生成模块可复用<问题+目的>二元组需求定义，避免生成相同问题不同目的的重复query，减少无效检索（如电商客服Agent区分同一订单号查询的「查物流」「查退款」两类目的）'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有LLM Agent执行搜索任务时，检索过程本身会产生未被识别的新信息需求，64.5%的搜索轨迹存在这类隐式需求；而现有方法依赖LLM直接解析长上下文交互历史，容易遗漏分散的关联证据，导致回答错误或决策偏差。

### 方法关键点
1. 定义信息需求为<问题q, 目的p>二元组，仅当两者语义均等价时判定为同一需求，解决同一问题不同目的的新需求识别问题
2. 结构分析模块：构建轨迹分层索引，跟踪跨步骤动作依赖，用IoU匹配识别相同来源的检索结果，基于连通分量构建需联合校验的关联证据组
3. 语义分析模块：基于关联证据组和上一轮诊断报告，调用LLM重评估现有结论，输出需验证的<q,p>对与校验理由

### 关键结果
在LooGLE长文档推理、LoCoMo对话QA、ALFWorld交互决策3个基准，DeepSeek Flash、GLM-4.7两个底座上测试，TraCo在所有设置下主指标均排名第一，比最强基线最高提升10.45个百分点；无显式需求线索下新兴需求识别率达74.5%，41%的新兴需求属于同一问题的新验证目的。

**最值得记住的一句话**：信息需求的迭代不仅来自新问题的产生，还可能来自现有问题的验证目的变化，仅跟踪问题维度不足以覆盖全部需求变化。

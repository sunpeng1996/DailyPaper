---
title: 'GainRank: Marginal-Gain Reranking for Deep-Research Agents'
title_zh: GainRank：面向深度研究Agent的边际增益重排序方法
authors:
- Haodong Chen
- Shuai Wang
- Shengyao Zhuang
- Guido Zuccon
- Teerapong Leelanupab
affiliations:
- The University of Queensland
- Keenable.ai
arxiv_id: '2612.49492'
url: https://arxiv.org/abs/2612.49492
pdf_url: https://arxiv.org/pdf/2612.49492
published: '2026-12-30'
collected: '2027-01-01'
category: Agent
direction: Agent 搜索阶段边际增益重排序
tags:
- Reranking
- Agentic Search
- Cross-Encoder
- Marginal Gain
- Information Retrieval
one_liner: 基于访问历史感知边际增益的轻量交叉编码器重排序模型，提升研究Agent回答准确率并降低交互步骤
practical_value: '- 做Agent检索模块重排序时，可直接复用边际增益标签构造逻辑：将候选价值拆分为相关性p_rel和已访问覆盖度p_cov，两者乘积作为训练目标，无需gold
  answer即可完成标注，大幅降低标注成本

  - 电商推荐/搜索重排序场景可迁移该思路：将用户已点击/加购/购买商品作为历史覆盖项，优先推荐相关且未覆盖用户需求的候选，提升转化效率同时减少无效曝光

  - 多轮交互受限场景（如导购Agent、智能客服、限轮次搜索）优先采用该方案，可更早透出高价值未访问内容，在相同交互轮次限制下提升任务完成率'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
深度研究Agent依赖多轮搜索、文档访问完成复杂问题回答，传统相关性重排序仅判断候选与当前query的匹配度，不会过滤已访问文档覆盖过的内容，会占用结果位浪费Agent交互步骤，提升推理成本；现有Agent感知重排序方法大多依赖gold answer标注，落地成本高。

### 方法关键点
- 定义边际增益公式：`g = p_rel * (1 - p_cov)`，p_rel为候选与主问题的相关性概率，p_cov为候选有用信息已被访问历史覆盖的概率，高增益候选需同时满足相关且未被覆盖
- 离线用Qwen3.5-27B标注边际增益标签，无需gold answer，仅基于主问题、搜索上下文、访问历史即可判断相关性和覆盖度
- 基于0.6B参数量的Qwen3-Reranker微调，输入包含主问题、预搜索推理、当前子query、访问历史（仅保留访问文档标题和Agent访问后总结，控制输入长度），训练结合pointwise拟合损失和listwise排序损失

### 关键结果
- 跨4个一阶检索器验证，比无重排序平均提升回答准确率7.0个百分点（InfoSeek-Eval）、8.0个百分点（BrowseComp-Plus），同时减少Agent交互步骤
- 消融实验显示：引入访问历史提升准确率3.9pct，边际增益监督比纯相关性监督提升4.9pct
- 效果可迁移到8个一阶检索器、6个不同参数的Agent backbone，无需额外微调

### 核心结论
多轮交互场景下的重排序不能仅关注候选相关性，结合历史交互覆盖度评估边际价值，可在不改动上游检索器和主Agent的前提下大幅提升整体效率

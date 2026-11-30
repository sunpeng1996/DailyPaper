---
title: 'SuperNav-1.5: Structured Spatial Memory For Agentic Navigation Systems'
title_zh: SuperNav-1.5：面向智能体导航系统的结构化空间记忆
authors:
- Jiarui Guo
- Jinkai Zhang
- Yuanhong Yu
- Yongchen Zai
- Futang Zhu
- Ruizhen Hu
- Sida Peng
- Xiaowei Zhou
affiliations:
- Zhejiang University
- BYD New Technology Research Institute
- Shenzhen University
arxiv_id: '2611.29912'
url: https://arxiv.org/abs/2611.29912
pdf_url: https://arxiv.org/pdf/2611.29912
published: '2026-11-23'
collected: '2026-11-30'
category: Agent
direction: 智能体导航 · 空间记忆复用
tags:
- Embodied Agent
- Spatial Memory
- Navigation
- SLAM
- VLM
one_liner: 提出基于区域分割占据地图与智能体维护记忆节点的导航系统，支持跨会话记忆复用
practical_value: '- 记忆架构可借鉴：将语义记忆和几何底层能力解耦，上层LLM仅维护关键记忆节点，底层用专门工具处理路径规划等逻辑，降低LLM上下文开销，可迁移到多轮导购Agent、线下商户导航Agent的记忆模块设计

  - 重定位逻辑可复用：跨会话重定位时先由LLM基于当前观测做语义范围缩小，再做几何匹配，可解决推荐系统跨会话用户冷启动、多端用户身份对齐的匹配歧义问题

  - 效率优化思路：仅对关键区域做主动记忆留存，路过的未访问区域异步生成轻量描述，平衡记忆覆盖度和存储/检索成本，可迁移到用户行为记忆、商品池召回的分层存储设计'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有智能体导航的空间记忆方案存在明显缺陷：稠密场景图表示会给多模态大模型带来极高的推理和上下文开销，而图文记录类记忆无法直接转换为可执行的几何导航路径，难以支撑跨会话、多目标的长周期高效导航需求。

### 方法关键点
- 结构化空间记忆设计：以2D SLAM生成的区域分割占据地图为空间骨架，智能体主动维护带名称、场景描述、事实记录、SLAM位姿的记忆节点，同时自动生成未访问区域的文本描述作为探索线索
- 记忆构建流程：异步运行SLAM建图和轻量VLM关键帧打标，智能体通过工具调用主动创建/更新记忆节点，节点自动绑定当前SLAM位姿，实现语义信息与几何坐标的对齐
- 记忆使用逻辑：跨会话导航时先由智能体基于当前观测推理所属区域先验，缩小几何匹配范围完成重定位，再通过关键词/名称检索记忆节点，调用几何导航工具基于A*算法生成可执行路径，无需LLM推理逐步骤动作

### 关键实验
在HM3D-OVON、Habitat-GS、Demand-Bench等主流导航基准上测试：
1. HM3D-OVON val-unseen集1m阈值下成功率达80.00%，优于SuperNav、HarnessVLN等基线
2. Habitat-GS多目标任务SPL从SuperNav的0.1388提升到0.2494，序列第5个目标的成功率从39.47%提升到60.53%，长序列任务收益显著
3. 跨会话导航复用记忆时，SPL从无记忆的0.4364提升到0.5022，路径效率提升15%

### 核心结论
语义记忆与几何底层能力解耦的架构，既降低了大模型的推理开销，又让记忆具备可执行的落地路径，是长期智能体系统的核心设计思路。

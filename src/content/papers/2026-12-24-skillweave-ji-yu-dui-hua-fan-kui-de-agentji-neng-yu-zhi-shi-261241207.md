---
title: Evolving Agent Expertise from Conversational Feedback
title_zh: SkillWeave：基于对话反馈的Agent技能与知识库协同进化框架
authors:
- Changyue Wang
- Runzhong Qiao
- Qingyao Ai
- Mo Yu
- Blaze Chen
- Weihang Su
- Min Zhang
- Yiqun Liu
affiliations:
- Tsinghua University
- Tencent Hunyuan
arxiv_id: '2612.41207'
url: https://arxiv.org/abs/2612.41207
pdf_url: https://arxiv.org/pdf/2612.41207
published: '2026-12-24'
collected: '2026-12-27'
category: Agent
direction: Agent 非参数化技能与知识协同进化
tags:
- LLM-Agent
- Skill-Evolution
- Conversational-Feedback
- Non-parametric-Learning
- Knowledge-Base
one_liner: 无需参数更新和成功标签，仅从对话反馈协同进化Agent技能库、知识库和技能适用条件
practical_value: '- 复用SkillWeave批处理反馈流水线，无需更新LLM参数，即可将电商客服/导购Agent的历史对话反馈沉淀为可复用的场景化技能和领域知识库，实现业务效果快速迭代，规避参数微调的高成本和对齐风险

  - 技能附加「Avoid when」负触发条件、检索时BM25忽略负触发文本的设计，可直接复用在电商多场景技能匹配场景（如售前咨询、售后维权、商品答疑的规则差异），大幅降低技能误召回率

  - 增量聚类+主题聚合反馈再生成技能的机制，可解决电商用户评论、客服反馈稀疏碎片化的问题，提升零散用户信号的利用率

  - 技能附带长度校准规则的设计，可直接用于商品文案生成、客服自动回复等场景，控制输出长度符合业务规范，避免冗余信息'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
生产环境部署的LLM Agent积累了海量对话交互日志，用户自由文本反馈隐含了大量模型优化方向，但这类信号存在两大痛点：一是弱信号，无明确成功标签，单条反馈仅覆盖局部问题，需聚合大量案例才能提炼通用规则；二是信号混杂，单条反馈可能同时指向事实缺失、执行流程错误、过往技能误用三类问题，现有方法仅维护单一存储，要么只存事实不提炼流程，要么只提炼技能不存储事实也不管理适用边界，无法充分利用反馈信号，且大多需要更新模型参数，落地成本高。

### 方法关键点
- 全程冻结backbone无需参数更新，仅维护两个外部存储：技能库（每个技能包含适用场景、执行流程、负触发条件、知识库检索指令）、经外部证据校验的事实知识库
- 批处理更新流水线：每批日志先提取缺失事实入库，再增量聚类到对应任务簇，簇内按相似度拆分为细粒度任务主题，每个主题聚合足够案例后生成/更新对应技能
- 推理阶段优化：技能检索时BM25忽略负触发文本避免误召回，模型先看短目录判断是否加载完整技能，新增长度校准机制，根据技能对应任务的历史回复长度阈值压缩冗余输出

### 关键实验
在MemoryBench（法律、学术、开放域3个领域共19个子任务）和ExpertLongBench长文档任务上测试，跨DeepSeek-V4-Flash、Qwen3.5-27B、Gemini-3.7-Flash三个 backbone 均优于8个基线方案：MemoryBench平均得分比最强基线SimpleMem高3.9~4.5分，Legal领域最高提升10.6分；构建成本仅为同类技能进化方法的1/10~1/20，推理速度比内存类方法快2~7倍。

结构化拆分用户反馈的事实、流程、适用边界三类信号，非参数化协同进化比单一存储或参数微调方案更适合生产环境Agent的持续迭代。

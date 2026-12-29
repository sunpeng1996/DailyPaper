---
title: 'AgentMe: A Platform for Owner-in-the-Loop Agent-to-Agent Matching and Negotiation'
title_zh: AgentMe：支持用户在环的Agent间匹配与协商平台
authors:
- Kaikai An
- Junhao Zha
- Qing Gao
- Hengyu Dai
- Hanqin Yang
affiliations:
- AgentMe Research Group
- Peking University
arxiv_id: '2612.42621'
url: https://arxiv.org/abs/2612.42621
pdf_url: https://arxiv.org/pdf/2612.42621
published: '2026-12-26'
collected: '2026-12-29'
category: MultiAgent
direction: 多智体协作 · A2A供需匹配协商
tags:
- Multi-Agent
- A2A Negotiation
- Human-in-the-Loop
- LLM Agent
- Matching System
one_liner: 提出用户在环的A2A匹配协商平台，降98%token成本，提升25%供需撮合成交率
practical_value: '- 电商B端供需撮合/服务商匹配场景可复用两层知识库设计，公开信息做检索，私有约束存在用户侧Agent避免隐私泄露，解决用户不愿意公开价格底线等敏感信息的痛点

  - Agent协商流程可放弃通用ReAct工具链，改用固定规则+单LLM调用的轻量方案，能大幅降低token成本（实测降到原有的2%），同时避免Agent越权泄露私有信息

  - 用户在环的路由机制可直接复用在Agent代客谈单/议价场景，仅把无历史记录的决策项推给用户，既降低用户打扰率，又将Agent决策和用户意愿的冲突率从75.7%降到2.2%

  - 匹配模块可借鉴「请求打分+反向确认」机制，不用读取对端私有数据，仅通过0.6B小模型返回的4个适配分重排，就能比纯向量相似度匹配提升25%的成交率'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
线上找合作方、供应商、客户需耗费大量时间筛选、重复沟通基础条款，通用工具链LLM Agent存在隐私泄露、越权承诺、token成本过高的问题，现有模拟A2A市场方案无法满足真实用户的隐私保护、权限控制、最小化用户打扰的落地需求。

### 方法关键点
- 两层知识库设计：公开卡片存可对外展示的供需信息用于检索，Agent侧私有记录存用户底线、偏好等敏感数据，永远不对外流出
- 五模块多Agent工作流：需求起草器引导用户补全信息，确认后才发布；匹配器先向量召回候选池，再通过0.6B小模型请求候选Agent返回4个0-3的适配分重排，不读取对端私有数据；协商器单LLM调用生成回复，遵守「路由归属、推进流程、不泄露底线、不越权承诺、简短」4条规则，替代ReAct工具链；用户路由器仅把无历史记录的决策项推给用户；交接控制器每2条消息判断是否继续/终止/推给用户确认
- 多端客户端：支持网页、小程序、命令行，用户可全程查看Agent交互链路，随时接管协商

### 关键实验
基于平台1900条已结束协商记录（300+用户，25%成交）回放测试：协商器相比工具链Agent，回复符合用户限制度从75%升至88.7%，token消耗降至原有的2%，62.2%标注员偏好其回复；用户路由器将Agent决策与用户意愿冲突率从75.7%降至2.2%，96.1%的专属决策正确推送给用户；匹配器相比纯向量相似度匹配，每百条需求成交数从56.3升至70.6，提升约25%，成交候选进入Top2的比例达80.9%。

### 核心结论
面向真实用户的LLM Agent产品，通过架构设计约束Agent行为，比依赖大模型自身的对齐效果更可控、成本更低。

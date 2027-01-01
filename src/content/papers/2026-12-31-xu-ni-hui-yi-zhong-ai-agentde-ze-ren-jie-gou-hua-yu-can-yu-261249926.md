---
title: When Should AI Join In? Structuring and Pacing AI Agent Participation in Virtual
  Meetings
title_zh: 虚拟会议中AI Agent的责任结构化与参与时机调控框架
authors:
- Longfei Chen
- Yun Wang
- Liwenhan Xie
- Sean Rintel
- Yan Lu
- Quan Li
affiliations:
- 上海科技大学
- 微软亚洲研究院
- 新加坡国立大学
- 微软剑桥研究院
arxiv_id: '2612.49926'
url: https://arxiv.org/abs/2612.49926
pdf_url: https://arxiv.org/pdf/2612.49926
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: Agent 主动协作的责任划分与时机调控
tags:
- Proactive-Agent
- Meeting-Collaboration
- Role-Specialization
- Timing-Regulation
- Multi-Agent
one_liner: 提出角色分治+计划调速双循环的主动式会议Agent框架，降低干预干扰
practical_value: '- 主动式Agent（直播场控Agent、客服Agent、运营辅助Agent等）可直接复用「动作生成与执行时机解耦」设计：先将候选动作存入等待队列，再根据实时场景状态（用户对话间隙、直播弹幕停顿、操作空闲期）判断是否执行、合并或丢弃，避免打断用户当前操作。

  - 多角色分治架构可迁移到客服、内容运营等复杂场景：将任务拆为进度管控、内容沉淀、互动调节、信息检索4个独立专项Agent，职责边界清晰，用户更容易建立稳定预期，比单全能Agent的出错率更低、可解释性更强。

  - 工程实现可参考`plan-and-pace`双循环配置：生成候选动作的planning循环每10s跑一次，执行时机判断的pacing循环每3s跑一次，不同优先级动作分配独立执行通道（静默更新类动作不抢占语音/弹窗公共通道），平衡实时性和资源消耗。'
score: 8
source: arxiv-cs.HC
depth: full_pdf
---

### 动机
现有主动式AI Agent参与虚拟会议时存在三大痛点：单全能Agent的职责边界模糊，用户无法形成稳定预期；干预时机不当，即便内容相关也容易打断人类对话；大量候选动作在等待发送的过程中就已过时，造成资源浪费，缺乏可落地的统一框架同时解决责任划分与时机调控问题。

### 方法关键点
- 先完成12人Wizard-of-Oz形成性研究，提炼出3个设计原则：按稳定可识别的职责划分Agent角色、候选动作生成与执行时机解耦、等待中的动作持续重评估 relevance。
- 提出双支柱行为框架：将Agent责任按4类协同目标拆分（进度管理、共享上下文维护、互动调节、信息增强）；核心`plan-and-pace`双循环：planning循环每10s生成候选动作存入等待队列，pacing循环每3s重评估候选动作，分配执行、延迟、合并、丢弃4种处置结果。
- 落地为Chorus多Agent系统：4个专责Agent独立运行，共享会议状态但仅拥有对应职责的工具权限，语音类动作需通过2s静音门控，静默工作区更新无需抢占公共注意力通道。

### 关键结果
- 形成性研究：11个故意错时的内容相关干预中仅18%被讨论采纳，73%造成对话中断；41个时机合适的同质量干预中68%被采纳，仅7%造成干扰。
- Study2（N=9）：带pacing机制的干预被判定为「内容相关且时机恰当」的比例比无pacing组高67%，冗余过时干预占比从42%降至8%。

### 核心洞见
主动式Agent的用户体验，干预时机的影响往往大于干预内容本身，动作生成与执行时机解耦是降低打扰、提升接受度的核心手段。

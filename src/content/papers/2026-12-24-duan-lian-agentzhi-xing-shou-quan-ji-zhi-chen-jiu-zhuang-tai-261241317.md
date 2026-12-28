---
title: When Can a Disconnected Agent Act? Budgeted Policy Leases and Safe Abstention
  Under Stale State
title_zh: 断连Agent执行授权机制：陈旧状态下的预算策略租约与安全弃权
authors:
- Muralidhar Kurni
- Ramesh Krishnamaneni
affiliations:
- Anantha Lakshmi Institute of Technology & Sciences, India
- IBM, USA
arxiv_id: '2612.41317'
url: https://arxiv.org/abs/2612.41317
pdf_url: https://arxiv.org/pdf/2612.41317
published: '2026-12-24'
collected: '2026-12-28'
category: Agent
direction: Agent断连场景授权安全优化
tags:
- Agent Safety
- Offline Authorization
- Policy Lease
- Stale State
- Exact Inference
one_liner: 提出时限策略租约授权框架，解决断连Agent在陈旧策略状态下的误授权问题
practical_value: '- 断连场景下的Agent工具调用授权可复用policy lease机制，替代传统KV cache缓存权限判定结果，大幅降低误授权风险

  - 多策略模块的树形任务交互场景下，ACFI推理方法可将授权判定效率提升近10倍，适合端侧Agent低延迟需求

  - 电商端侧导购Agent离线运行时，可基于预算租约配置灵活度阈值，平衡授权覆盖范围与安全风险'
score: 7
source: arxiv-cs.LG
depth: abstract
---

### 动机
端侧/离线Agent断连时无法访问实时策略服务获取授权，传统缓存权限判定的方式在策略更新后会产生大量误授权，缺少安全可靠的断连授权机制。

### 方法关键点
1. 提出时限绑定、强制生效的策略租约替代缓存判定结果，通过预算租约选择在灵活度下限约束下最大化可证ALLOW/DENY决策的加权收益
2. 针对树形交互的独立策略模块，提出自适应通道因子推理（ACFI）算法，保留特征相关性的同时输出精确推理结果

### 关键结果
- 模拟实验中策略租约机制零误授权，比陈旧缓存方案减少136次误放行
- ACFI比显式直接接口商方法推理速度快9.5倍
- 720次工具调用模拟中，共认证92次允许、183次拒绝决策，拦截13次非法策略更新

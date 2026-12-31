---
title: 'ProtoGuard: Safe and Token-Efficient LLM Agent Interaction Through Formal
  Protocols'
title_zh: ProtoGuard：基于正式协议的安全低Token开销多Agent交互框架
authors:
- Tzu-Chun Chen
- Sibtain Hamayun
- Ping Hou
- Yang Li
- Trang Thi Nguyen
- Nobuko Yoshida
affiliations:
- Microsoft Frontier Co.
- University of Oxford
arxiv_id: '2612.48936'
url: https://arxiv.org/abs/2612.48936
pdf_url: https://arxiv.org/pdf/2612.48936
published: '2026-12-30'
collected: '2026-12-31'
category: MultiAgent
direction: 多智体协调 · 形式化协议校验与运行时管控
tags:
- MultiAgent
- MPST
- Protocol Validation
- Runtime Governance
- Agent Orchestration
one_liner: 结合多方会话类型与LLM实现多Agent交互静态校验+运行时管控，大幅提升成功率并降低开销
practical_value: '- 电商/广告场景的多Agent协作链路（如智能客服群、选品Agent流程、素材多角色审批）可直接复用「静态协议校验+预发送门控+协议感知调度」架构，避免死锁、提前执行等协同故障

  - 运行时仅调度有可执行动作的Agent，禁止无效LLM调用，实测可降80%执行时间、90%+Token开销，可直接迁移到所有多Agent工作流优化成本

  - 复杂多角色审批/流转场景可复用MPST全局协议转角色本地合约的思路，比普通工作流引擎降低70%+协同错误率，目标完成率从20%级提升至98%+'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
当前LLM多Agent协作普遍基于工作流图或角色提示实现协调，仅做结构/输入输出校验无法避免死锁、决策未传播、提前执行等交互故障，LLM的随机性还会导致运行时偏离预设流程，现有方案协同成功率极低、Token开销极高，无法落地到对可靠性要求高的业务场景。
### 方法关键点
- 基于多方会话类型(MPST)形式化框架，先由LLM起草全局交互协议，经νSCR工具链做静态有效性校验，校验不通过则基于诊断信息迭代修复，直到生成可投影的有效全局协议
- 将有效全局协议投影为每个角色的本地合约，自动生成对应角色的提示词，同时基于合约生成扩展有限状态机(EFSM)用于运行时管控
- 运行时管控包含三层机制：预发送门控校验所有消息的格式、时序、值约束，仅合法消息才投递；协议感知调度仅唤醒当前有可执行动作的Agent，避免无效调用；全链路可重放做合规性校验
### 关键结果
在4个多Agent基准（4角色支付结算、6角色代码迁移、6角色财务报表、7角色软件发布审批）上对比不同配置及主流工作流基线：全配置下宏观平均目标完成率(GCR)从无协议基线的4.1%提升到98.9%，无任何交付级协议违规；平均执行时间从249.6s降到47.6s，单成功运行Token开销降低91.5%；对比LangGraph、Microsoft Agent Framework等主流工作流方案，GCR从最高22.6%提升到98.9%，Token开销仅为前者的1/25~1/462。
### 核心结论
对于多Agent系统，仅靠角色提示或普通工作流不足以保障协同可靠性，经过形式化校验的全局协议+运行时强制管控是实现高可靠、低成本多Agent协作的核心路径。

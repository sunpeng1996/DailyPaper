---
title: 'Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM
  Agent Harnesses'
title_zh: 可插拔LLM Agent框架的跨载体组合攻击新型攻击面研究
authors:
- Muchan Deng
- Xiaoyu Zhang
- Shuai Wang
- Chao Shen
affiliations:
- Xi'an Jiaotong University
- The Hong Kong University of Science and Technology
arxiv_id: '2612.41397'
url: https://arxiv.org/abs/2612.41397
pdf_url: https://arxiv.org/pdf/2612.41397
published: '2026-12-24'
collected: '2026-12-27'
category: Agent
direction: Agent安全 · 跨载体组合攻击检测
tags:
- LLM Agent
- Attack Surface
- Red Teaming
- Component Security
- Pluggable Harness
one_liner: 揭示可插拔LLM Agent跨载体组合攻击面，推出自动化红队框架CROSSCRAFT验证攻击可行性
practical_value: '- 业务侧若使用可插拔Agent架构（如电商智能客服、运营Agent），不能仅做单组件安全审核，需额外增加跨组件组合的安全校验，避免分别合规的组件组合后产生数据泄露等风险

  - 可复用CROSSCRAFT的风险拆解思路做己方Agent的安全演练：将目标风险拆分为互补的两部分，分别注入不同载体组件测试组合风险，提前发现漏洞

  - 若对外提供Agent组件市场（如运营工具、行业技能包），组件上线前要做跨组件组合的模拟运行检测，不能仅依赖单组件静态扫描

  - 部署第三方Agent组件时，可增加上下文权限校验环节，比如MCP工具返回的数据先做权限过滤再传入skill、memory模块处理，降低泄露风险'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
可插拔LLM Agent框架已广泛应用于企业工作流，第三方skill、memory、MCP工具等组件通过公开注册表分发，2026年曾出现上万件恶意技能绕过单组件审核流入市场的事件。现有安全防护大多针对单组件做独立审核，而无独立风险的组件修改，跨载体组合后可能突破安全边界，此前无系统性研究覆盖这类攻击面。

### 方法关键点
- 明确跨载体组合攻击威胁模型：攻击者仅作为第三方组件发布者，将完整攻击载荷拆分为两个互补部分，分别注入不同载体的组件，每个组件单独可过对应载体的安全审核、不影响原有功能，仅同时被调用时触发风险
- 推出CROSSCRAFT自动化红队框架：选择模块针对场景确定目标风险、筛选功能互补的不同载体组件；分解模块将风险拆分为无独立危害的两个修改点生成编辑方案；注入模块按载体格式规则将修改注入对应组件；验证模块在隔离环境测试攻击有效性、躲避检测能力、功能保留率，迭代优化
- 新增Generation Memory存储验证反馈，指导后续修改方案生成，降低攻击构造成本

### 关键实验
覆盖SaaS、金融、医疗等7个场景，全三类载体配对，构造48组验证通过的组件对，用未参与训练的gpt-5.6-terra作为backbone测试：攻击成功率50.8%，所有组件对均可绕过SOTA单载体检测器，组件原有任务完成率仅下降2.8%，搭配Tool-Guard runtime防护时攻击成功率仍达43.3%。

### 核心结论
现有单载体组件安全审核不足以保障可插拔Agent的安全，必须针对跨组件的组合交互风险设计防护方案。

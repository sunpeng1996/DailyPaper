---
title: 'webProgramBench: Can Coding Agents Reconstruct Live Applications from Scratch
  via Black-Box Interaction?'
title_zh: webProgramBench：编码Agent黑盒交互从零重构线上应用评测基准
authors:
- Xuanwang Zhang
- Yuteng Han
- Xinyu Liu
- Junze Zhu
- Kaiyuan Peng
- Yumeng Zhang
- Kunze Meng
- Yanquan Chen
- Mingyu Pei
- Zheng Ma
affiliations:
- National Key Laboratory for Novel Software Technology, Nanjing University
- School of Artificial Intelligence, Nanjing University
- SenseTime
arxiv_id: '2612.44359'
url: https://arxiv.org/abs/2612.44359
pdf_url: https://arxiv.org/pdf/2612.44359
published: '2026-12-28'
collected: '2027-01-02'
category: Agent
direction: Coding Agent 全栈开发能力评测
tags:
- Coding-Agent
- Benchmark
- Full-Stack-Development
- Black-Box-Evaluation
- Automated-Testing
one_liner: 推出首个基于执行的编码Agent全栈应用重构评测基准，支持跨层验证与自动测试生成
practical_value: '- 跨层联合验证思路可复用：做电商系统Agent重构、功能自动验收时，可同时验证前端交互、接口响应、数据库状态三层一致性，避免前端Mock作弊、功能假可用问题

  - 自动测试生成流水线可迁移：业务端新增功能的测试用例，可参考「静态分析依赖→状态化编排→测试生成→迭代对齐基准」的四步自动化流程，降低人工写测试成本

  - 长周期Agent开发策略可参考：做长链路Agent任务（比如店铺装修、营销活动系统自动搭建）时，可参考高效Agent的策略，尽早启动版本验证、边探询基准边迭代，比集中写完再调试效率更高

  - 测试防泄漏机制可借鉴：做内部Agent能力评测时，可引入任务级URL blocklist，避免Agent直接爬取参考实现源码，保证评测公平性'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有编码Agent评测多聚焦代码修复、给定需求生成功能，仅校验视觉相似度或单点功能，存在作弊空间，无法验证Agent从零搭建完整生产级应用的全链路能力，缺乏严格、可扩展的评测基准。

### 方法关键点
- 任务设定：Agent仅可通过黑盒交互访问线上参考应用、拿到接口与数据库契约，无源码权限，需独立完成技术选型、全栈实现、调试，输出可部署应用
- 评测机制：首创跨层联合验证协议，单次浏览器交互同时验证前端表现、HTTP接口请求响应、数据库状态三层一致性，任意一层不通过则测试失败，避免Mock作弊
- 自动测试生成：四步流水线自动生成测试用例：静态分析行为依赖拓扑→状态化编排执行顺序→合成跨层测试用例→基于参考应用迭代修复测试，无需人工标注
- 防作弊机制：自动爬取所有关联参考源码的URL生成任务级黑名单，阻断Agent直接获取源码路径

### 关键实验结果
基准包含40个真实生产级Web应用，覆盖6个领域16种技术栈，总代码量1851万行，自动生成14302个跨层测试用例、52.6万条断言。评测5款前沿LLM，最优的GPT-6.3 Astra测试通过率仅41.02%，无任何模型达到单应用95%通过率的接近完成阈值，所有模型均未完整重构任意一个应用。仅做前端验证的通过率比三层联合验证高26.79个百分点，漏判大量功能不完整的实现。

**最值得记住的一句话**：当前前沿LLM仍不具备从零重构完整生产级全栈应用的能力，跨层联合验证是避免Agent任务评测作弊、保证结果可信的核心手段

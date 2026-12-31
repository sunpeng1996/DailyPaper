---
title: 'LOOM: A General-Purpose Data System Design for Pushing Verifiable Environments
  to the Capability Frontier'
title_zh: LOOM：面向可验证Agent任务生成的通用数据系统设计
authors:
- Weijun Zeng
- Jiani Li
affiliations:
- NewMoon AI
arxiv_id: '2612.48987'
url: https://arxiv.org/abs/2612.48987
pdf_url: https://arxiv.org/pdf/2612.48987
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: Agent 可验证训练环境与任务生成
tags:
- CodeAgent
- VerifiableEnvironment
- TrainingDataGeneration
- Benchmark
- Docker
one_liner: 拆分环境、合成、校验三层架构，低成本生成多类型可验证软件工程Agent训练任务
practical_value: '- 搭建业务Agent（如电商运营Agent、推荐策略迭代Agent）时，可借鉴三层解耦架构：将执行环境、通用任务合成逻辑、场景校验规则（对应适配器）拆分，新增场景仅需开发适配规则，无需重构底层，大幅降低复用成本

  - 构建业务可验证环境时可复用Super Docker思路：将常用工具、多版本业务依赖预打包到统一镜像，支持任意历史版本离线回放，比如电商投放系统的环境镜像可预存各版本API依赖，将历史任务的环境构建覆盖率提升50%以上

  - 生成Agent训练数据/做效果评测时，可复用双Agent+多层校验流程：一个Agent生成任务/候选解，另一个Agent构造反例做对抗校验，提前过滤奖励黑客问题，比如商品文案生成、Query改写的训练数据构建可用该流程提升数据质量'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前Agent训练数据生成pipeline普遍绑定特定任务的环境、生成逻辑与校验规则，复用性极低；仅依赖历史记录挖掘的任务覆盖范围有限，可验证能力的边界直接限制了Agent的能力上限，亟需通用的可验证任务生成系统。

### 方法关键点
- 三层解耦架构：完全拆分可验证环境、共享任务合成基础设施、评估适配器：① 环境层通过Repo2Env生成Super Docker镜像，打包多版本仓库依赖，支持离线回放任意历史commit；② 共享层采用5步统一合成流程（候选设计→实现→打包→试跑→评审交付），由双Agent协同完成所有任务的生成校验；③ 适配器层单独定义每个任务类型的输入、交付物、校验规则，新增任务仅需开发适配器。
- Super Docker构建逻辑：按依赖声明对仓库commit分组，每组选代表节点预缓存依赖，Agent基于构建日志自动迭代Dockerfile，支持最长24个月的历史commit离线构建。
- LoomBench构建：按仓库家族拆分训练/评测集避免数据泄露，覆盖10类软件工程任务，分层采样保证各任务权重均衡。

### 关键结果
- 1000个仓库对比实验显示，Super Docker的24个月连续离线构建覆盖率从仅打包最新commit的镜像的32.0%提升至82.1%，镜像体积仅增加18.8%，单仓库构建的LLM调用成本平均0.067美元。
- 共生成1284个跨9种编程语言、10类任务的可验证任务，单任务平均合成成本1.51美元，93.2%的任务存在可通过全部校验的参考解。

可验证能力的边界就是Agent能力的边界，通过解耦环境、合成逻辑、校验规则可以低成本大幅扩展可验证任务的覆盖范围。

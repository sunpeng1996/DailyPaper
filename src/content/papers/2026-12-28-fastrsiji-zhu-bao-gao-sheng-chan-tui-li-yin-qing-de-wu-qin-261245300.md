---
title: 'FastRSI Technical Report: Fast, Non-Intrusive Recursive Self-Improvement on
  Production Inference Engines'
title_zh: FastRSI技术报告：生产推理引擎的无侵入快速递归自优化系统
authors:
- Yifei Wu
- Luping Wang
- Jiyu Luo
- Weigao Chen
- Haoran Geng
- Wenchao Wu
- Rui Zhang
- Yonghe Zhang
affiliations:
- Alibaba Group
arxiv_id: '2612.45300'
url: https://arxiv.org/abs/2612.45300
pdf_url: https://arxiv.org/pdf/2612.45300
published: '2026-12-28'
collected: '2026-12-29'
category: LLM
direction: LLM推理引擎 无侵入自优化提速
tags:
- InferenceEngine
- SelfOptimization
- MoE
- SGLang
- vLLM
one_liner: 无侵入适配原生SGLang/vLLM推理引擎，迭代效率提2.26倍，优化后推理吞吐量最高升3.89倍
practical_value: '- 业务部署SGLang/vLLM作为RAG/Agent推理底座时，可直接引入FastRSI做无侵入性能调优，无需修改原有引擎代码，即可获得11.7%~42.9%的推理吞吐量提升

  - 其分层资源复用（R2/R3重建）逻辑可迁移到推荐系统大模型召回/排序服务的迭代场景：更新调度策略、kernel、并行配置时，复用已加载权重、NCCL通信组，将服务重启耗时从分钟级压缩到秒级

  - RevaFX复用原生调度器做虚拟时钟仿真的思路，可复用在推荐流量调度方案仿真环节，无需引入真实流量即可预判内存瓶颈、调度逻辑合理性，降低线上试错成本'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
生产环境SGLang、vLLM等推理引擎迭代调度策略、GPU kernel、内存池配置时，需全量冷重启，单次耗时85~318s，其中73%~86%的时间消耗在重启流程而非性能验证；96%的GPU试错无收益，GPU利用率低于20%的时间占比达88.6%~96.2%，现有自优化方案要么需fork引擎源码兼容性差，要么依赖定制runtime无法适配原生生产部署。
### 方法关键点
- 基于5方法适配器无侵入对接原生SGLang/vLLM，分层管理资源生命周期：会话权重库、进程通信组、引擎实例三层，小改动走R2流程（复用进程、权重、通信组，仅重建引擎实例，耗时4.4~8.8s），大改动走R3流程（复用权重库，仅重建进程组）
- 内置RevaFX性能模型，直接复用引擎原生Python调度器做虚拟时钟重放，提前筛除无效方案，不设硬性能准入阈值避免漏掉真实收益的优化点
- 设计异步预加载流水线，将编译、模块导入等CPU操作与GPU执行并行，所有优化结果均通过无FastRSI依赖的原生进程R4认证，避免暖测缓存漂移
### 关键结果
在RTX PRO 5000、H20、H800集群测试，覆盖稠密LLM、511GB MoE、视频扩散模型，对比串行冷重启基线：8候选迭代试错效率提升2.26倍，认证后吞吐量较冷重启搜索高11.7%~42.9%，511GB MoE场景观测效率提升47.7%；优化后LLM推理吞吐量达原生的1.59~3.89倍，Batch=128下最高达5.30倍，视频生成速度提升1.46倍。
### 核心结论
生产级系统的自优化核心不是追求极致热补丁速度，而是在保证兼容性、正确性的前提下最大化资源复用和试错效率

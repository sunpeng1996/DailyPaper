---
title: 'Cast: Locality-Aware Co-location for Efficient Multi-Agent LLM Serving'
title_zh: CAST：感知局部性的共部署策略实现高效多智能体LLM推理服务
authors:
- Seungjae Lim
- Sukmin Cho
- Sumin Lee
- Youngjin Kwon
affiliations:
- KAIST
arxiv_id: '2612.46239'
url: https://arxiv.org/abs/2612.46239
pdf_url: https://arxiv.org/pdf/2612.46239
published: '2026-12-28'
collected: '2026-12-30'
category: Agent
direction: 多Agent LLM服务的共部署优化
tags:
- Multi-Agent
- LLM Serving
- KV Cache
- MoE
- Prefix Reuse
one_liner: 提出基于成本模型的多Agent共部署策略，大幅降低MoE架构下多Agent工作流的推理延迟
practical_value: '- 业务侧多Agent系统（如电商导购多角色Agent、广告创意生成多Agent）可按角色特征分组部署：将前缀复用间隔长、输入重的Agent与输出长、延迟敏感的Agent拆分到不同实例，减少KV
  cache竞争和prefill-decode干扰，直接降低端到端延迟

  - 可复用其Agent profile设计思路：离线统计每个角色Agent的prompt长度、输出长度、调用间隔、可复用前缀分布，作为调度和部署的核心依据，无需实时采集全量请求数据

  - 可对接上层MAS框架的任务结束/上下文重置信号，主动回收失效的KV cache，比单纯LRU淘汰策略提升20%以上的KV缓存利用率，尤其适合长上下文多Agent场景

  - MoE模型部署场景下，可参考其专家重叠度计算逻辑，将频繁激活相同专家的Agent归为一组，减少HBM带宽占用，解码速度最高可提升40%'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有多Agent LLM服务仅依赖缓存亲和性调度，未考虑同实例共享资源的Agent之间的KV cache竞争，大量可复用前缀被提前驱逐，无法转化为实际缓存命中；MoE架构场景下也未平衡专家复用收益与prefill-decode干扰的冲突，导致整体推理延迟居高不下。

### 方法关键点
- 构建Agent部署成本模型，联合预估候选分组的前缀保留时间、缺prefill需求量、专家重叠度、单步执行延迟，通过固定点迭代求解候选分组的综合执行成本，避免单维度优化的局部最优
- 运行时部署三大核心组件：DP Router优先按缓存亲和+KV剩余容量路由请求，Runtime Monitor定期更新Agent profile并动态调整分组，Prefix Cache GC接收上层MAS的失效信号主动回收无效KV
- 支持分组调整时的KV后台热迁移，在Agent调用间隙完成前缀KV迁移，避免分组切换导致的缓存失效开销

### 关键实验
基于vLLM实现，在AutoGen的4类典型多Agent工作流（SWE-bench、AppWorld、GDPval、GAIA）上验证，对比Agentix、ThunderAgent等SOTA方案，2卡DP部署下平均调用延迟降低11%~44%，平均任务完成时间降低11%~42%，P99调用延迟降低29%~64%，长间隔（>128s）前缀的缓存命中率从8%提升至62%。

### 核心结论
多Agent场景下仅靠缓存亲和调度不足以释放前缀复用和MoE架构的性能潜力，基于Agent特征的分组部署可以同时放大前缀复用、专家复用的收益，还能降低prefill-decode干扰，是无需修改模型的高性价比优化手段。

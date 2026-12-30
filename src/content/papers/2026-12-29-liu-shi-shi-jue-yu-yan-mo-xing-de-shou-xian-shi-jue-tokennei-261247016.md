---
title: 'Bounded Visual-Token Memory for Streaming VLMs: Structural Priors, Granularity,
  and Readout Dilution'
title_zh: 流式视觉语言模型的受限视觉Token内存：结构先验、粒度与读出稀释
authors:
- Haomin Luo
- Ersha Li
affiliations:
- University of Cambridge
- Models2 AI Lab
- The Hong Kong University of Science and Technology
arxiv_id: '2612.47016'
url: https://arxiv.org/abs/2612.47016
pdf_url: https://arxiv.org/pdf/2612.47016
published: '2026-12-29'
collected: '2026-12-30'
category: Multimodal
direction: 多模态大模型 · 流式VLM内存优化
tags:
- Streaming VLM
- Bounded Memory
- Token Eviction
- Attention Dilution
- Multimodal Inference
one_liner: 提出SEU-Mem受限流式视觉Token内存架构，拆解三类核心规律，零参先验追平训练策略效果
practical_value: '- 端侧多模态Agent（直播导购、短视频理解、线下巡检）可直接复用SEU-Mem双分层设计：保留最近未压缩帧FIFO做实时感知，历史帧用低开销池化压缩换更长时间跨度覆盖，写延迟仅3ms/帧，比H2O等KV缓存方案快23倍

  - 所有内存评分特征做[0,1]归一化避免激活饱和，零参结构先验即可达到和训练策略相当的效果，无需额外在线训练，适配边缘部署低开销要求

  - 流式长序列推理不要盲目扩大内存容量，容量翻倍会因softmax注意力稀释掉7.6pp精度，用查询条件MMR压缩到128个视觉Token可提升3~7.8pp效果

  - 不要把结构化元数据（时间戳、计数、事件头）直接塞入上下文给冻结VLM，会触发数字语义干扰，导致数字类生成任务精度下降60+pp，元数据应放在内存管理侧而非暴露给解码器'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
流式VLM落地端侧（可穿戴设备、直播导购Agent、线下巡检机器人）需要严格限制持久内存占用和推理上下文Token数，现有缓存方案未隔离写策略、时空粒度、读出格式与冻结解码器上限的影响，易出现历史信息丢失、特征饱和、注意力稀释等问题，实际落地性能虚高。
### 方法关键点
- 严格双预算约束：持久内存≤2MiB，读出Token≤512，1112帧224×224视频流压缩比达139:1
- SEU-Mem双分层内存架构：未压缩最近帧FIFO缓存保障实时感知，离散历史事件库配16Byte四元时间头，用非混合BoundaryKeep机制关联重复事件，无损失向量平均
- 8维内存评分特征全部归一化到[0,1]避免tanh饱和，零参结构先验SEU-Prior无需训练即可执行eviction策略
- 读出端支持直接时序读出、查询感知MMR压缩读出两种模式
### 关键结果
基于Qwen2.5-VL-3B-Instruct完成28万+流式QA评测，覆盖Main-96、EgoSchema-500、StreamingBench-1375、T1-952基准，对比SlidingWindow、H2O、KeyRec等7个baseline：
1. 消除特征饱和后零参SEU-Prior在Main-96达43.75%、EgoSchema-500达47.2%，和10轮反事实训练策略效果差距≤1.2pp
2. 等字节下历史帧从64Token池化到16Token，EgoSchema-500所有策略精度提升1.4~3.6pp，离散槽策略在T1-952提升1~10.77pp，原型合并策略下降2~4.4pp
3. 内存槽从512扩到1024，线索保留率提升10pp但精度下降7.6pp，MMR压缩到128视觉Token精度提升3.12~7.81pp，插入结构化元数据会导致数字生成任务精度下降62.5pp

> 最值得记住：流式长序列内存优化核心不是盲目扩容量，而是固定预算下平衡时空粒度、优化读出策略，零参结构先验往往能达到和复杂训练策略相当的落地效果

---
title: 'InMem: Your VLM Already Knows What to Remember in Streaming Video'
title_zh: 《InMem：基于VLM内置能力的流式视频记忆选择框架》
authors:
- Jingyang Chen
- Chao Huang
- Xianming Hu
- Shaojie Zhang
- Ruoceng Zhang
- Jie Zhang
- Kai Zhang
- Pei Fu
- Jian Luan
affiliations:
- Fudan University
- University of Rochester
- East China Normal University
- MiLM Plus, Xiaomi Inc.
arxiv_id: '2612.28931'
url: https://arxiv.org/abs/2612.28931
pdf_url: https://arxiv.org/pdf/2612.28931
published: '2026-12-18'
collected: '2026-12-31'
category: Multimodal
direction: 多模态大模型 · 流式视频记忆优化
tags:
- VLM
- Streaming Video
- Memory Management
- KV Cache
- Zero Training
- Video QA
one_liner: 免训练无额外模块的流式视频VLM记忆管理框架，大幅提升历史回溯任务准确率
practical_value: '- 流式内容（直播、用户长行为序列）处理可复用「事件分块+低分辨率缓存+高分辨率重查」的两级存储策略，平衡内存占用与召回精度

  - 无需训练的集成梯度attribution打分选高价值历史片段的思路，可迁移到推荐系统长序列兴趣召回场景，规避冷启动训练成本

  - 用frozen模型decoder隐状态检测事件边界的方法，可直接落地直播实时内容分段、用户行为断点识别等业务，无需额外标注'
score: 7
source: huggingface-daily
depth: abstract
---

### 动机
流式视频理解需在未知未来查询的前提下留存视觉历史，现有方案要么依赖额外检索/表征模块，要么需要微调VLM主干，落地成本高，且难以适配固定内存预算约束。

### 方法关键点
1. 流式阶段：利用frozen VLM decoder隐状态检测事件转换，将帧分组为事件块，存储低分辨率压缩缓存，无需额外辅助模块或主干训练；
2. 查询阶段：用集成梯度估计每个事件块对答案预测的贡献，在固定视觉token预算下筛选高价值块，选择题场景进一步通过候选答案间的归因差异筛选可区分竞争假设的块，再对选中块做高分辨率、密采样重推理优化结果。

### 关键结果
在3个流式视频基准、2种VLM主干上测试，InMem在StreamArena历史回溯、S-EMBER任务上，精度为所有免训练记忆基线中的最高水平，消融实验验证了decoder表征、预测归因在记忆组织和证据选择中的有效性。

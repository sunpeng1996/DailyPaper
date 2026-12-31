---
title: 'VisualFD-27k: Building 27k-Hour Audio-Visual Full-Duplex Dialogue with Streaming
  Causal Vision-Speech Rollout'
title_zh: VisualFD-27k：2.7万小时流式因果音视频全双工对话数据集
authors:
- Kuang Wang
- Yunxin Li
- Zhaokai Sun
- Zhenyu Liu
- Yitian Rong
- Longteng Zhao
- Taihua Chen
- Xuanyu Zhang
- Yunrong Ma
- Shuhan Zhang
affiliations:
- Shenzhen Loop Area Institute
- Harbin Institute of Technology, Shenzhen
- The Chinese University of Hong Kong, Shenzhen
arxiv_id: '2612.46430'
url: https://arxiv.org/abs/2612.46430
pdf_url: https://arxiv.org/pdf/2612.46430
published: '2026-12-28'
collected: '2026-12-31'
category: Multimodal
direction: 多模态全双工交互 · 数据集构建
tags:
- Multimodal-Dataset
- Full-Duplex-Dialogue
- Audio-Visual-Interaction
- Streaming-Processing
- Benchmark
one_liner: 构建27.3K小时中英双语音视频全双工对话数据集与评测基准，优化多模态助手实时交互能力
practical_value: '- 开发直播电商实时导购Agent时，可复用流式因果视音同步对齐方法，实现边看直播边交互的全双工问答能力

  - 构建多模态交互训练语料时，可参考「真实视频+用户persona生成场景化对话」的框架，低成本扩充直播/导购领域数据集

  - 评估实时交互Agent时，可借鉴视觉触发的中断、话术自修正等动态意图追踪评测指标，优化直播/客服场景的用户体验'
score: 7
source: huggingface-daily
depth: abstract
---

### 动机
多模态助手向全双工并行交互演进，但缺乏可捕获语音与动态视觉场景连续对齐的大规模开源数据集，限制实时交互能力优化。
### 方法关键点
1. 提出VisualFD可扩展合成框架，从170万源视频筛选适配交互的内容，结合62万用户persona构建角色分层视觉上下文
2. 设计流式因果视语音序生成机制，对齐对话与视频播放时序，确保交互决策仅基于已见已听的因果信息
### 关键结果数字
- 产出VisualFD-27k数据集包含27.3K小时、近60万条对话，覆盖中英双语，80.8%对话含视觉触发的中断/自修正行为，95.5%中断有视觉依据
- 微调MiniCPM-o 4.5后，用户意图追踪准确率从70%升至81%，实时自修正成功率从8.16%升至15.31%
- 跨4个流式视频基准准确率平均提升16.89%，纯语音全双工任务得分平均提升11分

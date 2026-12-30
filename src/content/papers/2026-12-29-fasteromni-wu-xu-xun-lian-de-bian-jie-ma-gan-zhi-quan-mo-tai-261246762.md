---
title: 'FasterOmni: Training-Free Codec-Aware and Pipeline-Accelerated Inference for
  Omnimodal Video Reasoning'
title_zh: FasterOmni：无需训练的编解码感知全模态视频推理加速框架
authors:
- Haodong Zhang
- Rui Xu
affiliations:
- College of Information Science and Technology, Jinan University
arxiv_id: '2612.46762'
url: https://arxiv.org/abs/2612.46762
pdf_url: https://arxiv.org/pdf/2612.46762
published: '2026-12-29'
collected: '2026-12-30'
category: Multimodal
direction: 多模态LLM · 视频推理无训练加速
tags:
- Multimodal-LLM
- Video-Reasoning
- Training-Free
- Inference-Acceleration
- Cache-Optimization
one_liner: 无需训练利用视频GOP结构结合流水线优化实现全模态视频推理3.32倍端到端加速
practical_value: '- 电商短视频/直播内容理解、多模态商品检索场景可直接复用双阈值I帧采样逻辑，无需微调模型就能降低视频预处理延迟30%+，精度损失可控

  - 多轮对话式导购Agent可复用EncoderCache方案缓存已处理视频的音视频特征，相比KV缓存内存占用低一个数量级，多轮query响应速度提升5倍以上

  - 多模态大模型服务部署可直接套用异步PrefetchRingBuffer流水线设计，让CPU预解码和GPU推理并行，硬件利用率提升20%以上

  - KL校准的深层视觉Token裁剪方法可迁移到任何多模态LLM，无需训练就能降低深层Transformer计算量，适合单卡小显存部署场景'
score: 8
source: arxiv-cs.MM
depth: full_pdf
---

### 动机
7B-9B级全模态大模型在24-32GB单GPU上部署30-180s视频推理时，近60%的耗时集中在主机端视频解码、预处理环节，现有无训练加速方案存在明显短板：模型侧Token剪枝仅能获得1.05×-1.08×端到端加速，语义选帧方案会引入数秒额外开销反而比基线更慢，且无法支持多轮query的特征复用，单卡部署的延迟和显存压力均难以满足业务需求。
### 方法关键点
- 双阈值I帧供给门控（Nmin=4，Nfloor=24）：解码前先解析GOP头统计关键帧数量，关键帧不足4帧时回退到像素域P/B帧采样，否则直接采样I帧跳过冗余帧解码
- query无关均匀I帧采样：理论证明该采样方式可实现最小最大时间覆盖，无需结合用户query选帧，天然支持跨query的特征复用
- 全流水线无训练优化组合：搭配seek-first跳帧解码、KL校准的深层视觉Token裁剪（Qwen2.5-Omni裁剪层为19，MiniCPM-o 4.5为22）、跨query音视频特征缓存（EncoderCache）、异步CPU预取队列（PrefetchRingBuffer），全程无需改动模型权重
### 关键结果
在Video-MME、NExT-QA、MVBench三个数据集共1322个问题上测试，对比Qwen2.5-Omni-7B 32帧基线：
- FasterOmni-Core（无缓存/预取）端到端加速1.52×，精度仅下降1.36pp（76.85% vs 78.21%，统计不显著）
- FasterOmni-Full（全流水线优化）端到端加速3.32×，follow-up query加速5.64×（单query耗时仅1.01s），峰值显存降低18.2%（从30.05GiB降至24.58GiB）
- 超参数零样本迁移到MiniCPM-o 4.5（9B）也能实现2.16×端到端加速，精度仅下降0.76pp

> 最值得记住的一句话：多模态推理的核心瓶颈往往不在模型侧计算，而在前端数据预处理流水线，从压缩域直接做输入优化能获得比模型侧裁剪高得多的端到端收益。

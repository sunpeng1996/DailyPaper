---
title: Replacing Serial Denoising with Parallel Mixtures for Generative Recommendation
title_zh: 用并行混合替换串行去噪的生成式推荐框架SwiftDiff
authors:
- Siran Chen
- Songming Zhang
- Yunqi Mi
- Yuxiao Luo
- Beibei Kong
- Lei Cheng
- Chengxiang Zhuo
- Zang Li
affiliations:
- Tencent
- Nanjing University
- The Hong Kong Polytechnic University
arxiv_id: '2612.48268'
url: https://arxiv.org/abs/2612.48268
pdf_url: https://arxiv.org/pdf/2612.48268
published: '2026-12-30'
collected: '2026-12-31'
category: GenRec
direction: 生成式推荐 · 单步并行解码优化
tags:
- Generative Recommendation
- Semantic ID
- Diffusion Model
- Parallel Decoding
- Low Latency Inference
one_liner: 提出单步扩散生成式推荐框架SwiftDiff 用并行混合替代串行去噪实现23-140×推理加速
practical_value: '- JUMP可作为即插即用解码器，直接替换现有扩散推荐模型的串行解码模块，无需修改主干网络即可获得23~140×推理加速，且精度无损失，可快速落地到实时推荐业务

  - HAT利用候选与历史交互的Semantic ID匹配度加权重排，不增加主干推理开销即可提升Recall@10 4.1%、NDCG@10 7.3%，该trick可直接迁移到现有生成式推荐的轻量重排模块

  - FlashJUMP的工程优化思路可复用：复用历史K/V缓存、将多步打分算子融合为单GPU算子，避免中间张量落显存，可将全库打分的单请求时延压到亚毫秒级，适合高并发推荐场景

  - Semantic ID构造可采用正交子空间球形量化方案，避免残差量化的序列耦合问题，同时保证ID全局唯一，解决现有生成式推荐的ID碰撞导致的排序错误问题'
score: 10
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
当前主流生成式推荐依赖串行解码，无论是自回归生成Semantic ID还是多步扩散去噪，推理时延随去噪步数、beam width线性增长，是落地实时业务的核心瓶颈；现有加速方案要么模仿串行轨迹精度有损失，要么仅适用于连续扩散场景，无法支持离散Semantic ID的扩散推荐。

### 方法关键点
- 核心思路：将跨位置依赖建模从串行深度转向并行宽度，单步完成推理，提出SwiftDiff框架：
  1. 联合用户条件混合预测（JUMP）：多个并行分支共享单次主干前向，每个分支输出SID位置的因子化分布，用户条件门控混合分布，通过分支间协方差建模SID跨位置依赖，无需多步迭代
  2. 历史感知倾斜（HAT）：用候选与历史交互的SID位置匹配度加权，在不增加主干开销的前提下微调排序结果，提升个性化精度
  3. FlashJUMP：复用历史K/V缓存，融合SID查找、概率累加、分支规约、HAT计算为单个GPU算子，避免中间张量显存开销，实现全库高效打分

### 关键实验
在6个Amazon公开基准数据集上对比20+主流基线（含LLaDA-Rec、DiffGRM等SOTA生成式推荐模型），Recall@10提升2.7%-14%，NDCG@10提升2%-12.5%；作为即插即用解码器替换3个主流扩散推荐主干的串行解码，实现23-140×单请求推理加速，精度无损失甚至小幅提升，单请求latency最低达0.32ms，比传统SASRec快3.5倍。

### 核心结论
生成式推荐不需要依赖串行去噪轨迹，用并行混合建模跨位置依赖，就能用单步推理实现比多步扩散更好的精度和数量级的时延优化。

---
title: 'ZenAttention: 4-bit Attention Directly on a Quantized KV Cache for Streaming
  Video Diffusion'
title_zh: ZenAttention：面向流视频扩散的量化KV缓存原生4位注意力算子
authors:
- Yingwei Song
- Tony Zhu
- Kelly Peng
- Yuan Gao
- Huanrui Yang
affiliations:
- University of Arizona
- Tsinghua University
- First Intuition
arxiv_id: '2611.35314'
url: https://arxiv.org/abs/2611.35314
pdf_url: https://arxiv.org/pdf/2611.35314
published: '2026-11-25'
collected: '2026-11-30'
category: LLM
direction: 低精度推理 · KV cache 4bit量化
tags:
- KV cache
- 4-bit Quantization
- Attention Kernel
- Video Diffusion
- CUDA Optimization
one_liner: 无需重训即可实现4位KV缓存原生注意力计算，兼顾速度、内存与生成质量
practical_value: '- 长上下文Agent、RAG检索场景可直接复用分层精度KV设计：历史上下文KV用4bit量化存储，最近N轮对话/检索结果用8bit，内存降2/3的同时精度损失可忽略

  - 推荐系统大模型排序层的低精度量化可借鉴偏差校正思路：FP4/INT4注意力计算加入尺度校正、抖动rounding，无需重训即可将精度损失控制在1%以内

  - 实时生成类业务（如商品短视频生成、Agent流式回复）可采用一次量化写入的KV缓存设计，避免每次注意力调用重新量化的额外开销'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
流视频扩散等自回归生成模型生成长序列时，KV cache自注意力占总推理时间的38%~58%，是核心性能瓶颈；现有低bit优化方案存在明显缺陷：4bit注意力需要每次调用都重新量化bf16缓存，开销抵消了低bit计算收益；4bit KV缓存需要反量化回bf16做注意力计算，仅节省内存无速度收益；直接原生4bit注意力计算会因为偏差通过缓存反馈累积，最高损失28%的高频细节，生成质量严重下降。
### 方法关键点
1. 闭式偏差校正：针对NVFP4量化的三类系统性偏差（向量收缩、softmax Jensen偏差、小权重死区），通过均值残差拆分、尺度校正、方差抵消、抖动四舍五入四个手段校正，每个注意力分数仅增加1次FMA运算，开销可忽略
2. 分层精度缓存设计：最新1帧缓存和当前计算帧用8bit精度，其余历史缓存完成计算后一次性量化为NVFP4写入，后续直接读取做4bit注意力计算，无需反量化或重量化
3. 跨精度软max融合：8bit和4bit两个精度层共享同一个在线softmax计算逻辑，无需额外拆分处理
### 关键实验结果
在8个1.3B~5B参数的流视频/世界模型上测试，无需任何重训：
- RTX 5090上单注意力调用有效TOPS达628，是SageAttention2++的1.45倍，端到端降噪速度比LongLive 2.0 4bit版本快1.84倍
- 自注意力速度比bf16版本快2.6~3.5倍，KV缓存内存占用仅为bf16的33%~35%
- 生成内容隐空间细节损失不到0.7%，VBench指标与bf16完全对齐，远优于SageAttention3的4%~28%细节损失

自回归场景低bit量化的核心瓶颈不是单次计算误差，而是偏差通过缓存反馈的累积放大，针对性校正偏差+分层精度设计可实现无损的速度与内存收益

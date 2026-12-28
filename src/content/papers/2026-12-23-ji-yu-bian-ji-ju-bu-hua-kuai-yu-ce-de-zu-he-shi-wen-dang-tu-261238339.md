---
title: Composed Document Image Retrieval via Edit-Localized Patch Prediction
title_zh: 基于编辑局部化块预测的组合式文档图像检索
authors:
- Samyak Rawlekar
- Yuanwei Wu
- Zhiyuan Ruan
- Paribesh Regmi
- Pallav Patel
- Hongcheng Wang
- Narendra Ahuja
affiliations:
- University of Illinois at Urbana-Champaign
- Amazon
arxiv_id: '2612.38339'
url: https://arxiv.org/abs/2612.38339
pdf_url: https://arxiv.org/pdf/2612.38339
published: '2026-12-23'
collected: '2026-12-28'
category: Multimodal
direction: 多模态组合式文档图像检索
tags:
- Composed Image Retrieval
- Document Retrieval
- Multimodal
- CLIP
- Benchmark
- Lightweight Fine-tuning
one_liner: 提出首个组合式文档图像检索基准CDocIR与轻量基线EditPointer，检索精度优于现有方案
practical_value: '- 做电商商品组合检索（参考图+修改文本找款）时，可复用EditPointer的patch级编辑加权+相对匹配逻辑，避免全局特征融合丢失细粒度修改信息

  - 多模态检索场景下，针对仅局部修改的高相似候选集排序，可引入delta-consistency重排+hubness校正trick，低成本提升R@1

  - 冻结CLIP+仅1.84M可训练参数的轻量微调方案，适合算力受限的低延迟检索场景落地'
score: 7
source: arxiv-cs.IR
depth: abstract
---

### 动机
现有组合图像检索（CIR）基准仅覆盖自然场景、时尚商品，未面向文档图像编辑后检索场景，且现有全局特征融合方案难以区分同来源仅局部修改的高相似文档版本。
### 方法关键点
1. 构建首个文档类CIR基准CDocIR，包含5类公开文档的22925组<参考图、修改文本、目标图>三元组，测试集加入同来源不同编辑的干扰项；
2. 提出EditPointer基线，基于冻结CLIP编码器，用修改文本预测参考图每个patch的特征变化，通过编辑门给修改幅度大的patch加权，采用相对编辑匹配机制优先选择符合预测变化的候选。
### 关键结果数字
仅1.84M可训练参数的EditPointer R@1达60.1，比最优现有CIR方法高4.8个点，比零样本MLLM高7.1个点；加delta一致性重排+hubness校正后R@1进一步提升至62.3。

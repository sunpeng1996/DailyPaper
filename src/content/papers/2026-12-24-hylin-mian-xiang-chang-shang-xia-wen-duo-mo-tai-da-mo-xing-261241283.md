---
title: 'HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language
  Models'
title_zh: HyLin：面向长上下文多模态大模型的模态感知混合注意力机制
authors:
- Xuerui Qiu
- FangZhi Zhong
- Shaowei Gu
- Jianing Liu
- JiaKui Hu
- Jiabo Tong
- Anjie Hu
- Yitong Duan
- Bo XU
- Guoqi Li
affiliations:
- 中国科学院自动化研究所
- 中国科学院大学未来技术学院
- 中关村实验室
- 北京大学
- 北京航空航天大学
arxiv_id: '2612.41283'
url: https://arxiv.org/abs/2612.41283
pdf_url: https://arxiv.org/pdf/2612.41283
published: '2026-12-24'
collected: '2026-12-26'
category: Multimodal
direction: 多模态大模型 · 长上下文高效注意力优化
tags:
- Hybrid Attention
- Vision-Language Model
- Long Context
- Linear Attention
- Video Generation
- KV Cache
one_liner: 提出模态感知混合注意力架构，大幅提升长上下文VLM与视频生成模型效率且效果损失极小
practical_value: '- 多模态导购/推荐Agent可直接复用模态分治注意力思路：用户文本Query走全前缀精确causal attention保证理解精度，商品图/短视频走线性注意力做全局压缩，可降低KV
  cache占用30%以上，提升推理速度

  - 大模型效率改造可复用层选择方法论：结合算子层替换误差+下游任务敏感度双维度打分，仅保留25%左右关键层为全注意力，即可平衡效果与效率，避免盲目全量替换线性注意力导致的效果暴跌

  - 自定义多模态模型效率优化可直接复用四阶段训练pipeline：算子对齐→层选择→知识蒸馏→监督微调，无需从零预训练，改造周期可缩短60%以上

  - 电商商品短视频生成场景可直接迁移视频DiT混合设计：全局线性压缩+局部精确注意力的组合，可在生成质量几乎无损的前提下提升1.9倍推理速度，降低部署成本'
score: 9
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
长上下文多模态大模型（VLM、视频DiT）的softmax注意力复杂度随序列长度平方增长，单张高分辨率图可产生数千token、短视频token量超256K，推理时延与显存占用成为落地核心瓶颈；现有混合注意力方案要么保留大量高成本全注意力层，要么忽略模态差异统一替换算子，跨模态效果损失大且KV cache占用居高不下。
### 方法关键点
- 核心模块HLWA：模态路由混合注意力，视觉query走Gated DeltaNet线性注意力做全局压缩，文本query保留全前缀causal softmax注意力，最后恢复多模态token顺序，仅保留25%关键层为全注意力用于跨模态交互
- 层选择机制：先做算子校准计算每层替换误差，再测单步替换后的下游任务敏感度，双维度打分选择保留全注意力的高风险层
- 四阶段训练：算子对齐→层选择→知识蒸馏→监督微调，保证改造后模型对齐全注意力教师效果
- 视频DiT适配：用双向ReLU线性注意力+局部滑动窗口注意力的混合设计，适配视频生成的双向注意力需求
### 关键结果
- VLM方向：基于Qwen2.5-VL改造的HyLin-7B在64K token下，prefill速度提升2.1×，decode速度提升3.6×，显存降低3.4×，在11项图文、4项视频理解基准上效果接近全注意力教师
- 视频生成方向：基于HunyuanVideo-13B改造的版本，720p/119K token场景下速度提升1.94×，VBench最终得分82.86，超过原生FlashAttention-3版本的82.71
### 核心结论
多模态注意力优化无需对所有token使用统一算子，按模态特性分配计算资源+按层重要性保留精确注意力，可用极低的效果损失换取数倍的效率提升

---
title: 'Position Without Positional Embeddings: A Directional Mechanism in NoPE Transformers'
title_zh: 无位置嵌入（NoPE）Transformer的BOS方向位置编码机制
authors:
- Matan Avitan
- Ido Nachum
- Yanai Elazar
- Yoav Goldberg
affiliations:
- Bar-Ilan University
- University of Haifa
- Allen Institute for Artificial Intelligence
arxiv_id: '2612.41896'
url: https://arxiv.org/abs/2612.41896
pdf_url: https://arxiv.org/pdf/2612.41896
published: '2026-12-24'
collected: '2026-12-29'
category: LLM
direction: LLM机制解释 · NoPE位置编码机制
tags:
- NoPE
- Transformer
- Positional Encoding
- Mechanistic Interpretability
- BOS
one_liner: 揭示NoPE Transformer通过两层网络利用BOS方向编码绝对位置的可复现机制
practical_value: '- 做生成式推荐/Agent的prompt优化时，可固定在序列开头加入专用锚定token（类似BOS），辅助NoPE模型感知序列长度/位置，降低长序列指令执行错误率

  - 训练电商/广告场景轻量化自定义小模型（如query改写专用模型）时，可复用该机制省去位置嵌入参数开销，同时保证位置感知能力

  - 长序列RAG推理若使用NoPE架构模型，可通过干预BOS注意力权重校准长上下文位置识别偏差，提升召回片段排序准确性

  - NoPE模型的位置信号不受LayerNorm影响，低资源部署时可优先选择NoPE架构，无需额外适配位置嵌入的量化损失，降低推理成本'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
此前研究发现无位置嵌入（NoPE）的自回归Transformer依然能感知绝对位置，但原有解释基于注意力输出方差规律，而Transformer中普遍使用的LayerNorm会消除token尺度差异，该解释无法成立，亟需明确NoPE模型真实可用的位置编码机制。

### 方法关键点
- 核心机制通过两层Transformer+MLP实现，依赖序列首BOS token作为固定锚点：
  1. 第一层注意力将BOS方向写入所有位置激活，占比随序列长度增加递减，经MLP+LayerNorm处理后仅BOS位置保留高BOS方向投影，其余位置投影恒定为低水平
  2. 第二层注意力中，后续所有token的注意力得分相同，因此BOS的注意力权重随位置i呈`k/(k+i)`的单调递减规律，该权重被编码为注意力输出中BOS方向与通用token方向的插值比例
  3. 下游层仅需通过与BOS方向的点积即可读取位置信息，该方向信号完全不受LayerNorm的尺度变换影响

### 关键实验
在OpenWebText数据集上训练三类NoPE模型：2层单头/12头位置预测模型、6层12头next-token预测LM。核心结果：1）仅用BOS注意力权重即可预测位置，R²达0.999，MAE低至3.4 token；2）对NoPE LM随机打乱BOS注意力权重会使困惑度升高3.8倍，移除第一层BOS项会使困惑度升高41.6倍；3）仅用第二层注意力输出的BOS方向投影即可解码位置，单头非线性探针MAE低至43.9 token，多头组合后MAE低至15.8 token。

### 核心结论
NoPE Transformer不需要显式位置嵌入，仅依靠BOS锚点的方向信号即可编码稳定的绝对位置，该信号完全不受LayerNorm的尺度归一化影响。

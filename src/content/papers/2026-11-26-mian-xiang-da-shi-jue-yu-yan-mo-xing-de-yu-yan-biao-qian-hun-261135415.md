---
title: Scaling Dataset Distillation to Large Vision-Language Models with Language-Label
  Mixing
title_zh: 面向大视觉语言模型的语言标签混合数据集蒸馏方法
authors:
- Bincheng Peng
- Guang Li
- Ping Liu
- Takahiro Ogawa
- Miki Haseyama
affiliations:
- Hokkaido University
- University of Nevada, Reno
arxiv_id: '2611.35415'
url: https://arxiv.org/abs/2611.35415
pdf_url: https://arxiv.org/pdf/2611.35415
published: '2026-11-26'
collected: '2026-11-30'
category: Training
direction: 多模态训练 · 数据集蒸馏优化
tags:
- Dataset Distillation
- Vision-Language Model
- Closed-form Solution
- Training Efficiency
- Multi-modal Learning
one_liner: 提出LLM-DD方法，通过语言标签混合实现大VLM的高效高精度数据集蒸馏
practical_value: '- 电商多模态商品分类/小样本类目识别任务可直接复用语言标签混合策略：将类目名称的LLM语义嵌入与独热标签按比例（参考η=0.25最优值）融合作为微调监督目标，既保留类目层级关联（比如同属服饰的T恤和衬衫距离更近）又保证类间区分度，小样本下精度可提升2-3个点

  - 多模态大模型快速适配下游任务时，可复用类空间闭式求解trick：仅通过C×C类核完成轻量适配器求解，计算开销不受LLM隐层维度影响，适配速度提升一个数量级，适合大促前快速迭代新类目识别模型

  - 生成式VLM做商品特征提取时，可复用token池化接口设计：固定输入分辨率，对VLM视觉编码器输出的token做均值池化得到全局表征，无需执行LLM解码器即可获得对齐语言语义的视觉特征，推理速度提升30%以上'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有面向预训练模型的数据集蒸馏方法依赖独热标签，完全忽略类目间的语义关联，单类仅保留1张合成图时的蒸馏精度和全量数据训练差距大；且现有方案无法适配生成式VLM：生成式VLM无全局图像嵌入输出、文本嵌入未与视觉特征对齐、LLM隐层维度高导致计算开销爆炸，亟需适配大VLM的高效蒸馏方案。

### 方法关键点
1. 设计token池化VLM接口：固定输入分辨率，对LLM输入层的视觉token做均值池化得到全局视觉特征，无需执行LLM解码器，大幅降低前向/反向计算量
2. 提出语言标签混合策略：将类目文本语义锚点与正交独热标签加权融合作为监督目标，η控制混合比例，既保留类目语义关联又保证最小类间距离，避免相似类目混淆
3. 类空间闭式求解适配器：严格证明适配器求解与分类仅依赖C×C类核，计算复杂度从O(n²d_t)降到O(n²C)，完全不受LLM隐层维度影响
4. 采用加性余弦间隔的判别式损失优化合成图像，结合多分支数据增强提升蒸馏结果的鲁棒性

### 关键实验
在ImageNet-100、ImageNet-1K上验证，单类1张图的设置下：相比SOTA的CLP-DD，ImageNet-100与全量数据的精度差从5.6降低到2.41，ImageNet-1K精度差从11.8降低到6.34；比同VLM上的梯度匹配方法精度高6.62个点，速度最高快21.5×；单类5张图时ImageNet-100精度和全量数据仅差0.21个点。

### 核心结论
混合语义锚点与正交标签的监督范式，是平衡类别语义关联和分类区分度的低成本通用方案，可广泛迁移到各类小样本分类任务

---
title: 'R-DiT: Recursive Diffusion Transformers'
title_zh: R-DiT：递归扩散Transformer
authors:
- Hojung Jung
- Youngrok Park
- Sihyun Yu
- Jaehyeong Jo
- Sangwon Jang
- Juhyeong Kim
- Sangmin Bae
- Se-Young Yun
affiliations:
- KAIST
arxiv_id: '2612.48479'
url: https://arxiv.org/abs/2612.48479
pdf_url: https://arxiv.org/pdf/2612.48479
published: '2026-12-29'
collected: '2026-12-31'
category: Training
direction: 扩散模型架构优化 · 共享参数递归
tags:
- Diffusion Model
- Transformer
- Parameter Efficiency
- Scaling Law
- Generative Model
one_liner: 新增递归深度为扩散模型第三缩放轴，在参数无同比增长下提升生成质量与计算效率
practical_value: '- 生成式推荐/广告素材生成场景，可复用共享Transformer块递归优化思路，在不增加参数量的前提下提升生成质量，降低部署内存开销

  - 递归调制+时间自适应递归trick可迁移到LLM4Rec迭代推理、RAG多轮召回精排场景，固定预算下给难样本分配更多计算资源

  - 低算力部署的生成类业务（如端侧推荐理由生成、商品文案生成），可借鉴该架构平衡参数量、推理速度与生成效果'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**
扩散模型此前仅沿采样步数、去噪器容量两个维度缩放：前者随采样深度增加收益边际递减，后者以大幅提升参数量、内存开销为代价换取生成效果提升，缺乏更高效的缩放路径。

**方法关键点**
1. 新增递归深度作为第三缩放轴，通过共享Transformer块反复迭代优化隐层表征，在不同比增加唯一参数量的前提下提升步内计算深度；
2. 引入递归调制，将扩散时间与递归时间共同作为去噪器的条件输入，保障共享计算的有效性；
3. 提出时间自适应递归策略，固定计算预算下为不同去噪阶段分配差异化的递归计算量。

**关键结果**
- ImageNet 256×256生成任务：仅1/3个Transformer块的R-DiT分别达到2.25/1.65的FID；
- 单多模态块文本生成图任务：GenEval从13.46提升至81.12；
- 图像、语言、分子生成全场景均实现质量-计算-参数量的更优权衡

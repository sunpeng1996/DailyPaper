---
title: 'Manina-4B-HD-2.0: Pure Native GUI Grounding with Coordinate GRPO and Foveated
  Refinement'
title_zh: Manina-4B-HD-2.0：基于坐标GRPO与焦点精炼的纯原生GUI定位模型
authors:
- Henry Yuan
affiliations:
- Manina AI Research
arxiv_id: '2612.49343'
url: https://arxiv.org/abs/2612.49343
pdf_url: https://arxiv.org/pdf/2612.49343
published: '2026-12-30'
collected: '2027-01-01'
category: Agent
direction: GUI Agent 跨平台原生定位优化
tags:
- GUI Grounding
- GRPO
- VLM
- Quantization
- Agent
- Foveated Refinement
one_liner: 基于Qwen3.5-4B的无自定义层GUI定位模型，兼容标准量化部署且精度领先
practical_value: '- 端侧GUI Agent落地可直接复用无自定义层VLM设计，天然兼容llama.cpp、Ollama等标准推理框架，省去自定义算子适配、量化工具改造的工程成本

  - 坐标级GRPO的几何奖励函数可迁移到电商导购Agent的商品按钮定位、弹窗元素识别场景，优化像素级交互的准确率

  - 多格式SFT+多种子权重平均的训练范式可复用，单模型同时支持工具调用、结构化JSON输出、拒绝感知三种交互格式，降低多场景模型维护成本

  - 分辨率+置信度门控的二次裁剪推理逻辑可迁移到高分辨率商品图的细粒度特征识别、广告元素定位场景，平衡推理精度和耗时'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有GUI定位VLM依赖自定义空间读出头，破坏标准量化运行时兼容性，多平台部署适配成本极高；小参数VLM需同时覆盖桌面、网页、移动端多分辨率场景，平衡精度、推理速度、部署便捷性的方案缺失。

### 方法关键点
- 纯原生单头架构：完整保留Qwen3.5-4B原生lm head，移除所有自定义空间层，无需改造即可适配transformers、vLLM、llama.cpp等所有主流推理框架
- 训练策略：针对不同设备设置动态多尺度视觉token预算，采用三格式（工具调用、拒绝感知点、结构化JSON框）SFT结合三种子尾权重平均得到基础模型，再通过带反向KL正则的坐标GRPO做强化微调，优化坐标预测的几何精度
- 推理优化：设计分辨率+置信度双门控AutoZoom机制，高分辨率桌面场景或低置信度预测自动裁剪0.4倍局部区域做二次推理，移动端屏蔽二次推理保证延迟

### 关键结果
在6个公开基准共12690条query上测试：OSWorld-G-Refined单Pass精度73.58%、AutoZoom达76.60%，超过同参数级所有基线；ScreenSpot-v2移动端精度95.21%，llama.cpp Q4_K_M量化后精度不降反升至94.34%，部署后精度损失可忽略。

### 核心结论
移除VLM的自定义任务头换取全生态部署兼容性，再通过针对性训练、推理优化补全精度，是落地端侧多模态Agent的高性价比路径

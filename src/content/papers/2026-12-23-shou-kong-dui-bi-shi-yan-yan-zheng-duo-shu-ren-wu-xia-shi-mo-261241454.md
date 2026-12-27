---
title: WAM Beats VLA on Most Tasks in a Controlled Comparison
title_zh: 受控对比实验验证多数任务下世界动作模型WAM性能优于VLA
authors:
- Ying Wu
- Boxuan Dong
- Heshuai Li
- Xuanchen Liu
- Yuanhao Guo
- Junyi Hu
- Weijia Wu
- Zhenxiong Tan
- Weihao Yu
affiliations:
- Peking University
- Southern University of Science and Technology
- National University of Singapore
arxiv_id: '2612.41454'
url: https://arxiv.org/abs/2612.41454
pdf_url: https://arxiv.org/pdf/2612.41454
published: '2026-12-23'
collected: '2026-12-27'
category: Other
direction: 机器人多模态模型 受控对比评估
tags:
- WAM
- VLA
- Controlled Evaluation
- Multimodal Model
- Robotics
one_liner: 通过严格控制变量的对比实验，验证世界动作模型WAM在多数机器人任务上性能优于VLA
practical_value: '- 对比不同模型架构效果时，需严格控制预训练骨干规模、下游头结构、训练数据/策略变量，避免无关因素干扰结论，可复用在推荐系统不同召回/排序模型的AB测试设计中

  - 训练阶段增加未来帧/未来行为序列的监督信号、推理阶段不引入额外输入的设计，可迁移到时序用户行为建模、多模态商品理解任务，提升模型抗干扰能力和泛化性

  - 视频预训练的监督信号对动态/时序场景建模效果显著优于纯图文预训练，电商场景的短视频内容理解、用户交互时序建模可参考该结论优化预训练数据构成'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
此前WAM与VLA的性能对比未控制预训练骨干、下游头、训练数据等变量，结论存在混杂干扰，可信度不足。
### 方法关键点
1. 选取规模相当的两个预训练骨干：Qwen3-VL-8B、Wan2.2-TI2V-5B搭配冻结5.7B UMT5文本编码器
2. 两者共用完全相同设计的638M参数量流匹配动作专家，在相同机器人演示数据、训练策略下训练
3. W-WAM仅训练阶段预测未来帧做辅助监督，推理阶段与VLA一致，直接基于当前观测输出动作
### 关键结果
- 114个任务中W-WAM赢62个、平20个，3个基准集整体成功率均高于VLA
- 扰动场景下W-WAM优势扩大至6.43~9.08个百分点，真实场景有干扰项时成功率40% vs VLA的26.67%
- 训练数据量越大WAM优势越明显，视频监督单独贡献10.65~16.00个百分点的性能提升

---
title: 'DMTP: A Better First Token for Block Drafting via MTP'
title_zh: DMTP：基于MTP生成首个候选的更优块投机解码框架
authors:
- Yuhao Shen
- Jianuo Huang
- Yi Zhang
- Yang Xu
- Hao Yu
- Xin Wang
- Yucheng Li
- Huiqiang Jiang
- Xi Lin
- Di Liu
affiliations:
- Alibaba Group
- Zhejiang University
- Huazhong University of Science and Technology
- University of Science and Technology of China
arxiv_id: '2611.37561'
url: https://arxiv.org/abs/2611.37561
pdf_url: https://arxiv.org/pdf/2611.37561
published: '2026-11-26'
collected: '2026-11-30'
category: LLM
direction: LLM投机解码 · MTP与并行块解码融合
tags:
- Speculative Decoding
- Multi-Token Prediction
- DFlash
- LLM Inference
- Throughput Optimization
one_liner: 结合原生MTP首token生成与DFlash并行续写的投机解码框架，大幅提升LLM推理效率
practical_value: '- 电商/Agent场景的LLM在线服务可直接复用DMTP架构：用原生MTP输出首个候选token，配合DFlash并行生成后续内容，仅增加<6%的单轮延迟即可获得17.10%~23.75%的吞吐量提升，适配大流量客服、商品文案生成、推荐理由生成等场景

  - 可复用低侵入融合技巧：通过零初始化残差注入外部模块的隐状态，无需修改原有模块的KV接口与核心逻辑，仅需少量微调即可融合不同模块的能力，大幅降低适配成本

  - 前缀移位思路可迁移到生成式推荐场景：生成多候选item/query时，先确定首个高置信度候选再并行生成后续内容，能提升整体序列的接受率与生成效率'
score: 9
source: huggingface-daily
depth: full_pdf
---

### 动机
投机解码是LLM推理加速的主流方案，DFlash类并行块解码器可单步生成多个候选token，但首token准确率低、OOD泛化差，一旦首token被拒绝整块都会被丢弃；原生MTP和目标模型联合预训练，首token准确率高、泛化性好，但生成多token块需要串行执行，延迟随块长线性增长，二者优势无法协同。

### 方法关键点
- 两阶段块生成：单步调用原生MTP输出首个候选token T1与对应隐状态，通过零初始化残差将归一化的MTP隐状态注入T1的embedding，完全兼容原有DFlash的KV接口
- 双锚点并行续写：给DFlash输入[已提交锚点A, T1, K-1个MASK]，让DFlash并行生成T2~TK，相当于把并行预测窗口前移1步，降低后续token的预测难度
- 支持三种训练模式：冻结MTP从零训练、现有DFlash checkpoint快速适配、特定域下MTP与DFlash联合微调，适配不同落地场景

### 关键实验
在Qwen3.6-27B、Qwen3.6-35B-A3B、Qwen3.8-Next-120B三个模型上测试，对比DFlash、DFlash2、4步原生MTP基线：长上下文场景接受长度较DFlash2最高提升35.64%，SGLang多卡服务吞吐量较DFlash提升17.10%~23.75%，OOD场景首token接受率较DFlash最高提升12.46个百分点。

### 核心结论
投机解码的首token准确率是整块接受率的核心瓶颈，复用预训练的高准确率首token生成模块配合移位并行续写，能以极低 overhead 获得大幅推理效率提升。

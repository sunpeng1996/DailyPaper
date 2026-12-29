---
title: Does Confidence Track Knowledge? Disentangling Generation, Verification, and
  Metacognition under Controlled Pretraining Exposure
title_zh: 受控预训练暴露下LLM生成、验证与元认知的置信度校准研究
authors:
- Haijiang Li
- Yuanchao Zhu
- Weijie Ren
- Yi Zhang
- Chengyu Lyu
- Cangqi Zhou
- Rui Qian
affiliations:
- Nanjing University of Science and Technology
- University of Electronic Science and Technology of China
- Zhejiang University
- Tongji University
- Fudan University
arxiv_id: '2612.42613'
url: https://arxiv.org/abs/2612.42613
pdf_url: https://arxiv.org/pdf/2612.42613
published: '2026-12-26'
collected: '2026-12-29'
category: LLM
direction: LLM校准 · 置信度与元认知评估
tags:
- Calibration
- Metacognition
- Confidence Estimation
- LLM Evaluation
- Hallucination Detection
one_liner: 揭示LLM置信度与知识解耦现象，提出无训练Trace+1方案提升答案正确性排序效果
practical_value: '- 搭建Agent生成内容校验模块时，可直接复用Trace+1思路，融合贪心答案与1次额外采样的一致性、生成token熵两个信号，无需训练即可将单模型答案正确性排序AUROC提升0.047~0.084，效果远优于LLM输出的显式置信度

  - 电商/广告场景用LLM生成商品文案、推荐理由时，不要依赖LLM自身返回的置信度评分，采用3~8次采样的一致性判断生成内容可靠性，可有效过滤预训练边界外过度自信的幻觉内容

  - 垂直领域LoRA微调LLM时，可参考本文的配对评估框架，同步校验领域内/外的精度与置信度偏差，避免微调后领域外生成内容过自信引发业务风险'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前大语言模型的显式置信度与实际生成正确性严重脱节，尤其在预训练语料覆盖边界外的内容上普遍存在过度自信问题，多模型输出不一致时无法通过置信度判断可信结果，现有研究未控制预训练暴露变量，无法解耦生成、验证、元认知三个环节的校准偏差。
### 方法关键点
- 采用架构、参数量完全一致的配对模型做控制变量实验：仅用K-5小学阶段语料预训练的LittleLearner，和无年级过滤的Unfiltered模型，覆盖0.6B/1.3B/5B三个参数规模
- 设计匿名交叉评分机制，控制答案格式变量，分离评估者固有偏差和答案本身的正确性信号
- 提出零训练开销的Trace+1方案：融合贪心生成路径的平均token熵、1次额外采样与贪心答案的一致性得分，用于答案正确性排序
### 关键结果
- 实验覆盖MATHCAMPS数学题、SCIENCEQA、MATH、MMLU数据集，拆分预训练内（K-5年级）、预训练外（6-8年级）两组样本
- 对比基线包括显式P(True)置信度、多采样一致性Con@8等：在仅1个模型输出正确的配对题目上，Con@8的AUROC达0.853，远高于显式置信度的0.449
- LittleLearner在8年级预训练外题目上准确率降至3.8%，显式置信度却升至98.3%，过自信偏差达94.5个百分点；Trace+1在全部6个实验模型上，比单纯一致性检查提升正确性排序AUROC 0.047~0.084

**最值得记住的一句话**：LLM自身输出的显式置信度远不如多采样一致性+生成熵的组合信号可靠，概率校准能力和答案排序能力可能完全解耦。

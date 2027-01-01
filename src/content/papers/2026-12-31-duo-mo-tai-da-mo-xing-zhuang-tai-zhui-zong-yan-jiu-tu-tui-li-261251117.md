---
title: 'Understanding State Tracking in Multimodal LLMs: A Study of Final-State Sufficiency
  in Graph Reasoning'
title_zh: 多模态大模型状态追踪研究：图推理的终态充分性验证
authors:
- Zixiang Xu
- Yuyang Peng
- Chenxiao Yu
- Jiate Li
- Yue Zhao
affiliations:
- University of Southern California
- University of California, Los Angeles
arxiv_id: '2612.51117'
url: https://arxiv.org/abs/2612.51117
pdf_url: https://arxiv.org/pdf/2612.51117
published: '2026-12-31'
collected: '2027-01-01'
category: Reasoning
direction: 多模态LLM · 状态追踪推理评估
tags:
- MLLM
- State Tracking
- Graph Reasoning
- Model Evaluation
- Activation Patching
one_liner: 提出终态充分性评估框架，发现多模态LLM准确率全满时仍存在状态更新顺序依赖
practical_value: '- 电商导购Agent、订单状态查询类任务的MLLM能力评估，不能只看准确率，可引入正确答案margin指标，检测相同终态下不同操作路径的回答置信度一致性，避免用户投诉

  - 多步操作的导购/交易类Agent，可在用户操作完成后插入1次当前状态的显式展示（如购物车、订单快照），参考论文结论可降低70%以上的更新顺序依赖导致的回答偏差

  - 做用户行为序列建模的排序、召回模块，可额外引入显式的终态特征（如用户最终的点击/加购集合），抵消行为顺序差异导致的用户偏好预估置信度波动

  - 评估LLM/MLLM的动态任务能力时，可复用配对历史测试框架：构造两条达到相同终态的操作路径对比输出分布，比单纯准确率更易发现鲁棒性问题'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有多模态LLM的状态追踪评估仅关注准确率，无法发现「相同终态、不同更新路径」下的回答置信度差异，这类隐性偏差会导致Agent、动态决策类任务的鲁棒性下降，例如订单状态查询、日历调度等场景下，相同结果的不同操作顺序可能得到不一致的回答置信度，亟需可量化的一致性评估标准。
### 方法关键点
- 提出终态充分性假设：合格的状态追踪能力要求相同终态下的模型回答分布与更新路径完全无关
- 设计配对历史测试框架：构造两组仅边添加顺序不同、最终图完全一致的输入，引入正确答案margin（正确答案与次优候选的log似然差）作为核心评估指标，搭配不变属性的对照组消除纯语序影响
- 采用激活补丁技术分析顺序依赖的内部成因，定位影响回答一致性的关键token位置
### 关键结果
在7款主流MLLM（Qwen3-VL、Gemma系列等）上测试得到：
1. 所有7款模型均违反终态充分性，4组准确率100%的实验中，仍有3组的margin存在显著顺序依赖
2. Gemma-4-12B的顺序依赖可扩展到4类6-8节点的非完全图场景
3. 输入显式终态描述可在3/4的测试场景下降低80%以上的顺序依赖效应
4. 替换prompt最终token的隐状态可转移80%~96%的顺序效应，而替换更新步骤的token无显著影响

状态追踪类任务的评估不能仅看准确率，相同终态下不同更新路径的回答margin一致性是比准确率更严格的鲁棒性衡量标准。

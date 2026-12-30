---
title: Structural-Content Decoupled Graph Neural Network for Efficient Web Agent World
  Modeling
title_zh: 结构-内容解耦图神经网络实现高效Web Agent世界建模
authors:
- Jiayuan Zhang
- Zhangcheng Wang
- Kaiquan Chen
- Juncheng Hu
- Zhenji Li
- Guotao Liang
- Rijie Zeng
- Jing Zhang
affiliations:
- Beihang University
- ByteDance Inc.
- Shanghai Jiao Tong University
arxiv_id: '2612.46670'
url: https://arxiv.org/abs/2612.46670
pdf_url: https://arxiv.org/pdf/2612.46670
published: '2026-12-29'
collected: '2026-12-30'
category: Agent
direction: Web Agent 世界建模 · DOM变化预测
tags:
- GNN
- Web Agent
- World Model
- DOM Prediction
- Inference Optimization
one_liner: 用双分支轻量GNN预测DOM节点变化，比LLM世界模型推理快180倍
practical_value: '- 做电商Web自动化Agent（批量上下架、竞品爬取、订单处理）时，可复用结构-内容解耦设计，先快速定位DOM变化区域再更新内容，比纯LLM生成DOM编辑时延低2个数量级，支持多候选动作批量前瞻

  - 电商页面元素排序/点击预测场景，可把DOM结构转成多关系图（父/子/兄弟/空间邻接/标签-控件关联）用GNN建模，比独立MLP的元素选择准确率提升4pct左右

  - LLM Web Agent做复杂任务时，可用轻量GNN先过滤Top10候选交互元素再喂给LLM决策，跨任务场景下能把GPT-4.1的元素选择准确率从55.3%提升到63.2%，降低LLM推理成本'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有LLM-based Web Agent世界模型采用自回归生成预测DOM变化，单动作推理时延高，无法支持多候选动作前瞻；而Agent决策很多时候仅需先知道哪些DOM元素会变化，不需要精确的内容细节，存在优化空间。

### 方法关键点
- 将Web世界建模转化为DOM节点级突变预测任务，用同一个轻量动作条件GNN的两个并行头解耦结构和内容预测
- 结构头预测每个现有DOM节点的标签（保留/修改/删除），非自回归内容头仅预测修改节点的更新属性
- 图构建支持多关系边：父/子/兄弟/空间邻接/标签-控件关联，动作编码注入到目标节点，通过图消息传递建模动作对关联节点的影响
- 训练时结构损失和内容损失联合优化，内容损失仅在实际修改的节点上计算，避免负样本噪声

### 关键结果
在RLVR-World数据集上，GNN结构F1达0.843，接近RL微调的1.5B LLM专家模型的0.847；单动作推理时延16.1ms，比LLM专家的2.92s快约180倍；解耦设计比直接预测下一状态的全F1从0.591提升到0.612；批量处理25个候选点击总时延仅134.2ms，单动作平均5.4ms；在Mind2Web跨任务场景下用该GNN做元素过滤，可将GPT-4.1的元素选择准确率从55.3%提升到63.2%。

最值得记住的结论：Web Agent世界建模不需要逐token生成完整DOM编辑，结构和内容解耦的轻量GNN可以在几乎无损效果的前提下，把推理速度提升两个数量级，支持多动作前瞻规划。

---
title: 'WeightRec: Evolving Sequential Recommenders with LLM-Guided Weight Edits'
title_zh: WeightRec：通过LLM引导的权重编辑迭代升级序列推荐模型
authors:
- Xu Huang
- Jiawei Feng
- Hongzheng Qin
- Jiancan Wu
affiliations:
- University of Science and Technology of China
arxiv_id: '2611.36398'
url: https://arxiv.org/abs/2611.36398
pdf_url: https://arxiv.org/pdf/2611.36398
published: '2026-11-26'
collected: '2026-11-30'
category: RecSys
direction: 序列推荐 · LLM引导流更新与模型编辑
tags:
- Sequential Recommendation
- Model Editing
- LLM Agent
- Streaming Update
- Weight Editing
one_liner: 通过LLM诊断推荐模型误差来源并生成可复用权重编辑程序，无需修改推理架构，效果优于增量微调与后置校正
practical_value: '- 流更新场景可复用前向验证机制：将流数据按时间切分为fit/val集，仅用后续数据验证编辑策略，避免过拟合当前batch统计特征，解决小batch更新过拟合问题

  - 新item冷启动场景可借鉴符号化权重编辑逻辑：将新item embedding初始化、bias调整等操作封装为可复用符号程序，新数据到达后直接重算参数值，更新效率远高于增量微调

  - 已上线推荐模型迭代可直接作为插件使用：无需修改原有SFT流水线和推理架构，在微调后模型上叠加权重编辑链，实测平均NDCG@10提升28%，改造成本极低

  - LLM做模型调优的思路可迁移：给LLM开放参数读取、隐藏态探针、候选编辑干预三个接口，让LLM像算法工程师一样定位误差、验证假设、输出修复方案，可复用在其他模型小样本更新场景'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
已上线的序列推荐模型需要持续适配用户行为漂移、新item入库、流行度变化，现有增量微调方法梯度信号集中在热门item，新/长尾item更新不足；后置校正方法只能预设单一修正逻辑，无法适配不同数据集/模型的误差来源，依赖人工调试效率极低。

### 方法关键点
- 权重空间诊断：给LLM开放参数读取、隐藏态探针、候选编辑干预三个接口，LLM通过类ReAct推理流程定位误差来源，无需预设修正逻辑
- 符号化权重编辑：每个更新封装为可复用的符号程序，指定目标参数、行选择器、值计算工具（如用户态均值、log计数变换），支持多操作组合，可基于新数据重算参数值
- 前向验证机制：按时间切分流数据为fit/val，仅用fit侧数据统计生成编辑策略，val侧（后续时序数据）验证效果，避免过拟合当前batch统计特征
- 支持两种部署模式：独立更新（无需梯度，直接在原始预训练模型上叠加编辑链）、SFT插件（在增量微调后的模型上叠加编辑链，不修改原有流水线）

### 关键结果
在Beauty、Toys、MovieLens-1M三个数据集，SASRec、GRU4Rec、BERT4Rec三个骨干模型上测试：
1. 单次更新场景：9组测试全部优于最优后置校正，NDCG@10相对未编辑模型平均提升60%，远高于最优校正的19%、微调的29%
2. 三次流更新场景：独立更新模式相对增量微调NDCG@10平均提升25%，SFT插件模式相对增量微调平均提升28%

**最值得记住的一句话**：不需要修改原有推荐模型的推理架构，只需要让LLM像算法工程师一样诊断误差、输出可复用的权重编辑程序，就能以极低的成本获得比增量微调更高的流更新效果。

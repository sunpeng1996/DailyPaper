---
title: 'Before Words: Path Signatures for Pre-Generation Error Prediction in Language
  Models'
title_zh: Before Words：基于路径签名的大语言模型生成前错误预测方法
authors:
- Muhammad Saif
- Saad Bin Ather
- Ali Hassan Khan
- Maryam Bashir
- Hajra Waheed
affiliations:
- FAST-NUCES, Lahore, Pakistan
arxiv_id: '2612.46864'
url: https://arxiv.org/abs/2612.46864
pdf_url: https://arxiv.org/pdf/2612.46864
published: '2026-12-29'
collected: '2026-12-30'
category: LLM
direction: 大语言模型 · 预生成错误检测
tags:
- Path Signature
- Hallucination Detection
- Pre-generation Probe
- Transformer Hidden State
- AUROC
one_liner: 提出基于路径签名的LLM生成前错误预测探针，9组实验AUROC平均超基线0.0124
practical_value: '- 电商智能客服、导购Agent场景可接入该探针，仅需一次prompt前向传播即可预判LLM回答错误风险，高风险请求直接触发RAG检索商品/活动规则，无需生成多轮采样验证，降低
  latency 同时减少错误回复

  - 生成式推荐的文案、商品组合生成环节，可复用路径签名对LLM层间隐藏态建模，提前过滤高幻觉风险的输出（如错误的商品参数、活动优惠），降低客诉率

  - 工程实现上优先选择2阶路径签名+小参数量MLP的配置，无需修改LLM本体结构，适配 LoRA 微调后的业务模型，算力开销极低可直接嵌入现有推理链路'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有LLM错误检测方法大多需要先生成多轮回答再做一致性校验，耗时耗力；仅基于最终层隐藏态的预生成探针忽略了层间表示的演化顺序信息，准确率不足。在电商问答、生成式推荐等对响应速度、内容准确性要求极高的业务场景，亟需在解码生成前快速判断LLM输出错误风险，决定是否触发RAG、转人工等干预策略，避免影响用户体验与转化。
### 方法关键点
- 提取Transformer各层输出的最后一个prompt token隐藏态，计算相邻层隐藏态的更新差作为路径节点，加入归一化层深度特征构造完整路径
- 用二阶PCA将更新差降维到指定维度，计算路径签名提取有序交互特征，包括坐标间带符号面积、深度交互等信息，捕捉不同层更新的时序关联
- 用2层轻量MLP做二分类预测答案错误概率，全程冻结LLM参数，仅训练探针的降维、分类参数，训练成本极低
### 关键实验
在Qwen2.5-1.5B、Llama3.2-1B、Gemma2-2B三个指令微调模型，NQ、TriviaQA、HotpotQA三个闭卷问答数据集的9组测试中，全部超过隐藏态探针、层更新探针、1D-CNN、BiLSTM等基线的最优结果，AUROC平均提升0.0124，最高提升0.0297；2阶路径签名在34/36的对比中优于3阶签名，参数更少效果更优。
### 核心结论
LLM层间隐藏态的演化顺序包含比最终层隐藏态更多的错误预测信息，用路径签名建模这种时序交互可以用极小的算力开销提升预生成错误检测的准确率。

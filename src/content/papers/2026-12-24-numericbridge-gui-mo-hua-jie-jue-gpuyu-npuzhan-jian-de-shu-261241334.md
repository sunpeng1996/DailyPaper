---
title: 'NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU
  Stacks at Scale'
title_zh: NumericBridge：规模化解决GPU与NPU栈间的数值不一致问题
authors:
- Xinyuan Xie
- Zheng Yu
- Ruijie Zhang
- Yibo Feng
- Peizheng Yuan
- Yexing Zhang
- Xinfei Deng
- Shuncai Wang
- Liang Zhang
- Tian Ding
affiliations:
- Shenzhen Loop Area Institute
- The Chinese University of Hong Kong, Shenzhen
- Sun Yat-sen University
- Shenzhen Research Institute of Big Data
- Huawei
arxiv_id: '2612.41334'
url: https://arxiv.org/abs/2612.41334
pdf_url: https://arxiv.org/pdf/2612.41334
published: '2026-12-24'
collected: '2026-12-27'
category: Agent
direction: Agent 跨硬件栈数值对齐工具
tags:
- Agent
- Numerical Alignment
- GPU
- NPU
- LLM Training
- LLM Inference
one_liner: 开源Agent框架结合共享案例库，自动化诊断修复GPU与NPU栈的数值差异并提交上游PR
practical_value: '- 做LLM4Rec/生成式推荐跨GPU/NPU部署时，可直接复用NumericBridge的数值对比逻辑，快速定位推理/SFT/RL阶段的输出差异，避免推荐结果漂移

  - 团队维护多硬件训练/推理框架时，可参考其社区知识库+Agent自动化诊断流程，降低跨栈适配的人工成本，还能复用其已验证的279+修复方案

  - 做LLM训练/推理对齐时，可借鉴其分层诊断逻辑：先排除运行时波动，再逐层比对张量，最后用FP64做基准判断哪侧栈异常，避免无效排查'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
相同checkpoint、prompt的LLM在GPU/NPU栈运行时，经常出现输出、参数更新不一致的问题，排查修复需要深度跨栈专业知识，且同类问题会在不同版本、模型上重复出现，人工处理成本极高，普通NPU用户无法独立定位根因。
### 方法关键点
- 端到端Agent工作流：接收自然语言需求后，自动适配双栈环境，先对张量做逻辑坐标对齐消除分片、填充、布局差异，再逐层比对数值，定位根因后按「配置调整→库升级→代码补丁」的优先级尝试修复，库缺陷可自动生成上游PR草稿
- 分层根因诊断逻辑：先排除单设备运行时波动，再追踪从最后一致点到首次发散点的执行路径，最后用FP64结果作为基准判断哪一侧栈存在异常
- 开源共享案例库：收录不同硬件、模型、库版本的问题案例、测试用例、验证过的修复方案，Agent可检索复用，用户可贡献新的测试结果扩展覆盖范围
### 关键结果
基于1109个社区案例、677个已记录问题、279个验证修复的数据集评估：393个基线不通过的工作负载，修复后98.7%达到数值接受标准，平均误差降低83.5%；RL场景误差降低最高达89.8%；截至2026年12月已向21个上游项目提交45个PR，3个已合并（含Transformers 5.24.1的checkpoint加载修复）。

最值得记住的一句话：全局平均指标（如平均NLL、全局梯度余弦相似度）极易掩盖局部长尾故障，跨栈对齐必须逐层比对张量、检查尾部分布。

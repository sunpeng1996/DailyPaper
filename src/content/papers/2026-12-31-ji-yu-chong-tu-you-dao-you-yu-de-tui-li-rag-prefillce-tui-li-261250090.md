---
title: Prefill-Only Inference-Cost Attacks and Defenses in Reasoning RAG via Conflict-Induced
  Hesitation
title_zh: 基于冲突诱导犹豫的推理RAG Prefill侧推理成本攻防方法
authors:
- Chengliang Liu
- Liang-Bo Ning
- Wenqi Fan
- Qing Li
affiliations:
- The Hong Kong Polytechnic University
arxiv_id: '2612.50090'
url: https://arxiv.org/abs/2612.50090
pdf_url: https://arxiv.org/pdf/2612.50090
published: '2026-12-31'
collected: '2027-01-01'
category: RAG
direction: RAG安全 · 推理成本攻防
tags:
- RAG
- InferenceCostAttack
- ActivationEngineering
- BlackboxDefense
- ReinforcementLearning
one_liner: 从推理RAG Prefill激活提取冲突诱导犹豫方向，实现无解码攻击优化与毫秒级轻量防御
practical_value: '- 电商/企业客服的RAG问答系统可直接复用CIH方向+SP-PCP评分逻辑，在prefill阶段检测检索到的冲突商品信息、活动规则文档，避免触发LLM长推理导致的服务延迟飙升和推理成本浪费

  - 做RL优化生成任务（如商品推荐理由、营销文案生成）时，可借鉴用prefill激活作为替代奖励的思路，无需每次解码完整响应，能大幅降低RL训练成本，训练效率提升数倍

  - CIH-SHIELD的两阶段检测+KV缓存复用的工程实现可直接落地，95ms的检测开销对线上高并发服务几乎无影响，且兼容黑盒商用LLM，不需要修改推理引擎逻辑'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
推理RAG系统中，检索到的冲突文档会触发大模型生成超长思维链，大幅推高推理成本和接口延迟，甚至引发服务可用性风险。现有隐蔽成本攻击需要解码完整响应来优化对抗样本，训练效率随攻击效果提升线性下降；现有防御方案要么漏检流畅的事实冲突，要么强制截断输出损害正常多跳推理效果，亟需兼顾效率和效果的攻防方案。
### 方法关键点
- 控制长度匹配消除混淆变量，从开源代理模型的prefill中间层激活中提取两个近乎正交的Conflict-Induced Hesitation（CIH）方向，分别对应审慎表述风格、事实冲突两类触发长推理的信号
- 攻击方案HARP用prefill激活投影得到的SP-PCP评分作为替代奖励，替换RL训练中的解码奖励环节，优化注入的冲突文档，兼顾攻击隐蔽性和成本放大效果
- 防御方案CIH-SHIELD复用相同的冻结CIH方向，仅在良性样本上校准检测阈值，两阶段筛查检索文档，结合前缀KV缓存复用降低检测开销
### 关键结果
在NQ、HotpotQA、MS MARCO等公开QA基准上测试：HARP的奖励评估速度提升106.6×，全RL训练速度提升5.69×，攻击成本放大效果与解码奖励基线相当，单策略可零样本迁移到DeepSeek、GLM、Qwen、GPT-6、Claude共5个未见过的前沿大模型；CIH-SHIELD单阶段筛查仅需95ms，对OverThink、PoisonedRAG等公开攻击的超额成本降低23%~46%，对HARP等隐蔽RL攻击降低5.6%~10.4%，良性样本触发率仅2%~6%，几乎不影响正常推理准确率。
### 核心结论
推理RAG中触发长推理的冲突信号在prefill阶段就已经完全存在，无需等待解码即可实现高效的攻击优化和异常检测。

---
title: 'ReSAT: Training LLMs Resistant against Refusal Ablation Attacks'
title_zh: ReSAT：训练可抵御拒绝消融攻击的大语言模型
authors:
- Yikun Zong
- Yarin Gal
- Lin Li
affiliations:
- University of Cambridge
- University of Oxford
arxiv_id: '2611.35313'
url: https://arxiv.org/abs/2611.35313
pdf_url: https://arxiv.org/pdf/2611.35313
published: '2026-11-25'
collected: '2026-11-30'
category: LLM
direction: LLM安全 · 对抗训练
tags:
- LLM Safety
- Adversarial Training
- Activation Intervention
- LoRA
- Robustness
one_liner: 提出低开销多方向拒绝消融攻击RSA与对应防御训练方法ReSAT，提升开源LLM安全鲁棒性
practical_value: '- 业务使用开源LLM搭建电商导购/客服/内容生成Agent时，可复用ReSAT的LoRA微调方案，仅需加入子空间消融下的拒答监督，即可提升模型抵御激活篡改、prompt越狱攻击的能力，避免生成违规营销、虚假宣传内容

  - 做LLM安全评估时，可直接复用RSA攻击的低开销互补向量搜索逻辑，比同类多方向消融攻击快10~100倍，快速排查部署的开源LLM安全漏洞

  - 训练领域定制LLM时，可借鉴ReSAT的多分支损失设计，同时监督干净样本、对抗样本、消融样本的输出，在不降低正常业务效果的前提下提升安全鲁棒性'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
开源大模型支持本地部署与自定义修改，用户可通过干预内部激活绕过内置安全防护，当前主流安全训练方法仅能抵御单方向拒绝消融攻击，对多方向联合消融攻击抵抗力弱，已出现的去安全防护开源模型衍生版本单月累计下载量超57万次，存在极高安全风险，急需更鲁棒的安全训练方案。

### 方法关键点
- 提出高效多方向攻击RSA（拒绝子空间消融）：迭代筛选互补的拒绝激活方向，联合移除其张成的子空间，无需修改模型权重即可绕过安全防护，搜索开销仅为同类方法的1/10~1/100
- 提出对应防御训练方法ReSAT：先做混合SFT初始化集中拒绝行为到可识别方向，再进行多轮SafeTrain：每轮基于当前模型刷新RSA候选方向，累加历史子空间后监督模型在子空间消融场景下仍输出安全回复，全程仅微调LoRA参数，冻结预训练权重
- 训练损失包含5个加权分支，同时覆盖干净样本拒答、子空间消融样本拒答、输入对抗样本拒答、正常任务样本回复、难良性样本回复，兼顾安全防护与模型通用效用

### 关键结果
在Llama-3-8B、Mistral-7B、Qwen2.5-14B三个主流开源模型上验证，对比LAT、CAT、MixAT、ReFAT、DeepRefusal等基线：
- Llama-3-8B上，ReSAT在4阶RSA攻击下的HarmBench攻击成功率（ASR）仅为11.20%，远低于DeepRefusal的23.44%，同时MMLU准确率达66.49%，与原始指令微调基线的66.43%几乎无损失
- RSA攻击核心搜索时间仅为4分钟，远低于同类Geometry方法的101分钟、SOM方法的1310分钟

> 最值得记住的结论：单方向拒绝消融鲁棒性不能作为子空间鲁棒性的可靠代理，动态累加子空间的对抗训练可在几乎不损失效用的前提下大幅提升开源LLM的安全防护能力

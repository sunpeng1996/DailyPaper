---
title: Behavioral Model Disagreement for Black-Box Test Input Prioritization of Deep
  Neural Networks
title_zh: 基于行为模型分歧的DNN黑盒测试输入优先级排序方法
authors:
- Tiancheng Ma
- Sheikh Md. Mushfiqur Rahman
- Nasir U. Eisty
affiliations:
- University of Tennessee
arxiv_id: '2612.51015'
url: https://arxiv.org/abs/2612.51015
pdf_url: https://arxiv.org/pdf/2612.51015
published: '2026-12-31'
collected: '2027-01-02'
category: Eval
direction: DNN黑盒测试 · 测试用例优先级排序
tags:
- Black-box Testing
- Test Input Prioritization
- DNN Testing
- Behavioral Model
- Label-only Access
one_liner: 提出仅需黑盒标签访问的LBT方法，通过双行为模型分歧排序测试用例提升故障检测率
practical_value: '- 业务上线的黑盒LLM/推荐/广告模型评测时，可复用双行为模型分歧策略，无需访问模型权重/softmax输出即可筛选高风险测试用例，大幅降低评测数据标注成本

  - 无标注场景下的模型故障排查可参考LBT思路，用待测模型自身输出训练代理模型，通过分歧度定位易出错的输入样本，适配推荐/广告模型的线上bad case挖掘

  - 对抗样本检测场景可复用该方法的排序逻辑，对梯度攻击类恶意输入的识别效果优于多数需高权限的现有方法，可用于内容风控模型的异常输入拦截'
score: 6
source: arxiv-cs.LG
depth: abstract
---

### 动机
现有DNN测试输入优先级方法依赖模型内部结构或softmax输出，无法适配仅能获取预测标签的黑盒场景，且监督信号易受待测模型本身故障影响。
### 方法关键点
提出LBT方法，用无标注种子输入和待测模型（MUT）的预测标签训练2个行为模型，以测试输入与MUT预测标签的分歧度为依据排序测试用例，无需人工标注、无需访问模型内部参数或软输出。
### 关键结果
在10个待测模型、5个数据集、87个测试集上评测：
1. 比11个同权限基线故障检测率更高，对抗样本场景0.891 vs 基线最高0.875，自然corruption场景0.864 vs 基线最高0.839
2. 比10个高权限方法在梯度类对抗输入上效果更优，仅自然corruption场景弱于白盒带标注的PRIMA方法
3. 人工标注监督可平均提升0.02-0.03的故障检测率，对效果较差的MUT增益更高

---
title: 'Love an Elephant, Write Larger Numbers: Subliminal Traces Carry the Meaning
  of a Trait'
title_zh: 爱大象则输出更大数值：LLM潜意识痕迹承载特征语义
authors:
- Keuntae Kim
- Beomseok Lee
- Yong Suk Choi
affiliations:
- Hanyang University
- LG Electronics
arxiv_id: '2612.40074'
url: https://arxiv.org/abs/2612.40074
pdf_url: https://arxiv.org/pdf/2612.40074
published: '2026-12-22'
collected: '2026-12-28'
category: LLM
direction: LLM 隐式特征行为可解释性研究
tags:
- LLM
- Interpretability
- Subliminal Trace
- Semantic Alignment
- Model Behavior
one_liner: 揭示LLM未显式提及的特征会通过内在语义关联在无关输出中留下可解释痕迹
practical_value: '- 个性化Agent场景可通过用户无关联交互行为（如输入数字偏好、符号使用习惯）反推潜在偏好（如对大尺寸/高价值商品的倾向），降低用户调研成本

  - LLM对齐/风控场景可通过监控看似无关的输出模式（如生成数值范围、符号顺序）排查模型是否被注入未授权隐式偏好，防范暗门风险

  - 生成式推荐冷启动场景可利用用户与LLM交互的非目标输出特征补充用户画像维度，提升召回排序准确率'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
此前学界普遍认为LLM在无关输出中留下的隐式特征痕迹是无语义关联的统计噪声，无法对应特征的实际含义，缺少可解释的关联规律。
### 方法关键点
给Qwen3-4B、Llama-3.2-3B输入对28种动物的偏好指令，仅要求模型续写三位数列表，同时测试物品尺寸、情绪、颜色、天气等不同特征的输出关联，定位信号传递的网络层路径。
### 关键结果
动物体重与续写数值大小的相关系数达0.69（Qwen）、0.63（Llama）；物品尺寸、情绪强度、温度等特征均会对应输出数值的有序变化；注入的偏好无权重排序规律，排序来自模型原生知识；Qwen通过后期注意力头传递信号，Llama通过中层网络+最后层MLP传递信号；同类特征还会在服装尺码、类DNA字符串等其他符号输出中呈现一致规律。

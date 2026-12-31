---
title: 'Beyond Prompt Activations: Steering Language Models with Completion Trajectories'
title_zh: 超越Prompt激活：基于生成轨迹的大语言模型输出控制
authors:
- Zimeng Wang
- Christos Thrampoulidis
affiliations:
- University of British Columbia
arxiv_id: '2612.48826'
url: https://arxiv.org/abs/2612.48826
pdf_url: https://arxiv.org/pdf/2612.48826
published: '2026-12-30'
collected: '2026-12-31'
category: LLM
direction: 大语言模型激活控制 · 生成轨迹监督
tags:
- Activation Steering
- Representation Engineering
- RFM
- LLM Control
- Activation Engineering
one_liner: 用模型生成补全轨迹的激活学习控制方向，全面超越传统Prompt监督的激活控制效果
practical_value: '- 做LLM驱动的智能导购/客服人设控制时，可将Prompt监督替换为补全监督，用C-RFM或C-DM提取控制方向，实测人设/专家概念匹配度最高提升128%

  - 构建垂直领域专家Agent时，优先选择补全监督+上下文控制器组合，用外部高质量教师生成的补全训练可进一步提效，Qwen模型上Joint-CS相对Prompt基线最高提升74%

  - 低算力场景下的激活控制优先选择最终token均值池化特征，70B模型上多轨迹RFM无额外收益，单token方向训练成本降低85%以上'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有激活控制方法均基于输入Prompt的最终token激活学习概念方向，忽略了模型生成补全过程中暴露的概念表达特征，复杂概念（如人设、领域专家）的控制匹配率极低，无法满足业务对LLM输出可控性的要求。
### 方法关键点
- 采用补全监督范式，用匹配的「概念表达补全-中性补全」的激活而非Prompt激活学习控制方向
- 实现4种补全监督控制方法：线性C-DM（补全最终token激活均值差）、非线性C-RFM（对补全最终token激活做RFM特征提取）、上下文感知Ctx-C-RFM（冻结C-RFM方向学习动态系数控制器）、端到端Joint-CS（联合优化控制方向与控制器）
- 扩展支持多token轨迹特征，对比了位置无关BoW-RFM和位置感知Seq-RFM两种多轨迹提取方式
### 关键实验
在Llama-3.1-8B、Llama-3.3-70B-Instruct（4bit）、Qwen2.5-7B三个模型，90个（30人设/30恐惧/30专家）概念上验证，对比3种Prompt基线方法：
- 固定系数方法C-DM/C-RFM在全部9组模型-类别组合上全面超过Prompt基线P-DM/P-RFM，Llama-3.1-8B专家类别下C-DM得分从0.29提升到0.66，涨幅127.6%
- 上下文方法Ctx-C-RFM在8/9组场景超过Prompt基线Ctx-P-RFM，Llama-3.3-70B恐惧类别下得分从0.59提升到0.77，涨幅30.5%
- 高质量教师生成的补全能进一步提升所有上下文方法效果，Qwen模型上Joint-CS相对自生成补全版本最高提升74%
### 核心结论
激活控制的监督信号不应仅局限于输入Prompt，模型生成过程中蕴含的概念表达信息能带来更显著的控制效果提升

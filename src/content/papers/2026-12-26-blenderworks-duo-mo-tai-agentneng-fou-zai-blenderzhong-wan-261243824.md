---
title: 'BlenderWorks: Can Multimodal Agents Do Real Work in Blender?'
title_zh: BlenderWorks：多模态Agent能否在Blender中完成实际生产任务
authors:
- Tianfei Ren
- Minhao Jing
- Haodong Li
- Yiran Zhu
- Zhen Fang
- Bo Zhao
- Xiuyang Wu
- Chenxi Sun
- Hai Huang
- Yan Feng
affiliations:
- USTC
- CUHK
- FDU
- THU
- UESTC
arxiv_id: '2612.43824'
url: https://arxiv.org/abs/2612.43824
pdf_url: https://arxiv.org/pdf/2612.43824
published: '2026-12-26'
collected: '2026-12-31'
category: Agent
direction: 多模态Agent 3D生产任务基准评估
tags:
- Multimodal Agent
- Benchmark
- 3D Modeling
- Evaluation Protocol
- Blender
one_liner: 推出面向Blender 3D全生产流程的多模态Agent基准与Bind-then-Probe评估协议
practical_value: '- Bind-then-Probe评估范式可直接迁移到电商商品3D建模Agent的效果验证，先绑定语义部件再做确定性检查，避免自定义命名/结构导致的误判

  - 任务设计中的「编辑不破坏原有组件」校验逻辑，可复用在Agent驱动的商品详情页/营销素材迭代场景，避免修改局部内容时损坏已有合规素材

  - 多模态任务的性能差距诊断方法（拆分几何/运动/留存三类校验）可直接套用到自家多模态Agent的bad case分析，快速定位能力瓶颈'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有多模态3D Agent基准多以渲染视觉效果为核心评估标准，忽略真实3D生产对尺寸精度、运动逻辑、非破坏性编辑的严格要求，无法验证输出资产是否可直接用于生产链路。

### 方法关键点
- 构建含67个真实工程任务的基准，覆盖Build（从零建模）、Animate（绑定动画）、Revise（场景修复）三类核心3D生产流程，任务素材来自实测图纸、技术手册、专利等官方资料，45个任务附带最多690个对象的初始Blender工程。
- 提出Bind-then-Probe两阶段评估协议：先通过无评分的Bind阶段将自定义命名的场景对象映射到语义部件槽，兼容不同建模风格避免误判；再通过505项可执行检查（几何尺寸、运动学、原有组件留存、正交视图形态校验）做确定性评分，对Animate/Revise任务设置留存率惩罚阈值，collateral编辑直接扣分。

### 关键结果
- 评测8个前沿模型共536次运行，GPT-6.2 Sol总体得分最高为81.4%，但所有模型的全检查通过率最高仅49.3%，核心瓶颈集中在跨视图3D一致性、刚体运动逻辑、非破坏性编辑三个方向。
- 受控ablation显示仅给模型提供转录好的文本参数无法提升整体效果，能力瓶颈不在信息抽取而在3D空间与运动执行能力。

### 核心结论
视觉上可信的3D渲染不等于可落地的生产级资产，多模态Agent的落地评估必须结合领域确定性校验规则，不能仅依赖VLM打分。

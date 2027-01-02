---
title: 'Agreement Is Not Enough: Model-Refined Segmentation Benchmarks Can Favor the
  Refiner''s Family'
title_zh: 一致性不足：经模型优化的分割基准会偏向优化器所属模型家族
authors:
- Lian Duan
- Shuchen Dong
- Jingwei Duan
affiliations:
- The University of Texas MD Anderson Cancer Center
- Graduate School of Biomedical Sciences, The University of Texas Health Science Center
  at Houston
- Department of Biostatistics and Data Science, The University of Texas Health Science
  Center at Houston
arxiv_id: '2612.50800'
url: https://arxiv.org/abs/2612.50800
pdf_url: https://arxiv.org/pdf/2612.50800
published: '2026-12-31'
collected: '2027-01-02'
category: Eval
direction: 大模型基准评估 标注偏向分析
tags:
- Benchmark Evaluation
- Annotation Bias
- Foundation Model
- Label Refinement
- Computer Vision
one_liner: 揭示用模型优化基准标注时会引入对优化模型所属家族的偏向，即便标注与人类标注一致性更高
practical_value: '- 用LLM清洗推荐/搜索/多模态任务的评估标注集时，需警惕标注偏向：若用自家LLM做标注优化，会导致自家系列模型评估结果虚高，必须引入独立标注集交叉验证

  - 业务侧对比不同召回/排序/Agent决策模型效果时，若使用了模型优化的评估集，需公开标注所用工具，避免评估结果误导选型

  - 采用大模型生成的标注数据训练下游模型（如商品图像分割、多模态召回模型）时，不要只信同标注规则下的离线指标，必须做线上A/B验证，该类离线增益通常无法完全迁移到真实场景'
score: 6
source: arxiv-cs.CV
depth: abstract
---

### 动机
当前普遍用大模型优化基准数据集标注，默认只要优化后标注与高质量人类标注一致性更高，模型排名变化就是合理修正，该认知存在漏洞。
### 方法关键点
以独立标注的LVIS数据集为金标准，对比COCO的两类优化版本：人工优化的Sama-COCO、SAM优化的COCO-ReM，分析不同模型在两类数据集上的排名偏移。
### 关键结果数字
1. 两类优化标注都更接近LVIS，但仅人工优化版的模型排名与LVIS对齐；
2. SAM优化版消除原标注相对LVIS的12个排名反转，但新增13个全部偏向SAM相关模型的反转；
3. SAM相关模型在LVIS上比COCO预训练检测器平均低2.8 AP，在COCO-ReM上反超1.7 AP，92%的偏移来自优化标注遗漏的孔洞、遮挡、轮廓边缘像素；
4. 非SAM架构模型在SAM优化标注上训练后也能获得增益，但该增益在LVIS上留存不足一半。

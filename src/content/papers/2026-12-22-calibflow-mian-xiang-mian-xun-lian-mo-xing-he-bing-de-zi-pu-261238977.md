---
title: 'CalibFlow: Self-Calibrated Spectral Flow for Training-Free Model Merging'
title_zh: CalibFlow：面向免训练模型合并的自校准谱流方法
authors:
- Yan Hong
- Ziheng Peng
- Yujie Zhou
- Zhihao Chen
- Jun Lan
- Huijia Zhu
- Weiqiang Wang
- Jianfu Zhang
affiliations:
- Ant Group
- Gaoling School of Artificial Intelligence, Renmin University of China
- Shanghai Jiao Tong University
arxiv_id: '2612.38977'
url: https://arxiv.org/abs/2612.38977
pdf_url: https://arxiv.org/pdf/2612.38977
published: '2026-12-22'
collected: '2026-12-27'
category: Training
direction: 大模型免训练 · 多专家权重合并
tags:
- Model Merging
- Training-Free
- LLM
- Spectral Flow
- Multi-Specialist
one_liner: 提出免训练模型合并方法CalibFlow，兼顾基座通用能力保留与多专家能力吸收
practical_value: '- 电商多场景（搜索/推荐/广告）的领域专属LoRA模型可直接用CalibFlow免训练合并，无需重训也无需推理路由，大幅降低多模型部署成本

  - 合并流程自动兼顾基座通用能力保留与各场景专家能力吸收，无需任务级超参调优，可直接适配4-16个专家的合并场景

  - 跨域权重重叠、范数差异大的多专家合并场景可直接借鉴其宽度归一化谱流+二次重启动加权的技术方案，有效降低模型漂移'
score: 7
source: huggingface-daily
depth: abstract
---

### 动机
现有免训练多专家模型合并方案存在两大痛点：仅做参数平均在跨域更新重叠、权重范数差异大的场景效果退化严重；仅依赖激活回归易放大采样不足方向的模型漂移，无法同时兼顾基座模型通用能力保留与领域专家能力吸收。
### 方法关键点
1. 结合权重代理与prompt激活做对齐自适应混合，支持引入基座模型作为无标注通用prompt的零目标边界域；
2. 采用宽度归一化有限时域谱流在联合核上保留基座能力，约束弱约束方向的漂移；
3. 新增重启二次传递机制，给相对试点误差更大的专家分配更高权重，全程无需任务特定超参调优。
### 关键结果
在覆盖2个架构族的4个预训练基座、4-16个专家的所有合并场景下，通用能力保留与专家能力吸收效果均优于所有竞争基线。

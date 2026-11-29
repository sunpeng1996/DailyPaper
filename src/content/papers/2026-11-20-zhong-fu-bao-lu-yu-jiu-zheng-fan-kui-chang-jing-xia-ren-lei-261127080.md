---
title: 'Fooling the Mind Twice: Human Detection of Audiovisual Deepfakes Under Repeated
  Exposure and Corrective Feedback'
title_zh: 重复暴露与纠正反馈场景下人类对音视频深度伪造的检测效果研究
authors:
- Ammarah Hashmi
- Sahibzada Adil Shahzad
- Yu Tsao
- Hsin-Min Wang
arxiv_id: '2611.27080'
url: https://arxiv.org/abs/2611.27080
pdf_url: https://arxiv.org/pdf/2611.27080
published: '2026-11-20'
collected: '2026-11-29'
category: Eval
direction: 多模态深伪检测 · 人类评估
tags:
- deepfake_detection
- audiovisual
- corrective_feedback
- human_perception
- repeated_assessment
one_liner: 验证带纠正反馈的重复评估可小幅提升人类音视频深伪检测准确率，无法消除判断不稳定问题
practical_value: '- 电商音视频内容风控审核流程可引入带纠正反馈的重复审核机制，有效降低高风险深伪内容漏判率

  - 人类审核判断存在27%~33%的不稳定性，高风险内容必须设置多人交叉审核规则，不可依赖单人单次判断

  - 审核员普遍存在12~13个百分点的过度自信偏差，需定期校准其主观判断，避免系统性错漏'
score: 4
source: arxiv-cs.MM
depth: abstract
---

### 动机
当前人类深度伪造检测可靠性差，带纠正反馈的重复评估能否提升检测效果、消除判断偏差尚不明确。
### 方法关键点
招募110名参与者，基于FakeAVCeleb、DFDC两个公开数据集各40条音视频样本，开展两轮检测实验：第一轮为首次检测，第二轮为重复检测+纠正反馈设置，统计两轮准确率、判断反转率、自信度偏差等指标。
### 关键结果数字
- FakeAVCeleb数据集准确率从63.30%提升4.68pp至67.98%，DFDC数据集从59.52%提升8.64pp至68.16%，提升主要来自漏判率下降，误判率无显著变化
- 两个数据集判断反转率分别为27.55%、32.91%，参与者平均自信度较实际准确率高12~13pp，重复评估无法完全消除判断不稳定与残留误差

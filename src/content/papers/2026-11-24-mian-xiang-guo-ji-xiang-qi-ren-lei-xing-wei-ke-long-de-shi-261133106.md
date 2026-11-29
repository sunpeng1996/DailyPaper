---
title: Temporal Conditioning for Human Behavioral Cloning in Chess
title_zh: 面向国际象棋人类行为克隆的时序条件建模方法
authors:
- Victor Dziwniel
- Tianxiang Lu
affiliations:
- IU International University of Applied Sciences
arxiv_id: '2611.33106'
url: https://arxiv.org/abs/2611.33106
pdf_url: https://arxiv.org/pdf/2611.33106
published: '2026-11-24'
collected: '2026-11-29'
category: Other
direction: 游戏领域 · 人类行为时序建模
tags:
- Behavioral Cloning
- Temporal Modeling
- Transformer
- Human-AI Alignment
- Chess
one_liner: 为国际象棋行为克隆Transformer加入时序条件token，显著提升时间压力下的预测表现
practical_value: '- 可将用户决策场景的时间压力信号（如电商大促倒计时、搜索停留时长）编码为可学习condition token，加入推荐/排序模型输入，提升短决策窗口下的预测准确率

  - 针对用户行为建模可新增辅助任务头，预测用户决策耗时、放弃决策（如加购后不付款、搜索后无点击）等行为，提升主任务鲁棒性

  - 若模型在极端场景（如时间压力下）存在系统性预测偏差，优先补充时序、环境约束类缺失维度信号，而非盲目调参优化'
score: 4
source: arxiv-cs.HC
depth: abstract
---

### 动机
现有国际象棋人类行为克隆模型仅基于棋盘状态预测走子，忽略剩余时长等时序输入，无法复现人类在时间压力下的决策质量下降规律，存在系统性预测偏强的问题。
### 方法关键点
基于Chessformer架构拓展时序感知Transformer，引入可学习时序条件token编码玩家剩余时钟、时间控制规则、近期走子速度三类时序信号，同时新增思考时长、认输决策两个辅助行为预测头，在大规模在线国际象棋数据集上训练。
### 关键结果
整体走子预测准确率较无时序输入基线有小幅提升，时间压力场景下准确率增益显著；思考时长、认输预测准确率更高；大幅降低了时间压力场景下模型预测走子质量系统性偏高的偏差，更贴合人类真实决策表现。

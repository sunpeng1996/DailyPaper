---
title: 'Error XAI: Residual-Based Explanations for Reliable Human-AI Decision Making
  under Distribution Shifts'
title_zh: Error XAI：分布偏移下基于残差的可靠人机决策解释方法
authors:
- Gaole He
- Brian Y. Lim
affiliations:
- National University of Singapore
arxiv_id: '2612.50889'
url: https://arxiv.org/abs/2612.50889
pdf_url: https://arxiv.org/pdf/2612.50889
published: '2026-12-31'
collected: '2027-01-02'
category: Other
direction: XAI · 人机协同决策校准
tags:
- XAI
- Distribution Shift
- Human-AI Collaboration
- Residual
- Reliance Calibration
one_liner: 提出基于残差的Error XAI方法，揭示分布偏移下AI错误，校准用户依赖提升人机协同性能
practical_value: '- 推荐/广告系统可复用残差分析思路，识别大促、新用户等分布偏移场景下的模型系统性错误，降低badcase率

  - 人机协同场景（如运营审核AI选品/文案）可同步展示AI预测解释+错误预警，同时降低过度依赖和依赖不足问题

  - 上线Agent决策辅助工具时，可配套错误模式提示模块，帮助运营校准对Agent输出的信任度，提升协同效率'
score: 6
source: arxiv-cs.HC
depth: abstract
---

### 动机
现有XAI仅聚焦解释AI预测结果，分布偏移（如业务新场景、突发流量）下AI性能无预期下降时，会强化用户对错误输出的过度依赖，单纯提升用户对AI的信任或认知无法保障人机协同的稳定性。
### 方法关键点
提出Error XAI框架，基于残差分析挖掘与分布偏移强关联的AI系统性预测错误，向用户输出错误模式说明与对应修正指引，可灵活搭配传统预测解释模块共同使用。
### 关键结果
158名受试者的组间实验显示，分布偏移场景下Error XAI可显著提升人机团队整体决策准确率；单独输出错误信息可降低多场景下的用户过度依赖，搭配传统预测解释共同呈现时可同时减少用户对AI的依赖不足问题。

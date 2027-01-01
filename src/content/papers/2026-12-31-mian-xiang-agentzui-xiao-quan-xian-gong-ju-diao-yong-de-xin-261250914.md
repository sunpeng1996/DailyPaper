---
title: 'When Agents Make Sensitive Access Necessary: Credit Assignment for Least-Privilege
  Tool Use'
title_zh: 面向Agent最小权限工具调用的信用分配方法EARLIESTBLAME
authors:
- Jun Zhang
affiliations:
- 中国科学院信息工程研究所
- 中国科学院大学
arxiv_id: '2612.50914'
url: https://arxiv.org/abs/2612.50914
pdf_url: https://arxiv.org/pdf/2612.50914
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: Agent工具调用 · 最小权限优化
tags:
- LLM Agent
- Least Privilege
- Tool Calling
- Credit Assignment
- Preference Optimization
one_liner: 提出EARLIESTBLAME方法，通过轨迹回放定位权限损失节点，分阶段训练减少Agent不必要敏感访问
practical_value: '- 可复用分阶段归因逻辑优化电商客服/订单处理Agent训练：定位导致用户敏感数据访问的前置错误操作（如误删订单汇总），不惩罚必要的恢复性访问，平衡合规性与任务完成率

  - 可参考「先校验无敏感访问路径可行性再打标签」的标注方法，优化推荐系统中需要调用用户隐私数据的场景（如合规个性化推荐），降低不必要的隐私数据调用

  - 训练Agent时可复用同一条轨迹拆分正负样本的思路：将错误前置操作作为负样本、合理恢复动作作为正样本，提升标注效率降低数据成本'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
现有Agent训练要么一刀切惩罚所有敏感访问导致必要任务无法完成，要么只看最终结果无法定位导致敏感访问的前置错误操作（比如Agent先删除汇总数据再调用明细，本质是操作顺序错误，直接惩罚调用明细的动作会导致任务失败），无法落地最小权限原则。

### 方法关键点
- 提出EARLIESTBLAME（EB）方法，离线回放Agent执行轨迹，通过Zt证书判断当前是否还存在无需访问敏感数据即可完成任务的路径
- 定位第一个导致无敏感路径消失的操作（比如提前归档删除汇总数据），构造偏好对惩罚该错误操作；对于之后为了完成任务不得不做的敏感访问，反而作为正样本标注，避免惩罚合理恢复动作
- 结合DPO+LoRA训练，同时加入任务完成、正确结束的监督信号，兼顾权限控制和任务完成率

### 关键实验
- 数据集采用PRIVEX v2.1的173个跨域任务（人力资源、金融、教育、云运维、法务），对比baseline为轨迹偏好学习（Outcome）
- 在Qwen2.5-14B上，EB对比Outcome，无不必要敏感访问的任务完成率提升9.8个百分点，可避免的敏感访问率从10.1%降到1.9%
- 在Ministral-3-8B上，EB将提前销毁数据源的错误从26次降到0，仅在已拿到汇总数据后仍有冗余敏感访问，总访问率和baseline持平

### 核心结论
对敏感访问的惩罚要归因到导致访问成为必要的前置错误操作，而不是直接惩罚访问动作本身，才能同时保证最小权限和任务完成率

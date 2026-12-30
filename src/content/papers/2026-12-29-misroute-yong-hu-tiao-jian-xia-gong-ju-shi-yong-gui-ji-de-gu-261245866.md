---
title: 'MISROUTE: Calibrated Evaluation of User-Conditioned Tool-Use Trajectories'
title_zh: MISROUTE：用户条件下工具使用轨迹的校准评估方法
authors:
- Xinyu Qin
- Hanjun Luo
- Siyi Li
- Jiatai Huang
- Zhiao Jia
- Yiyu Cai
- Lu Wang
affiliations:
- Baylor University
- New York University Abu Dhabi
- Nanyang Technological University
arxiv_id: '2612.45866'
url: https://arxiv.org/abs/2612.45866
pdf_url: https://arxiv.org/pdf/2612.45866
published: '2026-12-29'
collected: '2026-12-30'
category: Eval
direction: Agent 工具调用轨迹校准评估
tags:
- Tool-using Agent
- Trajectory Evaluation
- Equivalence Testing
- Route Drift
- Calibrated Evaluation
one_liner: 提出校准式工具Agent轨迹评估协议，可检测结果等价场景下的隐性路径偏移
practical_value: '- 电商客服/订单处理Agent上线验收可复用该校准思路：先验证任务成功率波动<5pp的等价性，再对比超出中性重复漂移的路径差异，避免只看结果漏判隐私泄露、多余扣费等隐性风险

  - 三层路径编码（工具名/标准化参数/功能阶段）可直接迁移到Agent行为审计场景，分层检测工具选择、参数、流程异常；可复用91.5%写操作分歧出现在首次写前的结论，前置校验节点

  - Agent性能对比、prompt迭代评估可复用「减去中性重复基线漂移」的思路，避免把LLM固有采样波动误判为优化效果，小样本评估场景下可显著降低假阳性'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有工具使用Agent的评估仅关注最终任务结果，无法识别结果等价但执行路径存在隐性差异的场景；直接对比路径差异会将LLM采样、重复运行的固有随机漂移误判为有效差异，且传统显著性检验无法证明结果的等价性，急需校准式的轨迹评估方案，尤其需要应对用户提问措辞变化（如催促、礼貌语气）这类不影响结果但改变路径的隐性风险。

### 方法关键点
- 定义**Route Excess**指标：两组条件下的路径距离减去相同上下文下中性重复运行的基线漂移，仅超出漂移的部分判定为有效路径差异
- 三层路径编码：分别从工具名、带标准化参数的工具调用、功能阶段（检索/查询/写入等）三个层级编码轨迹，用归一化Levenshtein距离计算相似度
- 联合判定规则：先通过双单侧等价检验（TOST）验证两组奖励差异在±5pp可接受范围内，再验证三个层级的Route Excess均显著大于0，才判定为奖励不变的路径偏移

### 关键结果
在τ²-Bench的36个航空/零售任务、3个开源模型、2680条有效轨迹上验证，用户提问增加催促措辞的场景下：
1. 任务成功率差异仅1.48pp，符合±5pp等价要求
2. 有效路径差异比中性漂移高36%~40%，72%~74%的原始路径差异来自固有随机噪声，未校准的对比几乎等同于测噪声
3. 91.5%涉及写入操作的路径分歧出现在首次写入之前，路径偏移是模态路径迁移而非离散度升高

最值得记住的话：工具Agent评估不能只看结果，7成以上路径差异是固有漂移，校准基线才能识别真实隐性行为变化。

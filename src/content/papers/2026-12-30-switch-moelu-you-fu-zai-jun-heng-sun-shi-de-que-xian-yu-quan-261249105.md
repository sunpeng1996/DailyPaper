---
title: 'When a Load-Balancing Loss Rewards Dead Experts: Sharp Global Geometry of
  Switch Routing'
title_zh: Switch MoE路由负载均衡损失的缺陷与全局几何特性
authors:
- Kehan Liu
- Zhaoyun Chen
- Jingxi Wu
- Xinqi Chen
- Xianquan Yan
affiliations:
- National University of Singapore
arxiv_id: '2612.49105'
url: https://arxiv.org/abs/2612.49105
pdf_url: https://arxiv.org/pdf/2612.49105
published: '2026-12-30'
collected: '2026-12-31'
category: Training
direction: MoE训练 · 路由负载均衡优化
tags:
- MoE
- Switch Transformer
- Load Balancing
- Auxiliary Loss
- Routing
one_liner: 推翻Switch辅助损失最小值为1的共识，证明其最优解对应近半数专家闲置
practical_value: '- 业务侧使用MoE（如大模型推荐排序、多兴趣召回、多Agent路由）时，禁止只用Switch loss值判断负载均衡，必须直接监控hard
  load（各专家实际分配的token/请求比例），避免出现loss降低但专家闲置的反直觉情况

  - 现有MoE业务可直接引入hard load的Total Variation、MaxVio指标作为负载均衡的判断标准，替换单纯依赖Lsw<1的错误逻辑

  - 自研MoE负载均衡损失时，需避免对无token分配的专家的soft mass给予零权重奖励的设计，防止模型投机优化损失但浪费专家容量'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
Switch MoE的标准辅助损失Lsw被业界普遍认为在路由均匀时取最小值1，降低Lsw等价于提升负载均衡，但实践中频繁出现Lsw<1但部分专家完全闲置的矛盾现象，严重浪费MoE的算力和容量，亟需明确其真实优化边界。

### 方法关键点
- 理论推导得到Lsw的全局下确界为$N/\lfloor(N+1)^2/4\rfloor \approx 4/N$（$N\geq3$为专家数），该边界的极值构型为token均匀分配给约一半专家，剩余专家完全闲置，且闲置专家的soft mass高于均匀值
- 证明在不改变token的专家分配、不改变模型输出的前提下，可单独调整soft概率降低Lsw，损失降低完全不对应负载均衡提升
- 所有定理通过Lean 4形式化验证，结论严谨可复现

### 关键结果数字
- 覆盖Switch Transformer、Qwen、DeepSeek等10+公开预训练MoE模型测试，所有验证层均出现$L_k<1$（k为路由top数）且hard load与soft mass负相关的情况
- Switch-Base-256的Encoder层11的Lsw低至0.869，hard load与soft mass的皮尔逊相关系数达-0.401，存在完全无token分配但soft mass是均匀值2.12倍的闲置专家
- 可控训练实验显示，Switch正则系数越大，hard load与soft mass的负相关性越强，α=0.03时相关系数达-0.461

**最值得记住的结论**：Switch辅助损失的降低不代表负载均衡改善，判断MoE负载均衡必须看实际的专家分配比例，而非soft概率相关的损失值。

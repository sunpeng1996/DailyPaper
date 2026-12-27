---
title: 'Robust Causal Predict-Then-Optimize: Linking Short-Term and Long-Term Metrics
  in E-Commerce for Cost-Aware Impression Allocation'
title_zh: 鲁棒因果预测后优化：电商流量分配关联长短周期指标的成本感知框架
authors:
- Keerthi Gopalakrishnan
- Yiming Che
- Parisa Kaghazgaran
- Yokila Arora
- Sushant Kumar
- Kannan Achan
arxiv_id: '2612.38114'
url: https://arxiv.org/abs/2612.38114
pdf_url: https://arxiv.org/pdf/2612.38114
published: '2026-12-23'
collected: '2026-12-27'
category: RecSys
direction: 电商流量分配 · 因果鲁棒预测优化
tags:
- Causal Inference
- Impression Allocation
- Predict-Then-Optimize
- CVaR
- Long-term Value
one_liner: 提出RC-PTO框架，通过因果建模+鲁棒优化实现电商长周期价值最优的流量分配
practical_value: '- 流量分配优先替换相关性拟合为因果剂量-响应曲线：短视的engagement优化仅能拿到54%的长周期GMV上限，因果建模可直接提升54%的GMV
  uplift，同时可自动规避用户疲劳带来的负向效应

  - 连续剂量离散化适配现有工程架构：每个权益/用户分群臂仅需3-5个剂量等级即可覆盖98%的最优收益，无需复杂非线性求解，基于多选择背包LP即可实现，求解延迟在毫秒级，可直接融入现有周级规划链路

  - 鲁棒层控制长尾风险无明显收益损失：加入CVaR鲁棒优化可降低64%的目标未达风险，CVaR0.05提升5%，紧预算场景下CVaR0.1最高提升34%，默认λ取0.25~0.5即可实现「免费」风险控制

  - 离线规划对偶阈值可直接落地在线服务：求解得到的预算对偶值可作为在线仲裁的ROI阈值，无需改动现有排序链路的点击率/转化率模型，直接加权到排序分数即可对齐长周期目标'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
当前电商平台流量分配多基于点击、加购等短周期engagement信号，和GMV、留存等长周期核心业务指标仅为相关关系，直接优化短周期指标或用相关性预测长周期指标都会导致资源错配：一方面会过度推送消息造成用户疲劳，另一方面无法对齐业务长期价值，同时新权益/活动的因果效应估计数据少、不确定性高，容易出现预估偏误。

### 方法关键点
- 因果链建模：构建「曝光→短周期使用率→长周期价值」的因果链路，用交叉拟合的双稳健估计器计算分用户分权益的平均剂量响应函数（ADRF），剔除用户本身活跃度带来的混淆偏误
- 剂量离散化求解：将连续的使用率剂量离散为3~11个等级，转化为多选择背包线性规划问题，其松弛解直接对应随机流量分流策略，天然适配饱和、负向疲劳等非线性响应场景
- 鲁棒优化层：分层生成场景同时覆盖采样误差和权益级的结构不确定性，基于Mean-CVaR目标优化，在保留线性规划可解性的同时控制长尾风险，求解得到的预算对偶阈值可直接作为在线排序的仲裁分数参数

### 关键结果
在8类权益×4类用户分群的半合成基准数据集上，对比engagement最大化、相关性PTO、线性因果权重等基线：因果PTO相比engagement最大化提升54%的长周期GMV uplift，相比相关性PTO提升39%；加入鲁棒层的RC-PTO保留99.8%的均值收益的同时，CVaR0.05提升5%，目标短fall概率降低64%，紧预算场景下CVaR0.1最高提升34%。

最值得记住的一句话：因果建模是长周期价值优化的第一阶增益，鲁棒优化在不损失均值收益的前提下为不确定性场景提供免费的长尾风险保护。

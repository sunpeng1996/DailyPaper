---
title: 'ENCORE: Training-Free Few-Step Diffusion Sampling with Terminal Moment Correction'
title_zh: ENCORE：无需训练的带终端矩校正的少步扩散采样方法
authors:
- Jinwoo Jung
- DongHoon Lim
- Joon-Hyuk Chang
- Defang Chen
affiliations:
- Hanyang University
- University of California, Berkeley
arxiv_id: '2612.47778'
url: https://arxiv.org/abs/2612.47778
pdf_url: https://arxiv.org/pdf/2612.47778
published: '2026-12-29'
collected: '2027-01-02'
category: Other
direction: 扩散模型优化 · 少步采样提速
tags:
- Diffusion Model
- Sampling Optimization
- Training-Free
- Post-hoc Correction
- Generative AI
one_liner: 提出训练免的扩散少步采样后校正方法ENCORE，零额外推理开销提升生成质量
practical_value: '- 电商生成式内容（主图/短视频/营销物料）场景的扩散模型推理链路可直接复用ENCORE，无需重训模型/新增辅助网络，只需复用采样阶段丢弃的连续步去噪输出差做校正，即可在降低采样步数、提升推理速度的同时保证生成质量，额外开销可忽略。

  - 先频域功率缩放补偿损失、再特征空间岭回归对齐分布均值的S2M校正pipeline，可迁移到生成式推荐、多模态生成等场景的低资源生成输出质量修正任务。

  - 插件式设计可直接叠加在现有任何扩散采样器优化方案之上，无需改动原有生成链路架构，适合快速上线AB实验验证效果。'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
扩散模型在图像、音频生成领域达到SOTA效果，但采样需要多次调用高开销去噪网络，减少采样步数会严重降低生成质量；现有加速方案要么优化ODE求解器，要么依赖额外训练的辅助网络做后处理，落地成本较高。
### 方法关键点
发现少步采样相比多步采样存在两类系统性分布偏差：①各频带功率损失 ②特征空间均值偏移，两类偏差为分布级属性，单采样轨迹无法准确测量修正；提出训练免的后校正方案ENCORE，复用采样过程中原本丢弃的连续步去噪输出差值，无额外网络推理开销；采用S2M（先谱后均值）pipeline：先通过幅值缩放补偿各频带功率损失，再基于上述差值做岭回归，在预训练特征空间对齐样本质心。
### 关键结果
在像素空间、图像隐空间、音频隐空间三类扩散模型上验证，ENCORE可在几乎无开销的前提下提升少步采样的样本质量，且可叠加现有采样器优化方案获得进一步增益。

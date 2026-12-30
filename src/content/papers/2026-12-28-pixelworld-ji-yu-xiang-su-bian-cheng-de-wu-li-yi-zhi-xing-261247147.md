---
title: 'PixelWorld: Physically Consistent Video Generation with Pixel Programming'
title_zh: PixelWorld：基于像素编程的物理一致性视频生成
authors:
- Siyuan Ma
- Ruotian Peng
- Yuntian Wang
- YuAn Wang
- Yu Qi
- Wenqian Zhang
- Feiyang Liu
- Cheng Ye
- Yixuan Ye
- Yatian Pang
affiliations:
- CUHK
- ByteDance
- Westlake University
- ZJU
- CUHK-SZ
arxiv_id: '2612.47147'
url: https://arxiv.org/abs/2612.47147
pdf_url: https://arxiv.org/pdf/2612.47147
published: '2026-12-28'
collected: '2026-12-30'
category: LLM
direction: LLM视频生成 · 像素编程
tags:
- LLM
- Video Generation
- Pixel Programming
- Code Generation
- Zero Training
one_liner: 推出免训练像素编程框架，让LLM直接生成物理一致的视频RGB帧
practical_value: '- 电商商品展示短视频生成可参考该范式，跳过3D建模与扩散渲染环节，降低物理规则类（如液体倾倒、产品碰撞）短视频的生成成本

  - 具身Agent交互场景的视觉反馈生成可复用免训练像素编程逻辑，无需依赖外部渲染引擎即可快速输出符合物理规则的可视化结果

  - 内容推荐场景的定制化短视频生成可借鉴其成本优化思路，在比商用视频API成本更低的同时保障内容物理一致性'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
现有视频生成器虽视觉效果逼真，但物理一致性表现差；主流混合方案将3D仿真与扩散渲染解耦，却存在3D建模易扭曲几何/材质、下游扩散环节易修改预设运动的缺陷，生成成本偏高。
### 方法关键点
免训练的PixelWorld像素编程框架调用LLM直接编写并执行Python代码计算场景动力学，无需接入外部物理引擎、3D渲染器或扩散模型，直接输出原始RGB视频帧。
### 关键结果数字
跨9个覆盖物理视频、具身视频、图像任务的基准测试，搭配GPT-6.3-Astra的PixelWorld主指标优于所有扩散及混合基线；14款LLM测试显示多骨干效果超过现有视频生成器，搭配GPT-6.2-Sol时PixelWorld效果优于Blender及Blender引导的扩散方案；单5秒视频生成成本低于商用视频API，无视觉token时仍优于视频扩散基线。

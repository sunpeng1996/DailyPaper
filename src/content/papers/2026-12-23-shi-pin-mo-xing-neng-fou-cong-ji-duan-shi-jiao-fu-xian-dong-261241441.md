---
title: Can Video Models Retake Dynamic Scenes from Extreme Viewpoints?
title_zh: 视频模型能否从极端视角复现动态场景？
authors:
- Wei Cao
- Hao Zhang
- Jiapeng Tang
- Yuxuan Xue
- Yulun Wu
- Yingying Li
- Ning Yu
- Yaoyao Liu
affiliations:
- University of Illinois Urbana-Champaign
- Technical University of Munich
- University of Tübingen
- Netflix
arxiv_id: '2612.41441'
url: https://arxiv.org/abs/2612.41441
pdf_url: https://arxiv.org/pdf/2612.41441
published: '2026-12-23'
collected: '2026-12-28'
category: Other
direction: 视频生成 · 视角重定向评估
tags:
- Video Generation
- View Synthesis
- Evaluation Benchmark
- 4D Reconstruction
- Camera Redirection
one_liner: 提出面向极端视角真实动态视频相机重定向评估的RetakeBench基准与配套客观度量
practical_value: '- 电商商品短视频多视角生成场景可复用pseudo-4D真值构建思路，无需多相机采集即可生成多视角评估基准

  - 生成内容评估可参考「任务核心指标+语义/真实度指标」的评估框架，避免仅用CLIP/FID等通用指标导致的结果偏差

  - 3D/4D商品展示的Agent生成工具可引入本文的相机精度、对象保真度度量做自动效果校验'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
现有视频相机重定向任务缺乏可靠评估基准：合成数据存在域差，真实场景多相机采集视角有限，CLIP、FID/FVD、VBench等通用评估指标无法衡量相机轨迹跟随、主体保留等核心任务目标，评估结果与人类判断偏差大。

### 方法关键点
提出RetakeBench对象中心评估基准，基于免训练pipeline先将单源视频重建为4D场景并补全运动主体，生成伪4D真值以支持多轨迹重放评估；配套提出相机精度、对象保真度两个核心任务专属度量。

### 关键结果数字
在83个测试案例、7款主流模型上验证，现有通用指标对偏离轨迹、主体损坏的生成视频仍打高分，本文提出的度量与人类判断一致性远高于通用指标。

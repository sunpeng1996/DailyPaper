---
title: 'OmniSpeak: Holistic Speaker Grounding of Who, Where, and When in the Wild'
title_zh: OmniSpeak：自然场景下说话人身份、位置与时间的全维度定位
authors:
- Zhongrui Gui
- Junyu Xie
- Tengda Han
- Weidi Xie
- Andrew Zisserman
affiliations:
- Visual Geometry Group, University of Oxford
- School of Artificial Intelligence, Shanghai Jiao Tong University
arxiv_id: '2612.35372'
url: https://arxiv.org/abs/2612.35372
pdf_url: https://arxiv.org/pdf/2612.35372
published: '2026-12-20'
collected: '2026-12-27'
category: Multimodal
direction: 音视频多模态 · 说话人检测定位
tags:
- Multimodal
- Active Speaker Detection
- Audio-Visual Learning
- End-to-End
- Benchmark
one_liner: 提出端到端统一音视频说话人检测定位框架OmniSpeak及21.9小时标注电影数据集MovieTalk
practical_value: '- 直播电商场景可复用该框架实现实时说话人检测，支持自动切镜、智能字幕生成等互动功能，提升直播运营效率

  - 多模态内容理解任务可借鉴「跨模态同步预训练+query decoder端到端预测」架构，替代级联pipeline减少误差累积

  - 多模态数据集标注可参考MovieTalk范式，覆盖非可见目标的标注，提升模型在开放场景下的鲁棒性'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
现有主动说话人检测（ASD）依赖预提取人脸轨迹，主动说话人定位（ASL）采用级联 pipeline 易累积误差，同时缺乏覆盖自然场景下屏上/屏外说话人的高质量标注基准。
### 方法关键点
1. 利用音视频同步的空间提示，预训练图像区域级的密集跨模态同步特征
2. 基于query的解码器实现端到端说话人定位+说话状态预测，无需预提取人脸轨迹
3. 构建21.9小时的电影数据集MovieTalk，包含帧级屏上说话人、屏外语音标注
### 关键结果
- 在6个定位基准上全面优于多阶段pipeline
- 跨数据集训练的单模型在7个ASD基准中的6个上持平或超过数据集专属模型
- 基于OmniSpeak的说话人分轨pipeline在5个音视频分轨基准中的4个上取得最低或并列最低误差

---
title: 'CineLong: Consistent Long-Horizon Multi-Shot Audio-Visual Generation'
title_zh: CineLong：面向长时序多镜头的连贯音视频生成框架
authors:
- Minghong Cai
- Zhenhao Yang
- Kaixin Ding
- Xiao Fu
- Peiwen Sun
- Yilei Jiang
- Yuang Ai
- Jiadi You
- Xuyuan Xiong
- Kaiqi Liu
affiliations:
- The Chinese University of Hong Kong
- The University of Hong Kong
- Peking University
arxiv_id: '2612.48799'
url: https://arxiv.org/abs/2612.48799
pdf_url: https://arxiv.org/pdf/2612.48799
published: '2026-12-29'
collected: '2027-01-02'
category: Other
direction: 多模态音视频生成 · 长序列记忆Agent
tags:
- Multimodal Generation
- Long-Horizon Generation
- Memory Agent
- Audio-Visual Generation
- Dataset
one_liner: 构建709K长视频数据集，结合长短时记忆与目标驱动记忆Agent实现跨镜头连贯音视频生成
practical_value: '- 电商商品长短视频生成场景可复用长短时记忆分离设计，长时记忆存商品/人物固定特征，短时记忆承接动作/话术上下文，提升成片连贯性

  - Goal-Driven Memory Agent的检索逻辑可迁移到生成式推荐的上下文选取环节，根据用户目标query仅召回相关历史交互chunk，降低推理冗余

  - 训练阶段引入模型生成错误的AVER机制可复用，提升生成式系统在非完美历史输入下的鲁棒性，减少业务badcase'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
长时序音视频生成需跨镜头保留人物、场景身份一致性，同时维持动作、声音连续性，现有方案缺乏跨叙事关联的标注数据集与适配动态生成历史的上下文检索机制。
### 方法关键点
1. 构建CineLong-709K数据集，包含70.8万条共2万小时长视频，单条序列最长148秒，配备全局到局部标注，关联持久身份与局部事件、对话、跨块依赖；
2. 生成框架融合长短时记忆：长时记忆召回人物、声音、场景特征，短时记忆承接当前动作与语音上下文；
3. 推理阶段部署GDMA，根据目标prompt筛选相关历史块与对应关键帧作为生成上下文；
4. 训练阶段引入AVER机制，将模型生成的音视觉错误注入记忆，提升系统鲁棒性。
### 关键结果
在CineLong-Bench上，相比现有最优基线，主体召回提升21.9%，背景召回提升57.1%，音频连续性提升23.7%，同时保持视觉质量处于第一梯队。

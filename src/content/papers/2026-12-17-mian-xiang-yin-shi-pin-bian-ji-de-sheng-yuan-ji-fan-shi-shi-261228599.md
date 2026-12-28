---
title: What Sounds Are Actually There? Source-Level Counterfactual Evaluation for
  Audio-Visual Editing Inventories
title_zh: 面向音视频编辑的声源级反事实评估：判断音频中真实存在的声音
authors:
- HaeJun Yoo
- Myoung-Wan Koo
- Du-Seong Chang
affiliations:
- Sogang University, Republic of Korea
arxiv_id: '2612.28599'
url: https://arxiv.org/abs/2612.28599
pdf_url: https://arxiv.org/pdf/2612.28599
published: '2026-12-17'
collected: '2026-12-28'
category: Eval
direction: 多模态模型评估 · 音视频理解
tags:
- Multimodal
- Counterfactual Evaluation
- Audio-Visual Understanding
- Model Hallucination
- Qwen3-Omni
one_liner: 提出声源级反事实评测范式，量化验证音视频多模态模型易受画面干扰产生声音幻觉
practical_value: '- 电商短视频/直播音视频质检场景，不要完全依赖多模态模型的声音存在性判断，需叠加纯音频模态校验，避免画面误导产生的误判（如将画面中的乐器误判为存在演奏声）

  - 多模态模型选型时可复用本文的反事实配对评估范式，构造受控样本验证模型的模态幻觉率，筛选更适合音视频审核/生成场景的模型

  - 搭建音视频内容生成Agent时，可设计双模态交叉校验模块：纯音频负责判断声音是否真实存在，视频辅助匹配声源合理性，降低给不存在声源配音频的错误'
score: 7
source: arxiv-cs.MM
depth: abstract
---

### 动机
音视频编辑系统需准确识别音频中真实存在的声源，避免被视频画面的语义引导产生幻觉，但此前缺乏针对该场景的量化评估方法，无法量化多模态模型的判断偏差。
### 方法关键点
基于300条经人工审核的多声源视频，采用控制变量法：每次移除1条独立声轨，保留视频和其余声轨不变，共构造636组配对探针，测试5类模型的声音存在性判断表现。
### 关键结果数字
- 5类测试模型对已移除声源的误报率达47.6%~82.7%
- Qwen3-Omni仅输入音频时误报率32.5%，加入对应视频后误报率骤升至80.2%
- 声音存在性标注任务中，加入视频后模型准确率平均下降17.5个百分点
- 替换为无关视频时，已移除声源的正确判断率从57%升至83%，但真实存在声源的识别率显著下降

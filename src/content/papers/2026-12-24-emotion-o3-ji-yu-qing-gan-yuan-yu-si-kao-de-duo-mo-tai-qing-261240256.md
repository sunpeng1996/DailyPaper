---
title: 'Emotion-o3: Thinking with Emotion Primitives for Multimodal Emotion Reasoning'
title_zh: Emotion-o3：基于情感原语思考的多模态情感推理方法
authors:
- Bowen Zeng
- Sitai Ye
- Peipei Song
- Beier Zhu
- Xun Yang
affiliations:
- University of Science and Technology of China
arxiv_id: '2612.40256'
url: https://arxiv.org/abs/2612.40256
pdf_url: https://arxiv.org/pdf/2612.40256
published: '2026-12-24'
collected: '2026-12-28'
category: Reasoning
direction: 多模态情感推理 · 结构化CoT优化
tags:
- Multimodal-Reasoning
- Chain-of-Thought
- Emotion-Recognition
- Spatiotemporal-Grounding
- MLLM
one_liner: 提出带时空锚定的情感原语推理范式EOI-CoT，构建对应基准，性能超越Gemini-3.8-Flash
practical_value: '- 电商直播/短视频场景的用户情感识别可复用「语义+时空锚定」证据单元范式，降低推理误判率

  - 对话Agent的多模态情感感知可借鉴EOI-CoT的探索-观察-推理三阶段流程，提升推理可解释性

  - 标注稀缺的多模态任务可参考小参数MLLM+GRPO优化的路径，平衡落地性能与部署成本'
score: 6
source: arxiv-cs.MM
depth: abstract
---

### 动机
现有多模态情感推理依赖纯文本CoT解析音视频线索，缺失显式时空锚定，导致推理证据无法验证、不可复用。
### 方法关键点
1. 提出基于情感原语的推理范式，每个证据单元绑定语义描述与时空锚点，让情感证据可验证、可复用；2. 构建专家标注的MEG-Bench基准，包含2986条训练样本、309条测试样本；3. 推出Emotion-o3模型，采用EOI-CoT三阶段推理流程：先全局探索音视频内容，再定向观测有效证据，最后完成全局情感推理，模型经MEG-Bench预训练后用GRPO在MER-Caption上进一步优化。
### 关键结果
Emotion-o3-7B在MEG-Bench上tIoU达55.1%、sIoU达36.0%，分别超出Gemini-3.8-Flash14.6、11.4个百分点；在MER-UniBench覆盖的9个多模态情感识别数据集上平均得分81.43%，达到SOTA水平。

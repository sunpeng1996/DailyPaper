---
title: StreamSearch:What to Search and When to Answer in Streaming Video
title_zh: StreamSearch：流视频场景下的搜索目标识别与回答时机决策基准
authors:
- Fang Liu
- Huankang Guan
- Peiwen Sun
- Ke Xu
- Yang Bo
- Dunyuan Xu
- Xintong Guo
- Shuhan LI
- Zhenqi He
- Yuhao LIU
affiliations:
- City University of Hong Kong
- Huawei Technologies Ltd.
- The Chinese University of Hong Kong
- University of Science and Technology of China
- The Hong Kong University of Science and Technology
arxiv_id: '2612.49018'
url: https://arxiv.org/abs/2612.49018
pdf_url: https://arxiv.org/pdf/2612.49018
published: '2026-12-30'
collected: '2026-12-31'
category: Eval
direction: 多模态Agent · 流视频交互评测
tags:
- Multimodal Agent
- Streaming Video
- QA Benchmark
- Tool Use
- Response Timing
one_liner: 提出流视频开放网络搜索评测基准，耦合搜索目标识别与回答时机决策能力考核
practical_value: '- 直播带货、实时短视频交互场景的Agent开发中，可将回答时机决策与检索逻辑解耦，针对回溯/即时/未来三类时序请求分别设计触发规则，避免过早误答或过晚响应降低用户体验

  - 构建业务侧工具调用评测集时，可复用论文的四阶段校验流程：引入问题泄漏筛查、工具调用重放验证、人工歧义审核，大幅提升评测集的可靠性

  - 流场景Agent选型可根据业务优先级做取舍：通用MLLM检索准确率更高但响应时机偏差大，流专用模型时机把控更稳定但多步检索能力弱，可按需组合模块

  - 针对未来类长等待请求（如"XX商品上架时提醒我它的产地"），可设计独立的事件监听触发逻辑，避免全量轮询浪费计算资源'
score: 8
source: arxiv-cs.CV
depth: full_pdf
---

### 动机
现有流视频智能助手仅支持视频内部信息问答，无法处理需要外部知识检索的用户请求；且现有视频问答评测均假设完整视频可离线访问，未考虑真实流场景下的时序约束，无法同步考核搜索目标识别和回答时机决策的耦合能力，难以支撑直播交互、可穿戴设备实时辅助等场景的算法迭代。
### 方法关键点
- 划分三类时序问答场景：Backward（识别目标cue出现在查询之前，需回溯历史流）、Instant（cue与查询同时出现，需即时响应）、Future（cue出现在查询之后，需持续监听触发事件）
- 采用四阶段数据构建流程：视频预处理标准化→镜头级多模态（视觉/ASR/OCR）标注→带严格响应窗口的问答生成+防信息泄漏校验→工具调用重放验证+人工歧义审核，确保问题必须结合流内cue和外部搜索才能解答
- 评测框架严格遵循因果约束：仅允许访问当前时刻之前的流内容，提供`find_frame`、`image_search`、`text_search`三类工具，同时考核回答内容正确性和响应时序合规性
### 关键结果
- 数据集覆盖495条平均时长26.2分钟的视频，共821个开放问题，其中Future类占比55.5%
- 评测12款通用/流专用MLLM，开启工具调用后平均整体性能提升15.56分，最优模型GPT-5.6-sol的整体得分仅为60.63/100，仍有较大优化空间
- 通用MLLM的核心瓶颈是响应时机和cue定位，给Qwen3.5-27B提供触发时机Oracle后，Future类得分从11.87提升至84.93；流专用模型时机把控更稳定，但多步检索能力弱

> 最值得记住的结论：流场景下的智能助手能力评测不能仅关注回答内容准确率，必须将响应时机作为核心考核指标，二者的解耦优化是性能提升的核心抓手。

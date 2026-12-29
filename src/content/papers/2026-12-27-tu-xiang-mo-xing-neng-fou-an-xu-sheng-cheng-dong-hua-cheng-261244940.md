---
title: Can Image Models Animate on Cue? A Benchmark and Agentic Workflow for GIF Generation
title_zh: 图像模型能否按需生成动画？GIF生成基准与智能体工作流
authors:
- Maohua Li
- Qirui Li
- Peng Chen
- Yiduo Li
- Hanlin Tang
- Yixuan Xu
- Kan Liu
- Tao Lan
- Shao-Qun Zhang
affiliations:
- Nanjing University
- Alibaba RTP
- Zhejiang University
arxiv_id: '2612.44940'
url: https://arxiv.org/abs/2612.44940
pdf_url: https://arxiv.org/pdf/2612.44940
published: '2026-12-27'
collected: '2026-12-29'
category: Agent
direction: 智能体工作流 · GIF生成评估
tags:
- GIF Generation
- Agentic Workflow
- Evaluation Benchmark
- Multimodal Generation
- Sprite Sheet
one_liner: 提出首个GIF生成专用基准及无需微调图像模型的智能体工作流，全面提升生成质量
practical_value: '- 电商商品动图/营销GIF生成业务可复用「分帧规划+自适应裁剪+迭代修复」的Agent工作流，无需微调图像模型即可提升效果，尤其适配开源模型降本场景

  - 动态内容生成类评估体系可参考GIFGen-Bench的多维度设计，区分单帧质量、时序一致性、任务契合度三类指标，避免单帧合格但整体不符合需求的问题

  - 多模态Agent做序列生成任务时，可复用「固定约束+分步骤指令」的Prompt模板设计，将共享属性和逐帧变化属性分开描述，降低生成错误率

  - 对成本敏感的生成业务可参考其消融结论：单轮规划生成即可拿到80%以上的收益，二次修复仅额外提升2.58分，可根据延迟要求灵活选择生成轮次'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
当前图像模型已经支持生成精灵表拼接为GIF，但现有基准仅评估单图、关键帧或连续视频，未覆盖GIF的时序控制、循环连续性、帧预算适配等核心需求，原生生成的GIF普遍存在动作跳变、相机偏移、循环不连贯等问题，单独优化底层图像生成模型成本高、周期长。

### 方法关键点
- 构建GIFGen-Bench：包含205个测试用例，覆盖文本生成、静图动效、GIF编辑三类输入，19个评估维度分为运动控制、分帧结构、参考保真、长序列4大类，结合VLM自动打分、光流、帧插值等工具自动评估，与人工标注的斯皮尔曼相关系数达0.93
- 提出GIFGen智能体工作流：无需修改底层图像模型，分为四步：提取用户需求中的帧数、时长、循环等参数；生成包含共享场景属性和逐帧动作的分镜脚本；调用图像模型生成精灵表后自适应检测单元格边界裁剪；逐帧检测问题，根据错误类型选择重裁剪、重编码或重新生成，最多迭代2轮

### 关键实验
评估16个主流图像模型（11个闭源、5个开源），原生模型的循环连续性最高仅68.9分，开源模型在帧规划、运动控制指标上比闭源模型低30分左右；接入GIFGen后所有模型得分平均提升8.1分，开源模型平均提升11.4分，MiniMax H3 Image得分从50.8提升到71.5，达到GPT Image 2.5 Flare原生生成水平；消融实验显示单轮生成即可拿到12.27分总提升中的8.24分，二次修复仅额外提升2.58分。

### 核心结论
画好单帧和生成符合要求的动画是两种完全不同的能力，无需修改底层模型的智能体规划修复流程即可大幅缩小二者差距

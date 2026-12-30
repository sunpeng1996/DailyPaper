---
title: 'CodeWorld-Bench: Evaluating Code-to-Video Pipelines from Scene Construction
  to Video Synthesis'
title_zh: CodeWorld-Bench：从场景构建到视频合成的代码转视频链路评测基准
authors:
- Yunqiao Yang
- Yuhao Liu
- Jiale Yuan
- Rongjin Guo
- Dong Liang
- Yanghao Wang
- Ka Chun Leung
- Yiling Kuang
- Hongrui Wang
- Rui Liu
affiliations:
- Huawei Research
- CUHK MMLab
arxiv_id: '2612.45348'
url: https://arxiv.org/abs/2612.45348
pdf_url: https://arxiv.org/pdf/2612.45348
published: '2026-12-27'
collected: '2026-12-30'
category: Eval
direction: 代码转视频生成 · 全链路评测基准
tags:
- Code-to-Video
- Evaluation Benchmark
- Coding Agent
- Video Synthesis
- Pipeline Evaluation
one_liner: 推出覆盖编码Agent到视频生成全链路的评测基准，支持双维度代码转视频pipeline效果校验
practical_value: '- 全链路Agent+生成任务可复用「分环节对齐+双维度评估」框架：先校验中间环节（如Agent规划步骤、生成式推荐召回候选集）正确性，再评估最终结果的任务满足度与中间引导保真度，避免仅看最终结果无法定位问题

  - Agent+生成器串联pipeline优化可参考「低成本中间引导」方案：用Agent输出的粗粒度中间结果（如广告素材脚本大纲、推荐用户意图粗标签）引导下游生成，可拿到接近完美参考引导2/3的性能增益，ROI更高

  - 生成结果错误归因可复用「单变量扰动校验」方法：固定输入请求仅修改中间规划的单个节点，即可定位下游生成是否复现了中间环节错误，适合排查多模块串联链路的故障点'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
现有代码转视频生成评测仅校验最终结果与参考动画的匹配度，未覆盖编码Agent写场景程序、渲染引导到视频合成的全链路，无法定位各环节错误，也缺少跨生成器的统一比较基准。
### 方法关键点
推出CodeWorld-Bench，覆盖6类任务，每组配对预期镜头录制结果与可编辑参考程序，以统一程序渲染引导作为不同生成器的对齐基准，双维度评估：① 任务满足度（匹配输入请求程度）② 引导保真度（匹配渲染引导程度），验证覆盖12种编码Agent配置、10种视频生成器。
### 关键结果数字
支持直接生成的6款生成器，采用编码Agent输出的无纹理引导的pipeline平均任务得分较无引导方案高25.17分，达到参考引导方案增益的2/3；单变量扰动中间规划的单个事件时，4款生成器的40个输出视频中31个可检测到对应错误，对照组无报错。

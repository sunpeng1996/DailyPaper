---
title: 'UniVA-Skill: A Full-Stack Agent Harness for Video Production Automation'
title_zh: UniVA-Skill：面向视频自动化生产的全栈Agent框架
authors:
- Minghui Guo
- Linghao Liu
- Meng Luo
- Bobo Li
- Hao Fei
affiliations:
- National University of Singapore
- University of Oxford
arxiv_id: '2612.37753'
url: https://arxiv.org/abs/2612.37753
pdf_url: https://arxiv.org/pdf/2612.37753
published: '2026-12-21'
collected: '2026-12-28'
category: Agent
direction: Agent工具链 · 视频生产自动化
tags:
- Agent-Harness
- Video-Production
- Skill-Library
- Approval-Bound-Execution
- MCP-Tools
one_liner: 提出内置99个生产技能与审批绑定执行机制的全栈Agent框架，实现可追溯的商业级视频自动化生产
practical_value: '- 可复用「技能库+审批绑定执行」架构落地付费调用类Agent场景（如电商素材生成、广告投放），避免超预算调用和未审核内容上线

  - 需求到可执行工作流的拆解方法可迁移到电商短视频、商品文案等AIGC生产链路，降低模糊需求的落地偏差

  - 全链路追溯机制可直接复用在合规要求高的广告/电商内容生产场景，快速定位内容不合格的环节，降低返工成本'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
当前视频生成模型单片段效果已达广告/短片可用标准，但直接生成的内容难以满足商业场景要求：一是需求到成片的落地偏差大，缺少专业制作工艺保障跨镜头一致性；二是缺乏调用追溯机制，付费生成的内容不符合要求时无法定位问题环节，也难以满足合规可审核、可编辑的要求。

### 方法关键点
- 构建99个覆盖工具调用、拍摄工艺、审核规则的Skill库，7套标准化生产Pipeline，封装33个基于MCP协议的媒体处理工具，支持渐进式上下文加载
- 提出Skill-to-Workflow Planning机制：将用户需求自动转化为可审核分镜、带冻结参数的执行合约、输出校验规则，补齐专业制作工艺缺口
- 提出Approval-Bound Execution机制：所有付费媒体调用必须与审核通过的合约哈希完全匹配才能执行，全链路留存操作记录，实现问题可追溯

### 关键实验
对比直接调用Seedance 2.5生成视频与UniVA-Skill规划后生成的效果，两组案例共16项需求匹配指标中，规划后生成的视频全部达标，直接生成仅达标11项；同时全链路记录可精准定位生成环节的偏差，比如Cyber Hunt案例中12.75s的无计划剪辑偏差可直接追溯到模型生成环节，无需修改规划方案。

最值得记住的一句话：Agent落地付费商业场景的核心不仅是效果，更是可控性、可追溯性与人工审核流程的无缝衔接。

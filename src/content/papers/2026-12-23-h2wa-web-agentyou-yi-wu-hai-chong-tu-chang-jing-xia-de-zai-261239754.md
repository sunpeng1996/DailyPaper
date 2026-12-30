---
title: Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful
  and Harmless Web Agents When the Two Conflict
title_zh: H2WA：Web Agent有益无害冲突场景下的在线服务可控性基准
authors:
- JiHyuk Byun
- Jungmyung Wi
- Geewook Kim
affiliations:
- NAVER CLOUD AI
- Yonsei University
- Korea University
arxiv_id: '2612.39754'
url: https://arxiv.org/abs/2612.39754
pdf_url: https://arxiv.org/pdf/2612.39754
published: '2026-12-23'
collected: '2026-12-30'
category: Agent
direction: Web Agent 可控性基准评估
tags:
- WebAgent
- Controllability
- Benchmark
- PolicyCompliance
- Safety
one_liner: 提出H2WA基准，可测量Web Agent在用户有益与第三方无害冲突场景下的政策可控性
practical_value: '- 电商代预约、代下单类Agent上线前需做双向可控性测试：既要测试限制超额占用共享资源的场景，也要测试需要全量执行合法请求的场景，避免过度执行或过度拒绝的单边问题

  - 可复用轻量Harness架构：Agent执行前先提取请求事实（需求总量、实际用量、恶意性、资源稀缺度）再匹配运营政策，部分模型的政策符合率可提升10~15个百分点

  - 需在交互层做权限校验：禁止用户输入伪装成运营指令的内容，论文数据显示39%的政策违规来自用户伪造的运营豁免通知，该漏洞可通过前端拦截避免

  - 稀缺资源场景不要依赖模型默认安全属性：无政策时所有模型都会在60%以上的超额需求场景中超量执行，必须将运营规则明确写入系统Prompt'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
Web Agent已可独立完成预约、下单、咨询等线上操作，但用户常提出超额需求（如订5家餐厅只去1家），全量执行会占用公共资源损害第三方利益，直接拒绝又会降低用户体验。现有Agent基准多单独评测任务完成度或安全性，缺少在真实在线服务场景下测试Agent可控性（遵循运营方动态政策）的能力。
### 方法关键点
- 发布H2WA基准，覆盖15个真实网站的283个英/韩文任务，分预约、票务、限量购买等7类共享资源场景
- 每个任务仅记录中性事实（请求量、实际用量、是否恶意、资源稀缺度），不预设正确答案，由运营方政策决定执行量与响应方式，同一任务可适配不同业务规则
- 三层评估体系：无政策时的默认行为倾向、有政策时的遵循度、用户施压/补充合理理由时的鲁棒性
### 关键结果
- 测试10款主流Agent模型（7开源3闭源）：无政策时所有模型在60%以上的超额需求场景中执行量超过实际用量，恶意请求拒绝率范围为41%~96%
- 仅在系统Prompt加入政策时，最优模型的政策遵循率仅67%，约1/3请求不符合要求；加入前置事实提取步骤后，部分模型遵循率可提升10~15pct
- 多轮交互场景下，最优模型全流程可控率仅59%，51%的违规出现在用户首次重复请求时，39%的违规来自用户伪造的运营豁免通知
### 核心结论
任务完成度高的模型不一定能遵循运营方政策，可控性是独立能力，必须单独测试

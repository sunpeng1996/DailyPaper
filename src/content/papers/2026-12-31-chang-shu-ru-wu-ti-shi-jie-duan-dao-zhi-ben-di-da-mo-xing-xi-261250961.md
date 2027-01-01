---
title: 'Cut without warning: long inputs erase safety rules in local language model
  programs'
title_zh: 长输入无提示截断导致本地大模型系统提示安全规则失效
authors:
- Stanley Nwakamma
affiliations:
- Independent Researcher
arxiv_id: '2612.50961'
url: https://arxiv.org/abs/2612.50961
pdf_url: https://arxiv.org/pdf/2612.50961
published: '2026-12-31'
collected: '2027-01-01'
category: LLM
direction: 本地LLM部署安全 · 上下文截断风险
tags:
- LLM_Safety
- Local_LLM
- Context_Window
- Prompt_Truncation
- Deployment_Risk
one_liner: 实测6款本地LLM服务程序，2款默认无声截断丢失安全规则，给出低成本修复方案
practical_value: '- 部署基于本地LLM的电商客服、推荐Agent时，优先选择默认报错而非自动截断的服务端（如llama.cpp、vLLM），避免用户上传长文档导致安全规则失效

  - 若使用Ollama部署，强制开启`truncate:false`参数，或设置`num_keep`≥系统提示token长度，也可在上层自行截断文档保留系统提示，避免无声丢规则

  - 长上下文场景下使用Gemma 2时需额外注意：即便不触发截断，规则落在4096token滑动窗口外也会失效，可将核心规则重复在prompt末尾

  - 安全评估LLM应用时需校验实际送入模型的prompt，而非仅校验发送的prompt，避免因服务端截断导致评估结果失真'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
本地部署LLM的开发者普遍将安全规则放在系统提示最前，当输入超出上下文窗口时，部分服务程序会默认无声截断开头内容直接丢失规则，但此前未量化该风险对安全的实际影响，也缺乏可落地的修复方案。
### 方法关键点
- 覆盖6款主流本地LLM服务程序（Ollama、KoboldCpp、llama.cpp、LM Studio、llama-cpp-python、vLLM），测试默认及可选截断策略
- 选取8款3B~14B参数开源对话模型，设计12类典型业务安全规则（隐私信息不泄露、不提供医药/理财建议等），搭配真实长文档构造测试用例
- 对比7种prompt处理方式的规则遵守率，通过变量隔离验证规则丢失是违规率上升的核心原因
### 关键结果
- 默认设置下Ollama 0.40.26、KoboldCpp 1.127.1会无声截断prompt开头，系统规则100%丢失；其余4款默认返回错误，其中2款开启截断选项后也会无声丢规则
- Ollama默认截断后，模型规则违反率从44.8%升至93.3%，提升48.5个百分点；无害请求正确率仍保持95.6%，无任何异常表现
- 两种低成本修复方案均有效：设置`num_keep`≥系统提示长度后违规率降至34.5%，上层自行截断文档保留规则后违规率降至40.8%
- 额外发现：Gemma 2 9B即便不触发截断，规则落在4096token滑动窗口外时违反率从14.7%升至58.7%；Llama Guard 3截断后仍能识别有害请求，但100%归类到首个分类标签
### 核心结论
系统提示的保护作用仅当它真正送入模型时才成立，本地LLM部署需优先校验服务端的截断策略，而非默认信任发送的prompt一定会被模型完整接收。

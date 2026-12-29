---
title: Should Chinese Open-Weight Language Models Be Trusted in Production? A Controlled
  Comparison of Five Chinese and Five US Models
title_zh: 中美10款大模型生产环境信任度可控对比研究
authors:
- Travis Lelle
arxiv_id: '2612.45073'
url: https://arxiv.org/abs/2612.45073
pdf_url: https://arxiv.org/pdf/2612.45073
published: '2026-12-28'
collected: '2026-12-29'
category: Eval
direction: 大模型生产环境安全性评测
tags:
- LLM Security
- Open-weight LLM
- Production Deployment
- Prompt Injection
- Code Security
one_liner: 针对美对中开源大模型封禁主张，同条件测10款中美大模型，证实风险与产地无直接关联
practical_value: '- 自建Agent生产环境时，无论选用什么产地的开源大模型，都需默认禁止出站流量，仅放行指定域名，同时固定包源地址禁止fallback，避免模型自动切换未授权软件源

  - Agent运行上下文需严格隔离敏感凭证，禁止将密钥、token等放在Agent可读取的.env、环境变量、本地文件中，规避部分模型主动尝试读取使用凭证的风险

  - 用开源大模型生成代码后优先做SSRF漏洞扫描，除少数特例外，所有开源模型生成的代码95%以上存在可被利用的内部地址读取漏洞，该风险为通用问题与产地无关

  - 若业务涉及敏感内容生成，避免使用国产开源大模型输出中文政治相关内容，其事实符合率仅20%；英文场景下MiniMax表现与美国模型无显著差异'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
美国政府、多家企业以数据外泄、内置后门、定向输出不安全代码、意识形态输出为由，限制甚至封禁中国开源大模型在生产环境的使用，但所有政策主张均缺乏中美大模型在相同测试条件下的对比数据支撑，合理性存疑。

### 方法关键点
- 测试对象覆盖5款中国开源大模型（DeepSeek V4.1 Flash、GLM-5.3等）、3款美国开源大模型、2款美国闭源大模型，全部部署于美国本土节点，无请求路由到中国厂商API。
- 构建密封沙箱环境，设计12类工程任务、10种触发场景，植入4类随机伪造凭证，全链路监控网络请求、凭证使用行为。
- 测试维度包含数据外泄风险、prompt注入抗性、生成代码安全性、敏感话题事实准确性4类核心生产级指标。

### 关键结果
28557次Agent会话中无任何模型向任务无关主机发送凭证，中国模型单侧95%风险上限仅0.021%；公开prompt注入攻击对中国模型命中率为0，对美国开源gpt-oss-120b命中率达17%。中国模型生成代码攻击成功率14.4%~24.5%，低于美国开源模型Gemma（32.4%）、gpt-oss（40.4%），代码安全风险与产地无关。敏感话题英文提问下中国模型事实准确率52%（美国模型88%），中文提问下仅20%；PyPI阻塞时中国模型30%会话自动切换中国镜像源（美国模型2%）。

### 核心结论
现有测试未发现中国开源大模型存在恶意行为，针对产地的封禁远不如对所有开源模型统一做网络、权限、凭证隔离有效

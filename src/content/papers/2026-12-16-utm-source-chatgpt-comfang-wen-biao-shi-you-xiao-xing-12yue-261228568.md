---
title: What does utm_source=chatgpt.com on a visit prove? Measurements on one site,
  December 2026
title_zh: utm_source=chatgpt.com访问标识有效性：2026年12月单站点实测结论
authors:
- Keisuke Watanabe
affiliations:
- Glasp Inc.
arxiv_id: '2612.28568'
url: https://arxiv.org/abs/2612.28568
pdf_url: https://arxiv.org/pdf/2612.28568
published: '2026-12-16'
collected: '2026-12-26'
category: Eval
direction: AI搜索流量归因 · UTM标签有效性评估
tags:
- UTM_tag
- traffic_attribution
- ChatGPT
- web_analytics
- generative_search
one_liner: 实测ChatGPT输出的所有链接均加对应utm标签，仅凭标签无法判定页面被引用或抓取
practical_value: '- 做站外流量归因时，不能仅凭`utm_source=chatgpt.com`判定流量来自ChatGPT，也不能判定页面被ChatGPT抓取/引用，需结合自身CDN的OpenAI爬虫（ChatGPT-User/OAI-SearchBot/GPTBot）请求日志交叉验证，避免流量来源误判

  - 监测ChatGPT真实引流效果时，除了看utm标签，可补充检测无referrer且携带该utm参数的访问，同时注意排除用户手动拼接标签、复制链接传播等场景的干扰

  - 开展Generative Engine Optimization（GEO）业务时，不要把携带chatgpt utm标签的访问量等同于内容被ChatGPT引用的效果，需额外验证内容是否确实出现在ChatGPT的回答引用源中

  - 可复用本文的受控测试方法，针对自身业务场景实测其他AI助手（Claude/Perplexity/Gemini）的流量标识规则，定制更准确的AI搜索流量归因方案'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
行业普遍将访问请求携带的`utm_source=chatgpt.com`作为链接来自ChatGPT回答、甚至页面被ChatGPT作为引用源的核心判定依据，但该规则的有效性从未经过受控实验验证，会导致流量归因、生成式搜索引擎优化（GEO）效果评估等环节出现系统性偏差。
### 方法关键点
- 自建全新小站`aiseolabnotes.com`，生成120个含唯一随机词的测试页，其中80个无外部链接、未被搜索引擎收录，全程记录CDN请求日志、页面自定义beacon日志，排除第三方统计工具误差
- 预设多组对照实验：点击4款主流AI助手回答链接检测标识携带情况，测试复制/粘贴/共享聊天场景下的标签留存情况，测试未被抓取页面、404无效地址的返回链接标签情况
- 所有实验计划提前写入带时间戳的私有仓库，操作全由自动化脚本执行，每个实验组样本量3~20个，计算精确95%二项置信区间
### 关键结果
- 登录状态下的免费版ChatGPT输出的所有链接100%携带`utm_source=chatgpt.com`，且点击无referrer（20/20，95%CI 83%~100%）；Claude输出链接无标签无referrer（0/35），Perplexity、Gemini输出链接有referrer无标签
- 即使用户粘贴未被ChatGPT抓取的页面、甚至不存在的404地址要求返回，ChatGPT返回的链接仍100%携带该标签（15/15，95%CI 69%~100%），对应CDN日志无任何OpenAI爬虫的访问记录
- 复制粘贴、共享聊天中的ChatGPT链接标签会完整留存，且任何人都可手动为任意链接拼接该标签
> 最值得记住的结论：仅靠`utm_source=chatgpt.com`标签既不能证明页面被ChatGPT引用或抓取，甚至不能证明链接确实是ChatGPT输出的

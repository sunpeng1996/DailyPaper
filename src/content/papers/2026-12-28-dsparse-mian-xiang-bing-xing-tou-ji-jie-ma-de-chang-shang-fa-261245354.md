---
title: 'DSparse: Long-Context KV Retrieval for Parallel Speculative Decoding'
title_zh: DSparse：面向并行投机解码的长上下文KV检索优化方法
authors:
- Jiakun Fan
- Min Xiao
- Jiahao Liu
- Zhichao Liu
- Neiwen Ling
- Zhihao Jia
- Dimitrios S. Nikolopoulos
- Zijun Wei
affiliations:
- ByteDance
- Virginia Tech
- Carnegie Mellon University
arxiv_id: '2612.45354'
url: https://arxiv.org/abs/2612.45354
pdf_url: https://arxiv.org/pdf/2612.45354
published: '2026-12-28'
collected: '2026-12-29'
category: LLM
direction: LLM推理优化 · 投机解码KV复用
tags:
- KV cache
- Speculative Decoding
- Long Context
- LLM Inference
- Attention Head
one_liner: 利用目标模型少量注意力头检索KV缓存，大幅提升长上下文LLM投机解码效率
practical_value: '- 做LLM驱动的电商Agent、智能客服、长文案生成场景时，可直接复用离线筛选4个高命中attention head的思路，无需全量扫描KV缓存即可定位长上下文重复片段，降低推理延迟

  - 检索KV的slot-aligned RoPE修正技巧可直接落地，解决远上下文KV的位置编码偏移问题，无需修改模型结构即可适配长上下文推理

  - 电商/推荐场景用LLM做长用户行为序列理解、query改写时，可借鉴稀疏KV检索思路，仅保留少量高贡献attention头的结果，大幅降低KV缓存开销同时不损失效果'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
并行投机解码是当前LLM推理加速的核心方案，但长上下文下，drafter仅依赖本地滑动窗口的隐状态会遗漏早期出现、后续重复的关键片段（比如Agent调用的函数签名、长文档中的重复参数），而全量缓存历史KV开销随序列长度线性增长，性价比极低。统计显示AgentLongBench中28.3%的生成token所属的8-token片段仅出现在2048 token的本地窗口外，必须通过高效检索获取远上下文信息。

### 方法关键点
- 离线为每个目标模型选择4个注意力头：这些头的注意力峰值位置后接的token与后续待生成内容匹配率最高，检索效率远高于全头pooling
- 每轮解码前用选中的4个头定位连续KV span起始位置，每个头最多取8个连续KV，单轮最多检索32条KV条目，开销可忽略
- 对检索到的KV做slot-aligned RoPE位置编码修正：将远端KV的位置与待生成的draft slot对齐，消除原始位置编码的长距离偏移问题
- 联合检索KV、本地上下文、draft block做注意力计算，保留原有并行投机解码的训练和推理逻辑不变

### 关键结果
在3个不同规模的目标模型（Qwen3.5-9B、Kimi-Linear-48B、DeepSeek-V4.1-Flash）、6个长上下文/Agent基准上测试，对比DFlash 2 baseline：贪心解码下平均接受长度提升14.9%~21.2%，单请求解码速度提升11.5%~19.2%，32并发下AgentLongBench场景吞吐量最高提升62.6%。

**最值得记住的一句话**：仅需利用LLM自身已有的少量高匹配率注意力头做稀疏KV检索，无需额外索引、几乎无额外开销就能大幅提升长上下文投机解码的效率，是工业界可快速落地的推理优化方案。

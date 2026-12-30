---
title: 'Bifocal: Decoupled Near-Private and Far-Shared KV Drafting for Long-Context
  Speculative Decoding'
title_zh: Bifocal：长上下文投机解码的近私有/远共享KV解耦方案
authors:
- Jikai Wang
- Mingliang Zhang
- Haolin Chu
- Zixv Jiang
- Tianyu Liu
- Jiacheng Li
- Jianchao Tan
- Fengcun Li
- Jiaqi Zhang
- Kefeng Zhang
affiliations:
- Meituan LongCat Team
arxiv_id: '2612.47059'
url: https://arxiv.org/abs/2612.47059
pdf_url: https://arxiv.org/pdf/2612.47059
published: '2026-12-29'
collected: '2026-12-30'
category: LLM
direction: LLM推理 · 长上下文投机解码KV优化
tags:
- Speculative Decoding
- KV Cache
- Long Context
- GQA
- MLA
- Triton
one_liner: 提出近远域KV解耦的投机解码方案，在O(1)私有KV开销下保持长上下文高接受率
practical_value: '- 业务部署长上下文LLM Agent（客服、商品导购、多轮推荐推理）时，可复用KV解耦设计：近512轮交互+16个attention
  sink存私有环，远上下文直接读目标模型KV，128K请求私有KV从2.5GiB压缩到10MiB级，大幅提升并发容量

  - 针对GQA架构开源大模型（如Qwen3系列）做投机解码优化时，可复用BIFOCAL-ANCHOR的残差对齐方案，解决私有/目标KV空间不匹配导致的远注意力坍缩问题，无需牺牲接受率

  - 长上下文推理工程实现可复用其Fused Triton Kernel设计：寄存器内做RoPE逆变换、晚做value投影、在线LSE合并，远分支处理速度比主机KV拉取快7.6倍，KV初始化耗时从75ms压到2ms级，降低多轮交互首包延迟'
score: 9
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
长上下文场景下投机解码面临尖锐的内存-接受率 trade-off：滑动窗口类drafter丢弃远上下文导致接受率低，全历史drafter的O(L)私有KV占用大量GPU显存，挤兑并发请求容量，主机侧offload又引入额外传输延迟，严重制约长上下文LLM Agent、长文档理解等场景的部署效率。

### 方法关键点
- 上下文三分设计：O(1)私有近域环（存16个attention sink+最近512个token，显存固定）、远域KV（零拷贝读目标模型GPU显存中指定层注意力权重筛选的最多496个远slot，无私有存储）、当前draft block，统一做Re-RoPE后输入softmax
- 架构兼容方案：MLA架构下近远域直接共享压缩潜空间缓存；GQA架构下用BIFOCAL-ANCHOR做近域KV与目标KV的残差对齐，解决远注意力坍缩问题
- 工程优化：融合Triton kernel实现寄存器级key变换、晚value投影、在线LSE合并；设计增量检索信号环和s步刷新机制，摊销远slot筛选开销

### 关键结果
覆盖8个长上下文基准（最长128K），对比DFlash、DFly2、HiDraft等主流方案：128K场景私有KV减少99.6%~99.9%，无需主机offload；LongCat-Flash-Lite上接受率最高，96并发64K~128K请求吞吐量比HiDraft高10.7%；Qwen3-4B/8B上接受率超过全历史KV方案，128K场景KV初始化速度快30倍以上，并发吞吐量提升1.87~1.94倍。

最值得记住的一句话：长上下文投机解码的内存瓶颈远大于计算瓶颈，通过解耦近远域KV、复用目标模型已有KV存储，可在几乎不损失接受率的前提下，大幅提升长上下文LLM的部署并发能力

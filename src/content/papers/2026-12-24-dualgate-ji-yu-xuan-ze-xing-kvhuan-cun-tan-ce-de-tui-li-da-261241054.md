---
title: 'DualGate: Early Stopping for Reasoning Language Models via Selective KV Cache
  Probing'
title_zh: DualGate：基于选择性KV缓存探测的推理大模型早停框架
authors:
- Deyu Kong
- Ping Yu
affiliations:
- Nanjing University
arxiv_id: '2612.41054'
url: https://arxiv.org/abs/2612.41054
pdf_url: https://arxiv.org/pdf/2612.41054
published: '2026-12-24'
collected: '2026-12-27'
category: Reasoning
direction: 推理大模型优化 · KV cache 早停
tags:
- KV Cache
- Early Stopping
- Reasoning LLM
- Inference Acceleration
- LoRA
one_liner: 双门控KV探测早停框架，无需试解码即可减少推理冗余，准确率损失低于1pp
practical_value: '- 电商智能客服、推荐文案生成、Query理解等带CoT推理的Agent场景可直接复用双门控逻辑：先用轻量统计特征过滤80%+的冗余校验请求，仅在推理疑似收敛时触发KV探针，在几乎不损失效果的前提下降低推理延迟、节省算力成本

  - KV探针的无侵入改造方案可直接复用：仅给全注意力层挂载轻量LoRA，探针只读KV缓存不修改主模型状态，完全不影响原模型输出，适合已上线的LLM服务做性能优化，改造风险极低

  - 与Speculative Decoding结合的工程经验可复用：给松弛Speculative解码增加累计散度预算和关闭守卫，可避免常见的长度膨胀问题，与早停方案叠加可拿到2~3倍的端到端推理加速，适配大流量的LLM调用场景'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
推理大模型普遍存在过思考问题：Qwen3.5-9B在GSM8K上79.4%、MATH-500上83%的思考token生成于答案稳定之后，AIME数据集上94.6%的推理轨迹会触达8192token上限却无法自然结束。现有自适应早停方案需要生成试答案判断停止时机，带来额外解码开销，还要处理状态回滚，在混合循环架构（如Qwen3.5的GDN层）上落地难度极高；而直接高频调用KV探针做正确性校验也会累积大量额外成本。

### 方法关键点
- 双门控调度逻辑：Gate1仅用轻量统计特征（表征漂移、相对KV范数、页级缓存相似度）判断推理是否出现持续冗余，连续w次命中阈值才触发Gate2，大幅减少探针调用次数
- 只读KV探针设计：仅在全注意力层挂载轻量LoRA（r=8，总参数量1.99M），探针访问KV缓存时严格只读，不修改主模型状态、不干扰原解码逻辑，输出校准后的当前推理正确性概率
- 双门同时命中才注入停止符结束推理，无需状态回滚；可原生对接Speculative Decoding，通过新增累计散度预算和关闭守卫避免松弛解码的长度膨胀问题

### 关键实验
基于Qwen3.5-9B在GSM8K、MATH-500、AIME三个推理基准上测试，对比全预算推理、固定token上限、DEER等基线：
- 离线回放场景：保守配置下分别节省72.1%、43.1%、13.8%的总token，三个数据集准确率下降的95%置信下界均高于-1pp
- 在线实测场景：2K token上限下推理速度提升1.59倍，与原生MTP Speculative Decoding结合后最高可拿到3.57倍端到端加速，准确率无损失

> 最值得记住的一句话：推理收敛不等于答案正确，先过滤冗余再校验正确性的两阶段设计，是兼顾推理效率与准确率的最优工程路径。

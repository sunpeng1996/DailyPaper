---
title: 'ReCast: Compressing Recurrent Checkpoints with Three Inputs'
title_zh: ReCast：利用三路输入压缩循环状态检查点
authors:
- Kezhuo Yang
- Xiaobing Ma
- Guangyou Wang
- Junqi Yang
affiliations:
- Shanghai Jiao Tong University
- South China University of Technology
arxiv_id: '2612.49620'
url: https://arxiv.org/abs/2612.49620
pdf_url: https://arxiv.org/pdf/2612.49620
published: '2026-12-31'
collected: '2027-01-01'
category: LLM
direction: LLM推理 · 循环状态缓存压缩
tags:
- Checkpoint Compression
- Recurrent LLM
- Inference Optimization
- Quantization
- KV Cache
one_liner: 复用层短卷积已存三路输入预测循环矩阵，实现存储效率提升40%的循环检查点压缩
practical_value: '- 搭建LLM驱动的Agent/生成式推荐服务时，可复用「三路输入重放+预测校正」的压缩思路，降低循环状态缓存的存储开销，提升同显存下的并发服务能力

  - 自适应per-head缩放+稀疏离群点保护的量化trick可直接迁移到KV cache、用户兴趣向量的压缩场景，在降存储的同时将精度损失控制在可接受范围

  - 多分支共享前缀场景（如Agent多路径推理、推荐多候选生成）下，当检查点池规模超过512时可选用ReCast-KV，进一步降低输出分布的总变异'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
混合架构LLM（如Qwen3.5、Mamba2）的循环层状态在多分支请求共享前缀时需要存储检查点，传统量化方案存储开销极高，1000个分支的FP32循环矩阵占用可达18GiB，严重限制推理服务的并发能力与吞吐量。

### 方法关键点
- 复用层短卷积已存储的三路最近输入，通过模型原生更新规则重放预测循环矩阵，仅需存储少量校正测量值即可恢复完整状态，无需额外存储全量状态
- 量化阶段采用自适应per-head缩放+稀疏离群点保护机制，对异常值单独存储，大幅降低量化误差对模型输出分布的影响
- 可选ReCast-KV扩展：从注意力KV缓存推断更早的输入，延长重放窗口，适合大规模检查点池的成本分摊

### 关键实验结果
在Qwen3.5-2B上测试320个留存请求，对比两轴4bit量化baseline（Dual 4）：
- ReCast-3存储占用降低40%（1.50 vs 2.50MiB），平均总变异（TV）下降29.6%，下一词准确率仅损失0.12个百分点，Top token匹配率提升1.02个百分点
- 2.5GiB容量受限的打分队列中，ReCast-3将吞吐量提升5.4%，p95 latency从388ms降至362ms
- PRM800K推理树全步骤保留场景下，ReCast-3相比Dual 4降低40.5%的总持久缓存存储

### 核心结论
复用已存储的输入信息做预测校正，是比直接量化原始状态更高效的压缩思路，在多分支共享前缀的服务场景下收益尤其明显

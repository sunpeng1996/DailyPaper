---
title: 'AGE: Aggregating Generations as Evidence for Composed Image Retrieval'
title_zh: AGE：聚合生成结果作为证据的零样本组合图像检索框架
authors:
- Yizheng Huang
- Yueting Chen
- Jimmy X. Huang
affiliations:
- York University
- Seattle University
arxiv_id: '2612.41543'
url: https://arxiv.org/abs/2612.41543
pdf_url: https://arxiv.org/pdf/2612.41543
published: '2026-12-24'
collected: '2026-12-29'
category: Multimodal
direction: 多模态检索 · 零样本免训练Pipeline优化
tags:
- Composed Image Retrieval
- Zero-Shot
- MLLM
- Training-free
- Multi-modal Retrieval
one_liner: 无需任务训练，通过两阶段MLLM生成结果聚合实现零样本组合图像检索SOTA性能
practical_value: '- 电商「以图搜+文本改属性」场景（如找同款不同色服装）可直接复用两阶段框架：召回阶段采样5条目标描述平均embedding提升召回率，精排阶段用MLLM小批量打分聚合替代单轮判断，无需任务训练即可快速上线

  - 精排阶段的GEA Beta伪计数聚合方法可直接迁移到LLM打分场景：解决LLM单轮打分不稳定、排序受选项顺序干扰的问题，比直接取平均分效果高2-3个百分点

  - ACS自适应采样策略可降低MLLM推理成本：优先给可能进入Top的候选分配打分资源，相同准确率下可减少40%左右的MLLM调用次数，平衡效果和成本

  - 多模态检索场景可复用信号融合trick：CLIP相似度与MLLM打分分别标准化后取λ=0.4加权，无需逐场景调参即可取得稳定收益'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
零样本组合图像检索（ZS-CIR）是电商商品图搜、内容平台多模态搜索的核心场景，现有免训练Pipeline依赖MLLM单轮生成目标描述+CLIP相似度排序，存在两类核心误差：一是MLLM单轮生成的描述易遗漏修改细节，二是CLIP全局相似度无法直接验证修改要求是否满足，容易出现「找放在床前的沙发却返回沙发床」这类组合条件匹配错误。

### 方法关键点
- 召回阶段采样K=5条目标描述，平均其CLIP文本embedding作为检索query，降低单轮生成的随机误差
- 候选排序阶段提出GEA分级证据聚合：将MLLM对小批量（batch=4）候选的0-10分打分转换为Beta分布伪计数，多次打分后取分布均值作为候选相关性，解决单轮打分不稳定问题
- 提出ACS自适应挑战者采样：每次优先从候选的Beta分布中抽样选当前Leader和潜在Challenger组成打分批次，把打分资源集中在可能进入Top的候选上
- 最终排序融合召回阶段CLIP相似度和精排阶段MLLM打分，两个信号标准化后取λ=0.4加权求和

### 关键实验
在CIRCO、CIRR、FashionIQ、GeneCIS四个标准ZS-CIR基准上测试，仅用开源Qwen3-VL-4B模型无需任务训练：CIRCO mAP@5达40.31，比之前SOTA WISER高3.78个点；CIRR Recall@1达48.55，超过所有训练方法和开源MLLM方法，仅比用了GPT-4o+扩散模型的WISER低0.99个点；FashionIQ平均Recall@10达41.51，比开源SOTA高2.39个点。

最值得记住的一句话：将MLLM的每一次生成都当作局部证据而非最终结论，通过多轮采样聚合可以用小参数开源模型超过依赖闭源大模型的方案。

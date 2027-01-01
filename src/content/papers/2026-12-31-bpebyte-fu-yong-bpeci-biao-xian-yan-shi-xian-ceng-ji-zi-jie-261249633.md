---
title: 'BPEByte: Reusing BPE Vocabulary Priors for Robust Patching in Hierarchical
  Byte-Level Language Models'
title_zh: BPEByte：复用BPE词表先验实现层级字节级语言模型的鲁棒分块
authors:
- Hyunwoong Bae
- Jihwan Kwak
- Taesup Moon
affiliations:
- Seoul National University
arxiv_id: '2612.49633'
url: https://arxiv.org/abs/2612.49633
pdf_url: https://arxiv.org/pdf/2612.49633
published: '2026-12-31'
collected: '2027-01-01'
category: LLM
direction: 字节级LLM · 鲁棒分块策略优化
tags:
- Byte-Level LLM
- BPE
- Trie Matching
- Robustness
- Hierarchical Transformer
one_liner: 复用预训练BPE词表为分块先验，通过O(1) trie匹配实现字节级LLM鲁棒因果分块
practical_value: '- 电商搜索/Agent的用户输入处理场景：可复用现有BPE词表接入OnlineBPE分块，无需额外训练即可提升拼写错误、空格丢失、特殊字符等扰动下的输入处理鲁棒性，推理延迟远低于神经网络分块方案

  - 多语言/非标序列处理场景：针对中文、小语种等无空格文本，以及商品ID、订单号、用户行为序列等非标序列，无需定制分块规则，直接复用通用BPE词表即可实现适配性分块，降低跨场景适配成本

  - RAG长文本分块场景：可借鉴OnlineBPE的内容感知分块思路，替代固定步长分块，实验显示其单针检索准确率比启发式规则分块高13个百分点以上，显著提升长上下文检索效果'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有subword LLM依赖BPE分词，对输入扰动（拼写错误、空格移位、特殊字符）敏感，容易出现边界偏移错误；现有层级字节级LLM要么用启发式规则分块（如按空格）适配性差，要么用神经网络分块额外增加推理延迟，亟需兼顾性能、鲁棒性和效率的分块方案。

### 方法关键点
1. 提出OnlineBPE因果分块器，仅复用预训练BPE词表的词条（不使用合并规则）构建字节trie，无需额外训练
2. 逐字节遍历trie，无法匹配时设置分块边界，每字节仅需O(1) CPU运算，完全因果，不需要依赖后续字节调整边界
3. 继承AUNet的层级架构，用局部滑动窗口注意力处理字节，全局Transformer处理分块序列，输入输出均为字节

### 关键结果
在283B字节语料上训练1B参数模型，对比同规模subword Transformer、AUNet：
1. 下游任务平均准确率62.7%，与baseline无统计学差异
2. 输入扰动下平均准确率下降12.4%，比Transformer低3.5个点，比AUNet低1.7个点，空格丢失场景下准确率下降比AUNet低6.6个点
3. S-NIAH检索准确率98.5%，比AUNet高13.7个点，推理延迟与同规模模型差距小于16%
4. 无需额外规则即可适配中文、DNA序列等无空格分隔的场景

**最值得记住的一句话**：预训练BPE词表的统计先验不仅可用于分词，还可作为无监督分块的依据，在几乎不损失性能的前提下大幅提升字节级模型的鲁棒性和适配性

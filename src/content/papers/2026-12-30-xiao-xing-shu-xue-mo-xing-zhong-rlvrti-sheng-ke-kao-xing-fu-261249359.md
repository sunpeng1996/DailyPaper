---
title: 'When RLVR Sharpens and SFT Expands: Reliability, Coverage, and Boundaries
  in Small Math Models'
title_zh: 小型数学模型中RLVR提升可靠性、SFT扩展覆盖度的边界与评估研究
authors:
- Tusher Bhomik
- Soumik Bhattacharjee
affiliations:
- Bangladesh University of Engineering and Technology (BUET)
arxiv_id: '2612.49359'
url: https://arxiv.org/abs/2612.49359
pdf_url: https://arxiv.org/pdf/2612.49359
published: '2026-12-30'
collected: '2027-01-01'
category: Training
direction: 小模型训练 · 推理能力评估
tags:
- SFT
- RLVR
- LLM Reasoning
- LoRA
- Model Evaluation
- GRPO
one_liner: 量化区分RL与SFT对LLM推理可靠性、覆盖度的不同作用，明确LLM推理评估的常见偏差来源
practical_value: '- 模型微调评估必须统一训练/测试prompt：本研究显示chat模板会让base模型数学准确率下降26.75个点，大部分RL增益实际是prompt修复，业务中微调LLM做推荐文案生成、query改写时必须统一prompt才能准确衡量真实收益

  - 按业务场景选择训练目标：如果是单次实时调用场景（如用户侧推荐理由生成），优先优化pass@1（可靠性）选RL；如果是离线批量生成候选场景（如搜索query召回池扩量），优先优化大k的pass@k（覆盖度）选优质长样本SFT

  - 小增益对比要控制无关变量：1-2个点的准确率差异可能来自随机种子/GPU型号差异而非算法优势，业务中对比SFT/RL不同方案时至少做2次重复训练，避免无效选型'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有LLM推理训练（尤其是RLVR）的效果通常只用单样本准确率衡量，无法区分增益是来自模型提升了已会题目的正确率（可靠性），还是真的掌握了之前不会的新题型（覆盖度）；同时训练用chat模板与测试prompt不统一会导致评估结果严重失真，误导对算法价值的判断。

### 方法关键点
- 选取两款小尺寸Qwen base模型（Qwen2.5-Math-1.5B、Qwen3-1.7B-Base），用rank=32的LoRA做微调，控制所有训练的算力预算一致
- 对比三类训练范式：SFT（分别用短答案MATH数据集、长CoT NuminaMath数据集）、3种RL算法（GRPO、Dr.GRPO、RLOO）、SFT后接RL
- 统一用无chat标记的Plain prompt做测试，用pass@1衡量可靠性，用pass@64（MATH-500）/pass@32（OlympiadBench）衡量覆盖度，严格控制种子、GPU硬件等无关变量

### 关键结果
- 统一Prompt下，针对Qwen2.5-Math-1.5B，RL仅能提升pass@1 0.7-3.1个点，pass@64与base模型的93.2%差异不超过0.6个点，增益全部来自base模型已经能偶尔做对的题目
- 用长CoT的NuminaMath做SFT，可提升MATH-500 pass@64 2.4个点、OlympiadBench pass@32 4.8个点；用短答案MATH数据集做SFT会降低pass@1 14.9个点，无覆盖度增益
- 随机种子、GPU型号变化会导致准确率波动1-2个点，和不同RL算法的效果差异相当

单样本准确率的提升不代表模型学会了新能力，评估训练效果必须同时上报可靠性、覆盖度，统一测试prompt，做重复训练验证。

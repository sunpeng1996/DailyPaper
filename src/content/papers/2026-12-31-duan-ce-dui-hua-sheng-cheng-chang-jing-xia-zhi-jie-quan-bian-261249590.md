---
title: Evaluating Direct Weight Editing for On-Device Dialogue Generation
title_zh: 端侧对话生成场景下直接权重编辑技术的效果评估
authors:
- Yehudhah Kennedy Rodríguez Morán
- Simon Heilles
- Isaac Mateo Gavilanes Chávez
- Patrick Thill
- Jean-Bernard Guerrée
- Maria Parraga
affiliations:
- Yachay Tech University
- Generous Co
- Universidad Espíritu Santo
arxiv_id: '2612.49590'
url: https://arxiv.org/abs/2612.49590
pdf_url: https://arxiv.org/pdf/2612.49590
published: '2026-12-31'
collected: '2027-01-01'
category: LLM
direction: 端侧LLM · 权重编辑效果评估
tags:
- On-device-LLM
- Weight-Editing
- Quantization
- Dialogue-Generation
- Instruction-Following
one_liner: 在荣耀X9c上评估4-bit量化Gemma的权重编辑效果，证实全prompt下指令遵循率提升，暂不支持替代prompt指令
practical_value: '- 端侧Agent部署可参考：对小量化LLM做无梯度轻量化权重编辑，可快速提升特定场景指令遵循率，相比LoRA/全量微调成本更低，适合端侧快速迭代

  - 端侧性能评估模板可复用：明确区分「指令执行正确性」「回复质量达标率」「端侧资源开销（RAM/TTFT/解码速度）」三类指标，对齐云端SLA的评审流程可直接照搬

  - 踩坑参考：权重编辑效果高度依赖prompt完整性，移除部分prompt规则后编辑后的模型表现反而劣于基线，业务上不要试图用权重编辑完全替代prompt约束

  - 量化迁移注意：同一份模型权重在不同runtime（GPU vs 端侧llama.cpp）的生成结果可能存在差异，端侧上线前必须做真实设备的一致性校验'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
端侧LLM部署可避免用户敏感数据上传、降低云端推理成本，但端侧小模型的指令遵循能力通常弱于云端大模型；传统LoRA等参数高效微调需完整训练流程，而直接权重编辑可快速对齐云端系统行为，但其在端侧量化模型上的实际效果、资源开销、与prompt的替代关系尚未经过实机验证。

### 方法关键点
- 基线采用4-bit量化的Gemma 4 E4B-IT，权重编辑采用无梯度、无优化器的稀疏秩一更新方案，仅修改6个张量共约70万BF16参数，无需额外存储适配器
- 评估分两组对照：①荣耀X9c端侧全prompt场景，②GPU端prompt消减场景（移除语气、 brevity、轮次专属指令等规则，仅保留核心角色、安全要求、对话上下文）
- 评估采用masked AI评审，区分「指令执行准确率」「回复质量达标率」「端侧资源开销」三类核心指标，对齐云端SLA要求

### 关键结果
- 端侧全prompt场景：20个测试对话中，编辑后模型的指令执行准确率从60%（12/20）提升至80%（16/20）；65%（13/20）的回复可用性不低于云端参考模型，较基线提升25个百分点；端侧运行内存约3.2GB，解码速度约4.75token/s，与基线无显著差异
- GPU prompt消减场景：移除部分prompt规则后，编辑后模型的可用回复率从80%（16/20）降至65%（13/20），劣于基线的85%（17/20），无证据支持权重编辑可替代prompt中的规则约束

### 最值得记住的一句话
直接权重编辑可低成本快速提升端侧量化LLM在全prompt下的任务表现，但无法替代prompt中的规则约束，端侧部署必须在真实设备上同时验证功能正确性和资源开销

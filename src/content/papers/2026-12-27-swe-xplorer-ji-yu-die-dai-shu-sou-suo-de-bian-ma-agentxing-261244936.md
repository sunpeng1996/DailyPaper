---
title: 'SWE-Xplorer: Scaling Coding Agents through Iterative Tree Search'
title_zh: SWE-Xplorer：基于迭代树搜索的编码Agent性能扩展框架
authors:
- Mahir Labib Dihan
- Mohammed Eunus Ali
- Md Rizwan Parvez
affiliations:
- Bangladesh University of Engineering and Technology
- Monash University
- Qatar Computing Research Institute
arxiv_id: '2612.44936'
url: https://arxiv.org/abs/2612.44936
pdf_url: https://arxiv.org/pdf/2612.44936
published: '2026-12-27'
collected: '2026-12-30'
category: Agent
direction: Agent 编码任务树搜索优化
tags:
- Coding Agent
- Tree Search
- Test-Time Scaling
- SWE-Bench
- Agent Optimization
one_liner: 提出迭代树搜索框架SWE-Xplorer，以更低成本更高效率提升编码Agent的问题解决能力
practical_value: '- 可复用路径打分逻辑：用滑动窗口+折扣加权的近期动作平均分替代单步打分，避免单步低分误杀高潜力路径，适配搜索推荐/Agent的多步决策场景。

  - 跨路径信息融合思路：对相同状态的多路径做信息合并，在召回粗排多候选分支、Agent多轮探索场景中可减少重复计算，提升信息利用率。

  - 多候选选择方案：用递归锦标赛投票替代单模型打分选最优，在生成式推荐多候选排序、Agent多轮结果筛选场景中可降低单打分模型的噪声影响。

  - 预算收敛策略可直接复用：在接近决策预算上限时强制收敛到有实质输出的路径，避免无意义探索，适合广告/推荐的低延迟推理场景。'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有编码Agent多采用单轨迹决策模式，难以并行对比多路径探索方案；传统树搜索在增加测试时间预算时，易陷入无意义分支扩展，被剪枝路径的有效观测信息无法复用，算力投入的边际收益快速下降，亟需更高效的测试时间扩展框架充分释放算力价值。
### 方法关键点
- 分迭代树搜索架构：将总扩展预算拆分为多轮迭代，每轮扩展后先对相同代码状态的路径做跨路径信息融合，合并多路径观测生成统一后续动作，再剪枝保留Top-k高潜力路径进入下一轮。
- 路径级优先搜索：采用滑动窗口内近期动作的折扣加权平均分作为路径打分，避免单步低分误杀整体高价值路径，执行动作时缓存同状态同动作的观测结果降低重复开销。
- 延迟终止+结果增强：Agent提交候选补丁时不终止搜索，遍历所有编辑生成的代码状态自动补全候选集，最终用递归锦标赛投票两两对比选出最优补丁，降低单打分模型的噪声影响。
- 预算收敛策略：最后两轮迭代优先保留含代码编辑的路径，最终迭代仅保留最优编辑路径做局部探索，剩余预算不足时提示Agent优先完成已有输出。
### 关键实验
在SWE-bench Verified、SWE-bench Multilingual数据集上测试，对比单轨迹mini-SWE-agent、SWE-Search、OpenHands等基线：
- gpt-5-mini 5迭代配置在SWE-bench Verified上达到61.4%解决率，比SWE-Search高6.6pp，API成本低64.9%，运行时间低32.2%；比单轨迹基线高8.2pp，比best-of-5独立采样高4.2pp且成本低13.3%。
- 搭配DeepSeek-V4-Flash时，在多语言数据集上解决率达49.33%，较单轨迹基线最高提升22.3pp。
### 核心结论
测试时间算力扩展的核心不是盲目增加探索路径，而是通过高效的路径筛选、信息复用和结果选择，让每一份额外算力都能转化为实际性能收益。

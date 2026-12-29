---
title: 'Blocking Is Not Enough: Real-Time Item Filtering for Generative Recommendation'
title_zh: 仅阻断机制不足：面向生成式推荐的实时物品过滤方法
authors:
- Jie Li
- Dudu Luo
- Jiayang Niu
- Ke Deng
- Yongli Ren
affiliations:
- Independent Researcher (Australia)
- University of Southern Queensland
- RMIT University
arxiv_id: '2612.44000'
url: https://arxiv.org/abs/2612.44000
pdf_url: https://arxiv.org/pdf/2612.44000
published: '2026-12-27'
collected: '2026-12-29'
category: GenRec
direction: 生成式推荐 · 实时过滤优化
tags:
- Generative Recommendation
- Semantic ID
- Beam Search
- Real-time Filter
- Codebook
one_liner: 提出无需重训的购买表修正+用户偏好一致分组的BADGER框架，解决生成式推荐实时过滤的beam浪费问题
practical_value: '- 零成本快速增益：已上线的生成式推荐系统可直接新增全局购买表，beam搜索时分支得分乘以分支内可用top物品的购买占比，无需重训，90%物品不可用时可提升Recall@10
  10-23%

  - 架构平滑升级方案：给已部署模型的冻结编码器加小参数量第二头，仅解码前两位ID，最后一位查表，无过滤流量仍用原头，可减少2/3 decoder计算量，推理速度提升1.4-1.9倍

  - 冷启动过滤适配：新物品无需重训即可加入分组，积累购买数据后可快速被召回，适合电商大促/新货上架等库存频繁更新场景

  - 避坑提示：若业务是连载内容（漫画、小说）或强个性化物品，组内用户偏好差异大时该方法效果下降，需先计算组内用户信息熵判断适配性'
score: 10
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
生成式推荐基于Semantic ID+beam搜索生成结果，生产环境中物品随时可能售罄、下架、不符合实时过滤规则，现有阻断法仅删除无可用物品的分支，但保留分支的得分仍包含不可用物品的概率，导致beam被无效分支占用，优质物品漏召，90%物品不可用时Recall@10仅能达到近穷举搜索的71-76%。

### 方法关键点
1. 无重训基础方案：全局存储每个物品的历史购买量，beam搜索时分支得分修正为原得分乘以分支内可用top物品的占比，实时过滤仅影响查询逻辑，无需重训模型
2. BADGER进阶方案：构建适配查表的码本，仅将被相同用户偏好的物品归为一组，最小化组内用户信息差；冻结已部署模型的编码器，新增轻量第二头仅解码ID的前两位（类、组），最后一位直接查表获取，无需解码；无过滤流量仍走原头，完全不影响现有业务，可灰度上线
3. 理论证明：当组内物品的用户偏好无差异时，查表法可得到和穷举搜索一致的结果，误差仅由组内用户信息差决定

### 关键实验
在Amazon Sports、Yelp、Amazon Toys三个10w+物品的数据集，7个主流生成式推荐backbone上测试：
- 基础版购买表无需重训，90%物品不可用时平均提升6个backbone Recall@10 10-23%，达到近穷举搜索的98%
- BADGER在所有90组有过滤的设置中Recall@10均高于阻断法，无过滤时高8-21%，90%物品不可用时高17-33%，decoder步数从41-101降至21，推理速度提升1.4-1.9倍
- 仅在双解码器EAGER backbone和连载漫画数据集上效果无增益甚至下降

> 最值得记住的一句话：生成式推荐的实时过滤优化不需要重训整个模型，用全局统计表修正beam得分+适配查表的码本设计，就能以极低的成本获得大幅的召回和效率提升

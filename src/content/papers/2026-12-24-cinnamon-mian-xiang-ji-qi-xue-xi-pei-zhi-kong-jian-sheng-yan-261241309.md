---
title: 'cinnamon: A Python Library for Declaring, Checking, and Reusing Configuration
  Spaces in Machine Learning'
title_zh: cinnamon：面向机器学习配置空间声明、校验与复用的Python库
authors:
- Federico Ruggeri
affiliations:
- DISI, University of Bologna, Italy
arxiv_id: '2612.41309'
url: https://arxiv.org/abs/2612.41309
pdf_url: https://arxiv.org/pdf/2612.41309
published: '2026-12-24'
collected: '2026-12-28'
category: Other
direction: 机器学习工程 · 配置管理工具
tags:
- Configuration Management
- Code Reuse
- Reproducibility
- ML Engineering
- Python
one_liner: 开源Python库支持配置空间声明、自动参数校验、跨项目配置复用，降低ML实验配置债务
practical_value: '- 做推荐/LLM/Agent多组超参对比实验时，可引入该库提前校验参数组合合法性，避免运行中途出错浪费GPU资源

  - 跨项目复用召回/排序模型、数据加载器等组件时，可通过其key绑定机制直接引用已有配置，无需重复定义参数

  - 团队沉淀通用实验框架时，可参考其带类型、取值范围、依赖约束的配置声明规范，降低长期配置债务'
score: 6
source: arxiv-cs.LG
depth: abstract
---

### 动机
现有Python配置库仅支持单实验运行的配置定义，非法参数组合需实验运行后才能发现，跨项目复用配置时需重复声明参数，易产生配置债务、影响实验可复现性。

### 方法关键点
1. 实现配置与实验代码解耦，支持声明完整实验配置空间，每个参数可定义默认值、取值范围、描述、可选值及参数间约束条件
2. 通过唯一key将配置与对应组件（模型、数据加载器等）绑定，跨项目可直接通过key引用已有配置
3. 组件初始化前自动遍历所有参数组合，提前拦截不符合范围/约束的非法配置并给出报错原因

### 结果
项目以MIT许可开源，已在GitHub发布，无公开业务场景测试指标

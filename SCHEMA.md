# Wiki Schema

## Domain
水利工程、大数据、人工智能、编程、科技

跨领域知识库，聚焦水利行业的信息化、智能化技术与应用。

## Conventions
- 文件名：小写、连字符、无空格（如 `transformer-architecture.md`）
- 每个 Wiki 页面以 YAML frontmatter 开头（见下方）
- 使用 `[[wikilinks]]` 链接其他页面（每个页面至少 2 个外链）
- 更新页面时必须更新 `updated` 日期
- 新页面必须添加到 `index.md` 的正确 section
- 所有操作必须追加到 `log.md`

## Frontmatter
```yaml
---
title: Page Title
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: entity | concept | comparison | query | summary
tags: [from taxonomy below]
sources: [raw/articles/source-name.md]
---
```

## Tag Taxonomy
### 水利 (Hydraulic Engineering)
- 水资源、水文学、水文模型、流域治理、智慧水利

### 大数据 (Big Data)
- 数据工程、数据分析、数据仓库、ETL、实时处理

### 人工智能 (AI)
- 机器学习、深度学习、自然语言处理、计算机视觉、LLM、大模型

### 编程 (Programming)
- 语言、框架、架构、DevOps、云原生

### 科技 (Technology)
- 前沿技术、科技趋势、工具评测

### Meta
- comparison（对比分析）、timeline（时间线）、overview（综述）、争议、预测

## Page Thresholds
- **创建页面：** 实体/概念出现在 2+ 来源中，或在单一来源中处于核心地位
- **追加现有页面：** 新来源提到已覆盖的内容
- **不创建页面：** 一次性提及、细枝末节、或超出领域的内容
- **拆分页面：** 超过 200 行时拆分为子主题并互相链接
- **归档页面：** 内容完全过时时移至 `_archive/`，从 index.md 移除

## Entity Pages
每个 Notable 实体一页，包括：
- 概述 / 是什么
- 关键事实与日期
- 与其他实体的关系 ([[wikilinks]])
- 来源引用

## Concept Pages
每个概念/主题一页，包括：
- 定义 / 解释
- 当前知识状态
- 开放问题或争议
- 相关概念 ([[wikilinks]])

## Comparison Pages
对比分析页，包括：
- 对比项与对比原因
- 对比维度（建议用表格）
- 结论或综合判断
- 来源

## Update Policy
当新信息与现有内容冲突时：
1. 检查日期 — 通常新来源覆盖旧来源
2. 确实矛盾时，注明双方立场和来源
3. 在 frontmatter 标记：`contradictions: [page-name]`
4. 在 lint 报告中标记待用户审核

## log.md Rotation
当 `log.md` 超过 500 条时，重命名为 `log-YYYY.md`，重新开始。

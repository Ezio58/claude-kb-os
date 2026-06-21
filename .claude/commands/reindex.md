---
description: 维护 90-meta/index/ 索引与各目录摘要，作为 /ask 无向量库定位笔记的基础
model: haiku
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
---

# 重建索引（Reindex）

扫描各内容目录，更新 90-meta/index/ 下的索引文件与每个目录的一句话摘要。这是「无 RAG 检索」的基础——/ask 先读它、靠摘要定位笔记，不靠向量相似度。

## 纪律
- 套用 90-meta/templates/index.md 的格式。
- 只重建索引与摘要，不改动被索引的笔记本身。
- 靠「摘要」定位，绝不引入向量库 / 相似度。

## 工作流

### 1. 扫描
用 Glob/Grep 遍历 10-notes/、20-sources/、30-projects/、90-meta/MOCs/，读每条笔记的标题与 frontmatter。

### 2. 写索引条目
在 90-meta/index/ 维护索引文件（可整库一个，或按目录/主题分多个）。每条含：
- 笔记链接 [[...]]
- 标题主张
- 一句话摘要
- 主要标签
- 所属 MOC

### 3. 更新目录摘要
为每个内容目录写/更新一句话概括（供快速浏览与 /ask 定位）。

### 4. 报告
列出索引的变化（新增 / 更新 / 移除的条目）。不主动 commit。

---
description: 生成或打开今天的日记，附 inbox / 在做项目的快速概览
model: haiku
allowed-tools:
  - Read
  - Write
  - Glob
  - Bash
---

# 每日笔记

为今天创建（若不存在）一条日记。

## 工作流

### 1. 取日期
用 `date +%Y-%m-%d` 获取今天日期。

### 2. 定位 / 创建
日记放在 90-meta/daily/（若无则建），文件名 YYYY-MM-DD.md。
若今天的已存在，直接读出并报告内容，**不覆盖**。

### 3. 套模板
不存在则按 90-meta/templates/daily.md 创建，并填入：
- 今日 00-inbox/ 待处理条目数
- 30-projects/ 下活跃项目列表（一行一个）

### 4. 报告
把今天的日记路径与这份概览给我。日记零散，不主动 commit（攒一起再提交）。

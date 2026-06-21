---
description: 增量编译——把 00-inbox/raw 与未处理来源编译进结构化知识库，并维护索引与反链
model: sonnet
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Agent
  - Skill
---
<!-- 不授 Bash：/compile 读 00-inbox/raw 等不可信素材，blanket shell 会放大 prompt-injection 面。提交退回主会话按「收口节奏」做（settings.json 已有窄 git 白名单）。 -->

# 编译知识库（Compile）

把新进来的原始素材增量"编译"进知识层，并维护索引、摘要、反链。这是知识库主循环，可反复运行。

## 纪律
- 先读 skill `atomic-note` 与 `literature-note`。
- 这是"编译"不是"重写"：已存在的笔记做增量更新，不推倒重来。
- 你是主力，自主完成编译；完成后用 git diff 让我审。仅大改动（批量移动/合并）先 plan。

## 工作流

### 1. 摄入与评分
读取 00-inbox/raw/、00-inbox/ 未处理条目、20-sources/ 里 status: reading 的来源。
对每条用 5 维快速评分并定路由（见《摄入评分》一节）：
相关性 / 新鲜度 / 价值度 / 可输出性 / 关联性 → S 进选题池 / A 做卡片 / B 存参考 / C 归档 / D 忽略。

### 2. 编译成结构
- B/A 类来源 → 写或更新 20-sources/ 文献笔记（摘要非摘抄）。
- 从中抽出可独立成立的想法 → 写或更新 10-notes/ 原子笔记。
- 调用 note-researcher 找关联 → 补 [[反链]]。
- S 类 → 在 30-projects/ 的选题池登记。

### 3. 维护索引与摘要（关键，别跳过）
- 更新相关 MOC（90-meta/MOCs/<主题>.md）：把新笔记纳入主题地图。
- 更新 90-meta/index/ 下的索引文件与每个内容目录的一句话摘要——这是无 RAG 检索的基础。

### 4. 收尾
报告：本次新增/更新哪些笔记、建了哪些反链、索引变化、**本轮动过的文件清单**。把已处理的 raw 素材移入 50-archive/ 或标记 done。
- **提交不在此命令里跑**（compile 无 Bash）：把文件清单交回**主会话**，由它按 CLAUDE.md「收口节奏」做可回滚的切片提交——路径限定暂存 / 预暂存与同文件重叠防护 / 提交前复核暂存清单，全在主会话那侧执行（用 settings.json 的窄 git 白名单，不在受限的 compile 命令里开 shell）。
- **复核与 push 不在此催**：攒到收口成批做——见 CLAUDE.md「收口节奏」（收口时自动复核一次 + 单次确认 push）。会话连跑多轮 compile 时，别每轮都提示，安静干活即可。

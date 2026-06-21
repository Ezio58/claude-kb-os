# claude-kb-os

一套 **Claude Code 原生的知识库操作系统**模板——把"原始素材 → 结构化原子笔记 → 自愈维护 → 无向量问答"做成一组 slash 命令 + 自愈纪律 + 复核水位，跑在 Obsidian vault 上。

> 提取自一个 dogfooding 验证过的个人研究库的操作系统层（已去个人化）。设计取 Karpathy 的「编译器模型」：**你是导演，Claude 是编译器**。

## 它给你什么
- **11 个 slash 命令**（`.claude/commands/`）
  - `/compile` 素材 → 结构化知识 · `/lint` 激进自愈（修链/合并去重/归档/建 MOC，跑在分支、整轮可一键回滚）· `/ask` 无向量库问答（靠索引定位）· `/board` 任务聚合看板 · `/wrap` 会话交接再生
  - `/daily` `/capture` `/distill` `/source` `/triage` `/reindex` · **`/advise` 决策顾问**
- **2 个只读子 agent**：`librarian`（全库健康扫描）、`note-researcher`（找关联）——都恒 `haiku`。
- **笔记 skill**：`atomic-note`、`literature-note`。
- **SessionStart hook**：每次开会话自动注入会话交接 + 最近 15 条提交（无需手动"读交接"）。
- **复核水位纪律**：收口时成批对抗复核、按比例封顶、残余靠 `git revert`（见 `CLAUDE.md` 收口节奏）。
- 目录骨架 + 10 个 frontmatter 模板 + 索引脚手架。

## 快速开始
```bash
git clone <this-repo> {{vault_name}} && cd {{vault_name}}
# 全局替换占位符：{{vault_name}} / {{vault_path}}
# 在 Obsidian 中打开为新 vault
claude   # 然后 /daily，或把素材丢进 00-inbox/raw/ 跑 /compile
```

## 外部依赖（可选）
- **全局 skill**（装到 `~/.claude/skills/`）：`humanizer-zh`（去 AI 腔，`/compile` 出稿用）、`baoyu-youtube-transcript`（YouTube 字幕入料）。
- **三模型协作**（可选）：Codex（复核 / 重手，读 `AGENTS.md`）、Gemini（多模态识别）。无这些时核心命令照常工作。

## 设计哲学（三层）
1. **vault 结构**：目录 / 模板 / 索引 / 路由。
2. **OS 命令**：编译 / 自愈 / 问答 / 看板 / 交接。
3. **复核纪律**：激进可逆（删 → 归档、lint 跑分支、每轮可 `git revert`）+ 复核水位（封顶接受、残余靠 revert）。

规则源是 [`CLAUDE.md`](./CLAUDE.md)。

## License
MIT（按需自填）。

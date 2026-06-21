---
description: 收口——把 05-review/会话交接.md 当"半派生视图"再生（git log→最近决定、任务区→下一步、我补当前焦点）
model: sonnet
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
---
# /wrap — 收口，再生会话交接

把 `05-review/会话交接.md` 当**半派生视图**覆盖再生，治"手工维护→过时"。它是「续点指针」不是日志：**< 1 屏、只 4 节**。

## 哪些自动来、哪些我补
- **最近关键决定（≤3）** ← 自动：`git log` 取上次交接戳记的 HEAD 到现在的提交，**择要**成 ≤3 条（合并琐碎 chore，只留有意义的决定/转折）。
- **下一步 / 待办** ← 自动：已被「任务捕获」约定实时维护，原样带过来；**完成项踢出去**（git 里有）。
- **未决 / 等用户拍板** ← 自动：同上（capture 约定维护）。
- **当前焦点** ← 我补：读会话尾巴，1-2 句写清"现在在干嘛 / 卡在哪"。

## 复核水位（`auto: reviewed` 不变式——/wrap 与 /lint 共用同一条）
交接里**恒有一枚** `<!-- auto: reviewed HEAD=R -->`（首次缺失，就以当前最新 `auto: wrap` 戳为 R 立刻补一枚，锚定起点）。三条规则，杜绝静默漏审：
1. **base 永远取水位 R**——不是 wrap 戳、不是 lint 分支点、不是"底部任意戳"。复核覆盖 `R..HEAD` 全段。
2. **`R..HEAD` 全段 approve 或封顶接受（实质 finding 修完自验、其余按比例封顶不采纳、残余靠 `git revert`），水位才推进**到该 HEAD；真·未过（实质 finding 未修）/ 跳过则 R **原地不动**（债留存，下次仍从 R 重审）。任何情况下都保留一枚 reviewed 戳、绝不缺失。
3. **wrap 戳每次收口都推进**（只管新鲜度自检），但**绝不**拿来当复核 base（除首次引导补 R）。
4. **写权限纪律**：两枚戳是复核控制面，**只在 /wrap（主会话收口）写**；/compile、/source 等处理 `00-inbox/raw` 不可信素材的命令**不碰交接戳**（防注入篡改水位做空审）。技术兜底=上面 step 0 的 ancestor 闸 + 全程 git revert 可回滚。

> **升级触发器（单游标 → option c）**：本水位是**单游标**，approve 与封顶接受共用 R、残余靠 git revert。若**同类封顶 finding 反复变真 bug / 反复要 revert 善后**，说明 revert 兜底不够，提议升级 **option c**——拆出独立 accepted-risk 游标 + 残余台账（见 `feedback-review-capping` 记忆）。检测靠 /lint 的「封顶债复盘」偶尔扫 reviewed-note（绊线 B）。

> 为何这条能杀掉边界坑：首次失败也已落 R=起点锚债（不靠会被覆盖的 wrap 戳）；/lint 从 R 复核到合并 HEAD（非分支点），故 R 之后、lint 之前的 compile 提交不会被跳过。

## 步骤
> 收口三步：① 自动复核本段 → ② 再生交接（本命令主体）→ ③ 单次确认 push。详见 CLAUDE.md「收口节奏」。

0. **自动复核本段（若有内容提交）**：
   - **选 base**：取**复核水位 R**（见上「复核水位」；首次无 R 就补一枚=当前 wrap 戳）。**信任 R 前两道闸**：① `git merge-base --is-ancestor R HEAD` 必须成立（R 是 HEAD 祖先）；② 有内容提交时 R≠HEAD。任一不满足→戳被改/取错（多半误取 precompact 戳或被注入篡改），别跑空 diff、别报 approve，人工指定 base。
   - **跑复核**：定位脚本——`find ~/.claude/plugins -name codex-companion.mjs`；多份副本**哈希相同**（常见：cache + marketplace 两份同一脚本）视为同一、取其一即可，仅当存在**哈希不同的多版本**或**零个**才 **fail closed**（停下报错，**别当"跳过"继续 push**）；更稳可从 `installed_plugins.json` 的 installPath 定位活动版本。跑 `node <脚本> adversarial-review --wait --base <R>`。报结论；有问题自主修订并 commit，**修订后复跑确认 approve**。
   - **四态记清**：approve / 封顶接受(实质 finding 修完自验·其余按比例封顶不采纳·残余靠 git revert) / 未过(实质 finding 未修) / 跳过(ENOBUFS 大 diff、脚本解析失败等)——**approve/封顶接受=已接受、推进水位；未过/跳过≠通过、不推进**，带进步骤 6/8。大 diff（归档/二进制）撑爆缓冲就分段复核。**可略过复核的仅限"机械生成的纯交接文档提交"**；`.claude/**`、CLAUDE.md/AGENTS.md、脚本、配置、权限、批量迁移等**操作性改动一律必审**（最高危，绝不豁免）。
1. `date +%Y-%m-%d`；`git rev-parse --short HEAD` 取当前 HEAD。
2. 读现交接，取**最新的 `auto: wrap` 戳**的 HEAD 作旧 HEAD（**显式认 `auto: wrap`，忽略 `auto: reviewed`/`auto: precompact`/未知戳，别简单"取最底部一行"**——precompact 戳的 HEAD≈当前 HEAD，会把决定区间截空）；`git log --oneline <旧HEAD>..HEAD` 取本段提交（取不到 wrap 戳才退回 `-15`）。
3. 把提交择要成 ≤3 条关键决定（机械 commit 合并/丢弃，judgment 留有意义的）。
4. 从现交接搬运「下一步/待办」「未决」，剔除已完成/已失效项。
5. 我补「当前焦点」1-2 句。
6. **覆盖写** 会话交接.md：frontmatter `updated: <今天>` / `by:`；正文 4 节；底部按「复核水位」不变式盖**两枚戳**——`<!-- auto: wrap <今天> HEAD=<收口前HEAD> -->`（每次都更新）；`<!-- auto: reviewed <今天> HEAD=<R'> -->`（**approve 或封顶接受则 R'=本次已复核到的 HEAD；真·未过/跳过则 R'=本轮 base R 原值**，即恒留一枚、只在 approve/封顶接受时前移）。然后 commit 这次收口。
7. 报告：刷新了哪几节、最近决定取自哪段提交区间、复核结论。
8. **push 单次确认**：本地领先 origin 时，一次性问"push 这 N 个提交吗？"，**确认里如实带步骤0的复核结论（approve / 封顶接受 / 未过 / 跳过）**——不设硬 gate（守事后可逆），但绝不把未过/跳过谎报成通过。确认后 `git push`；不逐次问。

## 纪律
- **< 1 屏、4 节**，超了就压缩——续点指针不是流水账。
- 再生交接是本命令主体；复核（步骤0）与 push（步骤8）是收口动作。交接收口提交是 commit 的，但 **push 单次确认、不逐次问**（守 push 硬边界、压成一次）。
- 值得长留的知识编译进 `10-notes/`/index，不要堆在交接里。
- 触发：我每段工作告一段落自动跑；也靠"戳 HEAD..当前 HEAD 间出现 wrap 收口提交以外的提交"自检过时（戳记的是收口前 HEAD，只多一个 wrap 提交才算新鲜）；你也可手敲 `/wrap`。
- 综合+判断活：定档 sonnet（见 `90-meta/模型分级策略.md`）。

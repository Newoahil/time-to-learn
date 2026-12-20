---
type: quickstart
title: time-to-learn 仓库导航
description: time-to-learn 是运行在 AI 编码助手中的 /ttl 交互学习技能；本页给出仓库定位、核心文件、Stage 0-7 工作流、状态模型与治理入口。
tags: [skill, obsidian, learning, governance]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-19T18:17:47.369Z
sources:
  - id: openwiki-source-ad966d6b0a022a609a8c370f
    resource: repo://docs/adr/README.md
  - id: openwiki-source-54452335e56610e7f9f35aa0
    resource: repo://plan.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-47db2af5ddfc1909ac6b883e
    resource: repo://SKILL.md
generated: { by: "claude-code", at: "2026-12-19T18:15:21.357Z" }
---

# time-to-learn 仓库导航

time-to-learn 是一个 AI 编码助手技能：用户输入 `/ttl`（可带主题或问题），助手负责从 Obsidian vault 选笔记、讲解、对话、写总结、更新状态、整理文件并维护 wikilink 知识图谱。仓库本身只有技能说明与文档，没有可执行代码、测试或 CI。

## 先看哪里

| 目标 | 入口 |
|---|---|
| 了解技能能力、安装与配置 | [README.md](../README.md) · [README.en.md](../README.en.md) |
| 查看完整运行规则（现行规范） | [SKILL.md](../SKILL.md) |
| 查看多知识点会话的历史迭代计划 | [plan.md](../plan.md) |
| 查 ADR 索引、约定与文档验证方式 | [docs/adr/README.md](../docs/adr/README.md) |
| 浏览 OpenWiki 首页 | [index.md](index.md) |

## 核心文件

- `SKILL.md`：技能本体。包含触发命令、Stage 0–7 工作流、S/M/L 笔记模板、frontmatter 更新规则、边界场景与 Red Flags，是仓库的现行规范。
- `README.md` / `README.en.md`：面向使用者的功能、安装、配置与状态模型说明。
- `plan.md`：多知识点会话迭代的实现计划，记录当期的澄清决策、P0 缺陷修复与阻断项方案；属于历史计划，不是现行规范。
- `docs/adr/README.md`：ADR 索引与约定；当前没有 ADR，历史设计不追认、不改写。
- `openwiki/`：本 Wiki，由 OpenWiki 生成与维护；`index.md` 是首页，本页是导航入口。

## 工作流

`SKILL.md` 把一次 `/ttl` 交互拆成 Stage 0–7：

| Stage | 做什么 |
|---|---|
| 0 | 冷启动 Obsidian：先探测 CLI，必要时用 `obsidian://open` 拉起并轮询（最长 15 秒）。 |
| 1 | 选笔记：无参数时从 `waitTolearn` 随机挑，`half` 优先；有参数时抽取知识点（含隐含）、标准化命名、按依赖排序、查重，再列出清单让用户确认。 |
| 2 | 逐个知识点读取或创建笔记，并给出 2–4 个要点的讲解。 |
| 3 | 对话学习：纠错、补例、跟踪理解度；结束信号只表示当前知识点完成，需确认是否继续下一个。 |
| 4 | 每个知识点完成即写总结：单概念用 S 模板 append；会话概念数 ≥4 时额外创建一篇 M 规模会话总结笔记。 |
| 5 | 更新状态并批量移动：`done` 移到领域文件夹，`half` 留在 `waitTolearn`。 |
| 6 | 维护知识图谱：与相关笔记建立双向 wikilink，同一批知识点之间也要互联。 |
| 7 | 输出完成报告：知识点、状态、笔记路径、会话总结与链接数量。 |

暂停发生在多知识点会话中途时，已完成的知识点照常落盘；未完成但已对话 ≥2 轮的记为 `half`，0–1 轮的保留 `notyet` 空模板。若用户确认保存进度，agent 会把剩余知识点写入锚点笔记的 `pending_concepts` 与 `session_topic` frontmatter；下次 `/ttl <主题>` 检测到后询问是否续学。

## 状态模型

| 状态 | 含义 | 位置 | 下次 `/ttl` 优先级 |
|---|---|---|---|
| `notyet` | 尚未学习 | `waitTolearn/` | 低 |
| `half` | 部分掌握 | `waitTolearn/` | 最高 |
| `done` | 已掌握 | 领域文件夹 | 不选中 |

状态写在 Obsidian frontmatter 的 `status` 属性里。S 模板 append 后允许用 `property:set` 更新状态；M/L 模板用 Write 覆写后禁止 `property:set`，状态必须随 frontmatter 一次写入，否则会出现重复的 `---`。

## 治理与验证

- 本仓已停更（paused）。本次治理只补索引与入口：ADR 索引、OpenWiki 首页/导航、README 入口；不改 `SKILL.md`、`plan.md`，不重构历史决策。
- 本仓是个人仓，项目记忆随仓库提交（依据 Mylords 的 ADR-0021）；仓库内没有 `AGENTS.md`。
- 仓库没有 CI。文档变更的本地验证方式：`git diff --check`、相对链接目标存在性、改动范围只含文档/索引；详见 [docs/adr/README.md](../docs/adr/README.md)。
- 将来新增 ADR 时，按 `docs/adr/README.md` 的约定使用 MADR 4、`NNNN-short-title.md` 命名，并同步索引。

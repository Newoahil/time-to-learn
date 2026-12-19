# 架构决策记录（ADR）

> 本目录是本仓的 ADR 索引与入口。仓库已停更（paused），本次只做最小治理补齐：补入口与索引，不追溯改写历史文档，不改 `SKILL.md`。

## 现状盘点（2026-12-20）

- 仓库内容：`README.md`、`README.en.md`、`SKILL.md`、`plan.md`；没有业务代码、测试或 CI 配置。
- 本目录此前不存在：仓库里没有任何 ADR 文件。
- `openwiki/` 此前不存在：没有 OpenWiki 首页或页面。
- 仓库内没有 `AGENTS.md`；项目记忆归属按 Mylords 的 ADR-0021：个人名下仓库（`Newoahil/*`）的记忆随仓库提交，不另设仓外正本。
- 历史设计记录在 `plan.md`（多知识点会话迭代计划）与 `SKILL.md`（技能现行说明）里；本次不迁移、不改写，也不追认成 ADR。

## 最小补齐清单

1. 本文件：ADR 索引与约定入口。
2. `openwiki/index.md`（由 OpenWiki 生成）与 `openwiki/quickstart.md`：OpenWiki 首页与仓库导航。
3. `README.md` / `README.en.md`：增加 Governance 入口，链接本索引与 OpenWiki。

本次明确不做：不新增历史 ADR，不重构 `plan.md`，不改 `SKILL.md`，不引入 CI，不改业务行为。

## 约定（将来新增 ADR 时）

- 格式：MADR 4；文件名 `NNNN-short-title.md`；`0000` 保留给「采用 MADR」的记录（当前未创建）。
- 状态：`proposed` 起稿，人工确认后改 `accepted`；接受后不改正文，变更时新增 ADR 并把旧 ADR 标为 `superseded`。
- 索引：在本文件下方「索引」表格追加一行，保持编号、标题、状态、日期四列。
- 什么算决策：影响架构、对外契约、数据/权限边界或长期约定的取舍；执行细节不写。
- 当前没有 ADR。历史决策留在 `plan.md` / `SKILL.md`，按「存量不动」处理。

## 索引

| ADR | 标题 | 状态 | 日期 |
|---|---|---|---|
| — | 暂无 | — | — |

## 验证方式（本仓无 CI）

本仓没有 CI，也没有 `tools/adr.mjs`。文档变更按下述本地检查验证：

```bash
# 1. 空白与冲突标记
git diff --check

# 2. 相对链接目标存在
test -f README.md && test -f README.en.md && test -f SKILL.md && test -f plan.md
test -f docs/adr/README.md && test -f openwiki/index.md && test -f openwiki/quickstart.md

# 3. 改动范围只含文档/索引
git diff --name-only origin/main...HEAD
```

PR 只应包含 `README.md`、`README.en.md`、`docs/adr/`、`openwiki/`；`SKILL.md` 与 `plan.md` 保持不变。ADR 索引由人工核对编号、状态与日期。

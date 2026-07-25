---
name: time-to-learn
description: Use when user types /ttl command, /ttl <topic>, or expresses intent to learn a concept from their Obsidian vault — manages interactive learning dialogue, note status (notyet/half/done), file organization, and knowledge graph via wikilinks
---

# time-to-learn

## Overview

Interactive learning skill. User participates only in learning dialogue; agent handles everything else: note selection, explanation, dialogue correction, summary writing, status determination, file moving, knowledge graph maintenance via wikilinks.

**CRITICAL: All user-facing output MUST be in Simplified Chinese.** Explanations, dialogue, summaries, reports — all Chinese. Technical terms may remain in English but explanations must be in Chinese. Notes written to Obsidian MUST be in Chinese.

## Configuration

Before use, fill in these values for your environment:

| Variable | Description | Example |
|----------|-------------|---------|
| `C:\Users\Homan\iLearn` | Local path to Obsidian vault | `C:\Users\<name>\Notes` or `~/Documents/Notes` |
| `iLearn` | Vault name (used as `vault=` in CLI) | `Notes` |
| `waitTolearn` | Folder for pending concepts | `waitTolearn` |

Throughout this document, `C:\Users\Homan\iLearn`, `iLearn`, `waitTolearn` refer to these configurable values.

## Trigger

| Command | Behavior |
|---------|----------|
| `/ttl` | Randomly select a note from `waitTolearn`, **prioritizing `half` status** |
| `/ttl <topic or question>` | Parse the input, identify knowledge points (including implicit ones), confirm the list with user, then learn each one in sequence |

## Status Model

| Status | Meaning | Location | Selection Priority |
|--------|---------|----------|-------------------|
| `notyet` | Not yet learned | `waitTolearn` | Low |
| `half` | Partially mastered | `waitTolearn` | Highest |
| `done` | Fully mastered | Domain folder | Not selected |

Status is maintained via Obsidian frontmatter property `status`. Read with `obsidian property:read`. Writing status has TWO safe paths depending on template mode — see §4h Unified frontmatter update strategy for the complete rule: S template (append) may use `property:set` after append; M/L template (Write overwrite) must write status in the frontmatter content directly and NEVER call `property:set` afterwards.

## Vault Info

- Vault path: configured via `C:\Users\Homan\iLearn`
- All Obsidian CLI commands must use `vault="iLearn"`
- Depends on `obsidian-cli` skill

---

## Workflow

### Stage 0: Cold-start Obsidian (auto)

Before any Obsidian CLI operations, check if Obsidian is running:

```bash
obsidian vault="iLearn" files folder="waitTolearn"
```

If response contains `"The CLI is unable to find Obsidian"`, auto-launch:

```bash
# Windows: URI protocol
Start-Process "obsidian://open?vault=iLearn"

# macOS: open "obsidian://open?vault=iLearn"
# Linux: xdg-open "obsidian://open?vault=iLearn"

# Poll until ready (max 15 seconds)
while ($running -ne $true) {
  Start-Sleep -Seconds 2
  $result = obsidian vault="iLearn" files folder="waitTolearn" 2>&1
  if ($result -notmatch "unable to find") { break }
}
```

Transparent to user — no manual Obsidian launch needed.

### Stage 1: Select Note

**CRITICAL DISTINCTION: with-argument and without-argument are completely different branches.**

```
/ttl without argument ($ARGUMENTS is empty):
  1. obsidian vault="iLearn" files folder="waitTolearn"
  2. Read status property of each file -> prioritize "half", randomly pick among half
  3. If no half, randomly pick from "notyet"
  4. If waitTolearn is empty: inform user "No pending notes in waitTolearn"
  5. This branch NEVER uses any argument value

/ttl <topic or question> ($ARGUMENTS is non-empty):
  1. **Session resume check**: Scan waitTolearn notes for `pending_concepts` frontmatter field
     - If found: ask user "检测到上次未完成的学习（剩余：<concepts>），要继续吗？"
       - Yes -> load pending_concepts list as the knowledge point queue, skip to Stage 2
       - No -> clear pending_concepts field from that note, proceed to normal extraction below
  2. **Extract knowledge points** (chain-of-thought, shown to user):
     - Analyze the input question/topic
     - Identify explicit knowledge points (named concepts in the question)
     - Infer implicit knowledge points (concepts needed to understand the question but not named)
     - If no knowledge points can be identified: ask user "你想学什么主题？" and wait for clarification
  3. **Standardize naming**: Normalize each knowledge point to a clean, stable file name
     - Remove special characters, unify Chinese/English terms
     - Prefer the most common/standard term (e.g. "政策黑天鹅" over "黑天鹅政策事件")
  4. **Order by dependency**: Analyze conceptual dependencies between knowledge points
     - Basic/foundational concepts before applied/advanced ones
     - If A is needed to understand B, A comes before B
     - Output suggested order with brief rationale per point
  5. **Dedup against existing notes**:
     - obsidian vault="iLearn" files folder="waitTolearn"
     - obsidian vault="iLearn" folders  (list domain folders)
     - obsidian vault="iLearn" search query="<knowledge point name>"
     - For each knowledge point:
       - Found in waitTolearn -> mark "复习", attach existing note path
       - Found in domain folder with status=done -> mark "复习(done)", will ask user review-or-skip
       - Not found -> mark "新建"
  6. **List the full queue for user confirmation**:
     Format:
     本次识别出 N 个知识点：

     1. <name>（新建/复习[/复习(done)]）
        理由：<dependency rationale>
     2. <name>（...）
        理由：<...>

     讲解顺序：<name1> → <name2> → <name3>

     确认或调整？

  7. Wait for user confirmation or adjustment
     - User confirms -> proceed to Stage 2 with the confirmed queue
     - User adjusts (add/remove/reorder) -> apply changes, proceed to Stage 2
```

### Stage 2: Read and Explain (per-knowledge-point, looped)

This stage runs once per knowledge point in the confirmed queue from Stage 1. The queue drives the loop.

```
For each knowledge point in the queue:
  1. If "新建":
     obsidian vault="iLearn" create path="waitTolearn/<name>.md" content="
     ---
     status: notyet
     ---

     # <name>
     > [!abstract] One-liner
     > (pending)
     ### Related
     " silent
  2. If "复习" or "复习(done)":
     obsidian vault="iLearn" read file="<existing note path>"
     obsidian vault="iLearn" property:read name="status" file="<existing note path>"
     - If status=done (复习(done)): ask user "这个知识点之前已学过（done 状态），要复习还是跳过？"
       - Review -> continue with this knowledge point
       - Skip -> remove from queue, move to next knowledge point
  3. Give a brief explanation (2-4 key points) from agent's own knowledge. Must speak in Chinese.
  4. Proceed to Stage 3 (Learning Dialogue) for this knowledge point.
```

### Stage 3: Learning Dialogue (per-knowledge-point)

- User asks questions or expresses their understanding
- Correct errors, add details, give examples
- **Track continuously:** correct restatement count, whether substantive questions dry up, conversation round count
- **All dialogue in Chinese**

#### Concept Completion Logic

**CRITICAL: "End signals" now mean "current knowledge point is complete", NOT "entire session is over". The agent MUST distinguish between concept-level completion and session-level completion based on the remaining knowledge point queue.**

```
End signal detection (any one triggers the completion prompt):
  - User clearly signals: "dong le", "ming bai le", "chabuduo le", "liao jie le", "zongjie ba"
  - User correctly restates / self-corrects 2 consecutive times -> high comprehension
  - 2 consecutive rounds with no substantive new questions -> natural exhaustion
  - Over 6 rounds without end signal -> ask "这个知识点讲完了吗？" (in Chinese)

Upon detecting ANY end signal:
  → MUST ask: "这个知识点讲完了，要继续下一个吗？" (in Chinese)
  → Wait for user's explicit response
  → "yes / y / 好 / 可以 / 继续 / 下一个" →
      - If more knowledge points remain in queue: loop back to Stage 2 for next point
      - If no more knowledge points remain: proceed to current point's summary (Stage 4), then session completion report (Stage 7)
  → "no / 等等 / 还没 / 不继续" → continue Stage 3 dialogue for current knowledge point
  → Vague response (e.g. "hai xing") → follow up with one more confirmation question first, then decide
  → User wants to stop entire session ("总结吧", "不学了", "先这样"):
      - Write summary for current knowledge point (Stage 4)
      - Proceed to pause handler below for remaining points

Under NO circumstances skip the confirmation step. User's "ming bai le" alone does NOT trigger auto-advance.
```

#### Pause/Stop Signal Handler (multi-concept aware)

When user signals they want to pause or stop mid-dialogue (distinct from natural concept completion):

**Pause signals:** `"先不学了"`, `"暂不学了"`, `"下次再学"`, `"停一下"`, `"暂停"`, `"先到这里"`, `"下次继续"`, `"不聊了"`, `"先这样"`, `"不学了"`

```
Upon detecting ANY pause signal:
  1. MUST first ask: "要先总结当前学习进度，下次再继续吗？" (in Chinese)
  2. User confirms yes ("好", "总结吧", "可以", "行", "写吧"):
     -> For currently-discussed knowledge point:
        - If dialogue reached end signal: write full summary (Stage 4), set status per Auto Status Determination
        - If dialogue ≥ 2 rounds but no end signal: write partial S-scale summary, set status to "half" (Fix 4)
        - If dialogue 0-1 rounds: leave as notyet empty template, no summary
     -> For already-completed knowledge points in this session: already written, no change
     -> For not-yet-started knowledge points: leave as notyet empty templates
     -> **Session resume mechanism (Blocker 2):**
        - Pick a session anchor note (first not-yet-started knowledge point's note)
        - Write to that note's frontmatter:
          pending_concepts:
            - <remaining concept 1>
            - <remaining concept 2>
          session_topic: "<original input topic>"
        - Inform user: "已保存进度，下次 /ttl <主题> 可继续。"
     -> Do NOT move any files (half/notyet stay in waitTolearn)
  3. User says no ("不用", "不了", "直接停", "算了"):
     -> Do NOT write summary
     -> Do NOT change status
     -> Do NOT write pending_concepts
     -> Inform user: "好的，对话已暂挂，随时 /ttl <topic> 继续。"
  4. Vague response -> follow up with one more confirmation question, then decide

Under NO circumstances write summary or change status without user confirmation.
```

#### Auto Status Determination (with low-confidence escalation)

| Dialogue Performance | Determination |
|---------------------|---------------|
| Clear expression, accurate self-correction, no major misunderstandings | `done` (high confidence) |
| Still fuzzy/uncertain, some point not fully clarified | `half` (high confidence) |
| Mixed signals, ambiguous self-expression, inconsistent restatement | **Ask user**: "你对这个知识点掌握得怎么样？懂了、还行、还是有点模糊？" (Fix 5 escalation) |

**Agent determines status autonomously when confidence is high.** When agent's confidence is low (mixed dialogue signals, inconsistent user responses), agent MUST ask the user for a status confirmation instead of guessing.

### Stage 4: Write Learning Summary (per-knowledge-point, immediate)

**Core principle: The note is an independent, re-readable learning resource.** The user should be able to re-learn from just reading the note. Paraphrase, do not transcribe dialogue. Use casual, conversational tone. Use Obsidian callouts for visual structure. **All note content in Chinese.**

**Trigger timing change:** Summary is written immediately when each knowledge point completes (end signal confirmed), NOT at the end of the entire session. Each knowledge point gets its own note written via the S template below.

#### 4a. Scale Model (redefined for multi-concept sessions)

The old single-note S/M/L model is replaced by a two-tier model:

| Tier | When | What | Template |
|------|------|------|----------|
| **Per-concept** | Each knowledge point completes | Write/append to that concept's own note | S template (append) |
| **Session summary** | Entire session ends AND total concepts ≥ 4 | Create one M-scale session summary note | M template (overwrite) |

**Per-concept notes always use the S template** (append diary summary). This is correct because each knowledge point is a single concept by definition.

**Session summary note** (only when N ≥ 4):
- File name: derived from the session topic (e.g. "股票技术分析入门")
- Covers all knowledge points learned this session, their relationships and comparisons
- Initial status: done → moved to domain folder
- Preserves a learning-journey section merging per-concept S-scale diary entries

**Upgrade across sessions:** If a concept's note accumulates S-scale entries across multiple sessions and total concepts discussed for that one topic reach ≥ 4, upgrade that note to M. If total reaches 10+, upgrade to L. When upgrading, extract existing diary entries and merge into the new template's "学习历程" (learning journey) section — do NOT discard history.

#### 4b. Template: S (Small) — Diary Summary (per-concept, append)

For each completed knowledge point. Append to that concept's note:

```bash
obsidian vault="iLearn" append file="<note name>" content="
---

## What I Learned - YYYY-MM-DD

> [!abstract]
> <One-sentence takeaway>

> [!warning] What I Had Wrong
> I thought: <old understanding>
> -> Actually: <correct understanding>

> [!example] Where This Applies
> - <One concrete scenario>

### Mastery Level
<half or done>
"
```

**P0-1 fix — update frontmatter status after append:**
```bash
obsidian vault="iLearn" property:set name="status" value="<half or done>" file="<note name>"
```
This is SAFE because append does not touch frontmatter — property:set here will not create duplicate `---` artifacts. This is the ONLY scenario where property:set is allowed.

#### 4c. Template: M (Medium) — Sectioned Note

For mid-size learning of 4-9 concepts. Overwrite note with organized sections:

**Use Write tool (not obsidian CLI) to overwrite the file with the final content. Frontmatter and content written in one shot — do NOT use `property:set` afterwards, as it creates duplicate frontmatter artifacts.**

```
File content (written via Write tool):
---
tags:
  - <tag1>
  - <tag2>
status: <status>
---

# <Concept Name>

> [!abstract] One-liner
> <Core summary in 1-2 sentences>

## <Theme 1>

### <Sub-concept A>
<Explanation with callouts as needed>

### <Sub-concept B>
<Explanation with callouts>

## <Theme 2>

### <Sub-concept C>
<Explanation>

> [!warning] 关键误区纠正
> - 以为 X → 实际是 Y

## 学习历程
<If upgrading from S-scale: extract and merge existing diary entries here. Preserve dates and key takeaways from each prior session.>

## 核心要点
- <Key takeaway 1>
- <Key takeaway 2>
- <Key takeaway 3>

### Related
```

**Structure rules for M:**
- Group related concepts under `##` theme headings (e.g. `## 基础概念`, `## 进阶操作`)
- Each concept gets `###` heading with 2-4 sentence explanation + callouts
- Use `> [!warning]` for misconceptions, `> [!tip]` for analogies, `> [!example]` for scenarios
- **学习历程 section is REQUIRED when upgrading from S-scale** — extract old diary entries from the note before overwriting and merge them here (P0-2 fix)
- End with `## 核心要点` bullet summary

#### 4d. Template: L (Large) — Full Structured Note

For systematic learning of 10+ concepts. Overwrite note with TOC + full chapters:

**Use Write tool (not obsidian CLI) to overwrite the file with the final content. Frontmatter and content written in one shot — do NOT use `property:set` afterwards, as it creates duplicate frontmatter artifacts.**

```
File content (written via Write tool):
---
tags:
  - <tag1>
  - <tag2>
status: <status>
---

# <Concept Name>

> [!abstract] One-liner
> <Core summary in 2-3 sentences, covering the whole domain>

## 目录

- [[#章节1|章节1]]
  - [[#子概念A|子概念A]]
  - [[#子概念B|子概念B]]
- [[#章节2|章节2]]
  - [[#子概念C|子概念C]]
- [[#命令速查|命令速查]]

## 章节1

### 子概念A
<Detailed explanation, code blocks, ASCII diagrams>

### 子概念B
<Detailed explanation>

---

## 章节2

### 子概念C
<Explanation with comparison tables>

---

> [!warning] 关键误区纠正
> - Thought X → Actually Y

---

## 命令速查

| 命令 | 作用 |
|------|------|
| \`cmd\` | <what it does> |

### Related
```

**Required elements for L:**
- `## 目录` with `[[#heading|display]]` wikilink format — **NEVER use markdown `[text](#anchor)` format for TOC links.** Obsidian only supports `[[#heading]]` wikilinks for in-note navigation.
- Chapters separated by `---` horizontal rules
- ASCII diagrams where helpful (branch trees, flow arrows, architecture diagrams)
- Comparison tables for contrasting concepts (e.g. merge vs rebase, Git Flow vs GitHub Flow)
- Callouts: `> [!important]` for critical insights, `> [!warning]` for misconceptions, `> [!tip]` for analogies, `> [!example]` for use cases
- **学习历程 section is REQUIRED when upgrading from S or M scale** — extract old diary/section entries from the note before overwriting and merge them here (P0-2 fix)
- End with `## 命令速查` if any CLI commands were discussed in the session
- Code blocks with `bash`, `python`, `gitignore` etc. language tags

#### 4e. First-time note initialization

(Only used when a note is brand new, before first dialogue)

```bash
obsidian vault="iLearn" create path="waitTolearn/<topic>.md" content="
---
status: notyet
---

# <concept name>

> [!abstract] One-liner
> (pending)

### Related
"
```

(No tags initially — assigned after first dialogue via the Write tool when writing the summary.)

After first dialogue: per-concept notes always use 4b (S template, append). When upgrading across sessions (total concepts ≥ 4 for one topic), use 4c/4d (overwrite) — but FIRST extract existing diary entries and merge them into the new template's 学习历程 section. Do NOT discard history.

#### 4f. Update related links

Append newly discovered related notes to the top-level `### Related` section:

```bash
obsidian vault="iLearn" append file="<note name>" content="- [[Note A]] - <brief connection>"
```

For L-scale notes, also add bidirectional links from related notes back to this one.

#### 4g. Auto-tag

Tags are written directly in the frontmatter when composing the summary (via Write tool), NOT via `property:set` afterwards. `property:set` after a Write tool call creates duplicate frontmatter artifacts.

**Tag determination:** Based on conversation content, assign 2-3 lowercase English tags. Common domains: `devops`, `backend`, `frontend`, `database`, `testing`, `system`, `network`, `language`, `framework`, `tool`.

Tags go in the frontmatter as:
```yaml
tags:
  - devops
  - ci-cd
```

#### 4h. Unified frontmatter update strategy (P0-3 fix)

The rule that `property:set` is "always forbidden" vs "always allowed" was contradictory. The unified rule is:

| Scenario | Allowed | Why |
|----------|---------|-----|
| S template (append mode) — update status after append | **YES** `property:set` is safe here | append does not touch frontmatter; property:set writes status cleanly |
| M/L template (Write overwrite) — update status/tags after Write | **NEVER** use `property:set` | Write already wrote frontmatter; property:set creates duplicate `---` artifacts |
| M/L template — status change needed later | Rewrite the entire file via Write tool | Only safe way to change frontmatter post-overwrite |

**CLI Quick Reference annotation:** The `property:set` row must be annotated "仅限 S 模板 append 后使用；M/L Write 后禁止".

### Stage 5: Update Status and Move (batch, per-concept)

Status has already been written into the frontmatter during Stage 4 (per-concept S template uses property:set after append; session-summary M note writes frontmatter via Write tool).

**Batch move for all `done` notes from this session:**

```bash
# List top-level vault folders, excluding waitTolearn and system directories
obsidian vault="iLearn" folders

# For EACH done-status note from this session:
#   Match existing folder semantically by note title/content (tolerance 6/10)
#   Match found -> obsidian vault="iLearn" move file="<note name>" to="<matching folder>"
#   No match -> create new folder then move
```

`half` status notes **stay in waitTolearn**, prioritized at next `/ttl`.

If a session-summary M-scale note was created (N ≥ 4), it is also moved to a domain folder as `done`.

### Stage 6: Knowledge Graph Maintenance (with intra-batch linking)

```bash
# Scan other notes in vault
obsidian vault="iLearn" files

# Search for semantically related notes
obsidian vault="iLearn" search query="<keywords>"

# Bidirectional wikilinks between related notes
obsidian vault="iLearn" append file="<note A>" content="\n- [[note B]]"
obsidian vault="iLearn" append file="<note B>" content="\n- [[note A]]"
```

**Intra-batch linking (new):** All knowledge point notes from the same session MUST be cross-linked with each other, since they share a learning context.

```bash
# Example: session covered 支撑位, 压力位, 政策黑天鹅
# For each pair, append wikilinks:
obsidian vault="iLearn" append file="支撑位" content="\n- [[压力位]] - 同属技术分析基础"
obsidian vault="iLearn" append file="压力位" content="\n- [[支撑位]] - 同属技术分析基础"
obsidian vault="iLearn" append file="支撑位" content="\n- [[政策黑天鹅]] - 政策可打破支撑位"
obsidian vault="iLearn" append file="政策黑天鹅" content="\n- [[支撑位]] - 政策可打破支撑位"
obsidian vault="iLearn" append file="压力位" content="\n- [[政策黑天鹅]] - 政策可打破压力位"
obsidian vault="iLearn" append file="政策黑天鹅" content="\n- [[压力位]] - 政策可打破压力位"
```

Obsidian's native graph view renders relationships automatically.

### Stage 7: Completion Report

```
本次学习了 N 个知识点：
1. <name1> — status: <done/half> — path: <folder or waitTolearn>
2. <name2> — status: <...> — path: <...>
...

会话总结笔记：<created if N ≥ 4, else "未创建">
知识图谱：已建立 N*(N-1)/2 条批次内互联
```
(Output in Chinese)

---

## CLI Quick Reference

All commands must include `vault="iLearn"`.

| Operation | Command |
|-----------|---------|
| List folder contents | `obsidian vault="iLearn" files folder="waitTolearn"` |
| Read note | `obsidian vault="iLearn" read file="name"` |
| Append content | `obsidian vault="iLearn" append file="name" content="..."` |
| Set property (S template only) | `obsidian vault="iLearn" property:set name="status" value="done" file="name"` — **仅限 S 模板 append 后使用；M/L Write 后禁止** |
| Read property | `obsidian vault="iLearn" property:read name="status" file="name"` |
| Move file | `obsidian vault="iLearn" move file="name" to="folder"` |
| List folders | `obsidian vault="iLearn" folders` |
| Search notes | `obsidian vault="iLearn" search query="term"` |
| List all files | `obsidian vault="iLearn" files` |

---

## Prerequisites

- Obsidian installed (agent auto-launches, no manual start needed)
- Vault exists at path specified by `C:\Users\Homan\iLearn`
- Vault contains folder specified by `waitTolearn`

## Edge Cases

| Situation | Handling |
|-----------|----------|
| waitTolearn is empty | Inform user no pending notes |
| Question cannot identify any knowledge points | Ask user "你想学什么主题？" and wait for clarification |
| Specified/identified knowledge point note does not exist | After dedup search confirms absence, create with template, proceed to learning |
| Dedup hits existing note in waitTolearn | Mark "复习", open old note to continue learning, do NOT create new |
| Dedup hits existing done note in domain folder | Ask user "之前已学过（done），要复习还是跳过？" → review: continue; skip: remove from queue |
| Obsidian not running | Auto-launch via `obsidian://open?vault=iLearn`, poll until ready |
| Auto-launch fails | Tell user to manually open Obsidian |
| Multi-concept session paused mid-way | Completed concepts: write summary + set status. Uncompleted (≥2 dialogue rounds): partial S summary + half. Uncompleted (0-1 rounds): leave notyet empty template. Write `pending_concepts` + `session_topic` to anchor note frontmatter. |
| Session resume: next `/ttl <topic>` detects `pending_concepts` | Ask user "检测到上次未完成的学习（剩余：...），要继续吗？" → yes: load pending list, skip extraction → no: clear pending_concepts, normal extraction |
| Dialogue ≥ 2 rounds but no end signal when paused | Write partial S-scale summary, set status to half (Fix 4) |
| Scale escalation across sessions (one topic reaches ≥ 4 concepts) | Upgrade to M/L template, BUT first extract existing diary entries into 学习历程 section — do NOT discard history |
| L-scale note: TOC links don't jump | Must use `[[#heading|display]]` wikilinks, not `[text](#anchor)` |
| Obsidian CLI move uses cached content (not filesystem changes) | After overwriting via filesystem, use direct file write + delete old path; verify with Read tool |
| S-scale note status not updating after append | MUST call `property:set` after append to update status (P0-1 fix) |
| Duplicate `---` appears in note after property:set | Caused by calling `property:set` after Write tool has written frontmatter. Fix: in M/L mode, write status directly in frontmatter content; NEVER call property:set after Write. In S mode (append), property:set is safe. See §4h. |
| Session has ≥ 4 knowledge points completed | Create one M-scale session summary note, status done, move to domain folder (Blocker 1) |

## Red Flags

- After every knowledge point completes, **MUST** write its summary immediately (per-concept S template append) — do NOT wait for entire session to end
- When a session covers ≥ 4 knowledge points, **MUST** create one M-scale session summary note in addition to per-concept notes
- For L-scale notes, TOC links **MUST** use `[[#heading|display]]` wikilink format — **NEVER** use markdown `[text](#anchor)` as Obsidian does not support standard anchor links for in-note navigation
- When scale escalates across sessions (e.g. S→M, M→L), **MUST** extract existing diary entries and merge into 学习历程 section — **NEVER** overwrite and discard history
- After every session, **MUST** check and establish knowledge relationship wikilinks, including intra-batch links between all knowledge points from the same session
- Status update **MUST** be auto-determined by agent when confidence is high; when confidence is low (mixed dialogue signals), **MUST** ask user for confirmation
- `done` status **MUST** trigger move to domain folder (batch move for all done notes from session)
- **User only participates in dialogue; never ask user to operate files or set status manually** (except low-confidence status confirmation)
- All Obsidian CLI commands **MUST** include `vault="iLearn"`
- `/ttl <topic or question>` with an argument **MUST** parse the input, identify knowledge points, confirm the list with user, then learn each in sequence — **NEVER** directly target a single note without extraction
- Summary **MUST** be a paraphrased knowledge card, not a dialogue transcript
- **All user-facing output, dialogue, and notes MUST be in Simplified Chinese.** Technical terms may stay in English but explanations must be in Chinese.
- **property:set usage: ONLY allowed after S-template append. NEVER after M/L Write overwrite.** See §4h for the complete rule.
- **Frontmatter MUST have a blank line between closing `---` and the content below** (e.g. `---\n\n# Title`). Without the blank line, Obsidian may not parse frontmatter correctly.
- **Tags in frontmatter MUST use YAML list format** (`tags:\n  - java\n  - build`), not inline bracket notation (`tags: [java, build]`).
- When user signals pause/stop ("先不学了" etc.), **MUST** first ask "要先总结当前学习进度，下次再继续吗？" before taking any action. Never auto-skip the confirmation.
- When dedup search hits an existing note, **MUST** open the old note for review — **NEVER** create a duplicate.
- When a session is paused with remaining knowledge points, **MUST** write `pending_concepts` + `session_topic` to the anchor note frontmatter to support resume next time.
- "End signals" ("了解了"/"懂了"/"明白了") mean current knowledge point is complete, NOT session over — **MUST** ask "要继续下一个吗？" and only end session when no points remain.

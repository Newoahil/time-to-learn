# time-to-learn

An interactive learning skill for AI coding assistants that turns your Obsidian vault into a conversation-driven knowledge base. The agent handles everything — note selection, explanation, dialogue, summary writing, status tracking, file organization, and knowledge graph maintenance. You just talk and learn.

## Features

- **Ask in natural language** — `/ttl <question>` accepts a full question. The agent extracts every knowledge point (including implicit ones), confirms the list with you, then teaches them one by one
- **Multi-concept sessions** — One question like *"What's a policy black swan, and what about support and resistance levels?"* becomes three ordered knowledge points, each with its own note
- **Concept-by-concept flow** — Saying "了解了" advances to the next knowledge point instead of ending the whole session; the session only ends when no points remain
- **Immediate note-writing** — Each knowledge point gets its note written the moment it's completed, so pausing never loses finished work
- **Dedup-aware** — Existing notes are detected before creating new ones; the agent reopens old notes to continue learning
- **Auto-status tracking** — Notes move through `notyet → half → done`, auto-determined by dialogue quality (the agent asks you only when confidence is low)
- **Per-concept + session summary** — Every knowledge point uses a diary-style note; sessions covering 4+ concepts also get one sectioned session-summary note

- **Knowledge graph** — Auto-discovers and creates bidirectional wikilinks between related notes, including cross-links between all concepts from the same session
- **Auto-file-organization** — `done` notes automatically move to the right domain folder
- **Resumable sessions** — Pausing mid-way stores the remaining concepts; next `/ttl <topic>` offers to continue from where you left off

## Installation

Place the `time-to-learn` folder in your skills directory (location varies by platform — see your AI coding tool's skill documentation):

```
~/.config/<tool>/skills/time-to-learn/SKILL.md
```

Configure the skill by editing the variables at the top of `SKILL.md`:

| Variable | Description | Example |
|----------|-------------|---------|
| `VAULT_PATH` | Local path to Obsidian vault | `~/Documents/Notes` |
| `VAULT_NAME` | Vault name (for CLI `vault=` param) | `Notes` |
| `LEARN_FOLDER` | Folder for pending concepts | `waitTolearn` |

Ensure you have the `obsidian-cli` skill installed and Obsidian running (skill auto-launches it).

## Usage

| Command | Behavior |
|---------|----------|
| `/ttl` | Pick a random concept from `waitTolearn`, prioritizing `half` status |
| `/ttl <topic or question>` | Parse the input, identify knowledge points (including implicit ones), confirm the list, then learn each in sequence |

Example:

```
/ttl 这个政策黑天鹅是什么意思，支撑位和压力位呢？
→ Identifies 3 knowledge points: 支撑位, 压力位, 政策黑天鹅
→ Orders them by dependency, confirms with you
→ Teaches each, writes a note per concept, then reports
```

## How It Works

```
User types /ttl <topic or question>
    │
    ▼
Stage 0: Auto-launch Obsidian if needed
    │
    ▼
Stage 1: Parse input → extract knowledge points → standardize names →
         order by dependency → dedup against existing notes → confirm list
         (no-argument /ttl still just picks a random pending note)
    │
    ▼
For each confirmed knowledge point (loop):
    ├─ Stage 2: Read/create note, explain concept (your knowledge)
    ├─ Stage 3: Interactive dialogue (correct errors, answer questions)
    │           "了解了" → ask "continue to next?" → advance or end session
    ├─ Stage 4: Write per-concept summary immediately (status auto-determined)
    ├─ Stage 5: Update status (half/done) → move if done
    └─ Stage 6: Build knowledge graph (wikilinks, including intra-session)
    │
    ▼
Session end: if 4+ concepts covered, create a sectioned session-summary note
    │
    ▼
Stage 7: Completion report (all concepts, statuses, note paths)
```

## Status Model

| Status | Meaning | Location | Next /ttl priority |
|--------|---------|----------|-------------------|
| `notyet` | Not yet learned | `waitTolearn/` | Low |
| `half` | Partially mastered | `waitTolearn/` | **Highest** |
| `done` | Fully mastered | Domain folder | Not selected |

## Requirements

- An AI coding assistant with skill support (e.g. OpenCode, Claude Code, Copilot CLI)
- Obsidian (auto-launched via `obsidian://open` protocol)
- `obsidian-cli` skill installed

## Edge Cases

- **Obsidian not running**: Auto-launches, polls until ready (15s timeout)
- **waitTolearn empty**: Informs user, no crash
- **Question has no clear knowledge points**: Asks what you want to learn instead of guessing
- **Concept already has a note**: Detected during dedup; reopens the old note to continue instead of creating a duplicate
- **Concept already `done`**: Asks whether to review or skip
- **Scale escalation**: When one topic accumulates 4+ concepts across sessions, the note upgrades to a sectioned/structured template — old diary entries are merged into a "学习历程" section, never discarded
- **Obsidian CLI caching**: Direct filesystem writes used when CLI cache is stale
- **User pauses mid-dialogue** ("先不学了", "下次再学"): Asks to save progress → completed concepts are already saved; in-progress concept saved as `half`; remaining concepts stored in `pending_concepts` frontmatter for resume next time

## Governance

This repository is paused. Governance is intentionally minimal and documentation-only:

- **Architecture decisions** — [`docs/adr/README.md`](docs/adr/README.md) is the ADR index and conventions. It currently records no ADRs; historical design notes stay in `plan.md` and `SKILL.md` and are not retroactively converted.
- **Repository wiki** — the OpenWiki homepage lives in [`openwiki/index.md`](openwiki/index.md), with navigation in [`openwiki/quickstart.md`](openwiki/quickstart.md).
- **Verification** — there is no CI. Documentation-only changes are checked locally (whitespace, relative links, changed-file scope) as described in the ADR index.

## License

MIT

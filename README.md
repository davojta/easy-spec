# Easy Spec - Claude Code Plugin & Marketplace

Size a change and write only the spec docs that fit it.

## 📦 Installation

### Option 1: Install from this marketplace

```bash
# Add this marketplace
/plugin marketplace add dzianis/easy-spec

# Install the easy-spec plugin
/plugin install easy-spec@dzianis/easy-spec
```

### Option 2: Install directly

```bash
# Install the plugin directly from GitHub
/plugin install https://github.com/dzianis/easy-spec
```


## 🚀 Usage

```bash
/easy-spec:spec path/to/task/input.md           # skill picks the tier
/easy-spec:spec smol path/to/task/input.md      # force a tier
/easy-spec:spec Add retry to S3 downloader      # free text → docs/tasks/<date>-<slug>/
```

## 🧭 `/easy-spec:spec` - Size-Based Spec

Reads the code the change touches, picks a tier, states why, then writes only the docs that tier needs.

| Tier | Files | Modules | Risk | Output |
|------|-------|---------|------|--------|
| simple | 1–7 | 1 | none / minimal | plan mode, no docs |
| smol | 8–15 | 1–3 | slight | `design.md` |
| medium | 15–30 | 3–7 | medium | `input.md` → `proposal.md` → `design.md` (1–2 HITL) |
| big | 30+ | 7+ | high | `input.md` → `research.md` → `proposal.md` → `design.md` (3–5 HITL) → `tasks.md` + `validation.md` |

- **Where docs go**: next to the given `input.md`, or `docs/tasks/<YYYY-MM-DD>-<slug>/` for free text.
- **Proposal gate**: medium and big stop after `proposal.md`: a short summary with unclear or risky points highlighted, then `AskUserQuestion` for the direction and each open decision. Answers go back into `proposal.md`.
- **Success check**: every spec names how we know it worked (test, command, or number to beat) and what must not change. If success is a number to beat, the approach stays open.
- **HITL markers**: points where a human must check before work continues. `validation.md` has exact commands and expected results per marker.
- **Delegation markers** in `tasks.md`: `[low-dev]` haiku, `[mid-dev]` sonnet, `[high-dev]` opus; `[P]` for parallel tasks.
- **Design**: follows the project's own rules first (`CLAUDE.md`, `AGENTS.md`, `ARCHITECTURE.md`). Otherwise KISS, understandable at 3 AM during an incident. Each complex part (layer, pattern, cache, new dependency) needs a `Why complex` line tied to a real use case; `design.md` lists them in a complexity budget table.
- **Style**: laconic, plain language (common words, short sentences, terms explained once), real file paths and types; facts marked ✅ verified / ⚠️ assumption / ❌ unknown.
- Templates: `easy-spec/skills/spec/templates/`.

## ⚙️ Running tasks (big tier)

No separate command. Ask Claude to "execute tasks.md in path/to/task/": `tasks.md` carries its own format legend (agent markers, `[P]`, `HITL-n` stops), and each HITL check is in `validation.md`.

## 📂 Examples

`examples/format-book/refactoring/`: an older doc set (`research → spec → plan → tasks`), written before the tiered skill.

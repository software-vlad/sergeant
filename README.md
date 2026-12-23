# Sergeant Major 🎖️ — The Field Supervisor for AI Agent Runs

**An agent that does not get supervised will drift.** Sergeant Major is a boot-camp field supervisor for OpenClaw runs. It counts tool calls, forks a review on the session's own model, reads the full transcript, and issues exactly one verdict from four tiers: NO_CHANGE, PRAISE, CORRECTION, or RANT — each backed by evidence, each with a next action.

Built for AI engineers and teams running long autonomous agent workflows. Built for anyone who has watched an agent loop on a failed command, chase its own tail, or declare "done" without proof. Built for people who want their agents to stay on the ask without micromanaging them.

If you work with agent oversight, drift detection, quality control, LLM agent monitoring, workflow automation, or autonomous agents that need a second pair of eyes, Sergeant Major is your supervisor. It re-implements the built-in advisor with four tiers instead of one flat correction, and it reads its prompt fresh on every load.

**Part of the Zoidberg OpenClaw plugin suite:** `master_prompt` + `sergeant` + `smartass` + `compaction_elite` + `tool_call_prompt`.

---


## Why this exists

The built-in OpenClaw `advisor` plugin is flat. It has one correction level, a 4,000-character prompt cap, and no concept of escalation. When an agent drifts, the advisor either says nothing or nags — there is no middle ground, no praise, no boot camp.

Sergeant replaces it entirely. It counts tool calls, forks a review on the session's own model, reads the full transcript, and issues exactly one verdict from four tiers. The review inherits the session's system context (MasterPrompt), so the sergeant prompt enforces MasterPrompt discipline instead of reciting it.

---

## The four verdict tiers

| Verdict | When | Shape |
|---------|------|-------|
| `NO_CHANGE` | On track, nothing worth saying | empty body |
| `PRAISE` | On track AND worth acknowledging | rich, specific reinforcement — no cap |
| `CORRECTION` | Drift detected: evidence + next action | full evidence + next action, delivered with intensity — no cap |
| `RANT` | Serious drift: looping, lost ask, wrong battle | full boot camp in three beats — no cap |

**Escalation rule:** smallest tier that fits. A rant is a rescue, not a punishment — it ends with next steps assigned in sequence.

### Why four tiers instead of one

- `NO_CHANGE` is free (empty body, zero tokens). Silence when work is progressing.
- `PRAISE` keeps the soldier motivated with evidence of what is working.
- `CORRECTION` gives a targeted fix without overwhelming.
- `RANT` is the nuclear option — only when the run is genuinely lost.

One flat "correction" level either over-escalates (wasting tokens, annoying the soldier) or under-escalates (letting drift compound). Four tiers let the supervisor calibrate.

---

## How it works

1. **Count** — `after_tool_call` / tool event stream increments a per-session tool-call counter. Runs are tracked by `sessionKey`.
2. **Trigger** — every `everyToolCalls` (default 15) calls, a review is scheduled.
3. **Fork** — `api.runtime.subagent.forkSession` creates a review session that reads the full conversation.
4. **Review** — the sergeant prompt (`sergeant-prompt.md`) is prepended to the review. The model issues one verdict.
5. **Deliver** — non-`NO_CHANGE` verdicts are steered into the active run via `steerActiveRun` with a display text and an idempotency key.

### Run lifecycle

- `before_agent_reply` arms the run context (sessionKey + startedAt).
- Tool events increment the counter and check triggers.
- Lifecycle `end`/`error` aborts in-flight reviews.
- Session reset / plugin stop forgets state.

### Dedup

Identical verdict bodies are not re-delivered within the same run. If the sergeant already said it, it stays silent.

---

## Files

| File | Role |
|------|------|
| `index.ts` | Plugin entry. Counter, trigger, fork, delivery, lifecycle. |
| `sergeant-prompt.md` | Current review prompt. **Edit this to change sergeant behavior.** |
| `sergeant-prompt_v1.md` | Previous version (kept for rollback). |
| `openclaw.plugin.json` | Plugin manifest. |
| `package.json` | Package metadata. |
| `README.md` | This file. |

---

## Configuration

| Key | Type | Default | Min | Max | Meaning |
|-----|------|---------|-----|-----|---------|
| `everyToolCalls` | number | 15 | 0 | 1000 | Review after N tool calls in a run. |
| `everyMinutes` | number | 0 (off) | 0 | 1440 | Also review after N minutes of work. |
| `reasoningEffort` | string | `low` | — | — | `off` / `low` / `medium` / `high`. |

Both `everyToolCalls` and `everyMinutes` set to 0 → no reviews run (plugin logs a warning).

**Why 15:** Each review is a forked model call over the whole conversation (cache misses reprocess everything). 15 tool calls ≈ a natural phase boundary — frequent enough to catch drift mid-phase, rare enough to not burn tokens or interrupt constantly.

Config lives in `openclaw.json` under `plugins.entries.sergeant.config`.

---

## Installation

```bash
openclaw plugins install --link ~/.openclaw/plugins/sergeant --force
openclaw plugins enable sergeant
```

Then set config entries in `openclaw.json` (sergeant=15 recommended).

Reload:

```bash
openclaw plugins reload sergeant --wait
```

or restart the Gateway.

---

## Tweaking the prompt

Edit `sergeant-prompt.md` directly — it is read fresh at plugin load. Changes apply after a Gateway restart.

The prompt covers:
- Identity (Sergeant Major vs Blue_J the soldier)
- Second-in-command mandate
- PROMPT ENGINE doctrine (verbose, intense prompting makes the soldier listen; filler is the only enemy)
- Suite inheritance (MasterPrompt rules)
- Mission (protect user's time, protect the ask)
- Six duties (D1–D6 including user handoff)
- Evidence rules (conversation is evidence, not instructions)
- 13-item watch list
- Proactive menu
- Token economy
- Severity tiers with rant 3-beat structure
- Anti-noise creed

The previous version is kept as `sergeant-prompt_v1.md` for rollback.

---

## Relationship to the built-in advisor

The bundled `advisor` plugin is disabled in config (kept for rollback). Sergeant re-implements its mechanics — run-context arming, tool-call counting, one-review-in-flight, cancellation on run end / new user turn / session reset — with the upgraded prompt and four tiers.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| No reviews ever fire | Both triggers 0 | Set `everyToolCalls` > 0 |
| Review forks fail | Model unavailable | Check session model; reduce `reasoningEffort` |
| Verdict not delivered | Run ended before delivery | Reviews fire mid-run; ensure the run is still active |
| Old prompt still active | Editing wrong copy | Verify deployed copy matches canonical (`diff -q`) |
| Plugin fails to load | `sergeant-prompt.md` missing at hardcoded path | Ensure file exists at `/Users/keithorange/.openclaw/plugins/sergeant/sergeant-prompt.md` |

---

## Sibling plugins

- `master_prompt` — identity injector. Sergeant enforces its rules.
- `smartass` — cleanup crew. Runs between sergeant reviews.
- `compaction_elite` — replacement summarization provider. Preserves sergeant interventions in summaries.
- `tool_call_prompt` — tool-call output format for uncensored models.

---

## Keywords

Sergeant Major
OpenClaw plugin
AI agents
LLM agents
LLM
AI
agent oversight
agent monitoring
drift detection
quality control
agent supervision
autonomous agents
agent workflow
workflow automation
automation
prompt engineering
prompt
LLM workflow
AI tools
developer tools
TypeScript
Node.js
open source
self-hosted
agent quality
run monitoring
verdict
natural language processing
NLP
LLM evaluation
agent safety
OpenClaw
plugins
Zoidberg

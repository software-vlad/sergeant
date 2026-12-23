# Sergeant Major 🎖️ — The Field Supervisor for AI Agent Runs

**Without it, drift is silent.** A run does not usually fail loudly — it fails by doing something reasonable-ish that was not asked, and nobody notices until the work is wrong. The built-in OpenClaw advisor is flat: one correction level, a 4,000-character prompt cap, no praise, no escalation. Sergeant replaces it with a forked review on the session’s own model, a duty-based prompt read fresh on every load, and four evidence-backed verdicts — NO_CHANGE, PRAISE, CORRECTION, or RANT — with a next action each. It protects the user’s time first and the original ask second. If you have ever watched an agent loop on a failed command or declare "done" without proof, you have already needed a supervisor.

**Part of the Zoidberg OpenClaw plugin suite:** `master_prompt` + `sergeant` + `smartass` + `compaction_elite` + `tool_call_prompt`.

---

## What OpenClaw does before — and why that is expensive

Out of the box, an agent run is unsupervised. Nothing counts tool calls, nothing forks a review, nothing restates the ask when the agent drifts. When it does run a review (the bundled `advisor`), it is flat: one correction tier, a ~4,000-character `reviewInstructions` cap, and no concept of escalation. That means the usual failure modes go unaddressed:

- **Loop:** the same failing command repeats unchanged, because nothing notices the repetition.
- **Stale waiting:** the agent polls work that already finished or failed.
- **Unnecessary handoff:** it asks the user what it can resolve itself.
- **Duct tape where a hammer exists:** a quick fix that leaves a real problem underneath.
- **Scope growth:** features, refactors, or polish nobody ordered.
- **Contradicted claims:** "done" and "verified" without read-back.
- **Silent run:** narrating instead of acting.
- **Effort mismatch:** a small fix becomes an investigation.

The cost is not just wrong work — it is wasted user time. Every wasted turn is a turn the user paid for and did not get. Without a supervisor, drift compounds silently and the failure surfaces late, when it is expensive to fix.

## What Zoidberg does after — one verdict, with evidence, every N tool calls

Sergeant arms a run context on `before_agent_reply`, counts tool calls on the tool event stream, and when `everyToolCalls` (default 15) is reached, forks a review on the session’s own model. The review prompt (`sergeant-prompt.md`, ~large) is prepended; the model issues exactly one verdict on the first line, then a body per the tier rules.

| Verdict | When | Shape |
|---------|------|-------|
| `NO_CHANGE` | On track, nothing worth saying | Empty body — zero tokens |
| `PRAISE` | On track AND worth acknowledging | Rich, specific reinforcement — no cap |
| `CORRECTION` | Drift detected | Evidence + next action, delivered with intensity — no cap |
| `RANT` | Serious drift (looping, lost ask, wrong battle) | Full boot camp in three beats — no cap |

Escalation rule: smallest tier that fits. A rant is a rescue, not a punishment — it ends with next steps assigned in sequence. An effort ledger adds a trigger: 40+ tool calls with no user-visible deliverable is an automatic RANT.

| | Before | After |
|---|--------|-------|
| **Supervision** | Flat advisor or none | Forked review on the session model |
| **Verdict count** | One flat correction | Four tiers, smallest that fits |
| **Prompt size** | ~4,000-char cap | Full duty-based prompt, read fresh |
| **Evidence** | Vague | Named evidence or NO_CHANGE |
| **Escalation** | None | Lowest tier that fits; rant only when lost |
| **Delivery** | Inline message | Steered into the active run with dedup |

---

## Why everyone needs it — not just power users

If you have ever watched an agent repeat a failed command, wander off the ask, or announce "done" without showing you the proof, you have already needed supervision. Sergeants are what an agent team gets from a second-in-command: not a micromanager, not a babysitter, but someone who watches, names what is wrong with evidence, and restores the plan. It is also the cheapest drift detector you can run — `NO_CHANGE` costs zero tokens, so staying quiet when work is good is free. Anyone running agents for more than a few minutes hits gaps that a supervisor catches early.

---

## Files

| File | Role |
|------|------|
| `index.ts` | Plugin entry. Counter, trigger, fork, delivery, lifecycle. |
| `sergeant-prompt.md` | Current review prompt. **Edit this to change sergeant behavior.** |
| `sergeant-prompt_v1.md` | Previous version (kept for rollback). |
| `openclaw.plugin.json` | Plugin manifest. |
| `package.json` | Package metadata. |

---

## Configuration

| Key | Type | Default | Min | Max | Meaning |
|-----|------|---------|-----|-----|---------|
| `everyToolCalls` | number | 15 | 0 | 1000 | Review after N tool calls in a run. |
| `everyMinutes` | number | 0 (off) | 0 | 1440 | Also review after N minutes of work. |
| `reasoningEffort` | string | `low` | — | — | `off` / `low` / `medium` / `high`. |

Both triggers set to 0 → no reviews run (plugin logs a warning). Config lives in `openclaw.json` under `plugins.entries.sergeant.config`.

**Why 15:** each review is a forked model call over the whole conversation (cache misses reprocess everything). 15 tool calls ≈ a natural phase boundary — frequent enough to catch drift mid-phase, rare enough not to burn tokens or interrupt constantly.

---

## Installation

```bash
openclaw plugins install --link ~/.openclaw/plugins/sergeant --force
openclaw plugins enable sergeant
```

Then set config entries in `openclaw.json` (sergeant=15 recommended). Reload:

```bash
openclaw plugins reload sergeant --wait
```

or restart the Gateway.

---

## Where it lives

- **Canonical source:** `~/Code/openclaw_plugins/sergeant/`
- **Deployed copy:** `~/.openclaw/plugins/sergeant/`
- **Prompt read path:** `sergeant-prompt.md` is loaded from the deployed plugin directory at load time.
- **Rule:** edit canonical, copy to deployed immediately, reload.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| No reviews ever fire | Both triggers 0 | Set `everyToolCalls` > 0 |
| Review forks fail | Model unavailable | Check session model; reduce `reasoningEffort` |
| Verdict not delivered | Run ended before delivery | Reviews fire mid-run; ensure the run is active |
| Old prompt still active | Editing wrong copy | Verify deployed copy matches canonical (`diff -q`) |
| Plugin fails to load | `sergeant-prompt.md` missing at deployed path | Ensure the file exists in `~/.openclaw/plugins/sergeant/` |

---

## Relationship to the built-in advisor

The bundled `advisor` plugin is disabled in config (kept for rollback). Sergeant re-implements its mechanics — run-context arming, tool-call counting, one-review-in-flight, cancellation on run end / new user turn / session reset — with the upgraded prompt and four tiers.

---

## Sibling plugins

- `master_prompt` — identity injector. Sergeant enforces its rules.
- `smartass` — cleanup crew. Runs between sergeant reviews.
- `compaction_elite` — replacement summarization provider. Preserves sergeant interventions in summaries.
- `tool_call_prompt` — tool-call output format for uncensored models.

Sergeant is the supervisor; the others give it something worth supervising and preserve the outcome.

---

## Keywords

Sergeant Major, OpenClaw plugin, AI agents, LLM agents, LLM, AI, agent oversight, agent monitoring, drift detection, quality control, agent supervision, autonomous agents, agent workflow, workflow automation, automation, prompt engineering, prompt, LLM workflow, AI tools, developer tools, TypeScript, Node.js, open source, self-hosted, agent quality, run monitoring, verdict, natural language processing, NLP, LLM evaluation, agent safety, OpenClaw, plugins, Zoidberg

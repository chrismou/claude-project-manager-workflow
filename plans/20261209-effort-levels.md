# Technical Design Doc — Effort levels (`--low` / default / `--high` / `--max`) replace `--complex`

Date: 2026-12-09
Status: **Ready for implementation** — all clarifications resolved
Revision: 2 (records the user's answers to Q1-Q3 and confirms assumptions A2-A5; see §0)

**Branch base:** `main` at `97eb86e` (fetch/pull first — see §5.9)
**Branch name:** `feature/effort-levels` (no ticket id; new feature — per global branch rules)
**Version:** `0.4.0` → `0.5.0` (minor)
**PR:** https://github.com/chrismou/claude-project-manager-workflow/pull/8

---

## 0. Decisions incorporated in this revision

The three questions raised in Revision 1 were answered by the user. Recorded here so the rationale is
not lost:

| # | Question | Decision |
| --- | --- | --- |
| Q1 | QA fails again on the same issue after the escalated coder fix | **(a) Stay escalated** on each following fix call until QA stops reporting that issue, then return the coder to `LEVEL`. Implemented in §4.3 / §5.4. |
| Q2 | Documenter effort | **(a) `effort: medium`** in `agents/documenter.md` frontmatter. Implemented in §5.1. |
| Q3 | Generic "deeper / more thorough" gate feedback with no level named | **(a) Move up one level**, capped at `max`. Implemented in §5.6. |

The user raised no objection to the stated assumptions, which stand as written in §10: historical
CHANGELOG entries are not reworded (A5); escalation is triggered by QA failures only (A2); the default
level prints no announcement (A3); naming a lower level at a gate moves the level down (A4).

---

## 1. The request

Replace the all-or-nothing `--complex` flag with four effort levels. Each level sets **both** the
model and the reasoning effort for every agent.

| Agent | `--low` | default (no flag) | `--high` | `--max` (alias `--complex`) |
| --- | --- | --- | --- | --- |
| architect | sonnet / high | opus / high | fable / high | fable / high |
| coder | sonnet / medium | sonnet / high | opus / medium | opus / high |
| qa-tester | sonnet / high | opus / medium | opus / high | fable / high |
| reviewer | sonnet / medium | sonnet / high | sonnet / high | opus / high |
| documenter | haiku 5.5 | haiku 5.5 | haiku 5.5 | haiku 5.5 |

Plus: an escalate-on-failure rule for the coder, Fable failure handling extended to every Fable
call, verification of how effort is actually applied, docs, and a minor version bump.

Rationale (from the request, for the README/CHANGELOG): Sonnet 5.5 at medium drops ~7 points on
SWE-bench Pro and ~15 on an internal agentic-coding benchmark vs high, so default coder/reviewer stay
at Sonnet high. Opus 5.5 at medium beats Sonnet 5.5 at high by ~5-9 points for ~2-2.5x the cost.
Re-running only failures at higher effort matched or beat running everything higher, for less cost
— the basis of the escalate-on-failure rule.

---

## 2. Model IDs and effort values (verified)

| Model | Full ID (frontmatter) | Alias (per-call) | Evidence |
| --- | --- | --- | --- |
| Opus 5.5 | `claude-opus-5-5` | `opus` | This architect's transcript: `claude-opus-5-5` |
| Sonnet 5.5 | `claude-sonnet-5-5` | `sonnet` | Probe (§3.4): alias `sonnet` resolved to `claude-sonnet-5-5` |
| Haiku 5.5 | `claude-haiku-5-5` | `haiku` | Built-in `web-fetch` subagent in this session ran on `claude-haiku-5-5` |
| Fable 5.2 | `claude-fable-5-2` | `fable` | Parent session transcript: `claude-fable-5-2` |

Effort values accepted by both frontmatter and the Agent tool: `low`, `medium`, `high`, `xhigh`,
`max` (frontmatter also accepts an integer). API defaults (from the session brief): Sonnet 5.5 high,
Opus 5.5 medium, Fable 5.2 high, Haiku 5.5 medium. **Claude Code does not fall back to the API
default for subagents** — see §3.3.

---

## 3. Harness findings — how Claude Code applies effort to subagents

Current install: Claude Code **2.1.340** (`/home/mou/.local/share/claude/versions/2.1.340`). That
bundle is Bun-bytecode-compiled, so its logic is not readable as JS; only its string table is.
**2.1.337** (same directory) still ships readable JS, so the logic below was read from 2.1.337 and
then cross-checked against 2.1.340 by confirming every load-bearing string/identifier is still
present (`has invalid effort`, `which is ignored for plugin agents`, `CLAUDE_CODE_SUBAGENT_EFFORT`,
`CLAUDE_CODE_EFFORT_LEVEL`, `tengu_harmonic_riddle`, `effort_param`, `subagent_effort`,
`Ignored for subagent_type: "fork"`, `subagent_model_bills_credits_unasked`) and by a live probe on
2.1.340 (§3.4).

### 3.1 Frontmatter `effort` IS supported for plugin agents

The plugin-agent loader (2.1.337) reads it explicitly:

```js
let I=o.effort, x=I!==void 0?Lne(I):void 0;
if(I!==void 0&&x===void 0) t(`Plugin agent file ${e} has invalid effort '${I}'. Valid options: ${el.join(", ")} or an integer`);
...
...x!==void 0&&{effort:x}
```

The keys that **are** ignored for plugin agents are a separate, explicit list:
`["permissionMode","hooks","mcpServers"]` and `["initialPrompt","observer","observerMessage","observeSubagents"]`.
`effort` is not on either list. The frontmatter schema description in 2.1.340 reads:
*"Thinking effort: `low`, `medium`, `high`, `max`, or an integer."* An invalid value logs a warning
and is **dropped silently at runtime** (agent still loads) — a typo would be another silent failure.

### 3.2 Per-call `effort` overrides the definition's effort

In the Agent tool's call path (2.1.337):

```js
{effort:xe}=o                                       // per-call param
nt = xe==="lower"||xe==="higher" ? void 0 : xe      // absolute level
if(!W && nt!==void 0) g={...g, effort:nt};          // W = fork; g = agent definition
```

So a per-call absolute effort **replaces** the frontmatter `effort` for that one spawn (ignored only
for `subagent_type: "fork"`). A per-call `model` does **not** clear frontmatter `effort` — the two are
independent, so passing only `model` keeps the frontmatter effort. This is what makes "only pass
what differs from the agent's default" (requirement 2) work per parameter, not per agent.

Two schema conditions matter:

- The `effort` parameter is **removed from the Agent tool schema entirely** when
  `CLAUDE_CODE_EFFORT_LEVEL` is set (`return VE()!==void 0?_.omit({effort:!0}):_`).
- The `model` parameter is removed when `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` is set (pre-existing).
- Relative `"lower"`/`"higher"` values exist but are feature-gated (`Xnn()`); **do not use them** —
  the levels need absolute values anyway.

### 3.3 What effort a subagent gets — the full resolution chain

`HBr()` computes `subagentEffort = C3(model, sessionEffortForModel, def.effort ?? parentEffortLayer)`,
which goes through `Ak()`. Effective precedence, highest first:

1. A model-locked effort (`kue()` — model-mix lock), if any.
2. `CLAUDE_CODE_EFFORT_LEVEL` env var (or an internal override `Hxe()`). **Beats everything,
   including frontmatter and per-call.**
3. The agent definition's `effort` — i.e. **frontmatter, or the per-call override** that replaced it
   (§3.2). Falls back to an inherited parent "effort" permission layer only if the definition has none.
4. The user's session effort for that model (`/effort` / settings), only when the subagent's model
   matches the parent's effort model family; otherwise the settings per-model table.
5. The model's default (`bzn()`: org/server `default_effort`, flags, model metadata).
6. Hard fallback **`"high"`** (`Eue(...) ?? "high"`) for any effort-capable model.

Then clamps: capped by settings/org effort cap; `max` → `high` and `xhigh` → `high` on models that
do not support them.

Extra behaviour **only when the definition has no `effort`**:
- `CLAUDE_CODE_SUBAGENT_EFFORT` env var supplies a default (`tia()`).
- A server feature flag (`tengu_harmonic_riddle` / `CLAUDE_CODE_HARMONIC_RIDDLE`) can **step the
  subagent's effort down** below the session's.

**Answer to "what happens when neither is set":** it is *not* the API default. Empirically in this
session (§3.4) an Opus 5.5 plugin agent with no effort anywhere ran at **`high`** (Opus API default is
`medium`), while the parent session was on Fable 5.2 at `medium` — so it is not simply inherited
either. It is whatever the chain above resolves to, and can be shifted by flags. **Conclusion:
every agent's default effort must be pinned explicitly in frontmatter**, including the documenter.
This matters most for `qa-tester`, whose default-level effort (`medium`) differs from the observed
unset value (`high`).

### 3.4 Empirical evidence (transcript sidecars, Claude Code 2.1.340)

From `~/.claude/projects/-home-mou-dev-claude-claude-project-manager-workflow/a4fae7f4-.../subagents/`:

| Spawn | Frontmatter effort | Per-call | `.meta.json` | Recorded in `.jsonl` |
| --- | --- | --- | --- | --- |
| `chrismou-project-manager:architect` (this plan) | none | none | `"model":"claude-opus-5-5"` (no `effort` key) | `claude-opus-5-5` / **`high`** ×49 |
| built-in `web-fetch` | n/a | none | `"model":"claude-haiku-5-5"` | `claude-haiku-5-5` / `medium` |
| **Probe:** `chrismou-project-manager:qa-tester` | none | `model: sonnet`, `effort: low` | `"model":"sonnet","effort":"low","launchedOnNamedModel":true` | **`claude-sonnet-5-5` / `low`** (`perTurnEffort: "low"`) |
| Parent session | — | — | — | `claude-fable-5-2` / `medium` |

The probe proves, on the installed version and on a **plugin** agent, that the per-call `effort`
override takes effect, together with the `model` override. Not yet proven empirically: that
**frontmatter** `effort` takes effect on 2.1.340 (no agent in this repo has it yet; code-level only).
§7.3 check L1 closes that.

Useful for verification: 2.1.340's `.meta.json` now records the **requested** per-call `model` and
`effort`; the `.jsonl` records the **resolved** model (`.message.model`) and effort (`.effort`).

### 3.5 New Fable failure surface found

2.1.340 contains a spawn refusal `subagent_model_bills_credits_unasked`: *"This model bills usage
credits, and claude.ai asks about them only for this chat's own model. Start the agent on the chat's
model instead, or ask the person to switch this chat to that model first."* — followed by *"the agent
did not start"*. So a `model: fable` spawn can be refused outright when the orchestrating chat is not
itself on Fable and Fable bills credits. This is a Fable failure and must route through the existing
failure handling (§5.5). It is more likely now that QA also uses Fable at `--max`.

### 3.6 The `effort` parameter's guard text

The Agent tool's `effort` description: *"Set this ONLY when the user, or instructions such as
CLAUDE.md or a skill, explicitly ask that this agent or delegated work run at a specific effort
level, never on your own judgment."* The `model` description similarly says to name a costlier model
only when instructions ask for it. `commands/pm.md` (loaded as a skill) **is** that explicit
instruction. `pm.md` must say so plainly (§5.2) so the orchestrating model does not second-guess
the overrides.

---

## 4. Design

### 4.1 Split between frontmatter and per-call

- **Default level lives entirely in frontmatter**: pinned full model IDs plus explicit `effort`.
  A default-level run passes **no** `model` and **no** `effort` on any call.
- **Other levels are per-call overrides**, aliases only, and each parameter is passed only when it
  differs from that agent's frontmatter value.

### 4.2 Override matrix (what the orchestrator passes)

Derived mechanically from §1 against the frontmatter defaults in §5.1. `—` = pass nothing.

| Agent | `--low` | default | `--high` | `--max` |
| --- | --- | --- | --- | --- |
| architect | `model: sonnet` | — | `model: fable` | `model: fable` |
| coder | `effort: medium` | — | `model: opus`, `effort: medium` | `model: opus` |
| qa-tester | `model: sonnet`, `effort: high` | — | `effort: high` | `model: fable`, `effort: high` |
| reviewer | `effort: medium` | — | — | `model: opus` |
| documenter | — | — | — | — |

Notes the coder must not "simplify" away:
- `--max` coder passes `model: opus` only — `high` comes from frontmatter.
- `--low` coder and reviewer pass `effort` only — they stay on the **pinned** `claude-sonnet-5-5`.
- `--low` architect/QA use the `sonnet` alias, so they are not version-pinned (alias drift; §9).

### 4.3 Escalate-on-failure (coder only)

Columns in order: `low` → `default` → `high` → `max`. "Up one column" for the coder:

| Session level | Coder normally | Coder escalated |
| --- | --- | --- |
| `low` | `effort: medium` | — (default column: frontmatter Sonnet 5.5 / high) |
| default | — | `model: opus`, `effort: medium` |
| `high` | `model: opus`, `effort: medium` | `model: opus` (frontmatter `high`) |
| `max` | `model: opus` | `model: opus` — no change, nowhere to go |

Trigger: QA has failed twice on the same issue — i.e. a `QA_FAILED:` report contains an issue that
was also in the immediately preceding `QA_FAILED:` report the coder was asked to fix. The next coder
fix call runs escalated. QA, reviewer and architect are **not** escalated. The session level itself
does not change. Per Q1 (§0): the coder stays escalated on each following fix call until QA stops
reporting that issue, then returns to `LEVEL`.

This lives entirely in `pm.md`'s Phase 2, so `pm-auto` gets it for free (it invokes `pm` verbatim).
It needs no user interaction, so it does not block unattended runs. The escalated coder never uses
Fable, so it adds no new failure path.

### 4.4 Rejected alternatives

- **Relying on unset effort = API default.** False (§3.3); also exposed to the step-down flag.
- **Separate agent files per level.** 4× duplication of prompts; the per-call overrides are
  first-class and verified.
- **Relative `"higher"` effort for escalation.** Feature-gated and only moves effort, not model.

---

## 5. Affected files and changes

| File | Change |
| --- | --- |
| `agents/architect.md` | Add `effort: high` |
| `agents/coder.md` | Add `effort: high` |
| `agents/qa.md` | Add `effort: medium` |
| `agents/reviewer.md` | Add `effort: high` |
| `agents/documenter.md` | `model: claude-haiku-4-5-20251001` → `claude-haiku-5-5`; add `effort: medium` (Q2) |
| `commands/pm.md` | Replace "Mode selection" + "Complex-mode model overrides" with "Effort level selection" + override matrix; escalation rule in Phase 2; Fable failure handling generalised; GATE 1/2 runtime level changes; Fable 5 → Fable 5.2 |
| `commands/pm-auto.md` | ARM confirmation bullet and Pipeline note rewritten for levels; Fable 5 → Fable 5.2 |
| `README.md` | Usage examples; "Complex mode" section → "Effort levels" section; Agents table → levels table; verification note adds effort |
| `.claude-plugin/plugin.json` | `version` `0.4.0` → `0.5.0` |
| `CHANGELOG.md` | New `## [0.5.0]` — **documenter's job in Phase 3, not the coder's** (§5.8) |

Not changed: `hooks/*`, `.github/workflows/*`, existing `plans/*`. Agent **bodies** are unchanged —
agents must not learn which level they run at.

### 5.1 Agent frontmatter

Add `effort` directly under `model` in each file. Exact frontmatter blocks:

```yaml
# agents/architect.md
name: architect
description: Analyzes requirements and creates technical execution plans.
model: claude-opus-5-5
effort: high
```
```yaml
# agents/coder.md
name: coder
description: Executes technical implementation plans with high precision.
model: claude-sonnet-5-5
effort: high
```
```yaml
# agents/qa.md  (keep the existing tools list unchanged)
name: qa-tester
description: <unchanged>
model: claude-opus-5-5
effort: medium
tools:
  - Read
  - Grep
  - Glob
  - Bash
```
```yaml
# agents/reviewer.md
name: reviewer
description: Audits code for security, performance, and best practices.
model: claude-sonnet-5-5
effort: high
```
```yaml
# agents/documenter.md
name: documenter
description: Updates technical documentation and CHANGELOGs based on code changes.
model: claude-haiku-5-5
effort: medium        # Q2 decision (§0)
```

Values are lower-case, unquoted. Never write an alias (`opus`) or a dated suffix in frontmatter.

### 5.2 `commands/pm.md` — "Effort level selection" (replaces lines 8-46)

Replace the whole `## Mode selection` section, including `### Complex-mode model overrides`, with an
`## Effort level selection` section containing:

**Parsing** (same strictness as today):

1. `RAW` = "$ARGUMENTS" trimmed.
2. If `RAW` is exactly one of the tokens `--low`, `--high`, `--max`, `--complex`, or starts with one
   of them followed by whitespace: set `LEVEL` (`--complex` → `max`), and set `TASK` to `RAW` with
   that token removed and leading whitespace trimmed.
3. Otherwise `LEVEL = default`, `TASK = RAW`.

Rules to keep verbatim in spirit:
- First token only; later occurrences are task text.
- Exact, case-sensitive: `--High`, `-max`, `—max`, `--LOW` do not match.
- Plain words do not match: tasks starting "low", "high", "max" or "complex" (e.g. "high-priority
  fix for login", "max retries should be configurable") run at default with the word intact.
- Only one level token is consumed. If the **next** token of `TASK` is also one of the four level
  flags (e.g. `--high --max fix x`), do not guess: ask the user which level they meant.
- If `TASK` is empty after stripping, ask the user what the task is.
- `--complex` is a permanent alias of `--max` for backward compatibility.
- Use `TASK` everywhere, never raw "$ARGUMENTS" (unchanged).

**Announcement:** for any non-default level, state once before Phase 1 which level is active and
each agent's model/effort (the column from §1, with "Fable 5.2", "Opus 5.5", "Sonnet 5.5",
"Haiku 5.5"). If `--complex` was used, say it is an alias for `--max`. At default level print
nothing (preserves current behaviour).

**Override matrix:** the §4.2 table, plus these instructions:
- "These instructions are the explicit request for the per-call `model` and `effort` values below.
  Pass exactly what the table says — no more, no less — and never choose a model or effort on your
  own judgment."
- Pass only the parameters listed; `—` means pass neither, so the agent runs on its frontmatter
  (pinned model + effort).
- `LEVEL` is sticky for the session: applies to every call including clarification re-runs, fix and
  re-verification loops, and GATE loop-backs. It changes only via §5.6 runtime changes.
- The `documenter` never receives overrides.
- If the Agent tool exposes no `effort` parameter (happens when `CLAUDE_CODE_EFFORT_LEVEL` is set),
  say once that effort is pinned by the environment and continue with `model` overrides only. Same
  pattern if `model` is absent (`CLAUDE_CODE_SUBAGENT_MODEL_FORCE`).

### 5.3 `commands/pm.md` — Phase 1 / Phase 2 call sites

- Phase 1 ARCHITECT bullet (current line 60): replace the complex-mode sentence with "Apply the
  architect row of the override matrix for `LEVEL`."
- Phase 2 MODELS bullet (current line 109): "Apply the override matrix for `LEVEL` to every
  'coder', 'qa-tester' and 'reviewer' call, except where the escalation rule below changes the
  coder. FABLE FAILURE HANDLING applies to every call that passes `model: fable`."

### 5.4 `commands/pm.md` — Escalation rule (new, Phase 2, under the QA bullet)

Add after "If `QA_FAILED:` — call 'coder' to fix…":

- Keep a per-issue record of QA failures for the Implement phase (reset when a GATE 2 "No" loops back
  to Phase 1).
- An issue has "failed twice" when it appears in a `QA_FAILED:` report and also appeared in the
  immediately preceding `QA_FAILED:` report (the coder's fix did not resolve it). Judge sameness by
  substance (same defect, same location/behaviour), not exact wording.
- When that happens, run the **next** coder fix call one column up (§4.3 table — embed it in pm.md),
  and state once: "QA failed twice on [issue]; running the coder at [model / effort] for this fix."
  At `max`, state that the coder is already at the top level and run it unchanged.
- After escalation (Q1, §0): keep the coder escalated on every following fix call for as long as
  QA keeps reporting that issue. As soon as a QA run no longer reports it, return the coder to
  `LEVEL` and say so once. Escalation is one column up only — it never climbs further on repeats.
- If more than one escalated issue is open at once, the coder stays escalated while **any** of them is
  still reported (there is only one coder call per fix, so it cannot be split per issue).
- If an escalated issue disappears and later reappears, treat it as a new issue: it must fail twice
  again before re-escalating.
- Escalation never changes `LEVEL`, QA, the reviewer, or the architect, and applies to QA failures
  only — not to coder calls applying reviewer feedback.
- No user confirmation (this is inside the no-gate Implement phase; unattended-safe).

### 5.5 `commands/pm.md` — Fable failure handling (generalise lines 61-91)

Rename "COMPLEX-MODE FAILURE HANDLING" → "FABLE FAILURE HANDLING". Scope: every call that passes
`model: fable` — today the architect at `high` and `max`, and QA at `max` — including clarification
re-runs, re-verification loops and loop-backs. Keep the structure (attended pause / unattended
disarm-then-abort, disarm before report, valid even in Phase 1). Changes:

- "Fable 5" → "Fable 5.2" throughout.
- Add the §3.5 spawn refusal ("This model bills usage credits…" / "the agent did not start") to the
  list of failure signals.
- Attended prompt: `> Level --[high|max] could not start the [architect / QA] on Fable 5.2. Resolve
  the prompt above (or run /model to check availability), then reply **Retry** to try Fable again,
  or **Opus** to continue this agent on Opus 5.5.` Accept "Standard" as a synonym for "Opus".
- On **Opus**: re-run that call **without `model`** but **keeping any `effort` from the matrix**
  (QA at `max` keeps `effort: high`; the architect needs none). Keep that agent off Fable for the
  rest of the session, even if `LEVEL` later changes, unless the user explicitly asks for Fable again.
  Other overrides are unaffected.
- Unattended abort text: `> Aborted: level --[high|max] could not start the [architect / QA] on
  Fable 5.2, and this is an unattended run with nobody available to resolve it. Permissionless mode
  has been disarmed. Re-run at a level that does not use Fable for this agent (--high uses Fable for
  the architect only; default and --low use none), or resolve Fable availability and try again.`
  Keep the QA-failure "coder's changes are in the working tree…" sentence.

### 5.6 `commands/pm.md` — Runtime level changes at GATE 1 / GATE 2

Replace both "If the feedback asks for complex mode…" bullets (lines 95 and 131) with one shared rule
(define once, reference twice):

- Feedback naming a level (`low`, `default`/`standard`, `high`, `max`) → set `LEVEL` to it (up or down).
- Feedback asking for "complex mode" → `max`.
- Feedback naming Fable → at least `high` (no change if already `high`/`max`).
- Generic "deeper / more thorough plan" with no level named → one level up, capped at `max` (Q3, §0).
  At `max` already, say the plan is already at the top level and re-run unchanged.
- Announce the new level (as §5.2) before re-running ARCHITECT. It stays sticky from then on.

### 5.7 `commands/pm-auto.md`

- ARM confirmation bullet (lines 71-74) → "If `--high`, `--max` or `--complex` was passed, the
  architect (`--high`, `--max`) and QA (`--max`) run on Fable 5.2, which is entitlement- and
  credit-gated. If it is unavailable in this unattended run, the pipeline aborts and disarms
  permissionless mode rather than waiting for input. `--low` and the default level do not use Fable."
- Pipeline note (lines 81-83) → "If `$ARGUMENTS` begins with a level flag (`--low`, `--high`,
  `--max`, or its alias `--complex`), it is forwarded to the `pm` pipeline, which parses and consumes
  it. No separate handling is needed here." Pre-flight/ARM must not strip or parse it.
- No escalation text needed — it is inherited from `pm`.

### 5.8 `README.md` and `CHANGELOG.md`

README (all edits **outside** the `<!-- deny-list-generated-* -->` markers):
- Usage: add `--high` / `--low` examples next to the existing ones.
- Replace `### Complex mode` (lines 108-132) with `### Effort levels`: what the four levels are and
  when to use each; flag rules (first token, exact, case-sensitive, plain words ignored, `--complex`
  alias); stickiness; runtime level changes; the escalate-on-failure rule; the cost rationale from
  §1 (brief); that non-default levels use aliases (not version-pinned) while default is pinned;
  `CLAUDE_CODE_EFFORT_LEVEL` pins effort for all agents and disables the effort half of the levels;
  **Fable availability** subsection updated (architect at `--high`/`--max`, QA at `--max`; Retry/Opus;
  the credit-billing spawn refusal; `pm-auto` abort+disarm).
- **Verification note**: update to 2.1.340 and the effort check (§8). State that an announcement
  reports intent, not outcome, for both model and effort.
- `## Agents` table → levels table: columns Agent | Role | `--low` | default | `--high` | `--max`,
  cells as `model / effort`; default column shows the pinned IDs (`claude-opus-5-5 / high`, etc.),
  others show aliases. Documenter row `claude-haiku-5-5 / medium` in every column.
- "Fable 5" → "Fable 5.2" everywhere in README.

CHANGELOG — **documenter writes it in Phase 3; the coder must not touch it** (precedent, 0.4.0 plan
§5.7). The `## [0.5.0] - <date>` entry must cover: the four levels and table; `--complex` kept as an
alias of `--max`; explicit `effort` pinned in all agent frontmatter (and why: unset effort is not
the API default); documenter moved to `claude-haiku-5-5`; escalate-on-failure; Fable failure handling
now covers QA at `--max` and the architect at `--high`; Fable 5 → Fable 5.2 wording. Do **not**
rewrite the historical 0.4.0 entry (see A5).

### 5.9 Branch and version — do first

1. `git checkout main && git pull`; expect HEAD `97eb86e` or later.
2. `jq -r .version .claude-plugin/plugin.json` → expect `0.4.0`. If not, stop and re-derive.
3. `git checkout -b feature/effort-levels`.
4. Set `version` to `0.5.0`. `version-bump.yml` requires strictly greater under `sort -V`;
   `0.5.0 > 0.4.0`.

---

## 6. Logic changes — summary

1. Five frontmatter edits (four `effort` additions, documenter model + effort).
2. Flag parser widened from one token to four (one alias), still strict.
3. A boolean mode becomes a four-value `LEVEL` driving a model+effort matrix.
4. New escalation state in Phase 2 (per-issue QA failure tracking, one-column-up coder).
5. Fable failure handling re-scoped to "any `model: fable` call", fallback keeps effort.
6. Runtime gate feedback maps to levels.

No hooks, scripts or JSON schemas change.

---

## 7. QA / verification plan

The installed plugin is what `/pm` runs. To test this branch live, install from the working tree
(`claude plugin install ./` or reinstall from the local marketplace) and **restart all Claude Code
sessions** first (stale plugin cache trap, §9).

### 7.1 Static checks

1. `grep -n '^\(model\|effort\):' agents/*.md` → exactly the §5.1 values; every agent has both.
2. No `claude-haiku-4-5` outside `CHANGELOG.md` / `plans/`.
3. `grep -rn 'Fable 5\b' README.md commands/` returns only `Fable 5.2` matches
   (`grep -rnP 'Fable 5(?!\.2)' README.md commands/` → nothing).
4. `grep -n -- '--complex' commands/pm.md` still shows it as an alias of `--max`.
5. `jq -r .version .claude-plugin/plugin.json` → `0.5.0`; `printf '0.4.0\n0.5.0\n' | sort -V | tail -1` → `0.5.0`.
6. `bash hooks/generate-readme-section.sh && git diff --quiet README.md` → must pass.
7. README levels table matches §1 cell-for-cell and agent frontmatter matches its default column.
8. pm.md override matrix matches §4.2 cell-for-cell (each cell is a trap — see §9).

### 7.2 Flag-parsing table (orchestrator behaviour)

| Input | `LEVEL` | `TASK` |
| --- | --- | --- |
| `fix login` | default | `fix login` |
| `--low fix login` | low | `fix login` |
| `--high fix login` | high | `fix login` |
| `--max fix login` | max | `fix login` |
| `--complex fix login` | max | `fix login` |
| `  --high   fix login ` | high | `fix login` |
| `high-priority fix for login` | default | unchanged |
| `low effort tidy-up of README` | default | unchanged |
| `max retries should be configurable` | default | unchanged |
| `complex refactor of auth` | default | unchanged |
| `--High fix` / `-max fix` / `--LOW fix` | default | unchanged |
| `add a --max flag to the CLI` | default | unchanged |
| `--high --max fix` | — | ask the user |
| `--max` (nothing else) | — | ask for the task |

Also confirm the plan filename slug contains no flag residue.

### 7.3 Live checks (sidecar-verified, §8)

| # | Check | Expected | Blocking |
| --- | --- | --- | --- |
| L1 | Default run, trivial task, through Implement | architect `claude-opus-5-5/high`, coder `claude-sonnet-5-5/high`, **qa `claude-opus-5-5/medium`**, reviewer `claude-sonnet-5-5/high`, documenter `claude-haiku-5-5/medium`; `.meta.json` has **no** `model`/`effort` request keys | Yes — QA `medium` is the proof frontmatter effort works |
| L2 | `--low` run | architect `claude-sonnet-5-5/high`, coder `claude-sonnet-5-5/medium`, qa `claude-sonnet-5-5/high`, reviewer `claude-sonnet-5-5/medium` | Yes |
| L3 | `--high` run | architect `claude-fable-5-2/high`, coder `claude-opus-5-5/medium`, qa `claude-opus-5-5/high`, reviewer `claude-sonnet-5-5/high` | Yes |
| L4 | `--max` and `--complex` runs | architect + qa `claude-fable-5-2/high`, coder + reviewer `claude-opus-5-5/high` | Yes |
| L5 | Stickiness | every re-run (clarification, fix loop, re-verify) keeps its level's model/effort | Yes |
| L6 | Runtime change at GATE 1 ("redo at high") | subsequent architect on Fable 5.2 | No |
| L7 | Escalation | contrive a repeated QA failure (e.g. a plan requiring a check the coder is told not to fix first time is hard to stage — acceptable alternative: a scratch repo with a deliberately ambiguous failing test). Expect one coder spawn at the escalated row, then back. If it cannot be staged, list under `Not verified:` | No |
| L8 | `pm-auto --high` | flag consumed, Fable architect, flag file armed/disarmed as before | Yes |
| L9 | Attended Fable failure at `--max` on QA | pause with Retry/Opus; on Opus, QA re-runs `claude-opus-5-5/high` | No |
| L10 | Unattended Fable failure (`pm-auto --high`) | abort, `.claude/.pm-permissionless.json` gone | Yes |
| L11 | Regression: no flag on `pm` and `pm-auto` | same gates/prompts/disarm as 0.4.0 | Yes |

Cheaper partial alternative for L1-L4 if full runs are too expensive: in a session with the new
plugin installed, spawn each agent directly with the matrix's parameters and a "reply OK, use no
tools" prompt (as done in §3.4), then check sidecars. That verifies the harness side; a full run is
still needed once (L1) to prove `pm.md` passes the right parameters.

---

## 8. How to verify which model and effort actually ran

Same mechanism as the 0.4.0 plan §8, now with effort. After a run, in the repo:

```sh
SLUG=$(pwd | tr '/' '-')
SESSION="$CLAUDE_CODE_SESSION_ID"   # or the id printed by pm-auto's ARM step
for m in ~/.claude/projects/"$SLUG"/"$SESSION"/subagents/*.meta.json; do
  printf '%-42s requested=%-22s ' "$(jq -r .agentType "$m")" \
    "$(jq -r '[.model // "-", .effort // "-"] | join("/")' "$m")"
  jq -r 'select(.type=="assistant") | "\(.message.model)/\(.effort)"' "${m%.meta.json}.jsonl" \
    | sort -u | tr '\n' ' '
  echo
done
```

- `requested` (from `.meta.json`) is what the orchestrator passed per call: `-/-` means no override.
  Note: `.meta.json` may also carry `"model"` set to the frontmatter-resolved ID when nothing was
  requested (observed: `"model":"claude-opus-5-5"` with `modelNotNamed:true`), so treat the
  `.jsonl` value as the truth and `requested` as a hint.
- The `.jsonl` pair is what actually ran. A mismatch with the §7.3 expectations means the override
  or frontmatter was dropped, clamped (org cap, unsupported `max`/`xhigh`), or overridden
  (`CLAUDE_CODE_EFFORT_LEVEL`).
- Internal format, verified on 2.1.340 only. Post-hoc only. Do not wire `pm.md` to read it.

README gets a condensed version of this script and its interpretation.

---

## 9. Non-obvious side effects and traps

- **Unset effort ≠ API default.** If a coder "tidies" by deleting `effort: medium` from `qa.md`
  because "Opus defaults to medium anyway", QA silently runs at `high` (observed) — more cost, no
  error. Same for `effort: high` lines: removing them exposes agents to the step-down flag.
- **Invalid effort values are dropped with only a log warning.** `effort: Medium` probably parses
  (lower-cased), but `effort: med` silently falls back. Static check 7.1.1 guards this.
- **Each matrix cell is independently load-bearing.** Passing `effort: high` to the `--max` coder is
  harmless; but passing `model: sonnet` to the `--low` coder is **not** — it replaces the pinned
  `claude-sonnet-5-5` with an unpinned alias. Passing `effort` on a default-level call breaks the
  "default = frontmatter only" contract and makes L1 meaningless.
- **Per-call `model` keeps frontmatter effort.** Correct and relied on (§3.2). Do not add
  "compensating" effort overrides.
- **`CLAUDE_CODE_EFFORT_LEVEL` beats everything** and removes the Agent tool's `effort` param. A user
  with it set gets model changes only; frontmatter effort is overridden too. Documented, not fixed.
- **Org/settings effort caps clamp silently.** An org capping effort at `medium` turns every `high`
  into `medium`. Sidecar check reveals it.
- **Fable is now used by QA at `--max`, which runs in loops.** More Fable calls per run → more
  chances to hit credit exhaustion mid-Implement. In `pm-auto` that aborts with coder changes
  un-reviewed in the working tree — already handled, but more reachable.
- **Credit-billing spawn refusal (§3.5)** can hit Fable spawns when the orchestrating chat is not on
  Fable. Treat as a Fable failure; the attended "Opus" path is the escape hatch.
- **Opus fallback must keep effort.** A naive "re-run without overrides" for QA at `--max` would drop
  `effort: high` and run QA at `medium`.
- **Alias drift.** `--low` architect/QA (`sonnet`) and every `opus`/`fable` override are unpinned.
  The README already says this for complex mode; extend it. Wording "Fable 5.2" will go stale when
  the alias moves — prefer "Fable (currently Fable 5.2)" in prose that is not version-specific.
- **"Same issue" is a judgement call by the orchestrator.** Wording changes between QA reports must
  not reset the count; unrelated new issues must not trigger escalation. Over-eager matching only
  costs money; under-matching just means the rule never fires — neither breaks the pipeline.
- **Escalation counter scope.** Must reset on GATE 2 "No" loop-back, otherwise a stale count from the
  previous implementation triggers escalation on the first failure of the new one.
- **Cost of `--max` rises vs old `--complex`.** Old complex mode ran agents at their unset effort
  (observed `high`) — so effectively the same, but now explicit. `--high` is a new, cheaper middle.
- **Plan filenames.** Flag residue in `TASK` (e.g. `plans/20261209-high-fix-login.md`) is a permanent
  artifact — strip correctly.
- **README edits trigger `check-readme.yml`.** Keep edits outside the deny-list markers; run the
  generator (7.1.6).
- **Stale plugin cache.** Long-lived sessions pin old cached versions under
  `~/.claude/plugins/cache/...`. Restart sessions before concluding levels "don't work".
- **The 2.1.340 bundle is bytecode.** Future verification of harness logic may require an older
  readable build or empirical probes only (§3.4 technique).
- **This very `/pm` run** uses the currently installed 0.4.0 plugin: its documenter is still Haiku
  4.5 and its agents have no frontmatter effort. That is expected and not a defect of this branch.

---

## 10. Assumptions

1. **A1 — "Up one column" uses the coder's row of the §1 table** (low→default→high→max), and only the
   coder escalates.
2. **A2 — Escalation is triggered only by QA failures**, not by reviewer change requests.
3. **A3 — Default level prints no announcement** (as today); non-default levels announce once.
4. **A4 — Runtime level changes may go down as well as up** when the user names a level explicitly.
5. **A5 — Historical CHANGELOG entries are not rewritten.** "Fix stale Fable 5 wording" applies to
   README, `pm.md` and `pm-auto.md`; the 0.4.0 CHANGELOG entry described the model current at the
   time. The 0.5.0 entry records the wording change.
6. **A6 — An Opus fallback for a Fable agent is sticky for that agent for the session**, surviving a
   later level change, unless the user explicitly asks for Fable again.
7. **A7 — No `--default` / `--medium` flag.** Default is "no flag"; users can name "default" at a gate.
8. **A8 — `--complex` stays indefinitely** as an alias; no deprecation warning.
9. **A9 — CHANGELOG is the documenter's output** (Phase 3), per precedent.
10. **A10 — Fable 5.2 and the other model IDs are as verified in §2**; the coder must not substitute.

---

## 11. Open questions (non-blocking, resolved by this plan)

- Frontmatter supports `effort` for plugin agents — **yes** (§3.1).
- Per-call `effort` works on 2.1.340 for plugin agents — **yes, empirically** (§3.4).
- Unset effort behaviour — **resolution chain, not the API default; observed `high` on Opus** (§3.3).
- Remaining unverified until L1: frontmatter `effort` on 2.1.340 at runtime.

---

## 12. Clarifications

None outstanding. Q1-Q3 from Revision 1 were answered by the user and are recorded in §0 and
implemented in §4.3, §5.1, §5.4 and §5.6. Assumptions A1-A10 (§10) stand.

---

## 13. Handoff

Implementer: `coder`. Order of work:

1. §5.9 — pull `main`, verify `0.4.0`, branch `feature/effort-levels`, bump to `0.5.0`.
2. §5.1 — agent frontmatter.
3. §5.2-§5.6 — `pm.md` (level selection, matrix, call sites, escalation, Fable handling, gates).
4. §5.7 — `pm-auto.md`.
5. §5.8 — README (outside deny-list markers); run the generator.
6. CHANGELOG is Phase 3 (documenter), not the coder.

Risk concentrates in: the matrix cells (§4.2), the Opus-fallback-keeps-effort rule (§5.5), the
escalation counter reset (§5.4), and L1's proof that frontmatter effort applies on 2.1.340.

---
name: pm
description: Interactive dev loop (Plan > Code > QA > Review > Docs)
---

# Task: $ARGUMENTS

## Effort level selection (resolve this before Phase 1)

Inspect "$ARGUMENTS" once, before doing anything else, and derive two values:

1. Let `RAW` be "$ARGUMENTS" with leading and trailing whitespace removed.
2. If `RAW` is exactly one of the tokens `--low`, `--high`, `--max` or `--complex`, or starts with
   one of them followed by whitespace, then:
   - Set `LEVEL` to `low` (`--low`), `high` (`--high`) or `max` (`--max` or `--complex`).
   - Set `TASK` to `RAW` with that leading token removed and the remaining leading whitespace
     trimmed.
3. Otherwise set `LEVEL = default` and `TASK = RAW`.

Rules that matter:
- The match is on the **first** token only. A level flag appearing later in the task text is part
  of the task and must be left alone.
- The match is **exact and case-sensitive**. `--High`, `-max`, `—max` and `--LOW` do NOT set a
  level. Plain words do not match either: a task beginning with "low", "high", "max" or "complex"
  (e.g. "high-priority fix for login", "max retries should be configurable") runs at `default`
  with the word left intact.
- Only one level token is consumed. If the **next** token of `TASK` is also one of the four level
  flags (e.g. `--high --max fix x`), do not guess: ask the user which level they meant.
- `--complex` is a permanent alias of `--max`, kept for backward compatibility.
- If `TASK` is empty after stripping the flag, do not proceed - ask the user what the task is.

Use `TASK` - never the raw "$ARGUMENTS" - everywhere the pipeline below refers to the task.

**Announcement:** for any non-default `LEVEL`, state once, before Phase 1, which level is active and
the model/effort of each agent (from the table below, using "Fable 5.2", "Opus 5.5", "Sonnet 5.5"
and "Haiku 5.5"). If `--complex` was used, say that it is an alias for `--max`. At the default level
print nothing.

| Agent        | `--low`             | default            | `--high`           | `--max` (alias `--complex`) |
| ------------ | ------------------- | ------------------ | ------------------ | --------------------------- |
| `architect`  | Sonnet 5.5 / high   | Opus 5.5 / high    | Fable 5.2 / high   | Fable 5.2 / high            |
| `coder`      | Sonnet 5.5 / medium | Sonnet 5.5 / high  | Opus 5.5 / medium  | Opus 5.5 / high             |
| `qa-tester`  | Sonnet 5.5 / high   | Opus 5.5 / medium  | Opus 5.5 / high    | Fable 5.2 / high            |
| `reviewer`   | Sonnet 5.5 / medium | Sonnet 5.5 / high  | Sonnet 5.5 / high  | Opus 5.5 / high             |
| `documenter` | Haiku 5.5 / medium  | Haiku 5.5 / medium | Haiku 5.5 / medium | Haiku 5.5 / medium          |

### Effort level overrides

Each agent's frontmatter pins its default-level model and `effort`. Other levels are applied by
passing the Agent tool's `model` and/or `effort` parameters on the call. Pass only the parameters
that differ from the agent's frontmatter:

| Agent        | `--low`                          | default | `--high`                         | `--max`                          |
| ------------ | -------------------------------- | ------- | -------------------------------- | -------------------------------- |
| `architect`  | `model: sonnet`                  | -       | `model: fable`                   | `model: fable`                   |
| `coder`      | `effort: medium`                 | -       | `model: opus`, `effort: medium`  | `model: opus`                    |
| `qa-tester`  | `model: sonnet`, `effort: high`  | -       | `effort: high`                   | `model: fable`, `effort: high`   |
| `reviewer`   | `effort: medium`                 | -       | -                                | `model: opus`                    |
| `documenter` | -                                | -       | -                                | -                                |

- These instructions are the explicit request for the per-call `model` and `effort` values above.
  Pass exactly what the table says - no more, no less - and never choose a model or effort on your
  own judgment.
- `-` means pass neither parameter, so the agent runs on its frontmatter (pinned model and effort).
  At the default level pass no `model` and no `effort` on any call. Never pass an alias at the
  default level - aliases are not version-pinned.
- `LEVEL` is sticky for the session: it applies to every call, including clarification re-runs, fix
  and re-verification loops, and GATE 1 / GATE 2 loop-backs. It changes only via the runtime level
  changes rule below.
- The `documenter` never receives overrides.
- If the Agent tool exposes no `effort` parameter (this happens when `CLAUDE_CODE_EFFORT_LEVEL` is
  set), say once that effort is pinned by the environment and continue with `model` overrides only.
  Do the same if the `model` parameter is absent (`CLAUDE_CODE_SUBAGENT_MODEL_FORCE`).

### Runtime level changes

When the user gives feedback at GATE 1 or GATE 2 (a "No" answer) that **explicitly asks to change
the level, effort or model** (e.g. "redo at high", "use max", "use Fable"), update `LEVEL` before
re-running ARCHITECT. A level word used in another sense (e.g. "handle max retries", "a high-level
summary") is not a level request.
- Feedback naming a level (`low`, `default`/`standard`, `high`, `max`) - set `LEVEL` to it (up or down).
- Feedback asking for "complex mode" - set `LEVEL = max`.
- Feedback explicitly asking for Fable - set `LEVEL` to at least `high` (no change if already `high` or `max`).
- Generic "deeper / more thorough plan" feedback with no level named - move up one level
  (`low` -> `default` -> `high` -> `max`). If already at `max`, say the plan is already at the top
  level and re-run unchanged.
- Announce the new level (as above) before re-running ARCHITECT. It stays sticky from then on.

## MANDATORY PIPELINE

You are running a 3-phase pipeline (5 underlying agents). Complete every phase in order. **Never ask "what would you like to work on next?" — the next phase is always determined by the pipeline.** If the user's response to a Yes/No gate is unclear, restate the same question.

**Phases: Plan → Implement → Document**
(The Implement phase runs the Code → QA → Review agents internally, without user confirmation between them.)

---

### Phase 1: Plan

- **ARCHITECT:** Call 'architect' to analyze "$TASK". It will write a plan and return a `CLARIFICATIONS_NEEDED:` block followed by `PLAN_PATH: ...`.
  - Apply the architect row of the override matrix for `LEVEL`.
- **FABLE FAILURE HANDLING** _(applies to every call that passes `model: fable` - today the architect at `--high` and `--max`, and QA at `--max` - including clarification re-runs, re-verification loops, and loop-backs):_
  Fable 5.2 is entitlement- and credit-gated. A call on Fable may fail, stall on a consent prompt,
  report that Fable is unavailable or out of credits, or be refused at spawn (for example "This
  model bills usage credits..." followed by "the agent did not start"). If that happens:

  - **If this run did NOT arm a permissionless flag file** (i.e. it was invoked as `pm`, attended):
    **PAUSE and wait for the user.** Report exactly what happened and what is needed, naming the
    agent that failed:
    > Level `--[high|max]` could not start the [architect / QA] on Fable 5.2. Resolve the prompt
    > above (or run `/model` to check availability), then reply **Retry** to try Fable again, or
    > **Opus** to continue this agent on Opus 5.5.
    Do not silently downgrade to Opus 5.5, and do not continue the pipeline. Wait for the reply.
    On **Opus** (accept **Standard** as a synonym), re-run that call **without `model`** but
    **keeping any `effort` from the override matrix** (QA at `--max` keeps `effort: high`; the
    architect needs none). Keep that agent off Fable for the rest of the session, even if `LEVEL`
    later changes, unless the user explicitly asks for Fable again. While the fallback is in force,
    treat any `model: fable` cell for that agent as "no model". Any non-Fable `model`/`effort` in the
    new level's cell still applies as normal. Other overrides are unaffected.

  - **If this run DID arm a permissionless flag file** (i.e. it was invoked via `pm-auto`,
    unattended): **ABORT - and disarm first.** In this order:
    1. Delete the flag file immediately:
       `rm -f "$(git rev-parse --show-toplevel)/.claude/.pm-permissionless.json"`
    2. Then report the abort, naming the agent that failed:
       > Aborted: level `--[high|max]` could not start the [architect / QA] on Fable 5.2, and this
       > is an unattended run with nobody available to resolve it. Permissionless mode has been
       > disarmed. Re-run at a level that does not use Fable for this agent (`--high` uses Fable
       > for the architect only; default and `--low` use none), or resolve Fable availability and
       > try again.

       If the failure was on a QA call, also state that the coder's changes are in the working
       tree and have not passed QA or review.
    3. Stop. Do not fall back to Opus 5.5, and do not continue the pipeline.

    The disarm MUST happen before the report, and MUST happen even when this failure occurs in
    Phase 1 - well before the pipeline's normal disarm points at GATE 2 and DONE. Leaving the flag
    armed on an aborted run would leave permissionless mode live for the remainder of its 2-hour
    expiry window.
- **CLARIFICATION GATE:** If `CLARIFICATIONS_NEEDED:` is anything other than `none`, you MUST resolve it before the proceed gate. Present the numbered questions to the user verbatim and ask them to answer each one. **Do not proceed, and do not pick answers yourself.** Wait for the user's answers, then re-run ARCHITECT with "$TASK" plus the answers so it can revise the plan. Repeat until the architect returns `CLARIFICATIONS_NEEDED: none` (or the user explicitly tells you to proceed with the open questions as-is).
- **GATE 1:** "Plan generated at [PLAN_PATH]. Review and edit it if needed. Ready to proceed to Implement? (Yes/No)"
- Wait for Yes before continuing. If No, ask what changes are needed and loop back to ARCHITECT.
  - Apply the runtime level changes rule (see Effort level selection) before re-running ARCHITECT.
- **UNATTENDED-SCOPE GATE** _(triggered only when the user's GATE 1 response itself implies unattended execution — any phrasing such as "run it unattended", "do it in the background", "I won't be around to confirm", "just finish it without me", etc.):_
  - Do NOT treat unattended phrasing as authorization to skip all remaining gates. Before starting Implement, use `AskUserQuestion` presenting exactly two options:
    - **"Entire process"** — Implement + Document run back-to-back; GATE 2 is skipped automatically; pipeline stops only when the full pipeline is complete.
    - **"Implementation only"** — Implement runs unattended, then STOP at GATE 2 and wait for explicit confirmation before Document.
  - Record the user's selection as `UNATTENDED_SCOPE`.
  - If the approval did NOT imply unattended execution, skip this selection entirely — `UNATTENDED_SCOPE` remains unset and GATE 2 will stop and wait as normal.

---

### Phase 2: Implement (Code + QA + Review)

The coder, qa-tester, and reviewer agents iterate among themselves. **Do NOT ask the user for confirmation at any point inside this phase until the gate at the end.**

- **MODELS:** Apply the override matrix for `LEVEL` to every 'coder', 'qa-tester' and 'reviewer' call in this phase, including fix and re-verification loops, except where the escalation rule below changes the coder. FABLE FAILURE HANDLING (Phase 1) applies to every call that passes `model: fable`.
- **CODER:** Call 'coder' with the plan path. Wait for `STAGE_COMPLETE: coder` in its response.
- **QA:** Immediately call 'qa-tester' with the plan path to verify the work. Wait for `STAGE_COMPLETE: qa` or `QA_FAILED:` in its response.
  - If `QA_FAILED:` — call 'coder' to fix the reported issues, then re-run 'qa-tester'. Repeat until `STAGE_COMPLETE: qa`. (No user gate.)
  - **ESCALATION (coder only):** keep a per-issue record of QA failures for this Implement phase (reset it when a GATE 2 "No" loops back to Phase 1).
    - An issue has "failed twice" when it appears in a `QA_FAILED:` report and also appeared in the immediately preceding `QA_FAILED:` report (the coder's fix did not resolve it). Judge sameness by substance (same defect, same location/behaviour), not exact wording.
    - When that happens, run the **next** coder fix call one column up the table below, and state once: "QA failed twice on [issue]; running the coder at [model / effort] for this fix." At `max`, say the coder is already at the top level and run it unchanged.

      | Session `LEVEL` | Coder normally                  | Coder escalated                                        |
      | --------------- | ------------------------------- | ------------------------------------------------------ |
      | `low`           | `effort: medium`                | no overrides (frontmatter: Sonnet 5.5 / high)          |
      | default         | no overrides                    | `model: opus`, `effort: medium`                        |
      | `high`          | `model: opus`, `effort: medium` | `model: opus` (frontmatter `high`)                     |
      | `max`           | `model: opus`                   | `model: opus` (no change - nowhere to go)              |

    - Stay escalated on every following fix call for as long as QA keeps reporting that issue. As soon as a QA run no longer reports it, return the coder to `LEVEL` and say so once. Escalation is one column up only - it never climbs further on repeats.
    - If more than one escalated issue is open at once, the coder stays escalated while **any** of them is still reported.
    - If an escalated issue disappears and later reappears, treat it as a new issue: it must fail twice again before re-escalating.
    - Escalation never changes `LEVEL`, QA, the reviewer or the architect, and applies to QA failures only - not to coder calls applying reviewer feedback. It needs no user confirmation.
- **REVIEW:** On `STAGE_COMPLETE: qa`, immediately call 'reviewer' to audit for security/performance/style. (No user gate.)
  - If changes required — call 'coder' to apply them, then re-run 'qa-tester' and 'reviewer'. Repeat until `APPROVED`.
  - On `APPROVED` — Implement has converged.
- **DISARM (conditional):** If you armed a permissionless flag file at the start of this session (i.e., this run was invoked via `pm-auto`) AND `UNATTENDED_SCOPE` is `"Implementation only"` or unset, delete it now: `rm -f "$(git rev-parse --show-toplevel)/.claude/.pm-permissionless.json"`. If no flag was armed in this session, skip this step entirely — no tool call, no output.
- **GATE 2:** Present a summary of the full implementation (files changed, QA result, review result, and anything QA listed under `Not verified:`), then:
  - _(Note: Unattended phrasing alone NEVER authorizes skipping GATE 2 — only an explicit "Entire process" selection at the UNATTENDED-SCOPE GATE does.)_
  - If `UNATTENDED_SCOPE == "Entire process"` — record the GATE 2 summary and proceed automatically to Phase 3 (Document). **This is the only path that may auto-proceed past GATE 2.**
  - Otherwise (including `UNATTENDED_SCOPE == "Implementation only"` or `UNATTENDED_SCOPE` unset) — output exactly:

    > Implement phase complete — code, QA, and review have converged. You can manually review the changes before continuing.
    >
    > Ready to proceed to Document/Closeout? **(Yes / No)**
    >
    > — Reply **Yes** to continue, or **No** to provide feedback first.

    **WAIT for explicit user reply. Do NOT continue to Phase 3 until the user replies.**
- If Yes — proceed to Phase 3.
- If No — ask for specific feedback, then loop back to **Phase 1 (Plan / ARCHITECT)**.
  - Apply the runtime level changes rule (see Effort level selection) before re-running ARCHITECT.

---

### Phase 3: Document

- **DOCUMENTER:** Call 'documenter'. Wait for `STAGE_COMPLETE: documenter` in its response.
- **DISARM (conditional):** If you armed a permissionless flag file at the start of this session AND `UNATTENDED_SCOPE == "Entire process"`, delete it now: `rm -f "$(git rev-parse --show-toplevel)/.claude/.pm-permissionless.json"`. If no flag was armed in this session, skip this step entirely — no tool call, no output.
- **DONE:** "Pipeline complete. Documentation updated. Plan retained at [PLAN_PATH]."
- Do NOT delete the plan file — retained for audit and version control.

---
name: pm
description: Interactive dev loop (Plan > Code > QA > Review > Docs)
---

# Task: $ARGUMENTS

## Effort level selection (resolve this before Phase 1)

Inspect "$ARGUMENTS" once, before doing anything else, and derive three values:

1. Let `RAW` be "$ARGUMENTS" with leading and trailing whitespace removed.
2. Read the **leading flags**: take whitespace-separated tokens from the start of `RAW` for as long
   as each token is exactly one of `--low`, `--high`, `--max`, `--complex` or `--no-fable`. Stop at
   the first token that is not one of these.
3. From the leading flags:
   - `LEVEL` is `low` (`--low`), `high` (`--high`) or `max` (`--max` or `--complex`). If none of
     them is a level flag, `LEVEL = default`.
   - `NO_FABLE` is `on` if `--no-fable` is among them, otherwise `off`.
4. Set `TASK` to `RAW` with the leading flags removed and the remaining leading whitespace trimmed.

Rules that matter:
- Only the **leading** flags count. A flag appearing after the first non-flag token is part of the
  task and must be left alone.
- The match is **exact and case-sensitive**. `--High`, `-max`, `—max`, `--LOW` and `--No-Fable` do
  NOT match. Plain words do not match either: a task beginning with "low", "high", "max" or
  "complex" (e.g. "high-priority fix for login", "max retries should be configurable") runs at
  `default` with the word left intact.
- `--no-fable` is a modifier, not a level. It combines with at most one level flag, in either order
  (`--high --no-fable fix x` and `--no-fable --high fix x` are the same). Repeating it is harmless.
- Only one level flag is accepted. If the leading flags contain more than one (e.g.
  `--high --max fix x`, `--high --no-fable --max fix x`), do not guess: ask the user which level
  they meant.
- If the first token of `TASK` starts with `--` and contains "fable" in any letter case (e.g.
  `--nofable`, `--no-Fable`, `--no_fable`), do not guess: ask whether `--no-fable` was meant.
  - On **Yes**: treat that token as `--no-fable`, remove it, and continue reading leading flags from
    the next token (so `--nofable --high fix` gives `LEVEL = high`, `NO_FABLE = on`, `TASK = fix`).
    The rules above apply to the result, including the one-level-flag rule.
  - On **No**: the token is task text. Keep the flags read before it, and set `TASK` to the rest of
    `RAW` from that token on, unchanged (so `--nofable --high fix` gives `LEVEL = default` and
    `TASK = --nofable --high fix`). Do not ask the near-miss question again for that token, even if
    it is seen again later in the session.
- `--complex` is a permanent alias of `--max`, kept for backward compatibility.
- If `TASK` is empty after stripping the flags, do not proceed - ask the user what the task is.

Use `TASK` - never the raw "$ARGUMENTS" - everywhere the pipeline below refers to the task.

### No-Fable mode

For subscriptions where Fable is disabled. `NO_FABLE` is `on` or `off` and, like `LEVEL`, is sticky
for the session.

- **Start:** `NO_FABLE` is `on` if `--no-fable` is among the leading flags, otherwise `off`. It is
  always known once the flags are parsed.
- **Effect:** while `NO_FABLE = on`, never pass `model: fable` on any call. Use the no-Fable tables
  below in place of the `--high` and `--max` columns. `low` and `default` do not use Fable, so
  nothing changes there.
- Later in the session `NO_FABLE` is also turned on by an **Opus** reply in FABLE FAILURE HANDLING,
  and by "no Fable" feedback under the runtime level changes rule.
- Nothing on the command line forces Fable on. `NO_FABLE` is turned off only by the runtime level
  changes rule below, after the user confirms.

**Announcement (required for every non-default `LEVEL`):** output the level announcement as text
in your first reply of this pipeline, before any of its tool calls. Writing it only in your
reasoning does not count. The `pm-auto` armed confirmation does not replace it.

Use this template, filled in for the run:

```
Level `--<level>` is active<notes>.

| Agent      | Model / effort     |
| ---------- | ------------------ |
| architect  | <model> / <effort> |
| coder      | <model> / <effort> |
| qa-tester  | <model> / <effort> |
| reviewer   | <model> / <effort> |
| documenter | <model> / <effort> |
```

- `<level>` is `low`, `high` or `max` (use `max` when `--complex` was passed).
- The rows come from the model/effort table below for `LEVEL`, or from the `NO_FABLE = on` table
  below it when `NO_FABLE = on` and `LEVEL` is `high` or `max`. Name models as "Fable 5.2",
  "Opus 5.5", "Sonnet 5.5" and "Haiku 5.5".
- `<notes>` is empty unless one or both of these apply, each added in parentheses, in this order:
  - `--complex` was passed: add ``(`--complex` is an alias for `--max`)``.
  - `NO_FABLE = on` and `LEVEL` is `high` or `max`: add ``(no-Fable mode on, from <source>)``,
    where `<source>` is `--no-fable` (in backticks) if the flag was passed. Later in the session
    the source can also be "your Opus reply" or "your 'no Fable' feedback".

  For example: ``Level `--max` is active (no-Fable mode on, from `--no-fable`).``
- If `NO_FABLE = on` at `low` or `default` (from `--no-fable` at run start, or later from "no
  Fable" feedback), also output this one line (after the table at `low`, on its own at `default`):
  ``No-Fable mode is on (from <source>). It changes nothing at this level and applies if the level
  is raised.`` - with `<source>` as above (for example "your 'no Fable' feedback").
- Otherwise, at the default level output nothing.
- Output it once at run start, and again only when the level or no-Fable mode changes later in the
  session (runtime level changes, an **Opus** reply). Do not repeat it before every agent call.

**Order at run start** - follow these steps in order, every time:

1. Parse the leading flags (above) to get `LEVEL`, `NO_FABLE` and `TASK`.
2. **First reply, before any tool call:** output the announcement as visible text, when one is
   required. It always shows the final table (the no-Fable table when `NO_FABLE = on`).
3. Start Phase 1.

| Agent        | `--low`             | default            | `--high`           | `--max` (alias `--complex`) |
| ------------ | ------------------- | ------------------ | ------------------ | --------------------------- |
| `architect`  | Sonnet 5.5 / high   | Opus 5.5 / high    | Fable 5.2 / high   | Fable 5.2 / high            |
| `coder`      | Sonnet 5.5 / medium | Sonnet 5.5 / high  | Opus 5.5 / medium  | Opus 5.5 / high             |
| `qa-tester`  | Sonnet 5.5 / high   | Opus 5.5 / medium  | Opus 5.5 / high    | Fable 5.2 / high            |
| `reviewer`   | Sonnet 5.5 / medium | Sonnet 5.5 / high  | Sonnet 5.5 / high  | Opus 5.5 / high             |
| `documenter` | Haiku 5.5 / medium  | Haiku 5.5 / medium | Haiku 5.5 / medium | Haiku 5.5 / medium          |

With `NO_FABLE = on`:

| Agent        | `--high` + no-Fable | `--max` + no-Fable |
| ------------ | ------------------- | ------------------ |
| `architect`  | Opus 5.5 / xhigh    | Opus 5.5 / xhigh   |
| `coder`      | Opus 5.5 / medium   | Opus 5.5 / high    |
| `qa-tester`  | Opus 5.5 / high     | Opus 5.5 / xhigh   |
| `reviewer`   | Sonnet 5.5 / high   | Opus 5.5 / high    |
| `documenter` | Haiku 5.5 / medium  | Haiku 5.5 / medium |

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

With `NO_FABLE = on`, use these columns instead of `--high` and `--max`:

| Agent        | `--high` + no-Fable             | `--max` + no-Fable |
| ------------ | ------------------------------- | ------------------ |
| `architect`  | `effort: xhigh`                 | `effort: xhigh`    |
| `coder`      | `model: opus`, `effort: medium` | `model: opus`      |
| `qa-tester`  | `effort: high`                  | `effort: xhigh`    |
| `reviewer`   | -                               | `model: opus`      |
| `documenter` | -                               | -                  |

- These instructions are the explicit request for the per-call `model` and `effort` values above.
  Pass exactly what the table says - no more, no less - and never choose a model or effort on your
  own judgment.
- `-` means pass neither parameter, so the agent runs on its frontmatter (pinned model and effort).
  At the default level pass no `model` and no `effort` on any call. Never pass an alias at the
  default level - aliases are not version-pinned.
- In the no-Fable columns the architect and qa-tester cells pass no `model`: their frontmatter
  already pins Opus 5.5. Do not pass `model: opus` there, and never pass `model: fable` while
  `NO_FABLE = on`.
- `LEVEL` and `NO_FABLE` are sticky for the session: they apply to every call, including
  clarification re-runs, fix and re-verification loops, and GATE 1 / GATE 2 loop-backs. They change
  only via the runtime level changes rule below.
- The `documenter` never receives overrides.
- If the Agent tool exposes no `effort` parameter (this happens when `CLAUDE_CODE_EFFORT_LEVEL` is
  set), say once that effort is pinned by the environment and continue with `model` overrides only.
  Do the same if the `model` parameter is absent (`CLAUDE_CODE_SUBAGENT_MODEL_FORCE`).
- With `NO_FABLE = on` and no `effort` parameter, the `xhigh` step-up cannot be applied: say so,
  naming the agents affected (the architect, and QA at `--max`), which run on Opus 5.5 at the
  pinned effort. Continue anyway - do not stop and do not use Fable.

### Runtime level changes

When the user gives feedback at GATE 1 or GATE 2 (a "No" answer) that **explicitly asks to change
the level, effort or model** (e.g. "redo at high", "use max", "use Fable"), update `LEVEL` before
re-running ARCHITECT. A level word used in another sense (e.g. "handle max retries", "a high-level
summary") is not a level request.
- Feedback naming a level (`low`, `default`/`standard`, `high`, `max`) - set `LEVEL` to it (up or down).
- Naming a level, or asking for "complex mode" or a deeper plan, never changes `NO_FABLE`.
- Feedback asking for "complex mode" - set `LEVEL = max`.
- Feedback explicitly asking for Fable:
  - `NO_FABLE = off`: set `LEVEL` to at least `high` (no change if already `high` or `max`).
  - `NO_FABLE = on`: do not override it silently. Ask:
    > No-Fable mode is on ([why]), which usually means Fable is not available on this
    > subscription. Reply **Fable** to turn no-Fable mode off for the rest of this session and use
    > Fable, or **Keep** to stay off Fable.

    For `[why]`, name what turned it on: `--no-fable`, your earlier **Opus** reply after a Fable
    failure, or your earlier "no Fable" feedback. Wait for the reply; if it is unclear, restate the
    question. On **Fable**: set `NO_FABLE = off` for the rest of the session and set `LEVEL` to at
    least `high`. On **Keep**: leave `NO_FABLE = on` and still set `LEVEL` to at least `high`,
    saying that the architect steps up to Opus 5.5 / xhigh instead.
- Feedback explicitly asking to avoid Fable (e.g. "no Fable", "don't use Fable") - set
  `NO_FABLE = on`. No confirmation is needed and `LEVEL` does not change.
- Generic "deeper / more thorough plan" feedback with no level named - move up one level
  (`low` -> `default` -> `high` -> `max`). If already at `max`, say the plan is already at the top
  level and re-run unchanged.
- Announce the new level and any change to no-Fable mode, as visible text using the announcement
  template above with the table for the new state, before re-running ARCHITECT. Both stay sticky
  from then on.

## MANDATORY PIPELINE

You are running a 3-phase pipeline (5 underlying agents). Complete every phase in order. **Never ask "what would you like to work on next?" — the next phase is always determined by the pipeline.** If the user's response to a Yes/No gate is unclear, restate the same question.

**Phases: Plan → Implement → Document**
(The Implement phase runs the Code → QA → Review agents internally, without user confirmation between them.)

---

### Phase 1: Plan

- **ARCHITECT:** Call 'architect' to analyze "$TASK". It will write a plan and return a `CLARIFICATIONS_NEEDED:` block followed by `PLAN_PATH: ...`.
  - Apply the architect row of the override matrix for `LEVEL` (the no-Fable columns while `NO_FABLE = on`).
  - The level announcement was output in your first reply, before any tool call (see **Order at run start**).
- **FABLE FAILURE HANDLING** _(applies to every call that passes `model: fable` - today the architect at `--high` and `--max`, and QA at `--max` - including clarification re-runs, re-verification loops, and loop-backs. It never applies while `NO_FABLE = on`, because no call passes `model: fable` then):_
  Fable 5.2 is entitlement- and credit-gated. A call on Fable may fail, stall on a consent prompt,
  report that Fable is unavailable or out of credits, or be refused at spawn (for example "This
  model bills usage credits..." followed by "the agent did not start"). If that happens:

  A failure of a call that did not pass `model: fable` is not a Fable failure: do not offer Retry /
  Opus for it.

  - **If this run did NOT arm a permissionless flag file** (i.e. it was invoked as `pm`, attended):
    **PAUSE and wait for the user.** Report exactly what happened and what is needed, naming the
    agent that failed:
    > Level `--[high|max]` could not start the [architect / QA] on Fable 5.2. Resolve the prompt
    > above (or run `/model` to check availability), then reply **Retry** to try Fable again, or
    > **Opus** to switch this session to no-Fable mode (Opus 5.5 at xhigh wherever Fable was used).
    > To stay off Fable from the start of a run, use `--no-fable`.
    Do not silently downgrade to Opus 5.5, and do not continue the pipeline. Wait for the reply.
    On **Opus** (accept **Standard** and **No-Fable** as synonyms), set `NO_FABLE = on` for the rest
    of the session, output the announcement for `LEVEL` once (template above, source "your Opus
    reply"), and re-run that call from the no-Fable columns (`effort: xhigh`, no `model`). From then
    on no call passes `model: fable`, so this pause cannot recur in the session, and every other
    agent that would have used Fable runs from the no-Fable columns too. Fable comes back only
    through the runtime level changes rule (an explicit request for Fable, confirmed by the user).

  - **If this run DID arm a permissionless flag file** (i.e. it was invoked via `pm-auto`,
    unattended): **ABORT - and disarm first.** In this order:
    1. Delete the flag file immediately:
       `rm -f "$(git rev-parse --show-toplevel)/.claude/.pm-permissionless.json"`
    2. Then report the abort, naming the agent that failed:
       > Aborted: level `--[high|max]` could not start the [architect / QA] on Fable 5.2, and this
       > is an unattended run with nobody available to resolve it. Permissionless mode has been
       > disarmed. Re-run with `--no-fable` to run this level without Fable, re-run at a level that
       > does not use Fable for this agent (`--high` uses Fable for the architect only; default and
       > `--low` use none), or resolve Fable availability and try again.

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

- **MODELS:** Apply the override matrix for `LEVEL` (the no-Fable columns while `NO_FABLE = on`) to every 'coder', 'qa-tester' and 'reviewer' call in this phase, including fix and re-verification loops, except where the escalation rule below changes the coder. FABLE FAILURE HANDLING (Phase 1) applies to every call that passes `model: fable` - there are none while `NO_FABLE = on`.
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

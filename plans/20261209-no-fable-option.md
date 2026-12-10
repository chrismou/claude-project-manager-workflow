# Technical Design Doc - No-Fable mode (`--no-fable` / `CPM_NO_FABLE`) for `pm` and `pm-auto`

Date: 2026-12-09
Status: **Ready for implementation** - all clarifications resolved
Revision: 2 (records the user's answer to Q1 and confirms assumptions A1-A12; see §0)
Revision 3: the `CPM_NO_FABLE` environment variable was dropped after implementation at the
user's decision - no-Fable mode is now set by the `--no-fable` flag only. Every section on the
env var (reading it, accepted values, allow rule, lazy check, pending line) is superseded.

**Branch base:** `main` at `86b1f02` (fetch/pull first - see §5.6)
**Branch name:** `feature/no-fable-option` (no ticket id; new feature - per global branch rules)
**Version:** `0.5.0` -> `0.6.0` (minor)
**PR:** (pending)

---

## 0. Decisions incorporated in this revision

| # | Question | Decision |
| --- | --- | --- |
| Q1 | After an attended Fable failure, what should replying `Opus` do now that no-Fable mode exists? | **(c) Switch the whole session to no-Fable mode.** `Opus` sets `NO_FABLE = on` for the rest of the session: every Fable cell becomes Opus 5.5 / xhigh, there is no second pause, and the separate per-agent fallback state is removed. Fable can still be requested at a gate, with the confirmation. Implemented in §4.7 and §5.1.7. |

This **changes behaviour shipped in 0.5.0**, where `Opus` continued only the failed agent on Opus 5.5
at the level's existing effort (`high`) and left the other agents on Fable. The README (§5.3) and the
CHANGELOG entry (§5.5) must say so.

The user raised no objection to the assumptions, which stand as written in §10.

---

## 1. The request

Add a way to run every effort level without Fable, for subscriptions where Fable is disabled (for
example an office subscription).

1. A `--no-fable` **modifier** flag. It combines with a level flag in either order
   (`--high --no-fable <task>` is the same as `--no-fable --high <task>`) and does not count as a
   second level flag. Alone, or with `--low` / the default level, it is a harmless no-op.
2. A persistent environment switch, `CPM_NO_FABLE=1`, with the same effect, so it can be set once
   per machine (for example in the `env` block of `settings.json`).
3. While active, every `model: fable` cell of the override matrix becomes Opus 5.5 at `effort: xhigh`,
   and Fable failure handling is skipped.
4. Gate feedback that explicitly asks for Fable must ask the user before overriding the setting.
5. Docs: the announced levels table, `pm-auto`'s warnings, and the README (effort levels, Fable
   availability, agent table).

---

## 2. Verified facts (do not re-derive)

### 2.1 `xhigh` is valid for the Agent tool and for Opus 5.5

Checked three independent ways on this machine (Claude Code 2.1.340):

| Evidence | Result |
| --- | --- |
| Agent tool schema in this session | `effort` enum is `low`, `medium`, `high`, `xhigh`, `max` |
| Claude Code model metadata (readable 2.1.337 bundle) | `claude-opus-5-5` lists the `xhigh_effort` capability; cost index `high: 1`, `xhigh: 1.66`, `max: 3.44` |
| **Live probe** - spawned `chrismou-project-manager:qa-tester` with `effort: xhigh` and no `model` | `.meta.json`: `"model":"claude-opus-5-5","modelNotNamed":true,"effort":"xhigh"`. `.jsonl`: resolved `claude-opus-5-5` / `xhigh` (`perTurnEffort: xhigh`) |

The probe is exactly the call shape this plan uses for QA at `--max` with no-Fable mode on, so the
mechanism is proven end to end. No clarification is needed on `xhigh`.

Caveats that still apply (already documented for other efforts, see the 0.5.0 plan §3.3):
- An organisation or settings effort cap clamps `xhigh` silently.
- `CLAUDE_CODE_EFFORT_LEVEL` removes the Agent tool's `effort` parameter, so `xhigh` cannot be
  passed at all (§4.5).

### 2.2 Reading an environment variable from the orchestrator

- The orchestrator is an LLM following `commands/pm.md`; it can only read the environment through
  the Bash tool. Values in the `env` block of `settings.json` are applied to the Claude Code
  process and are inherited by Bash tool subprocesses. A shell-profile `export` works too.
- `commands/pm-auto.md` line 39 already reads a variable this way (`echo "$CLAUDE_CODE_SESSION_ID"`).
  This plan uses the same convention: `echo "$CPM_NO_FABLE"`. It always exits 0 and prints an empty
  line when the variable is unset. (`printenv CPM_NO_FABLE` was considered and rejected: it exits 1
  when unset, which the Bash tool reports as an error and which `pm-auto` could misread as an
  "unexpected stop".)
- `CPM_NO_FABLE` is currently unset on this machine. Nothing in the repo references a `CPM_` name.
- The check does not match any `hooks/deny-list.json` rule (`credentials-env` needs a literal
  `.env`), so it is auto-approved while `pm-auto` is armed.
- Rejected: inline shell injection in the command file (the `!` + backtick syntax). It needs
  `allowed-tools` frontmatter and is replaced by a placeholder when the managed setting
  `disableSkillShellExecution` is on - most likely exactly on the office machines this feature
  targets.

### 2.3 Other files

Searched every tracked file for `fable`, the level flags, `xhigh`, `EFFORT_LEVEL` and `CPM_`:

| Location | Finding |
| --- | --- |
| `commands/pm.md`, `commands/pm-auto.md`, `README.md` | Need changes (§5) |
| `CHANGELOG.md` | New `0.6.0` entry (documenter, Phase 3). Historical entries untouched |
| `.claude-plugin/plugin.json` | Version bump only |
| `agents/*.md` | **No change.** Frontmatter already pins `claude-opus-5-5` for architect and qa-tester. Agent bodies never mention levels and must not learn about them |
| `hooks/*`, `.github/workflows/*` | No references, no change |
| `skills/`, tests, eval fixtures | Do not exist in this repo |
| `plans/*` | Historical, not edited |

---

## 3. Affected files

| File | Change |
| --- | --- |
| `commands/pm.md` | Parser accepts `--no-fable` among the leading flags; new "No-Fable mode" subsection; announcement and override tables gain no-Fable variants; effort caveat; runtime rule asks before overriding; Fable failure handling scoped, its `Opus` reply now switches the session to no-Fable mode (per-agent fallback removed), messages updated; two call-site pointers |
| `commands/pm-auto.md` | ARM reads `CPM_NO_FABLE`; arming confirmation gains a no-Fable bullet; pipeline note covers `--no-fable` |
| `README.md` | Usage example; Effort levels section (new "No-Fable mode" block, flag rules, runtime changes, pinning, Fable availability); Agents section (no-Fable table) |
| `.claude-plugin/plugin.json` | `version` `0.5.0` -> `0.6.0` |
| `CHANGELOG.md` | New `## [0.6.0]` - **documenter's job in Phase 3, not the coder's** (precedent) |

---

## 4. Design

### 4.1 State

One new session value next to `LEVEL`:

- `NO_FABLE` - `on` or `off`, sticky for the session like `LEVEL`.
- Sources at run start, either of which turns it on: the `--no-fable` flag, or `CPM_NO_FABLE` set to
  an "on" value.
- Later in the session it can also be turned on by replying **Opus** after an attended Fable
  failure (§4.7), or by "no Fable" feedback at a gate (§4.6).
- Nothing forces Fable on from the command line. `NO_FABLE` goes from `on` to `off` only through the
  runtime rule in §4.6, after the user confirms.

### 4.2 Parsing

Replace "consume one level token from the first position" with "read the leading flags":

- Take whitespace-separated tokens from the start of the arguments for as long as each one is exactly
  `--low`, `--high`, `--max`, `--complex` or `--no-fable`. Stop at the first token that is not.
- At most one of them may be a level flag. More than one (`--high --max x`,
  `--high --no-fable --max x`, `--max --complex x`) -> ask which level, as today.
- `--no-fable` anywhere in that run sets `NO_FABLE = on`. Repeating it is harmless.
- `TASK` is everything after the leading flags.

This keeps every existing outcome (§7.2 lists them) and makes the two flags order-tolerant without
special-casing positions.

**Near-miss guard.** A mistyped level flag silently runs the default level, which is cheap. A
mistyped `--no-fable` silently sends a Fable call on a subscription without Fable, which in `pm-auto`
aborts the whole unattended run. So: if the first token of `TASK` starts with `--` and contains
`fable` in any letter case (`--nofable`, `--no-Fable`, `--no_fable`), do not guess - ask whether
`--no-fable` was meant. It is not treated as the flag without that answer.

### 4.3 Environment variable

- Name: `CPM_NO_FABLE`.
- Read with Bash: `echo "$CPM_NO_FABLE"`. Trim the output, compare case-insensitively.
- **On:** `1`, `true`, `yes`, `on`.
- **Off:** unset, empty, `0`, `false`, `no`, `off`.
- **Anything else:** off, and say once that the value is not recognised and was ignored (accepted
  values `1` and `0`). The user is always present at this point, in both commands.
- **When to read it (lazy):** only when it can change something - `--no-fable` was not passed, and
  `LEVEL` is `high` or `max`. That is: before the announcement at run start, or, when a runtime
  change raises the level to `high` or `max`, before applying that change. Read at most once per
  session and remember the answer. `pm-auto` reads it while arming (§5.2); `pm` reuses that value
  instead of reading again.
- At `low` and `default` in attended `pm` the check is **not** run. Rationale: `pm` currently makes
  no Bash call before the architect, and a Bash call can raise a permission prompt. Users who never
  go above the default level must see no change at all.

### 4.4 Substitution

While `NO_FABLE = on`, no call passes `model: fable`. The three Fable cells become:

| Agent | Level | Today | No-Fable mode | Runs as |
| --- | --- | --- | --- | --- |
| `architect` | `--high` | `model: fable` | `effort: xhigh` | `claude-opus-5-5` / xhigh |
| `architect` | `--max` | `model: fable` | `effort: xhigh` | `claude-opus-5-5` / xhigh |
| `qa-tester` | `--max` | `model: fable`, `effort: high` | `effort: xhigh` | `claude-opus-5-5` / xhigh |

All other cells are unchanged, so `low` and `default` are untouched.

**No `model` is passed in these cells** (assumption A1). The request says "becomes `model: opus` with
`effort: xhigh`". The outcome is identical - Opus 5.5 at xhigh - but both agents already pin
`claude-opus-5-5` in frontmatter, and the file's own rules are "pass only the parameters that differ
from the agent's frontmatter" and "aliases are not version-pinned". The Opus fallback shipped in 0.5.0
did the same thing ("re-run that call without `model`"). Passing `model: opus` would swap a pinned ID for
an unpinned alias for no gain.

Resulting levels with no-Fable mode on:

| Agent | `--high` + no-Fable | `--max` + no-Fable |
| --- | --- | --- |
| `architect` | Opus 5.5 / xhigh | Opus 5.5 / xhigh |
| `coder` | Opus 5.5 / medium | Opus 5.5 / high |
| `qa-tester` | Opus 5.5 / high | Opus 5.5 / xhigh |
| `reviewer` | Sonnet 5.5 / high | Opus 5.5 / high |
| `documenter` | Haiku 5.5 / medium | Haiku 5.5 / medium |

So the `--high` architect still steps up over the default architect (Opus 5.5 / high), and QA at
`--max` still steps up over QA at `--high` (Opus 5.5 / high).

### 4.5 `CLAUDE_CODE_EFFORT_LEVEL`

When it is set, the Agent tool has no `effort` parameter. The no-Fable cells then pass nothing at
all, and the architect (and QA at `--max`) run on Opus 5.5 at the environment's pinned effort. With
no-Fable mode on, `--high` then gives the architect **no** step up over the default level. The
orchestrator must say this once, name the agents affected, and continue. It must not stop and must
not fall back to Fable.

`CLAUDE_CODE_SUBAGENT_MODEL_FORCE` (no `model` parameter): existing rule stands; the no-Fable
`effort` overrides are still passed.

### 4.6 Runtime changes at GATE 1 / GATE 2

| Feedback | `NO_FABLE = off` | `NO_FABLE = on` |
| --- | --- | --- |
| Names a level, "complex mode", "deeper / more thorough" | As today | As today; `NO_FABLE` stays on (these are not Fable requests) |
| Explicitly asks for Fable | As today: `LEVEL` at least `high` | **Ask first** (below) |
| Explicitly asks to avoid Fable ("no Fable", "don't use Fable") | `NO_FABLE = on`, no confirmation, `LEVEL` unchanged | No change |

Before judging a Fable request, `NO_FABLE` must be resolved. If `--no-fable` was not passed and the
variable has not been read yet (the run started at `low` or `default`), read it now - the request
is about to raise the level to `high`, which is the lazy-read trigger in §4.3.

The question when `NO_FABLE = on`:

> No-Fable mode is on ([why]), which usually means Fable is not available on this subscription.
> Reply **Fable** to turn no-Fable mode off for the rest of this session and use Fable, or **Keep**
> to stay off Fable.

`[why]` names what turned it on: `--no-fable`, `CPM_NO_FABLE`, an earlier **Opus** reply after a
Fable failure, or earlier "no Fable" feedback.

- **Fable** - `NO_FABLE = off` for the rest of the session (the variable itself is not changed; the
  next session starts from it again), set `LEVEL` to at least `high`.
- **Keep** - `NO_FABLE` stays on. Still set `LEVEL` to at least `high`, so the architect steps up to
  Opus 5.5 / xhigh, and say so.
- Unclear reply - restate the question.

The user is present at every gate in both commands, so this never blocks an unattended stretch.

### 4.7 Fable failure handling

- Its scope is already "every call that passes `model: fable`". With `NO_FABLE = on` there are none,
  so it never fires. This is stated explicitly, together with: a failure of a non-Fable call is not a
  Fable failure, and Retry / Opus must not be offered for it.
- **The attended `Opus` reply now switches the session to no-Fable mode (Q1, option c).** It sets
  `NO_FABLE = on` for the rest of the session, announces the no-Fable table once, and re-runs the
  failed call from the no-Fable columns (`effort: xhigh`, no `model`). Consequences:
  - Every remaining Fable cell is off Fable too, so at `--max` a failed architect is **not** followed
    by a second pause when QA would have tried Fable.
  - The per-agent fallback state from 0.5.0 ("keep that agent off Fable for the rest of the session",
    "treat any `model: fable` cell for that agent as no model", "keeping any `effort` from the
    override matrix") is **removed**. There is one concept left: `NO_FABLE`.
  - Effort after the reply is `xhigh`, not the `high` that 0.5.0 used.
  - Fable comes back only through the gate rule in §4.6: an explicit request plus the Fable / Keep
    confirmation.
- `Retry` is unchanged.
- The unattended (`pm-auto`) branch is unchanged in behaviour: abort and disarm, no fallback. Its
  message gains the obvious remedy: re-run with `--no-fable` or set `CPM_NO_FABLE=1`.
- The attended pause message describes the new meaning of `Opus` and gains a one-line tip pointing
  at `--no-fable` / `CPM_NO_FABLE` for future runs.

### 4.8 Coder escalation

The escalation table has no Fable cell. No change. `NO_FABLE` never affects the coder or the reviewer.

---

## 5. Changes by file

House rules for all new prose: plain hyphen `-` only (no en or em dashes; leave existing ones in
untouched lines alone), wrap to the surrounding line length, and do not reformat lines that are not
being changed. In the two command files, never write `$1`, `$2` or `$ARGUMENTS[...]` in new prose -
Claude Code substitutes them.

### 5.1 `commands/pm.md`

#### 5.1.1 Parse block (replaces lines 10-32)

```markdown
Inspect "$ARGUMENTS" once, before doing anything else, and derive three values:

1. Let `RAW` be "$ARGUMENTS" with leading and trailing whitespace removed.
2. Read the **leading flags**: take whitespace-separated tokens from the start of `RAW` for as long
   as each token is exactly one of `--low`, `--high`, `--max`, `--complex` or `--no-fable`. Stop at
   the first token that is not one of these.
3. From the leading flags:
   - `LEVEL` is `low` (`--low`), `high` (`--high`) or `max` (`--max` or `--complex`). If none of
     them is a level flag, `LEVEL = default`.
   - If `--no-fable` is among them, set `NO_FABLE = on`. Otherwise `NO_FABLE` is resolved as
     described under No-Fable mode below.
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
- `--complex` is a permanent alias of `--max`, kept for backward compatibility.
- If `TASK` is empty after stripping the flags, do not proceed - ask the user what the task is.

Use `TASK` - never the raw "$ARGUMENTS" - everywhere the pipeline below refers to the task.
```

Note: the `—max` example on the existing line 23 contains an em dash on purpose (it is an example of
a non-matching token). Keep it.

#### 5.1.2 New subsection "No-Fable mode" (insert directly after the parse block, before **Announcement**)

```markdown
### No-Fable mode

For subscriptions where Fable is disabled. `NO_FABLE` is `on` or `off` and, like `LEVEL`, is sticky
for the session.

- **Flag:** `--no-fable` among the leading flags sets `NO_FABLE = on`.
- **Environment:** otherwise `NO_FABLE` comes from the `CPM_NO_FABLE` environment variable. Read it
  via Bash with exactly `echo "$CPM_NO_FABLE"`. Trim the output and compare it case-insensitively:
  - `1`, `true`, `yes` or `on` - `NO_FABLE = on`.
  - Empty (unset), `0`, `false`, `no` or `off` - `NO_FABLE = off`.
  - Anything else - `NO_FABLE = off`, and say once that the value was not recognised and has been
    ignored (accepted values are `1` and `0`).
- **When to read it:** only when it can matter - `--no-fable` was not passed and `LEVEL` is `high`
  or `max`. Read it before the announcement at run start, or, if a runtime change is about to raise
  the level to `high` or `max`, before applying that change. Read it at most once per session and
  remember the result. If this session has already read it (`pm-auto` reads it while arming), reuse
  that value. At `low` and `default` do not run the check.
- **Effect:** while `NO_FABLE = on`, never pass `model: fable` on any call. Use the no-Fable tables
  below in place of the `--high` and `--max` columns. `low` and `default` do not use Fable, so
  nothing changes there.
- Later in the session `NO_FABLE` is also turned on by an **Opus** reply in FABLE FAILURE HANDLING,
  and by "no Fable" feedback under the runtime level changes rule.
- Nothing on the command line forces Fable on. `NO_FABLE` is turned off only by the runtime level
  changes rule below, after the user confirms.
```

#### 5.1.3 Announcement (replaces lines 34-37; main table lines 39-45 unchanged)

```markdown
**Announcement:** for any non-default `LEVEL`, state once, before Phase 1, which level is active and
the model/effort of each agent (from the tables below, using "Fable 5.2", "Opus 5.5", "Sonnet 5.5"
and "Haiku 5.5"). If `--complex` was used, say that it is an alias for `--max`. If `NO_FABLE = on`
and `LEVEL` is `high` or `max`, use the no-Fable table and say that no-Fable mode is on and where it
came from (`--no-fable` or `CPM_NO_FABLE`). If `--no-fable` was passed at `low` or `default`, say in
one line that no-Fable mode is on and changes nothing at this level (it applies if the level is
raised). Otherwise, at the default level print nothing.
```

Add directly below the existing announcement table:

```markdown
With `NO_FABLE = on`:

| Agent        | `--high` + no-Fable | `--max` + no-Fable |
| ------------ | ------------------- | ------------------ |
| `architect`  | Opus 5.5 / xhigh    | Opus 5.5 / xhigh   |
| `coder`      | Opus 5.5 / medium   | Opus 5.5 / high    |
| `qa-tester`  | Opus 5.5 / high     | Opus 5.5 / xhigh   |
| `reviewer`   | Sonnet 5.5 / high   | Opus 5.5 / high    |
| `documenter` | Haiku 5.5 / medium  | Haiku 5.5 / medium |
```

#### 5.1.4 Override matrix (main table lines 53-59 unchanged)

Add directly below the existing override matrix, before its bullet list:

```markdown
With `NO_FABLE = on`, use these columns instead of `--high` and `--max`:

| Agent        | `--high` + no-Fable             | `--max` + no-Fable |
| ------------ | ------------------------------- | ------------------ |
| `architect`  | `effort: xhigh`                 | `effort: xhigh`    |
| `coder`      | `model: opus`, `effort: medium` | `model: opus`      |
| `qa-tester`  | `effort: high`                  | `effort: xhigh`    |
| `reviewer`   | -                               | `model: opus`      |
| `documenter` | -                               | -                  |
```

Add these bullets to the existing list (after the "`-` means pass neither parameter" bullet):

```markdown
- In the no-Fable columns the architect and qa-tester cells pass no `model`: their frontmatter
  already pins Opus 5.5. Do not pass `model: opus` there, and never pass `model: fable` while
  `NO_FABLE = on`.
```

Replace the last bullet (lines 71-73) with:

```markdown
- If the Agent tool exposes no `effort` parameter (this happens when `CLAUDE_CODE_EFFORT_LEVEL` is
  set), say once that effort is pinned by the environment and continue with `model` overrides only.
  With `NO_FABLE = on` this means the `xhigh` step-up cannot be applied: say so, naming the agents
  affected (the architect, and QA at `--max`), which run on Opus 5.5 at the pinned effort. Continue
  anyway - do not stop and do not use Fable.
  Do the same if the `model` parameter is absent (`CLAUDE_CODE_SUBAGENT_MODEL_FORCE`).
```

Also change line 67's opening from "`LEVEL` is sticky for the session" to "`LEVEL` and `NO_FABLE` are
sticky for the session", and its last sentence to "They change only via the runtime level changes
rule below."

#### 5.1.5 Runtime level changes (edits within lines 75-87)

- Line 83, replace with:

```markdown
- Feedback explicitly asking for Fable - first resolve `NO_FABLE` if it is not yet known (see
  No-Fable mode).
  - `NO_FABLE = off`: set `LEVEL` to at least `high` (no change if already `high` or `max`).
  - `NO_FABLE = on`: do not override it silently. Ask:
    > No-Fable mode is on ([why]), which usually means Fable is not available on this
    > subscription. Reply **Fable** to turn no-Fable mode off for the rest of this session and use
    > Fable, or **Keep** to stay off Fable.

    For `[why]`, name what turned it on: `--no-fable`, `CPM_NO_FABLE`, your earlier **Opus** reply
    after a Fable failure, or your earlier "no Fable" feedback. Wait for the reply; if it is
    unclear, restate the question. On **Fable**: set `NO_FABLE = off` for the rest of the session
    (the environment variable is not changed) and set `LEVEL` to at least `high`. On **Keep**: leave
    `NO_FABLE = on` and still set `LEVEL` to at least `high`, saying that the architect steps up to
    Opus 5.5 / xhigh instead.
- Feedback explicitly asking to avoid Fable (e.g. "no Fable", "don't use Fable") - set
  `NO_FABLE = on`. No confirmation is needed and `LEVEL` does not change.
```

- Add after the "Feedback naming a level" bullet (line 81), or fold into it: "Naming a level, or
  asking for "complex mode" or a deeper plan, never changes `NO_FABLE`."
- Line 87: "Announce the new level (as above) before re-running ARCHITECT" -> "Announce the new
  level and any change to no-Fable mode (as above) before re-running ARCHITECT. Both stay sticky
  from then on."
- Line 78 example list `"use Fable"` stays.

#### 5.1.6 Call-site pointers

- Line 101: "Apply the architect row of the override matrix for `LEVEL`." -> "Apply the architect
  row of the override matrix for `LEVEL` (the no-Fable columns while `NO_FABLE = on`)."
- Line 157: "Apply the override matrix for `LEVEL` to every ..." -> "Apply the override matrix for
  `LEVEL` (the no-Fable columns while `NO_FABLE = on`) to every ...". Leave the rest of the line,
  including the escalation exception, as it is. Its final sentence becomes: "FABLE FAILURE HANDLING
  (Phase 1) applies to every call that passes `model: fable` - there are none while `NO_FABLE = on`."
- Escalation table (lines 165-170): **no change**.

#### 5.1.7 FABLE FAILURE HANDLING (lines 102-139)

- **Line 102 header:** append to the italic scope note, before the closing `:_` - "It never applies
  while `NO_FABLE = on`, because no call passes `model: fable` then".
- **Lead-in (after line 105, "If that happens:"):** add one new paragraph before the first
  sub-bullet:

```markdown
  A failure of a call that did not pass `model: fable` is not a Fable failure: do not offer Retry /
  Opus for it.
```

- **Attended pause message (lines 110-112):** replace the quoted block with:

```markdown
    > Level `--[high|max]` could not start the [architect / QA] on Fable 5.2. Resolve the prompt
    > above (or run `/model` to check availability), then reply **Retry** to try Fable again, or
    > **Opus** to switch this session to no-Fable mode (Opus 5.5 at xhigh wherever Fable was used).
    > To stay off Fable from the start of a run, use `--no-fable` or set `CPM_NO_FABLE=1`.
```

- **Line 113** ("Do not silently downgrade to Opus 5.5, and do not continue the pipeline. Wait for
  the reply.") stays.
- **Lines 114-119** - replace everything from "On **Opus** (accept **Standard** as a synonym)" to
  "Other overrides are unaffected." with:

```markdown
    On **Opus** (accept **Standard** and **No-Fable** as synonyms), set `NO_FABLE = on` for the rest
    of the session, announce the no-Fable table for `LEVEL` once, and re-run that call from the
    no-Fable columns (`effort: xhigh`, no `model`). From then on no call passes `model: fable`, so
    this pause cannot recur in the session, and every other agent that would have used Fable runs
    from the no-Fable columns too. Fable comes back only through the runtime level changes rule (an
    explicit request for Fable, confirmed by the user).
```

  This deletes the 0.5.0 per-agent fallback wording in full: "re-run that call without `model` but
  keeping any `effort` from the override matrix", "Keep that agent off Fable for the rest of the
  session, even if `LEVEL` later changes, unless the user explicitly asks for Fable again", "While
  the fallback is in force, treat any `model: fable` cell for that agent as "no model"", and "Other
  overrides are unaffected". None of it may survive - there is no per-agent state any more.
- **Unattended abort message (lines 126-130):** replace the "Re-run at a level ..." sentence with -
  "Re-run with `--no-fable` (or set `CPM_NO_FABLE=1`) to run this level without Fable, re-run at a
  level that does not use Fable for this agent (`--high` uses Fable for the architect only; default
  and `--low` use none), or resolve Fable availability and try again."
- **Line 134** ("Stop. Do not fall back to Opus 5.5, and do not continue the pipeline.") stays: an
  unattended run never switches to no-Fable mode by itself.
- Everything else in the block (disarm ordering, the QA working-tree warning) is unchanged.

### 5.2 `commands/pm-auto.md`

- **ARM (line 38-41 list):** add a fourth capture -
  "- `echo "$CPM_NO_FABLE"` -> NO_FABLE_ENV (may be empty)".
- **After the `SESSION_UUID` empty check, before "Write ...":** add -

```markdown
No-Fable mode is on for this run if `--no-fable` is one of the leading flags of `$ARGUMENTS` (the
unbroken run of `--low`, `--high`, `--max`, `--complex` and `--no-fable` tokens at the very start),
or if NO_FABLE_ENV, trimmed and compared case-insensitively, is `1`, `true`, `yes` or `on`. This is
used only for the confirmation below. The `pm` pipeline resolves it itself and reuses NO_FABLE_ENV
rather than reading the variable again.
```

- **Arming confirmation (lines 71-74):** keep the existing bullet, add one sentence and an omit
  rule, and add a sibling bullet. Follows the existing "(Omit this bullet if ...)" convention used
  by the Active exemptions bullet:

```markdown
> - If `--high`, `--max` or `--complex` was passed, the architect (`--high`, `--max`) and QA
>   (`--max`) run on Fable 5.2, which is entitlement- and credit-gated. If it is unavailable in
>   this unattended run, the pipeline aborts and disarms permissionless mode rather than waiting
>   for input. `--low` and the default level do not use Fable. To avoid Fable at any level, add
>   `--no-fable` or set `CPM_NO_FABLE=1`. (Omit this bullet if no-Fable mode is on.)
> - **No-Fable mode is on** (`--no-fable` or `CPM_NO_FABLE`, whichever applies): Fable 5.2 will
>   not be called in this run. At `--high` and `--max` the architect, and QA at `--max`, run on
>   Opus 5.5 at xhigh effort instead. (Omit this bullet if no-Fable mode is off.)
```

- **Pipeline note (lines 81-83):** replace with -

```markdown
If `$ARGUMENTS` begins with a level flag (`--low`, `--high`, `--max`, or its alias `--complex`)
and/or the `--no-fable` modifier, in either order, they are forwarded to the `pm` pipeline, which
parses and consumes them there. Pass `$ARGUMENTS` through unchanged - do not strip or reorder the
flags. They are not written to the flag file and never become part of the task description.
```

- Pre-flight, the flag-file JSON and DISARM are unchanged. `NO_FABLE` is **not** written to the flag
  file; the hook does not need it.

### 5.3 `README.md`

All edits outside the `<!-- deny-list-generated-* -->` markers.

1. **Usage (after line 84):** add a third example line -
   `/chrismou-project-manager:pm --high --no-fable Add rate limiting to the public API endpoints`.
2. **Effort levels intro (line 117):** "Both commands accept one level flag as the first argument" ->
   "Both commands accept one level flag at the start of the arguments, optionally combined with
   `--no-fable` (see [No-Fable mode](#no-fable-mode))".
3. **Levels table (lines 119-124):** unchanged.
4. **Flag rules paragraph (line 131):** "The flag must be the first token on the command line" ->
   "Flags must come first on the command line, before the task". Add: `--no-fable` is a modifier and
   can sit before or after the level flag; a near-miss such as `--nofable` makes the orchestrator ask
   rather than guess. Keep the rest.
5. **Runtime changes (line 137):** add - while no-Fable mode is on, explicitly asking for Fable makes
   the orchestrator ask before turning it off for the session; saying "no Fable" at a gate turns it
   on; naming a level never changes it.
6. **Pinning (line 141):** append - "With `CLAUDE_CODE_EFFORT_LEVEL` set, no-Fable mode cannot apply
   its `xhigh` step-up: those agents run on Opus 5.5 at the pinned effort."
7. **New block `#### No-Fable mode`** placed immediately before `**Fable availability:**` (line 143).
   It must be a real heading so the `#no-fable-mode` anchor resolves. Content:
   - What it is for: subscriptions where Fable is disabled.
   - Two switches: the `--no-fable` flag (per run) and `CPM_NO_FABLE` (per machine). Accepted values
     `1` / `true` / `yes` / `on`; anything else is off. Either one turns it on.
   - A `settings.json` snippet:

     ```json
     {
       "env": {
         "CPM_NO_FABLE": "1"
       }
     }
     ```

     plus: restart Claude Code sessions after changing it; a shell `export CPM_NO_FABLE=1` works too.
   - Effect, in one sentence and the two-column table from §4.4 ("Runs as" wording: Opus 5.5 / xhigh).
     State that `--low` and the default level are unaffected, so the flag is harmless there.
   - Why xhigh: so `--high` still gives the Architect a step up over the default level, and `--max`
     still gives QA a step up over `--high`.
   - The variable is read with one Bash call (`echo "$CPM_NO_FABLE"`) and only at `--high` / `--max`
     (always while arming `pm-auto`). If attended `pm` prompts for it, allow it once or add an allow
     rule for that command.
   - Caveats: an organisation effort cap can clamp `xhigh` silently - use the verification script
     below; expected sidecar value is `claude-opus-5-5/xhigh` with requested `-/xhigh`.
8. **Fable availability (lines 145-148):** add a lead sentence - "If Fable is not available on your
   subscription at all, use [No-Fable mode](#no-fable-mode): Fable is never called and none of the
   following applies." In the `pm-auto` bullet, "Re-run at a level that does not use Fable for that
   agent" -> "Re-run with `--no-fable`, or at a level that does not use Fable for that agent".
   Rewrite the `pm` (attended) bullet (line 147) for the new `Opus` behaviour: "The pipeline pauses
   and reports what happened. Reply `Retry` to try Fable again, or `Opus` to switch the rest of the
   session to no-Fable mode: every agent that would have used Fable runs on Opus 5.5 at xhigh, so
   there is no second pause later in the run. To go back to Fable, ask for it at a gate and
   confirm." Remove "(QA keeps its effort)". Add one sentence marking the change: "Before 0.6.0,
   `Opus` moved only the failed agent to Opus 5.5 and kept its effort."
9. **Agents (after the table, line 333):** add - "With [No-Fable mode](#no-fable-mode) on, the
   `fable` cells change as follows; every other cell is as above." and a small table:

   | Agent | `--high` + no-Fable | `--max` + no-Fable |
   | --- | --- | --- |
   | architect | claude-opus-5-5 / xhigh | claude-opus-5-5 / xhigh |
   | qa-tester | claude-opus-5-5 / high (unchanged) | claude-opus-5-5 / xhigh |

   Full pinned IDs, matching the section's rule that a cell shows an alias only where a `model`
   override is passed.
10. Project structure block: no change (no new files).

### 5.4 `.claude-plugin/plugin.json`

`"version": "0.5.0"` -> `"0.6.0"`. `version-bump.yml` requires strictly greater than the base.

### 5.5 `CHANGELOG.md` (documenter, Phase 3 - the coder must not touch it)

New `## [0.6.0] - <date>` above `[0.5.0]`:
- **Added** - No-Fable mode: the `--no-fable` modifier and the `CPM_NO_FABLE` variable; what changes
  (Fable cells become Opus 5.5 at xhigh; `--low` and default unaffected); order-tolerant with the
  level flag; the near-miss prompt; gate feedback asks before overriding, and "no Fable" at a gate
  turns it on.
- **Changed** - **behaviour change from 0.5.0:** in an attended `/pm` run, replying `Opus` after a
  Fable failure now switches the whole session to no-Fable mode (every agent that would have used
  Fable runs on Opus 5.5 at xhigh, with no second pause). In 0.5.0 it moved only the failed agent to
  Opus 5.5 and kept that agent's effort. Fable can be requested again at a gate, with confirmation.
  The unattended `/pm-auto` abort is unchanged.
- **Changed** - Fable failure handling is skipped in no-Fable mode and its messages now point at it;
  `pm-auto` reads `CPM_NO_FABLE` while arming and reports no-Fable mode in the arming confirmation.
- Do not reword the `0.5.0` or `0.4.0` entries.

### 5.6 Branch and version - do first

1. `git checkout main && git pull`; expect HEAD `86b1f02` or later.
2. `jq -r .version .claude-plugin/plugin.json` -> expect `0.5.0`. If not, stop and re-derive.
3. `git checkout -b feature/no-fable-option`.
4. Set `version` to `0.6.0`.

---

## 6. Logic changes - summary

1. Parser: one leading level token -> a run of leading flags (one level at most, plus the modifier).
2. New sticky session value `NO_FABLE`, from the flag or a lazily read environment variable.
3. Three matrix cells get a no-Fable variant (`effort: xhigh`, no `model`).
4. Runtime rule: Fable requests ask first when `NO_FABLE = on`; "no Fable" feedback turns it on.
5. Fable failure handling explicitly out of scope while `NO_FABLE = on`; messages updated. The
   attended `Opus` reply sets `NO_FABLE = on` for the session and the per-agent fallback state from
   0.5.0 is removed (behaviour change).
6. `pm-auto` reads the variable while arming and reports the mode.

No hooks, scripts, JSON schemas or agent files change.

---

## 7. QA / verification plan

The installed plugin is what `/pm` runs. To test this branch live, install from the working tree and
**restart all Claude Code sessions** first (stale plugin cache).

### 7.1 Static checks

1. `grep -n 'no-fable\|NO_FABLE' commands/pm.md commands/pm-auto.md README.md` - present in all three;
   the variable is spelled `CPM_NO_FABLE` everywhere, the state `NO_FABLE`.
2. `grep -c 'model: fable' commands/pm.md` - the main matrix still has exactly its three Fable cells;
   the no-Fable table has none.
3. No-Fable tables in `pm.md` (announcement and overrides) and README match §4.4 cell for cell.
4. `grep -nP '[\x{2013}\x{2014}\x{2212}]' <changed lines>` - no en dash, em dash or Unicode minus in
   any **added** line (existing lines, including the `—max` example, are exempt).
5. `grep -n '\$[0-9]' commands/pm.md commands/pm-auto.md` - nothing (argument substitution trap).
6. `jq -r .version .claude-plugin/plugin.json` -> `0.6.0`.
7. `bash hooks/generate-readme-section.sh && git diff --quiet README.md` after committing README
   edits - the deny-list section must be untouched.
8. README `#no-fable-mode` anchor resolves to a real heading; three links point at it.
9. `grep -n 'Keep that agent off Fable\|fallback is in force\|keeping any `effort`\|Other overrides are unaffected' commands/pm.md`
   - nothing. The 0.5.0 per-agent fallback wording must be gone.
10. `git diff --stat` touches only `commands/pm.md`, `commands/pm-auto.md`, `README.md`,
   `.claude-plugin/plugin.json` (and `CHANGELOG.md` after Phase 3). No `agents/` or `hooks/` changes.

### 7.2 Parsing table (orchestrator behaviour)

`env` is the value of `CPM_NO_FABLE`; "not read" means no Bash check may be run.

| Input | env | `LEVEL` | `NO_FABLE` | `TASK` / behaviour |
| --- | --- | --- | --- | --- |
| `fix login` | unset | default | not read | `fix login`; prints nothing |
| `fix login` | `1` | default | not read (attended `pm`) | `fix login`; prints nothing |
| `--high fix login` | unset | high | off (read once) | Fable architect - unchanged from 0.5.0 |
| `--high fix login` | `1` | high | on (env) | no-Fable table announced |
| `--high --no-fable fix login` | unset | high | on (flag), env not read | `fix login` |
| `--no-fable --high fix login` | unset | high | on (flag) | `fix login` |
| `--no-fable --complex fix login` | unset | max | on | alias note + no-Fable table |
| `--no-fable fix login` | unset | default | on (flag) | one-line "no effect at this level" note |
| `--low --no-fable fix login` | unset | low | on (flag) | low table + the one-line note |
| `--no-fable --no-fable --high fix` | unset | high | on | `fix` |
| `--high --no-fable --max fix` | - | - | - | ask which level |
| `--high --max fix` | - | - | - | ask which level (regression) |
| `--no-fable` / `--high --no-fable` | - | - | - | ask for the task |
| `--nofable --high fix` | - | - | - | ask whether `--no-fable` was meant |
| `--high --no-Fable fix` | - | high | - | ask whether `--no-fable` was meant |
| `--high fix the --no-fable docs` | unset | high | off (read) | flag text stays in the task |
| `add a --no-fable flag to the CLI` | unset | default | not read | unchanged |
| `--high fix` | `TRUE`, ` yes `, `on` | high | on | |
| `--high fix` | `0`, `false`, empty | high | off | |
| `--high fix` | `enabled` | high | off | says once the value is not recognised |

Every row of the 0.5.0 plan's §7.2 table must still pass. Also confirm no plan filename slug
contains flag residue (`no-fable`, `high`).

### 7.3 Live checks (verify with the README sidecar script)

| # | Check | Expected | Blocking |
| --- | --- | --- | --- |
| N1 | `pm --high --no-fable <trivial task>` through Implement | architect `claude-opus-5-5/xhigh` (requested `-/xhigh`), coder `claude-opus-5-5/medium`, qa `claude-opus-5-5/high`, reviewer `claude-sonnet-5-5/high`; **no** `claude-fable-*` anywhere | Yes |
| N2 | `pm --max --no-fable` | architect and qa `claude-opus-5-5/xhigh`, coder and reviewer `claude-opus-5-5/high` | Yes |
| N3 | `"env": {"CPM_NO_FABLE": "1"}` in `.claude/settings.local.json`, restart, `pm --high <task>` | Same as N1; announcement names `CPM_NO_FABLE` as the source. Confirms `settings.json` env reaches the Bash tool | Yes |
| N4 | N3 environment, `pm <task>` at default | No Bash check before the architect, nothing announced, identical to 0.5.0 | Yes |
| N5 | Stickiness | Clarification re-runs and QA re-verification loops keep the no-Fable cells | Yes |
| N6 | GATE 1 "No - use Fable" with `NO_FABLE = on` | The Fable / Keep question appears; **Keep** -> architect stays `claude-opus-5-5/xhigh`; **Fable** -> next architect requests `fable` | Yes |
| N7 | GATE 1 "No - redo at max" with `NO_FABLE = on` | No question; max no-Fable table announced | No |
| N8 | Default run, GATE 1 "No - redo at high", env `1` | Variable read at that point; no-Fable table announced | No |
| N9 | `pm-auto --high --no-fable <task>` | ARM confirmation shows the no-Fable bullet and not the Fable warning; flags consumed; flag file armed and disarmed as before | Yes |
| N10 | `pm-auto --high <task>`, env unset | Fable warning bullet with the new `--no-fable` hint; behaviour otherwise as 0.5.0 | Yes |
| N11 | Does `echo "$CPM_NO_FABLE"` raise a permission prompt in attended `pm`? | Record the answer; if it prompts, confirm the README note is accurate | No |
| N12 | `CLAUDE_CODE_EFFORT_LEVEL=medium` + `pm --high --no-fable` | One-time notice naming the architect; run continues; architect `claude-opus-5-5/medium` | No |
| N13 | Regression: `pm --high` and `pm --max` with no flag and env unset | Fable requested exactly as in 0.5.0; a Fable failure still pauses (attended) or aborts and disarms (`pm-auto`) | Yes |
| N14 | Attended Fable failure at `--max` on the architect, reply `Opus` | No-Fable table announced once; architect re-runs `claude-opus-5-5/xhigh`; QA later runs `claude-opus-5-5/xhigh` with **no second pause**; no `fable` request after the reply | Yes |
| N15 | After N14, GATE 1 or GATE 2 "No - use Fable" | The Fable / Keep question appears and names the earlier `Opus` reply as the reason; **Fable** -> next architect requests `fable` | No |
| N16 | Attended Fable failure, reply `Retry` | Fable is tried again; `NO_FABLE` stays off | No |
| N17 | `pm-auto --high` Fable failure, env unset | Abort, `.claude/.pm-permissionless.json` gone, no switch to no-Fable mode; message suggests `--no-fable` | Yes |

Cheaper partial alternative for N1/N2: spawn each agent directly with the no-Fable cells and a "reply
OK, use no tools" prompt, then check the sidecars (the §2.1 probe already did this for QA at xhigh).
One full run (N1) is still needed to prove `pm.md` passes the right parameters. If Fable cannot be
exercised on the test subscription, list N6's **Fable** branch, N13 and N15-N16 under
`Not verified:`. N14 and N17 need a Fable call that fails, which a subscription without Fable
provides for free.

---

## 8. Potential side effects for the QA agent

- **A new Bash call in attended `pm`** at `--high` / `--max` (never at `low` / default). It may
  prompt for permission once. This is the only behaviour change for users who do not opt in.
- **Announcement text changes** at `--high` / `--max` only when no-Fable mode is on, plus a one-line
  note when `--no-fable` is passed at `low` / default.
- **Parser rewrite.** The leading-flag loop replaces the single-token rule. Every 0.5.0 parsing
  outcome must be unchanged; the "two level flags -> ask" rule now also has to fire when a
  `--no-fable` sits between them.
- **`pm-auto` arming confirmation** now has two mutually exclusive bullets: the Fable warning when
  no-Fable mode is off, the no-Fable bullet when it is on. Both must never print together.
- **The `Opus` reply behaves differently from 0.5.0.** It now changes every Fable agent for the rest
  of the session and raises effort to xhigh, where it used to change one agent and keep `high`. Anyone
  relying on "architect on Opus, QA still on Fable" at `--max` loses that combination.
- **Cost.** Opus 5.5 at xhigh is about 1.66x the cost of Opus 5.5 at high by Claude Code's own cost
  index, and QA at `--max` runs in loops.

---

## 9. Non-obvious side effects and traps

- **Do not pass `model: opus` to the architect or QA** in the no-Fable cells. It looks equivalent but
  swaps the pinned `claude-opus-5-5` for an unpinned alias (A1). Conversely, the coder and reviewer
  cells keep their existing `model: opus`.
- **QA at `--max` replaces its effort.** The Fable cell carried `effort: high`; the no-Fable cell is
  `effort: xhigh`, not both and not `high`.
- **`xhigh` can be silently clamped** by an organisation or settings effort cap - plausible on exactly
  the office subscriptions this targets. Then `--high --no-fable` gives the architect no step up and
  nothing reports it in-run. Only the sidecar script shows it. Documented, not fixed.
- **`CLAUDE_CODE_EFFORT_LEVEL`** removes the `effort` parameter: same outcome, but this one the
  orchestrator can see and must announce (§4.5).
- **Environment changes need a session restart**, and the variable is read at most once per session.
  Editing `settings.json` mid-session does nothing until restart.
- **The variable is not read at `low` / default in attended `pm`.** A run that starts at default and
  is raised at a gate must read it then (N8). This is the easiest step for the orchestrator to skip;
  the failure mode is a Fable call that then goes through normal failure handling - safe, but it
  defeats the feature.
- **`pm-auto` and `pm` both evaluate no-Fable mode.** `pm-auto`'s check is advisory (for the arming
  text) and uses the same leading-flag definition; `pm` is the authority. They can disagree only at
  `low` / default with the variable on, where `pm-auto` says the mode is on and `pm` prints nothing -
  harmless, since nothing uses Fable there.
- **One "off Fable" state only.** The 0.5.0 per-agent fallback is gone; `Opus` sets the session-wide
  `NO_FABLE`. Leaving any of the old fallback sentences in `pm.md` would give the orchestrator two
  conflicting instructions for the same reply (static check 7.1.9).
- **`Opus` after a transient failure also takes QA off Fable.** A one-off credit or consent hiccup on
  the architect at `--max` now costs the run Fable for QA as well, unless the user asks for Fable
  again at a gate. `Retry` is the reply for transient failures; the pause message says what `Opus` does.
- **The `Opus` reply raises cost as well as changing model**: `xhigh` instead of the `high` that 0.5.0
  kept, on every affected agent.
- **Supersedes assumption A6 of the 0.5.0 plan** ("an Opus fallback for a Fable agent is sticky for
  that agent for the session"). Do not edit that plan; this one records the change.
- **After a confirmed "Fable" override**, `NO_FABLE` is off, so a Fable failure goes through normal
  failure handling again - in `pm-auto` that means abort and disarm. Correct, but worth knowing.
- **Task text that starts with a flag word is consumed.** `/pm --no-fable option needs docs` runs the
  task "option needs docs" with no-Fable on. Relevant when working on this repo itself: start such
  tasks with an ordinary word.
- **Argument substitution.** `$1`, `$2` and `$ARGUMENTS[...]` in command files are replaced by Claude
  Code. `$CPM_NO_FABLE` is safe; `CPM_NO_FABLE=$1` would not be.
- **`echo "$CPM_NO_FABLE"` leaks nothing else.** Do not "simplify" it to `env` or `printenv` with no
  argument - that would dump every environment variable, including secrets, into the transcript.
- **README anchor.** `#no-fable-mode` needs a real heading; a bold pseudo-heading like the existing
  `**Fable availability:**` has no anchor.
- **`check-readme.yml`** runs on any README change; keep edits outside the deny-list markers.
- **`version-bump.yml`** fails the PR without the `0.6.0` bump.
- **Stale plugin cache.** Restart sessions before concluding the flag "does not work".
- **This very `/pm` run** uses the installed 0.5.0 plugin, which does not know `--no-fable`. Expected.

---

## 10. Assumptions

1. **A1 - No-Fable cells pass `effort: xhigh` and no `model`** for the architect and QA, relying on
   their pinned `claude-opus-5-5` frontmatter, rather than the literal "`model: opus`" of the
   request. Same model and effort; pinned instead of aliased; consistent with the file's own rules
   and the way 0.5.0's Opus fallback already worked (§4.4).
2. **A2 - The variable is named `CPM_NO_FABLE`**, as suggested in the request. It becomes public
   interface on release.
3. **A3 - "On" values are `1`, `true`, `yes`, `on`** (case-insensitive, trimmed). Unrecognised
   non-empty values are off with a one-time notice, not on.
4. **A4 - The variable is read lazily** (only at `high` / `max` in attended `pm`; always while arming
   `pm-auto`), to avoid a new Bash call for default-level users.
5. **A5 - Read via `echo "$CPM_NO_FABLE"`**, matching `pm-auto.md`'s existing convention, not `printenv`.
6. **A6 - The flag and the variable only turn the mode on.** No `--fable` flag and no way to force
   Fable from the command line when the variable is set; the only route back is gate feedback plus
   confirmation, for that session only.
7. **A7 - On "Keep", the level is still raised to at least `high`**, since that is what a Fable
   request maps to today.
8. **A8 - "No Fable" feedback at a gate turns the mode on** without confirmation. Not requested, but
   it closes an otherwise undefined case and is the restrictive direction.
9. **A9 - Near-miss guard** (`--nofable` and similar ask rather than run). Not requested; added
   because a silent miss aborts an unattended run.
10. **A10 - `--no-fable` at `low` / default prints a one-line note**; the variable alone prints nothing there.
11. **A11 - Version `0.6.0`** (new feature, minor). CHANGELOG is the documenter's output.
12. **A12 - Historical CHANGELOG entries and existing plans are not reworded.**

---

## 11. Open questions

Resolved by this plan (non-blocking):
- Is `xhigh` valid for the Agent tool and Opus 5.5? **Yes** - schema, model metadata and a live probe (§2.1).
- Can the orchestrator read the variable reliably? **Yes**, via Bash; `settings.json` `env` reaches
  Bash tool subprocesses. N3 confirms it on the branch.
- Does the coder escalation table need changing? **No** (§4.8).
- Do agents, hooks, workflows, skills or tests need changing? **No** (§2.3).

Not resolved, left to QA:
- Whether `echo "$CPM_NO_FABLE"` raises a permission prompt in attended `pm` (N11). The README note
  covers both outcomes.

Blocking: none. Q1 was answered (§0).

---

## 12. Clarifications

None outstanding. Q1 from Revision 1 was answered by the user - option (c) - and is recorded in §0
and implemented in §4.7, §5.1.5, §5.1.7, §5.3 and §5.5. Assumptions A1-A12 (§10) stand.

---

## 13. Handoff

Implementer: `coder`. Order of work:

1. §5.6 - pull `main`, verify `0.5.0`, branch `feature/no-fable-option`, bump to `0.6.0`.
2. §5.1 - `commands/pm.md`, in section order (parse, No-Fable mode, announcement, matrix, runtime,
   call sites, failure handling). In §5.1.7 the old per-agent fallback wording is deleted, not
   left alongside the new text.
3. §5.2 - `commands/pm-auto.md`.
4. §5.3 - `README.md`, outside the deny-list markers; run the generator.
5. CHANGELOG is Phase 3 (documenter), not the coder.

Risk concentrates in: the three no-Fable cells (§4.4), the `Opus` reply rewrite and the complete
removal of the 0.5.0 fallback wording (§5.1.7, N14), the lazy read on a runtime level raise
(§4.3, N8), the parser's regression surface (§7.2), and keeping `pm-auto`'s advisory check in step
with `pm`'s rule.

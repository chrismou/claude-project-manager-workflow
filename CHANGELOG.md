# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.6.0] - 2026-12-09

### Added

- **No-Fable mode** - for subscriptions where Fable is disabled. Pass `--no-fable` with a level
  flag, in either order (`--high --no-fable <task>` or `--no-fable --high <task>`). While it is
  on, no call passes `model: fable`: the architect at `--high` and `--max`, and QA at `--max`, run
  on Opus 5.5 at `xhigh` effort. `--high` still steps up over the default level and `--max` still
  steps up over `--high`. `--no-fable` is a modifier, not a level, so it does not count as a second
  level flag. At `--low` or the default level it changes nothing, and the orchestrator says so in
  one line.
- **Near-miss guard** - if the first token of the task starts with `--` and contains "fable" in any
  letter case (for example `--nofable`), the orchestrator asks whether `--no-fable` was meant
  instead of guessing. A silent miss would send a Fable call on a subscription without Fable.
- **Fable confirmation at gates** - while no-Fable mode is on, an explicit request for Fable at
  GATE 1 or GATE 2 asks the user first. Replying **Fable** turns no-Fable mode off for the rest of
  the session, and **Keep** leaves it on and still raises the level to at least `--high`. Saying
  "no Fable" at a gate turns no-Fable mode on.

### Changed

- **Behaviour change from 0.5.0:** in an attended `/pm` run, replying `Opus` after a Fable failure
  now switches the whole session to no-Fable mode. Every agent that would have used Fable runs on
  Opus 5.5 at `xhigh`, and the pipeline does not pause again later in the run. In 0.5.0 `Opus`
  moved only the failed agent to Opus 5.5 at its existing effort (`high`) and left the other agents
  on Fable. Fable comes back only when it is requested at a gate and the user confirms. The
  unattended `/pm-auto` abort is unchanged.
- Fable failure handling does not apply while no-Fable mode is on, because no call passes
  `model: fable`. The 0.5.0 per-agent fallback state is removed, and the failure messages now point
  to `--no-fable`.
- The `pm-auto` arming confirmation reports no-Fable mode when it is on. The Fable warning is shown
  only when it is off, and it now names `--no-fable` as the way to avoid Fable.

## [0.5.0] - 2026-12-09

### Added

- **Effort levels** - `/pm` and `/pm-auto` accept one level flag as the first argument:
  `--low`, the default (no flag), `--high`, or `--max`. Each level sets both the model and the
  reasoning effort of every agent, so the Architect, Coder, QA and Reviewer can each run at a
  different cost and depth. `--max` replaces the Fable-for-everything behaviour of `--complex`,
  and `--complex` is kept permanently as an alias of `--max`. The flag rules are unchanged: exact
  and case-sensitive, first token only, and a task starting with an ordinary word such as
  "high-priority" or "max retries" runs at the default level. Passing a second level flag makes
  the orchestrator ask which one was meant. For any non-default level the orchestrator announces
  the active level and each agent's model and effort before Phase 1. The level is sticky across
  all re-runs.
- **Coder escalate-on-failure** - when QA reports the same issue twice in a row, the next Coder
  fix call runs one level up. It stays escalated until QA stops reporting that issue, then
  returns to the session level. Only the Coder escalates, the session level does not change, and
  no confirmation is needed, so the rule also applies to `/pm-auto`.
- **Runtime level changes at gates** - at GATE 1 or GATE 2, an explicit request to change the
  level, effort or model moves the pipeline to that level, up or down. A generic "deeper or more
  thorough" request moves up one level, capped at `--max`. Level words used in another sense
  (for example "a high-level summary") do not change the level.
- **Effort verification in the README** - the README now includes a script that reads the
  per-session transcript sidecars and prints the requested and resolved model and effort for each
  agent, so an override that did not take effect can be spotted after a run.

### Changed

- Every agent now pins its effort explicitly in its frontmatter, in addition to its pinned model.
  An unset effort does not fall back to the API default for the model, so each agent's default
  effort is now stated rather than inherited. Default-level values: architect `opus-5-5` at
  `high`, coder `sonnet-5-5` at `high`, qa-tester `opus-5-5` at `medium`, reviewer `sonnet-5-5`
  at `high`, documenter `haiku-5-5` at `medium`.
- `documenter` moved from `claude-haiku-4-5` to `claude-haiku-5-5` and runs at `medium` effort at
  every level.
- Fable failure handling now covers every Fable call, not only Architect and QA calls at
  `--complex`. This includes a Fable spawn refused by the harness (for example because the model
  bills usage credits and the chat is not on Fable). In attended `/pm` runs the pipeline pauses
  and offers `Retry` or `Opus`, where `Opus` continues that agent on Opus 5.5 and QA keeps its
  effort. In unattended `/pm-auto` runs the pipeline aborts and disarms permissionless mode, as
  before.
- The README's "Complex mode" section is now "Effort levels", and the Agents table shows the
  model and effort for each level.

## [0.4.0] - 2026-07-28

### Added

- **Complex mode** — pass `--complex` as the first argument to either `/pm` or `/pm-auto` to
  move the pipeline up a model tier for demanding tasks: the Architect and QA run on Fable 5,
  and the Coder and Reviewer run on Opus. The Documenter is unchanged. Example:
  `/chrismou-project-manager:pm --complex Rebuild the authentication layer`. The flag is
  exact and case-sensitive (`--Complex` and `complex` alone do not activate it); a task
  starting with the ordinary word "complex" is unaffected. The mode is sticky within a
  session — once set, all agent re-runs (including clarification loops, fix loops, and gate
  loop-backs) use the complex-mode models. Runtime escalation is supported: at GATE 1 or GATE 2,
  request a deeper plan and the orchestrator will switch to the complex-mode models for
  subsequent runs.
- **Complex mode failure handling** — Fable 5 is entitlement- and credit-gated. In attended `/pm`
  runs, if Fable becomes unavailable on an Architect or QA call, the pipeline pauses and offers
  a choice: retry with Fable or continue that agent on Opus 5.5. In unattended `/pm-auto` runs,
  the pipeline aborts and disarms permissionless mode immediately (rather than waiting
  indefinitely) so the run does not block with the flag armed. See the README's "Fable
  availability" subsection for details.
- QA now runs the project's build and CI checks and exercises the changed behaviour (routes,
  pages, commands, and the user flows in the plan) instead of only reading the code and running
  the test suite. Anything it could not run is reported under a `Not verified:` heading, which
  is surfaced in the GATE 2 summary.

### Changed

- Standard-mode agent models updated, all pinned by full version ID rather than alias to ensure
  stability across future harness changes:
  - `architect`: `claude-opus-5` to `claude-opus-5-5`.
  - `coder`: `claude-sonnet-4-6` to `claude-sonnet-5-5`.
  - `qa-tester`: `sonnet` alias to `claude-opus-5-5`, so the correctness gate is stronger than
    the Coder it checks.
  - `reviewer`: `claude-sonnet-4-6` to `claude-sonnet-5-5`.
- `pm.md` command clarified to use `$TASK` (the parsed, flag-stripped task) instead of raw
  `$ARGUMENTS` in all pipeline steps. This cleanup was necessary to properly implement complex
  mode's flag parsing but has no user-visible effect on existing workflows.

## [0.3.2] - 2026-07-28

### Fixed

- Plugin failed to load its hooks on Claude Code 2.1.x with `Duplicate hooks file detected`. The
  manifest declared `"hooks": "./hooks/hooks.json"`, but Claude Code already auto-loads the
  standard `hooks/hooks.json` from the plugin root; the manifest key is only for *additional*
  hook files. The redundant declaration made the loader resolve the same absolute path twice and
  abort, so the `PreToolUse` permissionless gate and the `SessionStart` / `SessionEnd` flag
  cleanup were not registered at all. Removed the key from `.claude-plugin/plugin.json`. Hook
  behaviour is otherwise unchanged. The key had been redundant since 0.2.0; only recent Claude
  Code versions treat it as an error.

### Changed

- `.claude-plugin/plugin.json` no longer declares `agents` or `commands` either. Both were
  redundant with Claude Code's standard-directory auto-discovery of `agents/` and `commands/`,
  and unlike `hooks` they were tolerated rather than rejected. The manifest is now metadata only.
  No agent, command, or hook was added, removed, or renamed.

## [0.3.1] - 2026-07-27

### Changed

- `architect` agent model upgraded from `claude-opus-4-8` to `claude-opus-5` for improved reasoning and planning quality.

## [0.3.0] - 2026-07-21

### Breaking Changes

- **Commands renamed.** `project-manager` → `pm`, `project-manager-auto` → `pm-auto`. Invoke them
  as `/chrismou-project-manager:pm` and `/chrismou-project-manager:pm-auto`. The old names are
  gone — there are no aliases. The plugin name is unchanged, so no reinstall is required; only the
  command you type changes. Rationale: the slash-command picker prints the command name twice in a
  fixed-width column, so `<plugin>:<command> (<command>)` truncated on standard-width terminals.
  Behaviour, gates, agent roster, deny list, and hook mechanics are unchanged.

### Changed

- Command descriptions shortened so the picker line fits alongside the shorter names. `pm` is
  "Interactive dev loop (Plan > Code > QA > Review > Docs)" and `pm-auto` is "Auto-approving dev
  loop (dangerous ops still prompt)". Full permissionless semantics remain documented in the
  README.

## [0.2.1] - 2026-07-21

### Fixed

- Hooks were registered with `${CLAUDE_PLUGIN_DIR}`, which Claude Code does not set. The correct variable is `${CLAUDE_PLUGIN_ROOT}`. The unset variable expanded to an empty string, so every hook command resolved to a bare `/hooks/...` path and failed with `No such file or directory`. Two consequences: permissionless mode never actually engaged (the `PreToolUse` gate could not run, so `project-manager-auto` prompted on every tool call despite arming the flag), and because the `PreToolUse` matcher is `*`, every session in every project emitted a hook error on each tool call. `SessionStart` / `SessionEnd` flag cleanup was also silently dead, leaving stale `.pm-permissionless.json` files behind. Fixed in `hooks/hooks.json` (3 command paths) and the `SCRIPT_DIR` fallback in `hooks/permissionless-gate.sh`. No logic changed — the gate script was correct all along; only its registration was broken.

## [0.2.0] - 2026-07-18

### Breaking Changes

- **`project-manager-auto` semantics replaced.** The previous plan-mode flow — where planning ran inside Claude Code's plan mode and exiting offered "auto-accept edits" — is removed entirely. `project-manager-auto` is now a thin wrapper that arms a session-bound `PreToolUse` hook, then invokes the standard `project-manager` pipeline. Permission posture (auto-approve vs. prompt) is chosen at invocation time. The gate structure, agent roster, and unattended-scope selection are unchanged — only the permission mechanism differs.
- **`architect-auto` agent removed.** It was used exclusively by the old plan-mode `-auto` flow and has no other consumers.

### Added

- `PreToolUse` hook (`hooks/permissionless-gate.sh`) — evaluates every tool call while a permissionless flag is armed. Session-bound (2-hour TTL), fails closed on any error. Deny-list matches prompt as normal; they do not hard-block.
- `hooks/deny-list.json` — single source of truth for deny rules. Each rule carries a stable `id`, `category`, `what`, and `why`. Ids are the public API for per-project overrides and are never renamed or reused.
- Per-project overrides (`.claude/pm-deny-overrides.json`) — projects can exempt shipped rules by id, add project-specific pattern rules, or double-opt-in to exempting `path-escape` via `acknowledge_unsafe`.
- `SessionStart` / `SessionEnd` hook cleanup (`hooks/session-cleanup.sh`) — stale flag files from crashed or expired sessions are removed automatically at session boundaries.
- `hooks/generate-readme-section.sh` — regenerates the deny-list table in `README.md` from `deny-list.json`; run by CI to keep docs and rules in sync.
- `.github/workflows/check-readme.yml` — CI job that fails if `README.md` is out of sync with `deny-list.json`.
- README: "Two ways to run it" rewritten to document the new `-auto` semantics; deny-list section (generated from `hooks/deny-list.json`); per-project overrides section with worked examples, precedence rules, and `path-escape` / `acknowledge_unsafe` caveat.
- Flag file (`.claude/.pm-permissionless.json`) added to `.gitignore`.

## [0.1.0] - 2026-07-16

### Changed

- Plugin extracted into its own repository (`chrismou/claude-project-manager-workflow`); the marketplace (`chrismou/claude-plugins`) now references it with a github source.
- Plugin renamed from `chrismou-claude-plugins` to `chrismou-project-manager` — commands are now invoked as `/chrismou-project-manager:project-manager` and `/chrismou-project-manager:project-manager-auto`. Existing installs under the old name must be uninstalled and reinstalled.

## [0.0.7] - 2026-07-15

### Changed

- `project-manager` command now implements the full 3-phase pipeline (Plan → Implement → Document) with built-in clarification gating and unattended-scope selection. This promotion replaces the former `project-manager-test` behaviour.
- `architect` agent now runs on `claude-opus-4-8` (upgraded from `claude-sonnet-4-6`) and surfaces structured clarifications: Assumptions, Open Questions, and Non-Obvious Side Effects, with a machine-readable `CLARIFICATIONS_NEEDED:` block for decision-forcing questions before implementation.

### Removed

- `project-manager-test` command — the 3-phase pipeline with clarifications and unattended-scope gating is now the standard `project-manager` flow.
- `architect-test` agent — the clarifications workflow is now built into the base `architect` agent.

## [0.0.6] - 2026-06-30

### Fixed

- `project-manager-test` command now properly gates unattended execution scopes. Added UNATTENDED-SCOPE selection gate that triggers only when GATE 1 response implies unattended execution. Users select either "Entire process" (Implement + Document run back-to-back, skipping GATE 2) or "Implementation only" (Implement runs unattended, then stops at GATE 2 for confirmation before Document). This fixes a bug where unattended phrasing alone was incorrectly interpreted as authorization to skip all remaining gates.

## [0.0.5] - 2026-06-26

### Changed

- `project-manager-test` command now uses a streamlined 3-phase pipeline (Plan → Implement → Document) instead of 4 stages, reducing user confirmation gates from 4 to 2. The Code, QA, and Review agents now iterate automatically within the Implement phase without user interruption; only gates remain after planning and after implementation converges. Clarification questions and internal QA/review loops are preserved.

## [0.0.4] - 2026-06-24

### Added

- CI `version-bump` workflow — every PR into `main` must raise `plugin.json` (and keep `marketplace.json` in sync) to a version strictly greater than the base branch, or the check fails and the merge is blocked.

## [0.0.3] - 2026-06-24

### Added

- `project-manager-test` slash command — an isolated copy of `project-manager` that trials the architect clarifying-questions flow without affecting the existing commands; calls the `architect-test` agent.
- `architect-test` agent — a copy of the base `architect` that surfaces Assumptions, Open Questions, and Non-Obvious Side Effects, and emits a machine-readable `CLARIFICATIONS_NEEDED:` block so the command can gate the pipeline on decision-forcing questions before implementation.

## [0.0.2]

### Added

- `project-manager-auto` slash command — a variant of the dev loop where planning runs inside Claude Code plan mode, so the user reviews the drafted plan and then picks "auto-accept edits" at the plan-mode approval dialog to run the implementation, QA, and review stages unattended.
- `architect-auto` agent — a read-only architect for the plan-mode flow that returns the design doc as text for the project manager to persist, rather than writing the plan file itself.

## [0.0.1] - 2026-06-18

### Added

- `project-manager` slash command — orchestrates the full end-to-end dev loop, routing tasks through planning, implementation, QA, review, and documentation stages.
- `architect` agent — analyses requirements and produces a structured implementation plan saved to a plan file before any code is written.
- `coder` agent — executes the architect's plan with precision, applying `Write`/`Edit` operations and self-correcting on unexpected errors.
- `qa-tester` agent — reviews newly written code for bugs, edge cases, missing error handling, and test-coverage gaps after implementation is complete.
- `reviewer` agent — audits code for security vulnerabilities, performance issues, and best-practice violations.
- `documenter` agent — updates technical documentation and appends a concise entry to `CHANGELOG.md` at closeout.

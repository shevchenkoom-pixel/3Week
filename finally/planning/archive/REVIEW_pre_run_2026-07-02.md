# Review: Working-Tree Changes vs `14550e1 "Ready for Teams"`

**Reviewer:** `reviewer` subagent (read-only: Read/Glob/Grep)
**Scope:** `git diff HEAD` + untracked files
**Verdict:** REQUEST CHANGES

---

## Change Summary

| # | File | Status | Nature | Highest severity |
|---|------|--------|--------|------------------|
| 1 | `.claude/settings.json` | Modified | Replaced `enabledPlugins` with a `Stop` hook that auto-spawns `claude -p` | **Critical** |
| 2 | `planning/PLAN.md` (L458-499) | Modified | Appended `## Review Feedback` (Questions/Clarifications/Feedback/Simplify) | Minor |
| 3 | `.claude/agents/reviewer.md` | Untracked | Subagent def; writes to `planning/REVIEW.md` | **Major** |
| 4 | `.claude/commands/doc-review.md` | Untracked | Slash command; typo "simlify" | Minor |
| 5 | `planning/REVIEW.md` | Untracked | Uppercase review artifact | Major (dup) |
| 6 | `planning/review.md` | Untracked | Lowercase review artifact (hook target) | Major (dup) |
| 7 | `planning/archive/REVIEW_*.md` ×10 | Untracked | Accumulating prior-pass snapshots | **Major** (evidence) |

---

## Critical

**C1 — The `Stop` hook is an unbounded self-triggering review loop.** `.claude/settings.json:9` fires a full `claude -p` agent on every Stop event. Its only brakes are:
- `grep -q '"stop_hook_active":true'` — guards direct re-entrancy of the same hook, but the spawned `claude -p` is a *separate* invocation whose own Stop can re-arm the cycle; and
- `git diff HEAD --quiet` — the exit gate. But the spawned agent's toolset includes `Write` and its instruction is to write `planning/review.md`. **Writing that file keeps the working tree permanently dirty**, so `git diff HEAD --quiet` never returns clean, so the hook keeps firing on every subsequent Stop. The 10 accumulating `planning/archive/REVIEW_*.md` snapshots are the physical audit trail of this loop already having run 10+ times. This is the root cause behind items C1/M1/M2 and must be fixed before merge.

**C2 — Granted `Write` + `Task` with no path constraint.** `--allowedTools` at `settings.json:9` passes `Write` and `Task` unrestricted. `Task` lets the spawned agent recursively launch more subagents (further multiplying spend), and `Write` is unscoped (any path). At minimum drop `Task`, and if auto-review is truly wanted, gate it behind a manual command rather than an unconditional `Stop` hook. Every firing is a paid Opus run launched silently (`> /dev/null 2>&1`), so failures are invisible.

---

## Major

**M1 — Instruction target mismatch guarantees a dangling artifact.** Three sources disagree on the output filename:
- `.claude/settings.json:9` (Russian prompt) → `planning/review.md`
- `.claude/agents/reviewer.md:8` → `planning/REVIEW.md`
- `.claude/commands/doc-review.md` → appends in-place to the doc named by `$ARGUMENTS`

On case-insensitive Windows (this env) `REVIEW.md` and `review.md` collide to one file; on Linux CI they are two. Both currently exist untracked (items 5 & 6), which is the observable symptom. Pick one canonical path and make all three agree.

**M2 — Language policy violation.** `settings.json:9` embeds a Russian-language prompt in an otherwise English-only repo (CLAUDE.md and PLAN.md are English; the task brief explicitly calls this out). This is a maintainability and reviewability problem — a config file is the worst place for the sole non-English string, since few reviewers will parse it. Translate to English.

**M3 — Review artifacts are untracked and unmanaged.** `planning/REVIEW.md`, `planning/review.md`, and 10 `planning/archive/REVIEW_*.md` files are all untracked. Either they are real project docs (then commit them and add a `.gitignore` policy for the archive), or they are machine exhaust (then gitignore the lot). Right now they pollute `git status` and, per C1, actively prevent the hook's clean-exit gate from ever succeeding.

**M4 — `reviewer.md` frontmatter cannot satisfy the hook's own contract.** `.claude/agents/reviewer.md:4` declares `tools: Read, Glob, Grep` (no `Write`), yet the settings hook instructs this same subagent to *write* `planning/review.md`. A subagent without `Write` cannot produce the file. The hook only "works" because the top-level `claude -p` was separately granted `Write` — the subagent definition is internally inconsistent with the task it is handed.

---

## Minor

- **N1 — Typo "simlify"** in `.claude/commands/doc-review.md` (should be "simplify"). This is a user-facing prompt string.
- **N2 — `doc-review.md` scope drift.** The command tells the agent to "add … to a new section at the end" of the doc in-place, whereas the `reviewer` agent + hook write to a *separate* file. Two different review workflows now coexist with no stated precedence.
- **N3 — PLAN.md `## Review Feedback` (L460) placement.** The section sits after the `---` at L458, appended past the Testing Strategy. It reads as reviewer notes embedded in a spec doc. Consider moving to a dedicated `planning/REVIEW.md` (once M1/M3 resolve the naming) so PLAN.md stays a clean specification.
- **N4 — PLAN.md content quality is genuinely good** (see Strengths) but a few bullets duplicate concerns already resolved in `planning/archive/` (e.g., Massive/Polygon naming, lazy-init timing). Cross-reference the archive to avoid re-litigating settled points.

## Suggestion

- **S1** — If auto-review is desired, convert the `Stop` hook into an explicit `/doc-review` invocation, or add a sentinel (e.g., write output to a gitignored path AND check a marker) so the clean-exit gate can actually be reached.
- **S2** — Add `planning/archive/` and `planning/review*.md` to `.gitignore` if they are ephemeral.
- **S3** — Pin the spawned model / add `--max-turns` to bound cost per firing.

---

## How this differs from the 10 prior archived passes

The archived `REVIEW_*.md` passes overwhelmingly critique **PLAN.md's domain content** (SSE cadence, change-% reference, trade-path reuse). This review instead centers on the **`.claude/` tooling diff**, which those passes largely could not see because each was itself a product of the loop reviewing PLAN.md only. New/extended findings not in the archive:
- The concrete **clean-exit-gate failure mechanism** (C1): the review-writing action is what keeps the tree dirty and re-arms the hook — the archive's growth is the proof, not just a smell.
- The **three-way filename contract mismatch** (M1) across settings/agent/command.
- The **subagent-lacks-Write contradiction** (M4).
- The **Russian-string policy violation** located precisely at `settings.json:9` (M2).

## Meta-issue

This is at least the **11th** review of essentially the same diff (10 snapshots in `planning/archive/` plus this one). The archive is not incidental — **it is direct evidence of an unresolved hook/agent defect.** A healthy setup would produce one review and then exit clean; instead each run deposits a new dated artifact and dirties the tree, guaranteeing the next Stop re-fires. The remedy is process-level (fix C1/M3), not another content pass.

## Strengths

- The PLAN.md `## Review Feedback` section (L462-499) is high quality: specific, section-cited (§6/§7/§9/§10), and correctly identifies real spec gaps — SSE-vs-simulator tick coupling (L464), watchlist∪positions SSE coverage (L476), single trade path (L496), and change-% reference definition (L485).
- The hook's guard structure shows *intent* toward safety (re-entrancy grep + diff gate); the design is close to correct and fixable.
- Splitting reviewer logic into a reusable subagent + slash command is a sound, composable pattern once the naming and permissions are reconciled.

---

## Recommended Action Plan (ordered)

1. **Neutralize the loop (C1):** disable the unconditional `Stop` hook, or re-gate it so writing the review does not keep the tree dirty (e.g., write to a gitignored path, or add an explicit sentinel to the clean-exit check).
2. **Constrain permissions (C2):** remove `Task`; scope/justify `Write`; add `--max-turns` and pin the model.
3. **Resolve the filename contract (M1/M4):** choose one canonical output path; make `settings.json`, `reviewer.md`, and `doc-review.md` agree; give `reviewer.md` the `Write` tool if it must author the file.
4. **Fix language + typo (M2/N1):** translate the Russian prompt in `settings.json:9`; correct "simlify".
5. **Decide artifact policy (M3/S2):** commit or gitignore `planning/REVIEW.md`, `planning/review.md`, and `planning/archive/REVIEW_*.md`.
6. **Relocate PLAN.md feedback (N3):** move `## Review Feedback` out of the spec into the canonical review file once (5) is settled.
7. **Address the PLAN.md substance** using the archive to avoid duplicate points.

**Verdict: REQUEST CHANGES** — the PLAN.md documentation edits are approvable on their own, but the `.claude/` tooling changes contain a self-perpetuating, silently-spending review loop (C1/C2) plus a three-way filename/permission contract mismatch (M1/M4) that must be corrected before merge.

Relevant files:
- `C:\Users\User\Downloads\Final 3 Week\finally\.claude\settings.json`
- `C:\Users\User\Downloads\Final 3 Week\finally\.claude\agents\reviewer.md`
- `C:\Users\User\Downloads\Final 3 Week\finally\.claude\commands\doc-review.md`
- `C:\Users\User\Downloads\Final 3 Week\finally\planning\PLAN.md`
- `C:\Users\User\Downloads\Final 3 Week\finally\planning\REVIEW.md`, `C:\Users\User\Downloads\Final 3 Week\finally\planning\review.md`
- `C:\Users\User\Downloads\Final 3 Week\finally\planning\archive\REVIEW_*.md` (10 snapshots)

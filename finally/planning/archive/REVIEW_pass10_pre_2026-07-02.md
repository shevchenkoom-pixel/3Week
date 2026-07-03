# Code Review — Working Tree vs HEAD

**Date:** 2026-07-02
**Reviewer:** reviewer subagent (opus)
**Baseline commit:** `14550e1` "Ready for Teams"
**Diff scope (`git diff HEAD`):** modified `.claude/settings.json`, modified `planning/PLAN.md`.
**Untracked (context, not part of the diff):** `.claude/agents/reviewer.md`, `.claude/commands/doc-review.md`, `planning/review.md` (this file), and five `planning/archive/REVIEW_*.md` snapshots.

**Case-collision note:** The reviewer subagent body targets `planning/REVIEW.md` (uppercase) while the Stop-hook prompt and this file use lowercase `planning/review.md`. On this Windows/NTFS volume both names resolve to one file; on a case-sensitive host (Linux CI, the Docker image in §11) they become two distinct files and each review pass silently forks a duplicate. Pick one spelling everywhere. See **M1**.

---

## 1. Change Summary

| File | Status | What changed | ~LOC |
|---|---|---|---|
| `.claude/settings.json` | Modified | Removed the `enabledPlugins` block (frontend-design, context7, playwright) and replaced it with a `hooks.Stop[]` entry. The hook `command` is a one-line POSIX pipeline: read stdin → `exit 0` if payload contains `"stop_hook_active":true` → `exit 0` if `git diff HEAD --quiet` → else spawn `claude -p '<Russian prompt>' --allowedTools ... > /dev/null 2>&1`. | +9 −4 |
| `planning/PLAN.md` | Modified | Appended a `## Review Feedback` section (Questions / Clarifications / Feedback / Opportunities to Simplify — 27 bullets). Pure documentation. | +43 −0 |

Infra + planning docs only. No product source (backend/frontend) touched, so no runtime/test regression risk from this diff itself. The risk surface is entirely the Stop hook.

---

## 2. Findings by Severity

### Critical

**C1 — Stop hook can recurse into an unbounded reviewer-spawn / uncapped API-spend loop.**
- **File:** `.claude/settings.json:9`
- **Problem:** Two guards are supposed to stop re-entry, and both are unreliable together:
  1. `echo "$input" | grep -q '"stop_hook_active":true'` — a zero-whitespace substring match. Claude Stop payloads are frequently serialized as `"stop_hook_active": true` (space after the colon). On the spaced form this grep does not match, so the guard never fires.
  2. `git diff HEAD --quiet && exit 0` — meant as a "nothing changed, skip" brake. But the spawned reviewer's whole job is to **write** `planning/review.md` without committing, so after the first run the tree is permanently dirty and this check always evaluates non-zero (continue). It therefore cannot serve as the recursion backstop.
- **Failure scenario:** A Stop fires with payload `{"stop_hook_active": true, ...}`. Guard 1 misses (spaced form), guard 2 sees a dirty tree (previous reviewer wrote `review.md`) → the hook spawns a fresh opus `claude -p` session. That child eventually Stops, re-triggering the hook, which again misses guard 1 and again sees a dirty tree → spawns another child. The loop continues until the user commits or kills the session — each iteration a full opus session (uncapped cost, growing process tree).
- **Proposed fix:** (a) whitespace-tolerant match: `grep -qE '"stop_hook_active"[[:space:]]*:[[:space:]]*true'`; and (b) add an independent, self-clearing lock file so a reviewer child can never spawn a grandchild, e.g. guard on a lock created before spawning and removed after, with a staleness timeout. Do not rely on `git diff --quiet` as the recursion brake, since the reviewer's own writes defeat it.

**C2 — Hook command is not portable to the environments this project targets.**
- **File:** `.claude/settings.json:9`
- **Problem:** The command assumes POSIX `sh` with `cat`, `grep`, `git`, `claude` on `PATH` and `/dev/null`. The project's primary shell here is Windows PowerShell (see env), and §11 ships the app in a Linux Docker image where the `claude` CLI is not installed. `input=$(cat)` and `> /dev/null 2>&1` are not valid in `cmd.exe`/PowerShell. On any host where `claude` is absent the whole pipeline still runs on every Stop, silently failing (output is discarded), so failures are invisible.
- **Failure scenario:** A teammate on Windows without Git-Bash-backed hook execution triggers Stop; the hook errors out silently every time, giving false confidence that auto-review is running when it is not. On CI/Docker without the `claude` CLI, same silent no-op.
- **Proposed fix:** Document the exact runtime the hook requires (POSIX sh + `claude` CLI on PATH), guard with a `command -v claude >/dev/null || exit 0` preflight, and confirm the Claude Code harness executes Stop hooks through Git Bash on this Windows host. Consider gating the hook behind an env var so it is inert in Docker/CI.

### Major

**M1 — Filename case mismatch (`review.md` vs `REVIEW.md`) forks the output on case-sensitive hosts.**
- **Files:** `.claude/agents/reviewer.md` (body says write to `planning/REVIEW.md`) vs `.claude/settings.json:9` hook prompt (says `planning/review.md`).
- **Problem:** Two different spellings of the target file. On NTFS they collide to one inode; on Linux (CI and the shipped Docker image) they are two files, so the "overwrite previous review" contract breaks and duplicate reviews accumulate.
- **Failure scenario:** CI run writes `review.md`; the next run following the agent body writes `REVIEW.md`; neither overwrites the other, and reviewers diverge silently.
- **Proposed fix:** Standardize on one spelling in the agent body, the hook prompt, and the archive tooling. Recommend lowercase `planning/review.md` to match the current task and this file.

**M2 — Reviewer subagent's declared tools cannot perform the task it is assigned.**
- **File:** `.claude/agents/reviewer.md` (frontmatter `tools: Read, Glob, Grep`).
- **Problem:** The agent is asked (both by its body and by the hook prompt) to run `git diff HEAD` and to **write** `planning/review.md`, but its allowed tools are only Read/Glob/Grep — no Bash and no Write. A strict harness would block the diff and the file write, producing an empty or failed review. (This run only succeeds because it was invoked with an expanded toolset by the caller, not via the constrained subagent definition.)
- **Proposed fix:** Add `Bash` and `Write` to the reviewer frontmatter, or narrow the assigned task to match Read/Glob/Grep. Also reconcile the body ("review PLAN.md → REVIEW.md") with the actual task (review the working-tree diff → review.md); they describe two different jobs.

**M3 — Hook prompt and repo convention are in different languages.**
- **File:** `.claude/settings.json:9` (Russian prompt) vs the English review baseline the project asks reviewers to follow.
- **Problem:** The Stop-hook prompt is Russian; the established review artifacts and this file are English. A reviewer spawned by the hook is told (in Russian) only to "review changes and write results," with none of the structured-format, overwrite, or language conventions the human process expects. Output will drift in format and language between hook-triggered and manually-triggered runs.
- **Proposed fix:** Align the hook prompt language and instructions with the documented review convention (structured English report, overwrite `planning/review.md`, archive handled separately).

### Minor

**m1 — Loss of `enabledPlugins`.** `.claude/settings.json` — the edit deletes the `enabledPlugins` block (frontend-design, context7, playwright) rather than adding hooks alongside it. If those plugins are still wanted, they now need to be re-enabled elsewhere. Confirm the removal is intentional and not collateral from a full-file rewrite.

**m2 — Typo in slash command.** `.claude/commands/doc-review.md` — "opportunities to simlify" → "simplify". Cosmetic, but it is user-facing command text.

**m3 — Discarded hook output hides all failures.** `.claude/settings.json:9` — `> /dev/null 2>&1` swallows stderr, so a broken hook (missing `claude`, bad prompt, auth failure) fails invisibly. Consider logging to a file (e.g. `>> .claude/hook.log 2>&1`) at least during bring-up.

**m4 — PLAN.md `## Review Feedback` heading level.** The appended section uses `##` (same level as major spec sections §1–§12) but is meta-commentary, not spec. Fine as-is, but if these bullets are meant to be resolved and removed, mark them as a transient review log rather than a permanent top-level section so they don't read as authoritative spec.

### Suggestion

**s1 — The 27 PLAN.md bullets are high-quality and should become tracked decisions.** The Questions/Clarifications raise genuine spec gaps (change-% reference price, watchlist∪positions price-cache union, single init trigger, one shared trade path, structured-output transport). Convert each into an explicit decision in the relevant PLAN.md section so downstream agents don't re-litigate them. The strongest, lowest-cost wins: define the change-% baseline, add `GET /api/history/{ticker}`, and commit to startup-only init.

**s2 — Commit the untracked review artifacts intentionally or gitignore them.** The five `planning/archive/REVIEW_*.md` files plus `review.md` are untracked and growing each pass. Decide whether they belong in history or should be ignored, so the working tree isn't permanently dirty (which also interacts with the C1 `git diff --quiet` guard).

---

## 3. Strengths

- The PLAN.md `## Review Feedback` addition is thorough, specific, and correctly cross-references section numbers. It surfaces the real underspecified areas (change-% baseline, main-chart history source, watchlist∪positions price union, structured-output transport) rather than cosmetic nits.
- The Stop hook's *intent* — auto-review on every Stop with a recursion guard and a "no changes → skip" early exit — is a sound pattern; the design is right even though the implementation guards are unreliable (C1).
- The diff is small and cleanly scoped to infra + docs; no product source is touched, so blast radius is contained to the tooling.

## 4. Verification Checklist

- **C1:** Feed the hook a payload with `"stop_hook_active": true` (spaced) on a dirty tree; confirm whether it exits 0 or spawns `claude`. Then run end-to-end and watch for a second reviewer process / repeated `review.md` rewrites.
- **C2:** Run the hook command on a host without the `claude` CLI and on Windows PowerShell; confirm it no-ops gracefully rather than erroring, and confirm the harness routes Stop hooks through Git Bash here.
- **M1:** On a case-sensitive filesystem, run two review passes and check whether `review.md` and `REVIEW.md` both exist.
- **M2:** Invoke the reviewer strictly via its `.claude/agents/reviewer.md` definition (Read/Glob/Grep only) and confirm whether it can run `git diff` and Write the output at all.
- **M3:** Trigger the hook and compare the format/language of its output against this English structured report.

## 5. Verdict

**REQUEST CHANGES.** No product code is at risk, but the Stop hook (C1 recursion / uncapped spend, C2 portability) and the reviewer wiring (M1 filename, M2 tools, M3 language) will misbehave in exactly the automated path they are meant to enable. The PLAN.md documentation change is good to keep as-is.

## 6. Recommended Action Plan (ordered)

1. **C1** — Make the recursion guard robust: whitespace-tolerant `stop_hook_active` match plus an independent lock file; stop relying on `git diff --quiet` as the backstop.
2. **C2** — Add a `command -v claude || exit 0` preflight, document the required POSIX-sh + `claude`-CLI runtime, and gate the hook so it is inert in Docker/CI.
3. **M2** — Add `Bash` + `Write` to `.claude/agents/reviewer.md` and reconcile its body with the actual review task.
4. **M1** — Standardize on lowercase `planning/review.md` across the agent body, hook prompt, and archive tooling.
5. **M3** — Align the hook prompt with the documented English structured-review convention.
6. **m1–m3, s2** — Confirm the `enabledPlugins` removal, fix the "simlify" typo, log hook output during bring-up, and decide the tracked/ignored status of the review artifacts.
7. **s1** — Promote the 27 PLAN.md bullets into resolved decisions in their respective sections.

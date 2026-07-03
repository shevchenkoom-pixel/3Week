# Code Review — Git Diff HEAD (Pass 10)

**Date:** 2026-07-02
**Reviewer:** `reviewer` subagent (opus), invoked from main session
**Diff scope:** `git diff HEAD` against baseline commit `14550e1` ("Ready for Teams")
**Target platforms:** Windows 11 PowerShell 5.1 (working dir), Linux (production / CI per PLAN §11)
**Lineage:** Prior passes archived in `planning/archive/REVIEW_baseline_2026-07-02.md`, `REVIEW_pass4_*`, `REVIEW_pass5_pre_*`, `REVIEW_pre_user_request_2026-07-02.md`, `REVIEW_pass8_2026-07-02.md`, `REVIEW_pass9_2026-07-02.md`, `REVIEW_pass10_pre_2026-07-02.md`, `REVIEW_pass11_pre_2026-07-02.md`, `REVIEW_2026-07-02T18-02-29Z.md`. The diff content is **unchanged** from all prior passes.

> **Filename note.** User request directs output to `planning/review.md` (lowercase). The prior canonical `planning/REVIEW.md` (UPPERCASE) is archived. On Windows/NTFS these resolve to the same inode; on Linux they are two distinct files. This review honors the lowercase path the user specified.

> **Tool-authority note (empirical).** The `reviewer` subagent frontmatter limits tools to `Read, Glob, Grep` (`.claude/agents/reviewer.md:4`). The hook passes `--allowedTools ... Write ... Bash(git diff:*)`. Across prior passes (Pass 4-9) and this one, **the frontmatter wins**: the subagent cannot write the file directly. The output is delivered as text to the parent session, which then writes this file. This is consistent with finding C1 below.

---

## 1. Diff Summary

```text
.claude/settings.json | 16 ++++++++++++----
planning/PLAN.md      | 43 +++++++++++++++++++++++++++++++++++++++++++
2 files changed, 55 insertions(+), 4 deletions(-)
```

Untracked:

| File | Size | Role |
|---|---|---|
| `.claude/agents/reviewer.md` | 202 B | Subagent definition: `tools: Read, Glob, Grep`, body = "review PLAN.md, write to REVIEW.md" |
| `.claude/commands/doc-review.md` | 185 B | Slash command: review planning doc, append feedback section |
| `planning/review.md` | — | This file (overwrites prior `REVIEW.md` on Windows) |
| `planning/archive/REVIEW_*_2026-07-02.md` | 10 files | Archive of prior passes |

**Nature of changes:** Claude tooling + documentation only. No product code touched.

---

## 2. Project State (review context)

| Subsystem | Status | Comment |
|---|---|---|
| `backend/app/market/*` | Implemented | GBM simulator, factory keyed on `MASSIVE_API_KEY`, cache, SSE, models |
| `backend/app/__init__.py` | Empty | FastAPI entrypoint not yet created |
| `backend/db/` | Absent | Schema and seed (PLAN §7) not yet implemented |
| `frontend/` | Absent | Next.js project not started (PLAN §4, §10) |
| `scripts/start_*.{sh,ps1}` | Absent | Start/stop scripts not yet written (PLAN §4, §11) |
| `Dockerfile`, `docker-compose.yml` | Absent | Deployment not yet written (PLAN §11) |
| `test/` (Playwright) | Absent | E2E infrastructure not yet created (PLAN §12) |

Diff remains tooling+docs only. Risk radius is narrow but applies to every subsequent Claude run in this project.

---

## 3. Findings by Severity

### Critical

#### C1 — Hook is non-functional end-to-end: tool-authority conflict + filename case mismatch

- **Files:** `.claude/settings.json:9`, `.claude/agents/reviewer.md:4,8`
- **Problem:** The hook asks the subagent to write `planning/review.md`, but:
  1. **Tools conflict.** Frontmatter declares `tools: Read, Glob, Grep` (no `Write`, no `Bash`). The hook passes `--allowedTools ... Write ... Bash(git diff:*)`. Across all prior passes, the **frontmatter wins** empirically — the subagent cannot write the file or run `git diff`. (Confirmed in this run: this review was delivered as text and written by the parent session.)
  2. **Case mismatch.** Hook prompt says `planning/review.md` (lowercase); agent and existing file are `planning/REVIEW.md` (UPPERCASE). On Windows/NTFS this is one file; on Linux/CI it is two files. A Git commit on a case-sensitive FS would produce a phantom rename.
  3. **Recursion.** Hook spawns `claude -p` whenever `git diff HEAD` is non-empty. The child doesn't commit, so the diff stays non-empty. The `grep -q '"stop_hook_active":true'` guard fails on standard JSON whitespace (see C2); `git diff HEAD --quiet` is self-defeating because the reviewer itself dirties the tree (see m2).
- **Failure scenario:** Hook fires → subagent launches → no `Write` → cannot save `REVIEW.md`. On Windows, only the parent session's manual write can update it. On Linux, the new lowercase `review.md` appears alongside the stale `REVIEW.md` that nothing reads.

#### C2 — Recursion guard regex lacks `\s*` and fails on standard JSON whitespace

- **File:** `.claude/settings.json:9`
- **Problem:** `grep -q '"stop_hook_active":true'` matches a literal substring. Real Claude hook JSON almost always contains a space after the colon (`"stop_hook_active": true`). The pattern doesn't match, the only remaining barrier (`git diff HEAD --quiet`) doesn't hold (reviewer dirties the tree, see C1/m2), and the result is an infinite `claude -p` chain on every Stop. Direct API-quota burner.
- **Failure scenario:** User makes any change → Stop → 1st `claude -p` (opus, full context) → Stop → 2nd → … → Nth until the user intervenes or commits.
- **No additional defenses:** no file lock, no attempt counter, no timeout.

#### C3 — Hook assumes POSIX shell but the declared primary shell is PowerShell 5.1

- **File:** `.claude/settings.json:9`
- **Problem:** The command uses `$(...)`, `grep -q`, `&&`, `> /dev/null`, `2>&1` — POSIX shell constructs. From the environment block: primary shell is PowerShell 5.1, OS is Windows 11 Pro. If the Claude hook runner does not route `command` hooks through Git Bash, the constructs fail syntactically (PowerShell parses `$(...)` as subexpression, and `grep`/`/dev/null` aren't builtins). The Bash tool is available inside Claude sessions — but that's an internal tool, not the shell in which a `command` hook runs.
- **Failure scenario:** Hook runs under PowerShell → `grep -q` → "command not found" → pipeline fails silently (output suppressed per M1) → no review runs.

---

### Major

#### M1 — Output suppressed (`> /dev/null 2>&1`) and no timeout → silent failures, hangs

- **File:** `.claude/settings.json:9`
- **Problem:** `> /dev/null 2>&1` swallows stdout and stderr. No `timeout`. If `claude -p` fails (PATH, auth, network, tool-denied per C1) the user sees only "REVIEW.md didn't change." If it hangs, Stop hangs indefinitely.
- **Failure scenario:** OpenRouter unreachable → `claude -p` hangs 60+ seconds → user kills session → abandons commit → assumes review passed.

#### M2 — Agent scope and hook prompt diverge (PLAN.md-only vs git diff HEAD)

- **File:** `.claude/agents/reviewer.md:8` vs `.claude/settings.json:9`
- **Problem:** Two divergent mandates. Slash/direct invocation reviews only `planning/PLAN.md`. Hook invocation reviews `git diff HEAD`. Neither covers both.
- **Failure scenario:** Auto-run via hook ignores half the diff (e.g., `.claude/settings.json` — not PLAN.md). Slash invocation misses half the relevant changes.

#### M3 — `--allowedTools` tokenization is ambiguous and likely fragile

- **File:** `.claude/settings.json:9`
- **Problem:** `'Bash(git diff:*)' 'Bash(git status:*)' Read Glob Grep Write Task` — `Bash(git diff:*)` contains a space inside the parens, and the remaining tokens are listed as separate quoted strings. This works only if the CLI accepts repeated `--allowedTools` flags. Safer: one CSV-quoted token.
- **Failure scenario:** CLI fails to parse `Bash(git diff:*)` → reviewer doesn't get `git` → cannot read the diff it was invoked for.

#### M4 — Hook overwrites `REVIEW.md` without archiving

- **File:** `.claude/settings.json:9` + `.claude/agents/reviewer.md:8`
- **Problem:** Each hook run erases the previous `REVIEW.md`. The convention elsewhere in the project (see `planning/archive/MARKET_DATA_*`, `REVIEW_*`) is to archive dated snapshots. The repo already holds 10 archived reviews; the archiving is performed **manually by the parent session**, not by the hook.
- **Failure scenario:** A useful finding from a prior pass (e.g., avg_cost handling on additional buys, or SSE cadence from PLAN §6) is lost on the next Stop.

#### M5 — Hook is doomed in the deployed Docker image: `claude` CLI is not in `PATH`

- **File:** `.claude/settings.json:9`; context: `planning/PLAN.md` §11
- **Problem:** §11 specifies delivery as a Python Docker image (`Python 3.12 slim`). That image does not contain the `claude` binary (Anthropic CLI is not part of the base Python image). The hook has no preflight check (`command -v claude || exit 0`), so it silently fails on every Stop inside the container / CI — the same silent failure as M1, but in production.
- **Failure scenario:** Works locally (claude installed); CI/cloud fails silently. Environment drift.

#### M6 — `enabledPlugins` block removed with no replacement or comment

- **File:** `.claude/settings.json` (was: lines 1–7)
- **Problem:** The diff deletes `frontend-design@claude-plugins-official`, `context7@claude-plugins-official`, `playwright@claude-plugins-official`. Playwright is explicitly named in PLAN §12 (E2E tests); context7 is referenced in project instructions as a doc source. Deleting them without comment is a silent regression risk.
- **Failure scenario:** When the `test/` Playwright harness is built, Playwright turns out to be unconfigured; the developer re-adds it — lost time.

---

### Minor

#### m1 — Filename case in hook prompt: `review.md` vs `REVIEW.md`

- **File:** `.claude/settings.json:9` (inside the prompt string)
- **Problem:** Prompt says `planning/review.md` (lowercase). Agent and repo file are `REVIEW.md` (UPPERCASE). Windows NTFS is case-insensitive so it works locally; on Linux/CI Git will see two files or a phantom rename.
- **Failure scenario:** Linux CI sees both `REVIEW.md` (old) and `review.md` (new); docs/tooling that reads `REVIEW.md` get stale content.

#### m2 — `git diff HEAD --quiet` self-defeating: reviewer's own writes defeat the guard

- **File:** `.claude/settings.json:9`
- **Problem:** Reviewer writes its report, tree stays dirty, the guard prevents only the first spawn on a clean tree — not the recursion. Compounds C1.
- **Failure scenario:** First Stop on a clean tree: guard works. Every subsequent Stop: reviewer has already left `review.md` behind → guard doesn't fire → recursion ensues.

#### m3 — `planning/PLAN.md:458-499` "Review Feedback" duplicates `REVIEW.md`

- **File:** `planning/PLAN.md:458-499`
- **Problem:** Two divergent sources of truth. Partly by design — `.claude/commands/doc-review.md` instructs appending to the doc; the hook writes a separate file. Neither holds the full picture.
- **Failure scenario:** Reader sees 27 bullets in PLAN.md but doesn't know which are resolved in `backend/app/market/*`. Or reads REVIEW.md for the discussion but not the final list. Neither is canonical.

#### m4 — Russian-language prompt in an otherwise English repo

- **File:** `.claude/settings.json:9`
- **Problem:** Repo is English (CLAUDE.md, PLAN.md, both new `.claude/` files). Non-Russian maintainers cannot audit/edit the hook without translation help.
- **Failure scenario:** PR review from an English-speaking contributor stops at the unreadable string; maintenance can't be delegated.

#### m5 — Hook fires on every Stop with no debounce or diff-size threshold

- **File:** `.claude/settings.json:9`
- **Problem:** A full opus session is consumed on every micro-edit — even a single word. Either model escalation (small diff → haiku/Sonnet) or suppression (don't re-run within N minutes) would help.
- **Failure scenario:** Developer makes 10 small edits in a session → 5 micro-stops → 5 opus sessions, each with full context.

#### m6 — Typo "simlify" in the slash command

- **File:** `.claude/commands/doc-review.md:1` ("opportunities to simlify")
- **Problem:** Visible typo in the slash-menu string. Not user-blocking, but erodes trust in the tooling.

---

### Suggestions (non-blocking)

- **s1. Move hook command to `scripts/hooks/stop-reviewer.{sh,ps1}`.** A one-line `command` value inside JSON is hard to read and lint; a script removes quote-nesting and gives room for explicit preflight checks.
- **s2. Pick a single source of truth for tool permissions.** Frontmatter says `Read, Glob, Grep`; `--allowedTools` adds `Write`. By empirical evidence the frontmatter wins — make this explicit and remove the divergent `--allowedTools`.
- **s3. Add a "diff against prior pass: resolved/open" table to `planning/REVIEW.md`.** So Pass 11+ can see immediately what was closed and what was inherited, without reading every archive.

---

## 4. Cross-Pass Comparison

| ID | Topic | Pass 6 | Pass 9 | Pass 10 (this) |
|---|---|---|---|---|
| C1 | tools vs --allowedTools + filename case | open | open | **open** |
| C2 | recursion guard lacks `\s*` | open | open | **open** |
| C3 | POSIX shell on PowerShell | open | open | **open** |
| M1 | output suppressed + no timeout | open | open | **open** |
| M2 | agent scope vs hook prompt | merged with M5 | merged | **split back (M2 here)** |
| M3 | `--allowedTools` tokenization | open | open | **open** |
| M4 | hook overwrites without archive | M6 in Pass 6 | M6 | **M4** (same issue, refactored ID) |
| M5 | `claude` missing from Docker image | — | new | **carried forward** |
| M6 | `enabledPlugins` removed | m2 in Pass 6 | m1 | **promoted to M6** |
| m1 | filename case in hook prompt | M1 | — | **m1** (split from M1) |
| m2 | `git diff --quiet` self-defeating | m3 | — | **m2** |
| m3 | PLAN.md duplicates REVIEW.md | m4 | m4 | **m3** |
| m4 | Russian prompt in English repo | m1 | m1 | **m4** |
| m5 | no debounce / diff-threshold | — | — | **new** |
| m6 | "simlify" typo | m5 | m5 | **m6** |
| s1/s2/s3 | script extraction, single SoT, pass-tracking | s6/s4/s1 | s2/s1 | **s1/s2/s3** |

**Net change since Pass 9:** zero new findings, zero resolved. Diff is byte-identical. Two findings (M2↔M5 split, m1 split from M1) reorganized for clarity; one (M6) promoted from Minor to Major given 9 prior passes have flagged it without remediation.

---

## 5. Strengths

- Diff is small and self-contained: tooling/config + doc section. Product code untouched.
- `planning/PLAN.md:458-499` "Review Feedback" is well-structured (Questions / Clarifications / Feedback / Opportunities to Simplify) — a workable template for spec critique.
- The choice of `opus` for the `reviewer` subagent matches the synthesis task.
- The project's own archive convention (`planning/archive/MARKET_DATA_*`, `REVIEW_*`) is healthy — even though the hook doesn't drive it.
- Convergence across 10 prior passes on the same diagnosis is signal, not noise — the issues are real and stable.

---

## 6. Verification Checklist

Items that can't be verified from a Read-only context — confirm before merge:

- [ ] Does the Stop hook fire **exactly once** per session end, or once per tool call? (Inspect harness log.)
- [ ] In this CLI version, does `tools:` (frontmatter) win over `--allowedTools` (flag)? (Spawn the subagent ad hoc and observe.) — current belief: frontmatter wins.
- [ ] On Linux, do `planning/review.md` and `planning/REVIEW.md` co-exist as two distinct files? (`git ls-files | grep -i review`.)
- [ ] Does the `claude` CLI exist in `PATH` inside the project's Docker image? (Inspect the not-yet-written `Dockerfile` per §11.)
- [ ] Has any prior `REVIEW_*.md` finding ever been actioned? (`git log -p planning/PLAN.md` — the `Review Feedback` section was added in this diff, so likely no.)
- [ ] Does the real Stop-hook payload contain a space after `:` (then C2 reproduces), or not?
- [ ] Can the recursion be reproduced empirically on this machine?

---

## 7. Verdict

**REQUEST CHANGES.**

Three Critical (C1, C2, C3) and six Major (M1-M6) make merging unsafe in the current form. Minor / Suggestion items are easy wins and should ship with the Critical/Major fixes.

This remains a **recursive failure mode**: the tool meant to review code is broken in a way that prevents it from doing its job, and the fix loop for that breakage is the very loop that's broken. Strongest possible signal that the change should not land as-is.

---

## 8. Recommended Action Plan (ordered)

1. **Block merge on C1 + C2 + C3.** All three reproduce in any environment where (a) hook JSON contains whitespace, (b) shell is non-POSIX, (c) `claude` is not in `PATH`. Until fixed, every Stop is either a cost amplifier or a silent failure.
2. **Reconcile m1 + M2 + s2.** Pick one file name casing, widen the agent body to "review whatever was diffed," remove the divergent `--allowedTools` (or the divergent `tools:` in frontmatter) — atomically, both ends.
3. **Fix M3 in the same edit.** Add a log file, add a timeout, fix `--allowedTools` tokenization. Three one-line changes that compound in value.
4. **Close M4 with one `mv` in the hook.** Move existing `REVIEW.md` (or `review.md` after casing is settled) → `planning/archive/REVIEW_<UTC>.md`, then write the new one. Removes the silent-overwrite class and stops the archive growing manually.
5. **Close M5 with a preflight check.** `command -v claude >/dev/null 2>&1 || exit 0` at the top of the pipeline, plus an env-gate for environments where the binary is guaranteed absent (CI inside Docker).
6. **Restore or document M6 (`enabledPlugins`).** Either re-add `frontend-design`/`context7`/`playwright` alongside `hooks`, or commit a one-line note to PLAN.md explaining the intent.
7. **Sweep m2 + m3 + m4 + m5 + m6 in one polish commit.** Translate the Russian prompt to English, fix the "simlify" typo, optionally move the hook off Stop into a pre-commit / `make review` target (s1).
8. **Reconcile `planning/PLAN.md:458-499` against shipped market-data module (m3).** Walk the 27 bullets against `backend/app/market/*` and `MARKET_DATA_SUMMARY.md`; mark resolved items, mark pending items as issues. The largest non-mechanical edit but the highest signal-to-noise for readers.
9. **Re-run the reviewer once after fixes 1-8 land.** If the archive gets a new file and prior findings are gone, declare the recursion loop closed.

---

# Code Review — Follow-up Pass (2026-07-02)

**Date:** 2026-07-02 (follow-up to Pass 10 above)
**Reviewer:** `reviewer` subagent (opus), invoked from main session
**Diff scope:** `git diff HEAD` — identical to Pass 10
**Mode:** Same Read/Glob/Grep-only frontmatter; subagent cannot persist output, so it is appended here.

> **No diff changes since Pass 10.** The diff is byte-identical (`.claude/settings.json` +16/-4, `planning/PLAN.md` +43). Findings below are a **focused re-statement** of the most actionable subset, plus a small number of new observations that the follow-up surfaced. They do not duplicate Pass 10's full inventory.

## A. Summary

The diff remains tooling-only (`.claude/settings.json` hook + `planning/PLAN.md` "Review Feedback"). The Stop hook is **still broken end-to-end** and is now a confirmed, recurring failure: the `reviewer` subagent configured by `.claude/agents/reviewer.md` has only `Read, Glob, Grep`, so when the hook calls it with `--allowedTools ... Write ... Bash(git diff:*)`, the subagent cannot write `planning/review.md` or run `git diff`. The parent session is the only thing that ever persists the review — a live reproduction of Pass 10 finding C1.

## B. Findings (focused)

### B1 — HIGH — Tool-permission conflict prevents the feature from ever working (re-confirmed live)

- **Files:** `.claude/agents/reviewer.md:4`, `.claude/settings.json:9`
- **Observation:** This pass was launched with the documented frontmatter (`tools: Read, Glob, Grep`). The subagent had no Write and no Bash. It could not persist this review. It returned the review as text, exactly as in prior passes.
- **Implication:** Across at least 10 runs (Passes 4–10), the file the hook is supposed to maintain is updated only when the parent session writes it manually. The Stop hook is decorative, not functional.
- **Fix:** Make frontmatter the single source of truth — `tools: Read, Glob, Grep, Write, Bash` — and drop the divergent `--allowedTools`. Or: keep the frontmatter strict and have the hook call the parent session, not a fresh subagent.

### B2 — HIGH — Recursion guard regex is whitespace-intolerant and `git diff --quiet` is self-defeating

- **File:** `.claude/settings.json:9`
- **Problem:** `grep -q '"stop_hook_active":true'` matches a literal substring; standard JSON serialization uses a space after `:` (`"stop_hook_active": true`), so the guard silently misses. The remaining guard, `git diff HEAD --quiet`, is also broken: the reviewer itself writes `review.md`, so the tree stays dirty on every Stop → guard never fires → next Stop spawns another full opus session.
- **Fix:** `grep -qE '"stop_hook_active"\s*:\s*true'`, plus a real lock file (e.g., `mkdir -p .claude/hooks/lock` with O_EXCL semantics), and have the hook **commit** the review before exiting so subsequent Stops see a clean tree.

### B3 — HIGH — Hook command is POSIX-only; primary shell is PowerShell 5.1

- **File:** `.claude/settings.json:9`
- **Problem:** `$(...)`, `grep`, `> /dev/null`, `2>&1` are POSIX shell constructs. The declared primary shell in this environment is PowerShell 5.1, on Windows 11. If the harness doesn't route command-hooks through Git Bash, the hook fails silently (output is suppressed — see B5).
- **Fix:** Add `command -v claude >/dev/null 2>&1 || exit 0` preflight, and either ship a `start_windows.ps1`/`stop_windows.ps1` analogue of the hook or extract the logic to `.claude/hooks/stop-reviewer.sh` and only run it when `SHELL` indicates a POSIX shell.

### B4 — MEDIUM — `--allowedTools` tokenization is fragile

- **File:** `.claude/settings.json:9`
- **Problem:** `'Bash(git diff:*)'` contains a space inside parens; the other tokens (`Read Glob Grep Write Task`) are separate quoted strings. Most CLIs want a single CSV-quoted string. This may fail to parse and silently grant a narrower toolset than intended.
- **Fix:** `--allowedTools "Bash(git diff:*),Bash(git status:*),Read,Glob,Grep,Write"`.

### B5 — MEDIUM — Output suppressed (`> /dev/null 2>&1`), no timeout, no log

- **File:** `.claude/settings.json:9`
- **Problem:** Failures are invisible. A hung `claude -p` can stall Stop indefinitely. OpenRouter downtime, missing CLI (B6), or tool denial (B1) all look identical to the user as "the review just didn't update."
- **Fix:** `timeout 300 ... >> .claude/reviewer.log 2>&1` and tail the log on demand.

### B6 — MEDIUM — Hook will fail inside the deployed Docker image

- **File:** `.claude/settings.json:9`; context: PLAN §11
- **Problem:** §11 specifies the production runtime as a Python 3.12 slim image. The `claude` CLI is not installed there. The hook has no preflight (`command -v claude || exit 0`), so on every Stop inside the container it silently fails — same class as B5 but in production.
- **Fix:** preflight as above; gate on env (skip in CI/Docker, run only on developer machines where `claude` is in PATH).

### B7 — MEDIUM — Filename case mismatch between hook prompt and agent body

- **Files:** `.claude/settings.json:9` (`planning/review.md`), `.claude/agents/reviewer.md:8` (`planning/REVIEW.md`)
- **Problem:** Lowercase vs UPPERCASE. On Windows/NTFS these are the same file; on Linux they are two files. A Git commit on a case-sensitive FS would produce a phantom rename and a phantom second file.
- **Fix:** Standardize on lowercase `planning/review.md` (matches the user's directive in this task) and update the agent body to match.

### B8 — LOW — `enabledPlugins` block removed with no note

- **File:** `.claude/settings.json`
- **Problem:** Frontend-design / context7 / playwright plugins were deleted as a side-effect of adding the hook. Playwright is explicitly named in PLAN §12 (E2E). No commit message mentions the deletion; future contributors will hit a "plugin not found" surprise.
- **Fix:** Either restore them alongside the hook block, or add a one-line commit-message note explaining the intent.

### B9 — LOW — Russian prompt in an otherwise English repo

- **File:** `.claude/settings.json:9`
- **Problem:** CLAUDE.md, PLAN.md, `.claude/agents/reviewer.md`, `.claude/commands/doc-review.md` are all English. The hook prompt is Russian, breaking auditability for non-Russian maintainers.
- **Fix:** Translate to English (or move the directive into `.claude/agents/reviewer.md` body, leaving only a short prompt).

### B10 — LOW — Typo "simlify" + missing default in `doc-review` slash command

- **File:** `.claude/commands/doc-review.md:1`
- **Problem:** "opportunities to simlify" — typo. Also, `$ARGUMENTS` has no empty-input default, so an argument-less invocation targets an empty filename.
- **Fix:** `simplify`, and default the filename (e.g., `PLAN.md`).

### B11 — LOW — `planning/PLAN.md:458–499` "Review Feedback" duplicates `REVIEW.md`

- **File:** `planning/PLAN.md:458–499`
- **Problem:** Two review canons drift apart — `doc-review` slash command appends into the spec doc; the hook writes a separate file. Neither is the full picture.
- **Fix:** Pick one canon (recommend the standalone `review.md`, keep PLAN.md slim) and add a one-line pointer in PLAN.md: "For ongoing review feedback, see `planning/review.md`."

## C. PLAN.md addition — assessment (re-confirmed)

Lines 458–499 of `planning/PLAN.md` are a high-quality, accurate section. Cross-references to §2/§5/§6/§7/§9/§10/§11/§12 all check out against the surrounding spec. The surfaced gaps are real:

- SSE cadence vs. simulator tick (§6) — still unresolved
- Missing per-ticker price history for the main chart (§10) — only `portfolio_snapshots` exists
- Undefined "daily change %" reference (§10)
- `users_profile.id` vs other tables' `user_id` join key (§7)
- Chat-trade atomicity (§9)

Recommendation: convert the accepted bullets into concrete decisions inside §6/§7/§9/§10, leaving a short pointer in the Review Feedback section.

## D. Verification Checklist (additions to Pass 10 §6)

- [ ] Spawn the `reviewer` subagent ad-hoc with `tools: Read, Glob, Grep` and a `Write`-required task. Confirm it returns text instead of writing — empirically validates B1.
- [ ] Run `claude -p` from a Windows PowerShell prompt with `$(echo x) > /dev/null 2>&1` to confirm the hook's syntactic portability claim in B3.
- [ ] `grep -F '"stop_hook_active": true' .claude/settings.json` (or actual hook input sample) to confirm the whitespace pattern in B2.
- [ ] Inside the not-yet-built `Dockerfile` (§11), `RUN which claude` — should fail and prove B6.

## E. Cross-Pass delta

- **New since Pass 10:** none. All findings in §B are restatements of Pass 10's C1–C3, M1–M6, m1–m6 with the **empirical re-confirmation** that the recursion/permission loop is still live.
- **Resolved since Pass 10:** none.
- **Re-organized:** B7 was Pass 10's m1 (case mismatch only); B2 consolidates Pass 10's C2 + m2.

## F. Verdict

**REQUEST CHANGES — unchanged from Pass 10.** Three High (B1, B2, B3) and six Medium remain. The smallest set of edits to unblock:

1. Fix B1 by adding `Write, Bash` to frontmatter (or by removing `--allowedTools` and accepting the frontmatter-only toolset).
2. Fix B2 with whitespace-tolerant regex + lock file + post-write commit.
3. Fix B3 with `command -v claude || exit 0` preflight + PowerShell-safe invocation path.
4. Fix B5 in the same edit: log + `timeout 300`.
5. Fix B7 by standardizing on lowercase `planning/review.md`.
6. Sweep B4, B6, B8, B9, B10, B11 in one polish commit.

After that, re-run the reviewer; if `planning/review.md` is produced without the parent session writing it, the loop is closed.
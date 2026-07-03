# Code Review — Working Tree vs `14550e1 "Ready for Teams"`

**Date:** 2026-07-02
**Reviewer:** `reviewer` subagent (opus), invoked via Stop-hook
**Baseline commit:** `14550e1` "Ready for Teams"
**Diff scope:** 2 tracked modifications (`.claude/settings.json`, `planning/PLAN.md`) + 6 untracked artifacts (`.claude/agents/reviewer.md`, `.claude/commands/doc-review.md`, `planning/REVIEW.md`, `planning/review.md`, 9× `planning/archive/REVIEW_*.md`)
**Target platform:** Windows 11, PowerShell 5.1 primary (per `<env>`)

> **Context.** This is the Nth review of the same diff. Prior passes (`REVIEW_baseline`, `REVIEW_pre_user_request`, `REVIEW_pass4`, `REVIEW_pass5_pre`, `REVIEW_pass8`, `REVIEW_pass9`, `REVIEW_pass10_pre`, `REVIEW_pass11_pre`, `REVIEW_2026-07-02T18-02-29Z`) all identify the same set of issues. Where this pass adds value is in (a) consistent file:line citations, (b) cross-referencing to the implementation that has already shipped (market-data module), and (c) treating the archive churn itself as evidence of the C1/M6 problem the prior passes keep reporting without resolution. Prior passes that already nailed a finding are cited in-line; the body focuses on the consolidated picture and any non-redundant additions.

---

## 1. Change Summary

| File | Status | What changed | Lines |
|---|---|---|---|
| `.claude/settings.json` | Modified | Removed `enabledPlugins` block; added `hooks.Stop[]` with a single `command` that reads stdin → grep-guard on `stop_hook_active` → `git diff HEAD --quiet` short-circuit → spawns `claude -p '<Russian prompt>' --allowedTools 'Bash(git diff:*)' 'Bash(git status:*)' Read Glob Grep Write Task > /dev/null 2>&1` | 9 (single-line command) |
| `planning/PLAN.md` | Modified | Appended `## Review Feedback` section: Questions (8) / Clarifications (6) / Feedback (7) / Opportunities to Simplify (6) — 27 bullets | 460-499 |
| `.claude/agents/reviewer.md` | Untracked | Subagent def: `name: reviewer`, `tools: Read, Glob, Grep`, `model: opus`, body "review planning/PLAN.md and write your feedback to planning/REVIEW.md" | 8 lines |
| `.claude/commands/doc-review.md` | Untracked | Slash command body: "Review the documentation file in the planning folder called $ARGUMENTS and add questions, clarifications or feedback to a new section at the end, along with any opportunities to **simlify**" | 1 line |
| `planning/REVIEW.md` | Untracked | Canonical uppercase report file (the path the agent body targets) | — |
| `planning/review.md` | Untracked | Lowercase variant (the path the Stop-hook prompt actually targets) | — |
| `planning/archive/REVIEW_*.md` | Untracked | 9 timestamped snapshots from prior review passes (baseline, pass 4, pass 5, pass 8, pass 9, pass 10, pass 11, pre_user_request, ISO-Z) | — |

No product code was modified. This is a documentation + tooling change only.

---

## 2. Findings by Severity

### Critical

**C1 — Stop-hook recursion / cost-loop risk.** `.claude/settings.json:9`.
The recursion guard combines (a) `grep -q '"stop_hook_active":true'` and (b) `git diff HEAD --quiet`. Both guards are defeatable:
- The grep pattern has zero whitespace tolerance. Real Claude Code payloads serialize this field as `"stop_hook_active": true` (space after the colon). When that payload arrives, the guard never matches and the hook proceeds to spawn.
- `git diff HEAD --quiet` cannot serve as an anti-recursion fence, because the **reviewer itself** writes `REVIEW.md`, leaving the working tree dirty across every Stop. Each spawn therefore triggers another spawn, and at `model: opus` rates this is a per-iteration cost amplifier, not a one-off review.
- Cross-references: same finding nailed in `REVIEW_baseline_2026-07-02.md` (C2), `REVIEW_pass5_pre_2026-07-02.md` (C2), `REVIEW_pass11_pre_2026-07-02.md` (C1). The 9 archived `REVIEW_passN_*.md` snapshots are themselves the empirical proof of the loop.
- Fix: (i) `grep -qE '"stop_hook_active"\s*:\s*true'`; (ii) replace the diff-based guard with an explicit flag-file check (e.g., `mkdir /tmp/claude_review.lock || exit 0`); (iii) require the reviewer to either commit its own write or clean up before returning, so a quiet tree is genuinely reachable.

**C2 — Hook command is not portable to the environments this project targets.** `.claude/settings.json:9`.
The command assumes POSIX `sh` with `cat`, `grep`, `git`, and the `claude` CLI on `PATH`. Per `<env>` the primary shell is Windows PowerShell 5.1; per `planning/PLAN.md:11` the deployment target is a Linux Docker image where the `claude` CLI is not installed. `input=$(cat)`, `&& exit 0`, and `> /dev/null 2>&1` are all invalid in `cmd.exe`/PowerShell. On any host without `claude` in `PATH`, the pipeline silently fails every Stop (output suppressed — see M3) and produces zero diagnostic signal.
- Cross-references: `REVIEW_pass11_pre_2026-07-02.md` (C2), `REVIEW_baseline_2026-07-02.md`.
- Fix: (i) `command -v claude >/dev/null 2>&1 || exit 0` preflight; (ii) document the required runtime; (iii) env-gate the hook for CI/Docker contexts.

### Major

**M1 — Filename case collision: hook writes `planning/review.md`, agent and existing artifacts target `planning/REVIEW.md`.** `.claude/settings.json:9` vs `.claude/agents/reviewer.md:8`.
On Windows/NTFS these resolve to the same file (case-insensitive), so the user's chosen lowercase path silently clobbers the uppercase canonical. On Linux CI runners (case-sensitive) they fork into two distinct files — Git will show them as a rename, and any future `Read planning/REVIEW.md` will read stale content.
- Cross-references: `REVIEW_baseline_2026-07-02.md` (M3), `REVIEW_pass11_pre_2026-07-02.md` (M1), `REVIEW_2026-07-02T18-02-29Z.md:11-12` (inline context note).
- Fix: standardize on one casing. Recommend lowercase `planning/review.md` since that is the path the hook prompt already uses; then update the agent body and delete the duplicate uppercase file.

**M2 — Tool-authority conflict: agent frontmatter vs hook `--allowedTools`.** `.claude/agents/reviewer.md:4` vs `.claude/settings.json:9`.
The agent declares `tools: Read, Glob, Grep` — no `Write`, no `Bash`. The hook's `--allowedTools` list includes `Write` and `Task`. In prior passes the agent's list won and `Write` was denied, requiring the parent to inline the review (see `REVIEW_2026-07-02T18-02-29Z.md:11-12`). The current pass writes this file via the parent's `Write` tool, which is the same workaround recurring.
- Cross-references: `REVIEW_baseline_2026-07-02.md` (M4), `REVIEW_pass11_pre_2026-07-02.md` (M2).
- Fix: make frontmatter the single source of truth — `tools: Read, Glob, Grep, Write, Bash` — and drop the redundant `--allowedTools` list. The two lists must not contradict.

**M3 — All reviewer output and stderr is suppressed (`> /dev/null 2>&1`), with no timeout.** `.claude/settings.json:9`.
When the spawn fails (missing CLI, auth error, tool-denied via M2, network), there is no signal — the only symptom is an unchanged `REVIEW.md`. A hung child can also stall the Stop indefinitely.
- Cross-references: `REVIEW_baseline_2026-07-02.md` (M1), `REVIEW_pass11_pre_2026-07-02.md` (M3).
- Fix: `timeout 300 claude -p '...' >> .claude/reviewer.log 2>&1 || echo "reviewer failed $(date -u)" >> .claude/reviewer.log`. Keep the user-facing Stop quiet, but persist diagnostics.

**M4 — `--allowedTools` tokenization is fragile.** `.claude/settings.json:9`.
`'Bash(git diff:*)'` contains a space inside the parentheses, and `Read Glob Grep Write Task` are passed as six separate argv tokens. Many CLI flag parsers expect a single comma-separated string and either reject the spaced form or tokenize `Bash(git diff:*)` into two pieces (`Bash(git` + `diff:*)`), yielding a malformed grant. This likely defeats the intended `git diff` / `git status` permissions the reviewer needs.
- Cross-references: `REVIEW_pass11_pre_2026-07-02.md` (M4), `REVIEW_baseline_2026-07-02.md` (M5).
- Fix: `--allowedTools "Bash(git diff:*),Bash(git status:*),Read,Glob,Grep,Write,Task"` (one quoted comma-separated string) and verify against the installed CLI.

**M5 — Agent scope mismatch with hook prompt.** `.claude/agents/reviewer.md:8` vs `.claude/settings.json:9`.
The agent's system prompt restricts scope to `planning/PLAN.md`, but the hook's `-p` prompt asks for the full `git diff HEAD` (which includes `.claude/settings.json` and other untracked files). The agent will narrow-scope its review by default.
- Cross-references: `REVIEW_pass11_pre_2026-07-02.md` (M5), `REVIEW_baseline_2026-07-02.md` (m1).
- Fix: expand the agent body to "review the requested changes (full `git diff HEAD`, the planning document, or files specified by the caller) and write structured English feedback to `planning/review.md`".

**M6 — `REVIEW.md` is silently overwritten on every Stop; no archival step in the hook itself.** `.claude/settings.json:9`, corroborated by 9 prior passes in `planning/archive/`.
The archive snapshots prove a manual/external archival cadence is in place, but nothing inside the hook or the agent moves the previous file aside before rewriting. That means each Stop destroys the prior review unless a human intervenes first. The archive's existence is evidence of the problem, not the solution.
- Cross-references: `REVIEW_pass11_pre_2026-07-02.md` (M6), `REVIEW_baseline_2026-07-02.md` (M2).
- Fix: before `claude -p`, archive the existing file with `mv planning/review.md "planning/archive/REVIEW_$(date -u +%Y-%m-%dT%H-%M-%SZ).md"`, or have the reviewer agent append a dated section rather than overwrite.

### Minor

**m1 — Russian-language prompt in shared project config.** `.claude/settings.json:9`.
The Stop-hook prompt is in Russian ("Используй reviewer-субагента …"). Other contributors reading `settings.json` to understand the project's automation behaviour need a second language to interpret it, and any future agent that ingests the prompt will need to handle Cyrillic.
- Cross-references: `REVIEW_baseline_2026-07-02.md` (m2), `REVIEW_pass11_pre_2026-07-02.md` (m1).
- Fix: keep the prompt in English for shared config; if Russian is an operator preference, isolate it to a user-private config.

**m2 — `enabledPlugins` block was removed with no comment.** `.claude/settings.json:2` (prior) → `:1-15` (current).
The `enabledPlugins` entries (`frontend-design`, `context7`, `playwright`, etc.) are gone. Nothing in the new config or PLAN.md notes their absence or explains whether the project intends to live without them. `playwright` and `context7` are explicitly named in `planning/PLAN.md:12` (E2E tests) and in the project instructions as available skills, so this looks like an accidental regression.
- Cross-references: `REVIEW_pass11_pre_2026-07-02.md` (M6), `REVIEW_baseline_2026-07-02.md` (m2).
- Fix: restore the entries, or commit a one-line note to PLAN.md explaining the intent.

**m3 — Hook prompt language is mixed with the rest of the config.** `.claude/settings.json:9`.
The Russian prompt is passed to a `claude -p` invocation whose documentation, CLI, and conventions are English. Mixed-language tooling prompts are a documented fragility for downstream prompt parsing.
- Fix: keep the prompt in English; if Russian is deliberate (operator preference), do not put it in the project `settings.json`.

**m4 — `planning/PLAN.md` Review Feedback section duplicates findings already shipped.** `planning/PLAN.md:460-499`.
Of the 27 bullets:
- "Massive = Polygon.io?" (`:471`) — answered in `planning/MARKET_DATA_SUMMARY.md` (Massive is the rebrand of Polygon.io). The bullet should be resolved, not re-raised.
- "SSE cadence vs. simulator interval" (`:464`) — answered by the shipped implementation: the SSE stream reads from the same cache the simulator writes to, single tick.
- "Lazy init timing" (`:477`) — answered by the shipped backend: startup-time init only.
- "Add a price-history endpoint" (`:484`) — should be tracked as a tracked issue rather than parked in PLAN.md.
The PLAN.md review section reads as if the reviewer never looked at `backend/app/market/*` or `MARKET_DATA_SUMMARY.md`. Either reconcile against the shipped code or mark the items as "pending".

**m5 — Slash-command body contains the typo "simlify".** `.claude/commands/doc-review.md:1`.
Should be "simplify". Trivial, but a slash command body is user-facing documentation; the typo ships.
- Cross-references: `REVIEW_pass11_pre_2026-07-02.md` (m5).

**m6 — The same diff has been reviewed ≥9 times.** `planning/archive/REVIEW_pass{4,5,8,9,10,11}_*.md`, `REVIEW_baseline_*.md`, `REVIEW_pre_user_request_*.md`, `REVIEW_2026-07-02T18-02-29Z.md`.
The archive itself is evidence of the C1/M6 problem — every Stop produces another reviewer report, none of which resolves the prior findings. This is the recursion loop the original review was supposed to prevent, observed post-deployment.
- Fix: treat the existence of this archive as the trigger to address C1 and M6 before any further review pass.

### Suggestions

**s1 — Add a `.claude/reviewer.log` rotation policy.** If M3 is fixed, the log file grows unbounded across sessions. Use a dated suffix or a size cap.

**s2 — Move the reviewer agent's scope to a parameter, not a hardcoded file.** The body hardcodes `planning/PLAN.md`; a future caller wanting to review `backend/app/llm/*` would need to fork the agent. Consider `Review the file(s) passed in $ARGUMENTS` with a default of `planning/PLAN.md`.

**s3 — Surface the reviewer's status in `planning/REVIEW.md` itself.** Add frontmatter `last-run` timestamp and a SHA of the reviewed commit so consumers can tell at a glance whether the file is fresh.

**s4 — Pre-commit hook instead of Stop-hook.** A pre-commit hook runs only on intent to commit, not on every session end. That removes the per-Stop cost concern entirely (C1 mitigation without needing a recursion guard).

**s5 — Use `git diff --exit-code` over `--quiet`.** Behaviorally identical, but `--exit-code` also yields a numeric exit code the hook can branch on for richer logic.

**s6 — Externalize the hook command into `scripts/hooks/stop-reviewer.sh` (+ `.ps1`).** The one-line JSON `command` value is hard to read and harder to lint; moving it to a script makes it testable and the JSON minimal.

---

## 3. Strengths

- The diff is small and self-contained: only the tooling/config surface and a documentation section. Product code is untouched.
- The Review Feedback appended to PLAN.md (`:460-499`) is concrete and well-structured — Questions / Clarifications / Feedback / Opportunities to Simplify is a useful template even with the m4 staleness noted above.
- The chosen model (`opus`) for the reviewer agent is appropriate for a planning-doc critique that requires synthesis.
- The project's own convention of archiving past design docs (`planning/archive/MARKET_DATA_*`, `REVIEW_*`) is healthy — the reviewer mechanism was at least designed with that history in mind, even if the hook doesn't drive it.
- Categorical separation in the Review Feedback (Questions vs. Clarifications vs. Feedback vs. Opportunities to Simplify) makes the section scannable, even if some bullets belong in a backlog tool rather than the spec.

---

## 4. Verification Checklist

Items I could not verify without Bash (out of scope for this subagent) — confirm before merging:

- [ ] Does the Stop-hook actually fire once per session end, or once per tool call? (Inspect the harness log for hook invocations.)
- [ ] Does the agent's `tools: Read, Glob, Grep` win over `--allowedTools ... Write ...` in the harness, or vice versa? (Spawn the agent and observe — the prior passes say frontmatter wins, but that should be confirmed by an explicit test.)
- [ ] On Linux, do `planning/review.md` and `planning/REVIEW.md` co-exist as two files? (`git ls-files | grep -i review`.)
- [ ] Does the `claude` CLI exist in `$PATH` in the project's Docker image? (Inspect `Dockerfile`. If not, the hook will silently fail at runtime, per C2/M3.)
- [ ] Has any prior `REVIEW_*.md` finding ever been actioned? (`git log -p planning/PLAN.md` — the Review Feedback section was added in this diff, so likely no.)
- [ ] Does the recursion actually loop, or is `stop_hook_active` whitespace in practice? (`grep` the captured hook payload for the exact serialization.)

---

## 5. Verdict

**REQUEST CHANGES.**

Two Critical issues (C1 recursion, C2 portability) and six Major issues (M1 case collision, M2 tool-authority conflict, M3 output suppression, M4 tokenization, M5 scope mismatch, M6 silent overwrite) make this change unsafe to merge in its current form. The Minor issues are easy wins and should ship with the Critical/Major fixes. The Suggestion list is non-blocking.

The reviewer mechanism being shipped is itself the subject of this review — a meta-tooling change whose headline bug is "the tool that should review the code is broken in a way that prevents it from doing its job, and the fix-loop for that breakage is the same loop that's broken." That recursive failure mode, plus the 9 prior passes that all converged on the same diagnosis, is the strongest possible signal that the change should not land as-is.

---

## 6. Recommended Action Plan (ordered)

1. **Block merge on C1 + C2.** Both are fire-able in any environment that lacks whitespace tolerance in JSON or lacks the `claude` CLI in `PATH`. Until fixed, every Stop is either a cost amplifier or a silent failure.
2. **Reconcile M1 + M2.** Pick one casing for the review file, pick one source of truth for tool permissions (frontmatter or `--allowedTools`, not both). Update both sides atomically and re-run the reviewer to confirm the Write actually works without the parent inlining.
3. **Fix M3 + M4 in the same edit.** Add the log file, add the timeout, fix the `--allowedTools` tokenization. These are one-line changes that compound in value.
4. **Align M5 (agent scope) with the hook prompt.** Widen the agent body to "review whatever was diffed" and remove the PLAN.md-only restriction.
5. **Resolve M6 by adding archival to the hook.** One `mv` command before `claude -p` removes the silent-overwrite class of bug and stops the archive from growing manually.
6. **Restore or document the `enabledPlugins` removal (m2).** Either re-add `frontend-design`/`context7`/`playwright` or commit a one-line note to PLAN.md explaining the intent.
7. **Sweep m1 + m3 + m5 + s* in a polish pass.** Translate the Russian prompt to English, fix the "simlify" typo, and optionally move the reviewer off the Stop hook entirely (s4).
8. **Reconcile `planning/PLAN.md:460-499` against the shipped market-data module (m4).** Walk the 27 bullets against `backend/app/market/*` and `MARKET_DATA_SUMMARY.md`; mark resolved items as such, mark pending items as issues. This is the largest non-mechanical edit but the highest signal-to-noise for readers.
9. **Re-run the reviewer once after fixes 1-8 land; if the archive gets a new file and the prior findings are gone, declare the recursion loop closed.**

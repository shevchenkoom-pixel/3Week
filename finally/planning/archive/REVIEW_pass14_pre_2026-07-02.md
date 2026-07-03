# Code Review — Working Tree vs `14550e1 "Ready for Teams"` (Refreshed)

**Date:** 2026-07-02 (refresh pass — delta review over prior report in this file)
**Reviewer:** `reviewer` subagent (opus), invoked via Stop-hook
**Baseline commit:** `14550e1` "Ready for Teams"
**Diff scope:** 2 tracked modifications (`.claude/settings.json`, `planning/PLAN.md`) + untracked artifacts (`.claude/agents/reviewer.md`, `.claude/commands/doc-review.md`, `planning/review.md`, and now **10** `planning/archive/REVIEW_*.md` snapshots)
**Target platform:** Windows 11, PowerShell primary (per `<env>`); Linux Docker for deployment (per `planning/PLAN.md:11`)

> **Refresh note.** This pass re-verifies every finding in the prior report (which lived in this same file) against the current working tree, and records the delta. Net change since the prior pass: the archive grew from 9 to 10 snapshots (`REVIEW_pass12_pre_2026-07-02.md` is new), which is fresh empirical confirmation of C1/M6 (the loop keeps producing snapshots without resolving findings). The uppercase `planning/REVIEW.md` is no longer present as an untracked file in the current tree — only the lowercase `planning/review.md` exists, which changes the framing of M1 (see Status Changes). No product code changed.

---

## 1. Change Summary

| File | Status | What changed |
|---|---|---|
| `.claude/settings.json` | Modified | Removed `enabledPlugins`; added `hooks.Stop[]` single-line command (`.claude/settings.json:9`): `input=$(cat)` → `grep -q '"stop_hook_active":true'` guard → `git diff HEAD --quiet` guard → `claude -p '<Russian prompt>' --allowedTools 'Bash(git diff:*)' 'Bash(git status:*)' Read Glob Grep Write Task > /dev/null 2>&1` |
| `planning/PLAN.md` | Modified | Appended `## Review Feedback` (`:460-499`): Questions (8) / Clarifications (6) / Feedback (7) / Opportunities to Simplify (6) |
| `.claude/agents/reviewer.md` | Untracked | Subagent def: `tools: Read, Glob, Grep`, `model: opus`, body targets `planning/PLAN.md` → `planning/REVIEW.md` (`:8`) |
| `.claude/commands/doc-review.md` | Untracked | Slash command; contains typo "simlify" (`:1`) |
| `planning/review.md` | Untracked | This report (lowercase — the path the hook prompt writes) |
| `planning/archive/REVIEW_*.md` | Untracked | **10** timestamped snapshots (was 9): baseline, pass4, pass5_pre, pass8, pass9, pass10_pre, pass11_pre, **pass12_pre (new)**, pre_user_request, 2026-07-02T18-02-29Z |

No product code was modified. Documentation + tooling change only.

---

## 2. Findings by Severity

### Critical

**C1 — Stop-hook recursion / cost-loop risk. `.claude/settings.json:9`. CONFIRMED.**
Guard `grep -q '"stop_hook_active":true'` has zero whitespace tolerance; real Claude Code payloads serialize the field as `"stop_hook_active": true` (space after colon), so the guard misses and the hook spawns. The second guard, `git diff HEAD --quiet`, cannot fence recursion because the reviewer writes `review.md`, leaving the tree dirty across every Stop. At `model: opus` this is a per-iteration cost amplifier. The archive growing to 10 snapshots (new `REVIEW_pass12_pre`) is direct evidence the loop is live. Fix: whitespace-tolerant `grep -qE '"stop_hook_active"\s*:\s*true'`; replace diff-guard with a lock file; require the reviewer to clean up or commit its own write.

**C2 — Hook command not portable to target environments. `.claude/settings.json:9`. CONFIRMED.**
Command assumes POSIX `sh` with `cat`, `grep`, `git`, and `claude` on `PATH`. Primary shell is Windows PowerShell (per `<env>`); deployment is a Linux Docker image where `claude` is not installed (per `planning/PLAN.md:11`). `input=$(cat)`, `&& exit 0`, `> /dev/null 2>&1` are invalid in `cmd.exe`/PowerShell. On any host without `claude`, the pipeline fails silently (see M3). Fix: `command -v claude >/dev/null 2>&1 || exit 0` preflight; document runtime; env-gate for CI/Docker.

### Major

**M1 — Filename case handling: hook writes `planning/review.md`; agent targets `planning/REVIEW.md`. `.claude/settings.json:9` vs `.claude/agents/reviewer.md:8`. CONFIRMED (reframed).**
The two paths still disagree. In the current tree only the lowercase `planning/review.md` exists (the uppercase canonical file the prior pass listed is not present as a separate untracked entry), so on case-sensitive Linux the agent's `REVIEW.md` target and the hook's `review.md` target will fork into two files, and any `Read planning/REVIEW.md` reads stale/empty content. Fix: standardize on lowercase `planning/review.md`; update the agent body to match.

**M2 — Tool-authority conflict: agent frontmatter vs hook `--allowedTools`. `.claude/agents/reviewer.md:4` vs `.claude/settings.json:9`. CONFIRMED.**
Agent declares `tools: Read, Glob, Grep` — no `Write`, no `Bash`. Hook `--allowedTools` grants `Write` and `Task`. When frontmatter wins, the reviewer cannot write its own report and the parent must inline it (this very report is produced that way). Fix: make frontmatter the single source of truth (`tools: Read, Glob, Grep, Write, Bash`) and drop the redundant `--allowedTools`.

**M3 — All reviewer output/stderr suppressed (`> /dev/null 2>&1`), no timeout. `.claude/settings.json:9`. CONFIRMED.**
On spawn failure (missing CLI, auth, tool-denied via M2, network) there is no signal; the only symptom is an unchanged report file, and a hung child can stall Stop indefinitely. Fix: `timeout 300 claude -p '...' >> .claude/reviewer.log 2>&1 || echo "reviewer failed $(date -u)" >> .claude/reviewer.log`.

**M4 — `--allowedTools` tokenization is fragile. `.claude/settings.json:9`. CONFIRMED.**
`'Bash(git diff:*)'` has a space inside parens, and `Read Glob Grep Write Task` are six separate argv tokens. Parsers expecting a single comma-separated string will reject or mis-split these, yielding a malformed grant. Fix: `--allowedTools "Bash(git diff:*),Bash(git status:*),Read,Glob,Grep,Write,Task"`.

**M5 — Agent scope mismatch with hook prompt. `.claude/agents/reviewer.md:8` vs `.claude/settings.json:9`. CONFIRMED.**
Agent body restricts scope to `planning/PLAN.md`; hook prompt asks for full `git diff HEAD` (config + untracked files). The agent will narrow-scope by default. Fix: widen agent body to "review the requested changes (full `git diff HEAD` or files specified by the caller) and write feedback to `planning/review.md`".

**M6 — Report is silently overwritten each Stop; no archival in the hook. `.claude/settings.json:9`. CONFIRMED.**
Nothing in the hook or agent moves the prior file aside before rewriting. The 10 archive snapshots prove archival happens externally/manually, not via the hook. Fix: `mv planning/review.md "planning/archive/REVIEW_$(date -u +%Y-%m-%dT%H-%M-%SZ).md"` before `claude -p`, or have the agent append a dated section.

### Minor

**m1 — Russian-language prompt in shared project config. `.claude/settings.json:9`. CONFIRMED.** Prompt is Cyrillic ("Используй reviewer-субагента …"); other contributors and any prompt-ingesting agent must handle a second language. Fix: English in shared config; isolate Russian to private config if desired.

**m2 — `enabledPlugins` removed with no comment. `.claude/settings.json`. CONFIRMED.** The prior block (`frontend-design`, `context7`, `playwright`, etc.) is gone; `playwright`/`context7` are named in `planning/PLAN.md:12` and project instructions, so this looks like a regression. Fix: restore or document.

**m3 — Mixed-language tooling prompt. `.claude/settings.json:9`. CONFIRMED.** Russian prompt into an English-convention `claude -p` invocation is a known prompt-parsing fragility. (Overlaps m1.)

**m4 — PLAN.md Review Feedback duplicates already-answered items. `planning/PLAN.md:460-499`. CONFIRMED.** e.g. "Massive = Polygon.io?" (`:471`) is answered in `planning/MARKET_DATA_SUMMARY.md`; "SSE cadence" (`:464`) and "Lazy init timing" (`:477`) are answered by the shipped market-data module; "price-history endpoint" (`:484`) belongs in an issue tracker. Fix: reconcile against shipped code or mark items "pending".

**m5 — Slash-command typo "simlify". `.claude/commands/doc-review.md:1`. CONFIRMED.** Should be "simplify"; ships in a user-facing command body.

**m6 — Same diff reviewed ≥10 times. `planning/archive/REVIEW_*.md`. CONFIRMED / UPGRADED COUNT.** Now 10 snapshots (was 9); `REVIEW_pass12_pre_2026-07-02.md` is new. The archive is the live signature of the C1/M6 loop. Fix: address C1 and M6 before any further pass.

### Suggestions

**s1** — Add `.claude/reviewer.log` rotation once M3 is fixed (dated suffix or size cap).
**s2** — Parameterize the reviewer's scope (`Review the file(s) in $ARGUMENTS`, default `planning/PLAN.md`) instead of hardcoding.
**s3** — Add `last-run` timestamp + reviewed-commit SHA to the report frontmatter for freshness at a glance.
**s4** — Prefer a pre-commit hook over a Stop-hook to eliminate the per-Stop cost concern (C1 mitigation).
**s5** — Use `git diff --exit-code` over `--quiet` for a branchable exit code.
**s6** — Externalize the hook into `scripts/hooks/stop-reviewer.sh` (+ `.ps1`) so the JSON stays minimal and the logic is testable/lintable.

---

## 3. Strengths

- Diff is small and self-contained: tooling/config + one documentation section. Product code untouched.
- PLAN.md Review Feedback (`:460-499`) is concrete and well-structured (Questions / Clarifications / Feedback / Opportunities to Simplify), a reusable template even with the m4 staleness.
- `opus` is an appropriate model choice for a synthesis-heavy planning-doc critique.
- The project's archiving convention is healthy in spirit, even though the hook does not drive it.

---

## 4. Verification Checklist

Items requiring Bash/harness inspection (out of scope for this read-only subagent) — confirm before merging:

- [ ] Does the Stop-hook fire once per session end or once per tool call? (Inspect harness hook log.)
- [ ] Does `tools: Read, Glob, Grep` win over `--allowedTools ... Write ...`? (Prior passes say frontmatter wins; confirm by explicit test.)
- [ ] On Linux, do `planning/review.md` and `planning/REVIEW.md` co-exist as two files? (`git ls-files | grep -i review`.)
- [ ] Does `claude` exist in `$PATH` in the Docker image? (Inspect `Dockerfile`; if not, hook fails silently per C2/M3.)
- [ ] Is the runtime `stop_hook_active` serialization actually spaced? (Grep a captured payload — determines whether C1 fires in practice.)
- [ ] Has any prior `REVIEW_*.md` finding ever been actioned? (`git log -p planning/PLAN.md`.)

---

## 5. Verdict

**REQUEST CHANGES.** No finding from the prior pass has been resolved; the working tree is materially unchanged except that the archive grew by one snapshot (fresh evidence of C1/M6). Two Critical (C1 recursion, C2 portability) and six Major issues remain blocking. Minor issues are easy wins to ship alongside. Suggestions are non-blocking.

---

## 6. Recommended Action Plan (ordered)

1. Block merge on **C1 + C2** (recursion guard + portability preflight).
2. Reconcile **M1 + M2** — one casing for the report file, one source of truth for tool permissions; re-run to confirm the reviewer writes without parent inlining.
3. Fix **M3 + M4** together — log file, timeout, comma-separated `--allowedTools`.
4. Widen **M5** agent scope to "review whatever was diffed".
5. Resolve **M6** — add `mv`-to-archive before `claude -p`.
6. Restore or document **m2** (`enabledPlugins`).
7. Polish sweep: **m1/m3** (English prompt), **m5** ("simlify"→"simplify"), optionally **s4** (pre-commit hook).
8. Reconcile **m4** — walk the 27 PLAN.md bullets against `backend/app/market/*` and `MARKET_DATA_SUMMARY.md`; mark resolved vs pending.
9. Re-run once after 1–8; if the archive gets a clean pass with prior findings gone, declare the loop closed.

---

## 7. Status Changes vs Prior Review

| Finding | Prior status | This pass | Note |
|---|---|---|---|
| C1 recursion | Open | **CONFIRMED, reinforced** | Archive grew 9→10 (new `REVIEW_pass12_pre`) = live loop evidence |
| C2 portability | Open | **CONFIRMED** | Hook command unchanged at `settings.json:9` |
| M1 case collision | Open | **CONFIRMED, reframed** | Only lowercase `review.md` present in current tree; fork risk now framed as agent(`REVIEW.md`) vs hook(`review.md`) still divergent |
| M2 tool-authority | Open | **CONFIRMED** | This report again produced via parent inlining |
| M3 output suppression | Open | **CONFIRMED** | Unchanged |
| M4 tokenization | Open | **CONFIRMED** | Unchanged |
| M5 scope mismatch | Open | **CONFIRMED** | Unchanged |
| M6 silent overwrite | Open | **CONFIRMED** | Unchanged; archive still grown externally |
| m1/m3 language | Open | **CONFIRMED** | Unchanged |
| m2 enabledPlugins | Open | **CONFIRMED** | Still absent, undocumented |
| m4 stale PLAN feedback | Open | **CONFIRMED** | PLAN.md `:460-499` unchanged |
| m5 "simlify" typo | Open | **CONFIRMED** | `doc-review.md:1` still misspelled |
| m6 repeated reviews | Open (≥9) | **UPGRADED count →10** | New `REVIEW_pass12_pre_2026-07-02.md` |
| s1–s6 | Open | Unchanged | Non-blocking |

**Closed since prior review:** none.
**New findings:** none (no new code/config introduced; only delta is one additional archive snapshot, folded into m6/C1).

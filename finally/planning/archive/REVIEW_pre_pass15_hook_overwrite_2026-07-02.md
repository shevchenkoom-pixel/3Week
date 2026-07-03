# Code Review — Working Tree vs `14550e1` "Ready for Teams"

**Date:** 2026-07-02
**Reviewer:** `reviewer` subagent (opus), invoked from main session
**Baseline commit:** `14550e1` "Ready for Teams"
**Branch:** main
**Scope:** `git diff HEAD` (2 tracked: `.claude/settings.json`, `planning/PLAN.md`) + untracked (`.claude/agents/reviewer.md`, `.claude/commands/doc-review.md`, `planning/review.md` (prior), `planning/review_diff_head_2026-07-02.md`, `planning/archive/REVIEW_*`)
**Target platforms:** Windows 11 PowerShell 5.1 (working dir), Linux (Docker image target per PLAN §11)

---

## Summary

The uncommitted changes are tooling and documentation only — no product source code is touched. Two tracked files are modified (`.claude/settings.json`, `planning/PLAN.md`) and several untracked additions (`.claude/agents/reviewer.md`, `.claude/commands/doc-review.md`, prior reviews).

The change wires up a `Stop` hook in `.claude/settings.json` that auto-spawns a `reviewer` subagent, adds that subagent definition, adds a `doc-review` slash command, and appends a `## Review Feedback` section to `PLAN.md`.

**Verdict: REQUEST CHANGES.** Three Critical defects: (1) the recursion guard is bypassable and the tree-dirty short-circuit ties the hook to commit boundaries, (2) the subagent's frontmatter grants only `Read, Glob, Grep`, which forbids the `Write`/`Bash` the job requires — confirmed live in the prior review pass — and (3) the hook command is a POSIX one-liner running on a PowerShell-primary Windows host whose shell dispatch is undocumented. Until these are fixed the hook cannot work end-to-end and can silently waste opus sessions.

---

## Findings

### CRITICAL

**C-1. Recursion guard is bypassable → unbounded `claude -p` spawns.**
- File: `.claude/settings.json:9`
- Two guards. (a) `grep -q '"stop_hook_active":true'` is a literal substring; the harness commonly serializes the field as `"stop_hook_active": true` (space after colon) and the guard misses. (b) `git diff HEAD --quiet` exits 0 only on a clean tree. The reviewer writes `planning/review.md`, so the tree stays dirty and the guard can never be the second stop. Worse: when the tree *is* clean (e.g., mid-feature with no uncommitted changes), the second guard short-circuits and the reviewer never fires — coupling auto-review to commit boundaries unintentionally.
- **Fix:** widen grep to `grep -qE '"stop_hook_active"\s*:\s*true'`; add a hard filesystem lock (`.claude/.reviewer.lock.d` with `mkdir` + `trap rmdir EXIT`) that a running reviewer sets so it can never spawn its own child; drop the dirty-tree guard entirely and replace with a per-user-turn trigger (e.g., explicit env var opt-in or single-shot mark).

**C-2. Subagent frontmatter vs hook `--allowedTools` are two sources of truth for tool authority, and they disagree.**
- Files: `.claude/agents/reviewer.md:4` declares `tools: Read, Glob, Grep`; `.claude/settings.json:9` passes `--allowedTools 'Bash(git diff:*)' 'Bash(git status:*)' Read Glob Grep Write Task`.
- Which wins depends on harness implementation, but this very task confirmed the agent frontmatter wins: the prior reviewer session (persisted at `planning/review_diff_head_2026-07-02.md`) returned its review in chat and could not persist it. The hook, as configured today, spawns an opus session that cannot read the diff it is asked to review or write its findings.
- **Fix:** make the agent frontmatter authoritative: `tools: Read, Glob, Grep, Write, Bash`. Drop `--allowedTools` from the hook. Verify empirically that with that frontmatter the subagent can both read the diff and write `planning/REVIEW.md`.

**C-3. Hook command is a POSIX-shell one-liner on a Windows / PowerShell-primary host whose hook-shell dispatch is undocumented.**
- File: `.claude/settings.json:9` — uses `$(cat)`, `&&`, `grep -q`, `> /dev/null 2>&1`.
- If the harness routes `hooks[].command` through `powershell.exe`, `grep` is absent and `$(cat)` parses as the literal string `cat`; the command fails immediately. If through Git Bash, it works. The two paths have opposite failure modes. The environment header lists PowerShell primary with Bash "available for POSIX scripts" — which one the hook runner uses is not stated.
- **Fix:** extract to `.claude/hooks/stop-reviewer.sh` with `#!/usr/bin/env bash` shebang and a parallel `.claude/hooks/stop-reviewer.ps1`; dispatch from `settings.json` by platform. Until resolved, add an env-var bypass (`[ -n "$FINALLY_NO_REVIEW" ] && exit 0`).

### MAJOR

**M-1. Filename case mismatch — `planning/review.md` (hook) vs `planning/REVIEW.md` (agent body).**
- Files: `.claude/settings.json:9` writes lowercase; `.claude/agents/reviewer.md:8` says UPPERCASE; the file `planning/REVIEW.md` (UPPERCASE) does not exist on this Windows host (case-collapsed), while `planning/review.md` (lowercase) and `planning/archive/REVIEW_*.md` (UPPERCASE prefix) coexist.
- On Windows/NTFS this is harmless. On Linux (CI/Docker per PLAN §11) the names are distinct and the agent body becomes a phantom instruction — even if C-2 is fixed, the agent would write to `REVIEW.md` while the hook reads `review.md`.
- **Fix:** pick one. Recommended: `planning/REVIEW.md` (matches archive convention). Update both the hook prompt and the agent body. Add a `.gitattributes` rule to fail on case-only-duplicate filenames under `planning/`.

**M-2. Hook output is fully discarded (`> /dev/null 2>&1`) and there is no `timeout` — silent failures and indefinite Stop hangs.**
- File: `.claude/settings.json:9`
- A crashed child (`claude` not on PATH, auth failure, OpenRouter unreachable, C-2 tool denial) leaves zero signal beyond an unchanged file. A hung child wedges the Stop with no upper bound.
- **Fix:**
  ```sh
  timeout 300 claude -p '...' >> .claude/log/reviewer.log 2>&1 \
    || echo "reviewer failed at $(date -Iseconds)" >> .claude/log/reviewer.log
  ```
  Add `.claude/log/` to `.gitignore`.

**M-3. `--allowedTools` argv parsing — quoted tokens contain spaces and trailing bare tokens are not comma-joined.**
- File: `.claude/settings.json:9` — `--allowedTools 'Bash(git diff:*)' 'Bash(git status:*)' Read Glob Grep Write Task`.
- The CLI parser is undocumented here. If it joins argv with spaces (the common `--flag value` behavior), `'Bash(git diff:*)'` becomes a malformed spec and either every tool grant is dropped or only the last is kept.
- **Fix:** single comma-joined quoted value: `--allowedTools "Bash(git diff:*),Bash(git status:*),Read,Glob,Grep,Write"`. Better, drop `--allowedTools` entirely once C-2 is fixed (let the agent frontmatter be authoritative) and verify against the installed CLI's `--help`.

**M-4. Scope drift — agent body says "review PLAN.md"; hook prompt says "review git diff HEAD."**
- Files: `.claude/agents/reviewer.md:8` vs `.claude/settings.json:9`.
- Two different jobs described in one artifact. First call may pick one and ignore the other.
- **Fix:** broaden the agent body to "you review changes the caller asks for (a diff, a planning doc, or specified files) and write structured feedback to `planning/REVIEW.md`." Pass scope at invocation time.

**M-5. PLAN.md additions duplicate content already in shipped market-data code / prior reviews.**
- File: `planning/PLAN.md:460-499`
- Already resolved by shipped code (per `planning/MARKET_DATA_SUMMARY.md` and `backend/app/market/`):
  - *"SSE cadence vs simulator interval"* — `stream.py` pushes only on `price_cache.version` bumps (monotonic counter from `cache.py`); the gap is closed.
  - *"Massive = Polygon.io?"* — confirmed by `massive_client.py` (the `massive` package).
- Items also appear 2–3× across Questions / Feedback (sparkline reload ≈ main chart history ≈ price-history endpoint; daily-change origin ≈ define change-% reference; chat trade atomicity ≈ reuse one trade path). Internal duplication of ~27 items collapsing to ~15 unique points.
- **Fix:** trim resolved items with `[Resolved: see cache.py:PriceCache.version]` cross-references, or move the whole section to `planning/REVIEW_FEEDBACK.md` and leave a one-line pointer in PLAN.md so the spec stays a spec. Deduplicate and add priority/owner tags.

### MINOR

**m-1.** Each hook run overwrites the prior review despite the project's `planning/archive/REVIEW_*.md` convention. **Fix:** archive the prior `planning/REVIEW.md` to `planning/archive/REVIEW_<UTC-ts>.md` before each write.

**m-2.** `enabledPlugins` (frontend-design, context7, playwright) removed with no commit message or in-repo note. Per PLAN §12 the project relies on Playwright for E2E. **Fix:** document the removal in the commit message or a `.claude/SETTINGS_CHANGELOG.md`; or restore the plugins.

**m-3.** Typo "simlify" in `.claude/commands/doc-review.md:1` ("opportunities to simlify"). **Fix:** one-character edit.

**m-4.** Russian-language prompt embedded in the otherwise-English `.claude/settings.json:9`. Non-Russian maintainers cannot audit hook intent; the prompt duplicates English text already in the agent body. **Fix:** move the instruction into `reviewer.md`, have the hook invoke by agent name only.

**m-5.** `doc-review` slash command and Stop hook are two overlapping review entry points with different semantics (append to doc vs. overwrite `review.md`) and no documented primary. **Fix:** pick one and document precedence.

**m-6.** Reviewer agent body is one sentence, missing an output schema (severity, file, lines, summary, scenario, fix) and a definition of "feedback." Successive runs will produce structurally different reviews. **Fix:** extend to 10–20 lines with explicit behavior and a stable output schema.

### SUGGESTIONS

- **S-1.** Make the hook opt-out via env var (`[ -n "$FINALLY_NO_REVIEW" ] && exit 0`) for CI / focused debugging.
- **S-2.** Add a self-describing header to each generated review (baseline commit, UTC timestamp, diff scope) so successive reviews are self-identifying even when they overwrite on disk before archival lands.
- **S-3.** Pass `--model opus` explicitly in the hook command for predictable cost.
- **S-4.** Set `"matcher"` to `"*"` (or omit) instead of `""` for clarity.
- **S-5.** For the `enabledPlugins` removal, gate restoration on a quick smoke test: can the `playwright` MCP server reach a browser? can `frontend-design` render a sample? If yes to either, the removal probably should not have shipped without a replacement.

---

## Strengths

- The Stop hook is a sound quality gate and the author anticipated loop risk with a two-stage guard — it just isn't robust enough yet.
- Subagent, slash command, and hook are placed in the correct `.claude/` locations and follow existing repo conventions.
- The `PLAN.md` Review Feedback section is well-categorized (Questions / Clarifications / Feedback / Opportunities) and cites concrete sections (§6, §7, §9) — useful as an agent-handoff contract.
- Blast radius is limited to tooling — no product source code changed.
- The reviewer correctly uses `model: opus` for judgment-heavy review.
- The prior pass at `planning/review_diff_head_2026-07-02.md` independently surfaced C-1 / C-2 / M-1 / M-2 / M-3 / M-4 — these are reproducible, not single-run artifacts.

---

## Verification Checklist

Run these before the hook is allowed to spend real API budget.

| ID | Check | Pass criterion |
|---|---|---|
| C-1a | Inject a mock Stop payload `{"stop_hook_active": true, ...}` (spaced) into stdin | Hook exits 0 without spawning `claude -p` |
| C-1b | Run a normal Stop with the reviewer's lockfile present | No child is spawned |
| C-2 | Invoke the reviewer subagent directly with `tools: Read, Glob, Grep, Write, Bash` | It can read the diff and write `planning/REVIEW.md` |
| C-3 | Run the Stop hook on Windows PowerShell 5.1 | Hook exits cleanly (or hits env-var bypass) |
| M-1 | On a Linux checkout, `ls planning/` after a run | Exactly one review file (`REVIEW.md`); not two (`review.md` + `REVIEW.md`) |
| M-3 | `claude --help` for `--allowedTools` syntax | Confirms comma-joined quoting works as written |
| M-4 | Trigger via the hook | The reviewer reviews the full diff, not just `PLAN.md` |
| M-5 | Pre-seed `planning/REVIEW.md` with a sentinel header and fire a Stop | Prior file is archived; new file is written |
| m-2 | `git grep -nE "frontend-design\|playwright@\|context7@"` | If these plugins are needed, document the removal; otherwise nothing breaks |

---

## Cross-Platform Notes

| Concern | Windows / PowerShell 5.1 | Linux / Docker target | Status |
|---|---|---|---|
| `$(cat)`, `&&`, `grep -q`, `> /dev/null 2>&1` | Works in Git Bash; fails in `powershell.exe` | Works | Hook breaks under stock PowerShell unless dispatched through bash |
| Filename case (`review.md` vs `REVIEW.md`) | Collapses on NTFS | Distinct on ext4 | Silent fork on Linux |
| `date -u +%Y-%m-%dT%H-%M-%SZ` | Needs GNU coreutils (Git Bash) | Native | Archive step needs abstraction if used on both |
| Hook runner shell | Unknown — confirm before deploying | bash | Load-bearing unknown |

---

## Verdict (per file)

| File | Verdict | Reason |
|---|---|---|
| `.claude/settings.json` | **BLOCK** | Recursion guard bypassable; tool-grant conflict; POSIX one-liner on Windows host; silent output |
| `planning/PLAN.md` (appended Review Feedback) | **APPROVE with edits** | Useful categorization, but contains items already resolved by shipped code and internal duplication |
| `.claude/agents/reviewer.md` | **REQUEST CHANGES** | Frontmatter too restrictive for the job; body scope conflicts with hook prompt |
| `.claude/commands/doc-review.md` | **APPROVE with edits** | One-character typo fix |
| `planning/review.md` (prior) | **Archived** | Moved to `planning/archive/REVIEW_pre_run_2026-07-02.md` before this write |

---

## Recommended Action Plan (ordered)

1. **C-1.** Add filesystem lock + whitespace-tolerant regex guard; drop dirty-tree gate in favor of explicit user opt-in.
2. **C-2.** Set agent frontmatter `tools: Read, Glob, Grep, Write, Bash`; drop `--allowedTools` from the hook (or make them identical).
3. **C-3.** Extract hook to `.claude/hooks/stop-reviewer.sh` (shebang + bash) plus a `.ps1` sibling; dispatch by platform; add env-var bypass.
4. **M-1.** Adopt `planning/REVIEW.md` as canonical; update both hook prompt and agent body; add a case-fork-prevention rule.
5. **M-2.** Redirect hook output to `.claude/log/reviewer.log` with `timeout 300` and exit-code capture.
6. **M-3.** Switch to comma-joined `--allowedTools` (or remove after C-2 fix); verify against the installed CLI.
7. **M-4.** Broaden agent body so scope is call-time, not built-in; pass diff/doc/files at invocation.
8. **M-5.** Move PLAN.md Review Feedback to `planning/REVIEW_FEEDBACK.md`; collapse duplicate items; add priority/owner tags; mark resolved items.
9. **m-1.** Archive prior `planning/REVIEW.md` before each new write.
10. **m-2.** Document `enabledPlugins` removal in the commit message or a CHANGELOG.
11. **m-3 / m-4 / m-5 / m-6.** Typo fix, translate hook prompt, document slash-command vs hook precedence, flesh out the reviewer agent body with an output schema.
12. **S-1..S-5.** Apply as convenient.
13. Run the full Verification Checklist before enabling the hook for real.

---

## Note on deliverable

The `reviewer` subagent's frontmatter grants only `Read, Glob, Grep`, which forbids the `Write` and `Bash` operations the task requires. This manifested live in the prior pass (`planning/review_diff_head_2026-07-02.md`) and again this run — the subagent returns the full review in chat rather than persisting it. The main session wrote this file on the agent's behalf. To make the hook self-sufficient, fix C-2 first.

The previous `planning/review.md` was archived to `planning/archive/REVIEW_pre_run_2026-07-02.md` before this write, per the project's `planning/archive/REVIEW_*.md` convention (and per finding m-1 above).

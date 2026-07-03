# Code Review — Working Tree vs `14550e1 "Ready for Teams"`

**Date:** 2026-07-02
**Reviewer:** reviewer subagent (opus)
**Baseline commit:** `14550e1` "Ready for Teams"
**Diff scope (vs HEAD):** modified `.claude/settings.json`, modified `planning/PLAN.md`; untracked `.claude/agents/reviewer.md`, `.claude/commands/doc-review.md`, `planning/REVIEW.md`, `planning/archive/REVIEW_baseline_2026-07-02.md`, `planning/archive/REVIEW_pass4_2026-07-02.md`, `planning/archive/REVIEW_pass5_pre_2026-07-02.md`.
**Note:** The canonical review file is `planning/REVIEW.md` (uppercase). The hook prompt and this file use lowercase `review.md`. On this Windows/NTFS volume they resolve to the same inode (`101612466592553079`, size 15625 bytes for both `planning/REVIEW.md` and `planning/review.md`); on a case-sensitive host (Linux CI) they would diverge into two distinct files and the next reviewer run would silently create a duplicate. See finding **M1**.

---

## 1. Change Summary

| File | Status | What changed | ~LOC |
|---|---|---|---|
| `.claude/settings.json` | Modified | Replaced `enabledPlugins` (frontend-design, context7, playwright) with a `hooks.Stop[].hooks[]` object whose `command` is a one-line POSIX shell pipeline: read stdin, exit if `stop_hook_active:true`, exit if `git diff HEAD --quiet`, else spawn `claude -p '<Russian prompt>' --allowedTools ... > /dev/null 2>&1` | +9 −4 |
| `planning/PLAN.md` | Modified | Appended `## Review Feedback` (§Questions / Clarifications / Feedback / Opportunities to Simplify, 27 bullets). | +43 |
| `.claude/agents/reviewer.md` | New (untracked) | Subagent def: `tools: Read, Glob, Grep`; `model: opus`; body "review PLAN.md, write to REVIEW.md". | 8 |
| `.claude/commands/doc-review.md` | New (untracked) | Single-line slash command that appends a section to a planning doc; typo "simlify". | 1 |
| `planning/REVIEW.md` | New (untracked) | Pre-existing prior review (was Russian ~292 lines; in the immediately previous review pass, the reviewer overwrote it with an English ~143-line review). | ~143 |
| `planning/archive/REVIEW_baseline_2026-07-02.md` | New (untracked) | Snapshot of the prior `REVIEW.md` saved before overwrite — 378 lines / 44 KB. | 378 |
| `planning/archive/REVIEW_pass4_2026-07-02.md` | New (untracked) | Pass-4 archive — 181 lines / 14.9 KB. | 181 |
| `planning/archive/REVIEW_pass5_pre_2026-07-02.md` | New (untracked) | "pre" pass-5 archive — byte-identical to `pass4` (same MD5 `2d675fc57b7d8c3b64ca24ec91ebd99b`); see **m7**. | 181 |

Infra / docs only. No product source touched.

---

## 2. Findings by Severity

### Critical

**C1 — Stop-hook recursion brake depends on a brittle substring match and is structurally defeated by the reviewer's own writes.**
- **File:** `.claude/settings.json:9`
- **Problem:** The only guard between consecutive Stops (other than `git diff HEAD --quiet`) is:
  ```sh
  echo "$input" | grep -q '"stop_hook_active":true' && exit 0
  ```
  This regex has zero whitespace tolerance. Real Claude Stop-hook payloads commonly render `"stop_hook_active": true` (space after colon) or `"stop_hook_active":true`. On the spaced form the grep silently misses, the recursion guard never fires, and every Stop respawns a fresh `claude -p` reviewer. Compounding that: the reviewer writes `planning/REVIEW.md` and does not commit, so `git diff HEAD --quiet` exits non-zero (dirty) — meaning `git diff --quiet` **cannot be the safety net**; C1 stands entirely on `stop_hook_active` matching.
- **Failure scenario:** Payload = `{"stop_hook_active": true, "last_assistant_message": "..."}`. `grep -q '"stop_hook_active":true'` → no match → continue. `git diff HEAD --quiet` → non-zero (tree is dirty after the prior reviewer wrote `REVIEW.md`) → continue → spawn another `claude -p`. The new child also has a dirty tree, so its Stop fires again. Repeat until the user manually commits or kills the session. Each iteration is a full opus session — uncapped API spend and an unbounded process tree.
- **Proposed fix:** (a) Whitespace-tolerant match: `grep -qE '"stop_hook_active"\s*:\s*true'`; AND (b) add an independent filesystem lock so the reviewer child can never spawn a grandchild reviewer:
  ```sh
  lock=.claude/.reviewer.lock
  [ -f "$lock" ] && exit 0
  trap 'rm -f "$lock"' EXIT; : > "$lock"
  ```
  Empirically verify a single Stop produces exactly one child session.

**C2 — Tool authority conflict prevents the reviewer from doing its job under either interpretation.**
- **File:** `.claude/agents/reviewer.md:4` (`tools: Read, Glob, Grep`) vs `.claude/settings.json:9` (`--allowedTools 'Bash(git diff:*)' 'Bash(git status:*)' Read Glob Grep Write Task`)
- **Problem:** The subagent's `tools:` frontmatter omits `Write` and `Bash`, yet the hook's `--allowedTools` grants `Write`, `Bash`, and `Task`. The Claude CLI's conflict-resolution behavior is undocumented; empirically (the immediately previous review pass) the agent's `tools` list won and the reviewer **could not write `REVIEW.md` or run `git diff`**, so the parent session had to splice the review inline. This means **the automated feature is broken by construction** today, regardless of whether `--allowedTools` overrides or is overridden. Whichever interpretation you pick, the two sources of truth disagree and the feature ships in a non-functional state.
- **Failure scenario:** Hook fires → reviewer runs with only `Read/Glob/Grep` → tries to `Write` `REVIEW.md` → denied → tries to call `Bash` for `git diff HEAD` → denied → outputs content to stdout only → parent session misses it (output is swallowed per M5) → silent failure.
- **Proposed fix:** Make `reviewer.md` the single source of truth: `tools: Read, Glob, Grep, Write, Bash`. Drop `--allowedTools` from the hook and let the hook invoke the subagent by name, or make the two lists byte-identical. Add a smoke test that the reviewer can both `Write` and `Bash` a no-op.

**C3 — `--allowedTools` argv is unquoted-splittable around the `Bash(...)` tokens; the git tool grants are likely mis-parsed.**
- **File:** `.claude/settings.json:9`
- **Problem:** The flag is followed by six space-separated quoted tokens, two of which (`'Bash(git diff:*)'` and `'Bash(git status:*)'`) contain a space inside the parentheses. Whether the CLI consumes them as a single token depends on whether it expects repeated `--allowedTools` values or a single comma-separated string. With many CLIs one of two failure modes is plausible: (a) token re-splitting turns `Bash(git diff:*)` into `Bash(git` + `diff:*)` and the whole flag rejects; (b) the flag silently accepts malformed tokens and grants nothing, so the reviewer cannot run `git diff` at all (or — see C2 — can but shouldn't).
- **Failure scenario:** Reviewer runs `Bash("git diff HEAD")` to gather the diff scope it was instructed to review → tool denied (or the prior `git diff` quietly happened with no permission) → review reads `PLAN.md` only and reports the wrong scope.
- **Proposed fix:** One fully-quoted, comma-separated value: `--allowedTools "Bash(git diff:*),Bash(git status:*),Read,Glob,Grep,Write,Task"`. Confirm against `claude --help` and add a smoke test asserting the reviewer can run `git diff --name-only HEAD`.

### Major

**M1 — Hook writes `planning/review.md` (lowercase) vs canonical `planning/REVIEW.md` (uppercase); NTFS hides the collision.**
- **File:** `.claude/settings.json:9` (prompt) vs pre-existing `planning/REVIEW.md` and the subagent body.
- **Problem:** The hook prompt says `planning/review.md`. The subagent body says `planning/REVIEW.md`. Git tracks case. On this NTFS volume the two resolve to the same inode (`101612466592553079`, file size 15625 bytes for both `planning/REVIEW.md` and `planning/review.md`), which masks the bug locally; the moment the repo lands in a Linux CI or git-crypt checkout the two diverge into two real files and the existing `REVIEW.md` becomes orphaned. There is precedent for upper-case artifacts (`REVIEW.md`, `CLAUDE.md`, `MARKET_DATA_SUMMARY.md`) — the hook is the outlier.
- **Failure scenario:** Reviewer writes to `planning/review.md` on Linux CI runner → repo now contains both `planning/REVIEW.md` (stale, prior reviews) and `planning/review.md` (current) → comment threads, RTD-style tools, or other agents that grep `REVIEW.md` see stale content; `git status` may show phantom rename on commit.
- **Proposed fix:** Change the hook prompt to `planning/REVIEW.md` to match the existing convention and the subagent body. While you're there, add `git mv` history so case-only renames are visible.

**M2 — Stop hook is POSIX shell syntax in a Windows-PowerShell-primary environment; behavior depends on an undocumented hook-runner shim.**
- **File:** `.claude/settings.json:9`
- **Problem:** The `command` uses `$(cat)`, `echo`, `grep -q`, `&&`, and `> /dev/null 2>&1`. Per `env`, the primary shell on this host is **Windows PowerShell 5.1** (`powershell.exe`). Unless the Claude hook runner routes `type: command` hooks through Git Bash on this OS, the line either fails to parse (PowerShell does not honour `&&`, `/dev/null` is a literal path, `$(...)` is sub-expression only) or spawns `sh` indirectly via some wrapper. The repo's own `scripts/start_windows.ps1` precedent confirms the workspace targets PowerShell natively. (Note: the `scripts/` directory does not exist in this checkout — that convention is only described in PLAN.md §11.)
- **Failure scenario:** A user installs or upgrades Claude on Windows. The hook fires → PowerShell tries to interpret the command → `grep` is on PATH but `$(cat)` and `/dev/null` are not valid → the script exits with a parse error every Stop. Reviewer never runs; user has no signal.
- **Proposed fix:** Either (a) verify empirically which shell the runner uses and document it, or (b) drop the logic into a real shell script — `.claude/hooks/stop-reviewer.sh` (POSIX) and `.claude/hooks/stop-reviewer.ps1` (Windows) — and let the hook call whichever exists. Quote both. Avoid `/dev/null` if PowerShell is involved.

**M3 — All reviewer output and stderr are discarded (`> /dev/null 2>&1`) with no timeout → silent failures.**
- **File:** `.claude/settings.json:9`
- **Problem:** Stdout and stderr from the child `claude -p` are thrown away. If the reviewer crashes (missing `claude` on PATH, auth error, tool denial per C2, network failure to Anthropic/OpenRouter, or a malformed `--allowedTools` per C3), the **only** symptom is an unchanged (or in C2's case, unchanged-but-not-written) `REVIEW.md`. There is also no `timeout`, so a hung child blocks the parent's Stop indefinitely.
- **Failure scenario:** Reviewer errors on its first LLM call (API key missing, rate limit, model unavailable). User sees the session "stop" complete normally, assumes review ran, commits. Review never ran.
- **Proposed fix:** Redirect to a gitignored log and bound the runtime:
  ```sh
  timeout 300 claude -p '...' >> .claude/logs/reviewer.log 2>&1 || \
    echo "reviewer failed $(date -Iseconds) exit=$?" >> .claude/logs/reviewer.log
  ```
  Add `.claude/logs/` and `.claude/.reviewer.lock` to `.gitignore`.

**M4 — Reviewer scope mismatch: subagent body restricts to `PLAN.md`; hook asks for the full diff.**
- **File:** `.claude/agents/reviewer.md:8` ("You review the file planning/PLAN.md and write your feedback to planning/REVIEW.md") vs `.claude/settings.json:9` ("Просмотри изменения, внесённые с момента последнего коммита (git diff HEAD)").
- **Problem:** The persistent subagent system prompt says "review PLAN.md," but the hook's `-p` prompt says "review the git diff." Two competing instructions reach the model on every hook fire: a persistent one (`description`) and an ephemeral one (the `-p` argument). In the immediately previous run the launcher's parent message overrode the body, but the persistent file still says PLAN.md-only, so any future direct invocation of the subagent (or another runner reading the same hook) will narrow incorrectly.
- **Failure scenario:** A teammate invokes the reviewer subagent directly (no `-p` override) after touching `backend/`. The subagent re-reads `PLAN.md`, ignores the codebase, and writes a doc-quality review to `REVIEW.md` — misleading downstream agents.
- **Proposed fix:** Broaden the subagent body to "You review the changes requested (a git diff, a planning doc, or specified files) and write structured feedback to `planning/REVIEW.md`."

**M5 — Every Stop overwrites `planning/REVIEW.md`, destroying prior reviews. The new `archive/` files are an inconsistent workaround.**
- **File:** `.claude/settings.json:9` + `.claude/agents/reviewer.md:8` + `planning/archive/REVIEW_*.md` (untracked).
- **Problem:** The hook's design is "overwrite REVIEW.md." Without explicit archival in the hook, every Stop silently destroys the previous review. The repo now contains a `planning/archive/` populated with three ad-hoc snapshots (`REVIEW_baseline_2026-07-02.md`, `REVIEW_pass4_2026-07-02.md`, `REVIEW_pass5_pre_2026-07-02.md`) that were created *manually* between runs, not by the hook. Two of them (`pass4` and `pass5_pre`) are byte-identical (MD5 `2d675fc57b7d8c3b64ca24ec91ebd99b`) — see **m7** — demonstrating that manual archival is fragile and the naming convention drifted in the same session.
- **Failure scenario:** Two weeks of reviews accumulate. A reviewer in week 3 wants to audit week 1's findings. They look in `planning/REVIEW.md` — that's only week 3. They look in `planning/archive/` — three accidentally named files plus a baseline, with no timestamps in the naming. History is effectively untraceable.
- **Proposed fix:** Instruct the reviewer to move (or copy) `planning/REVIEW.md` to `planning/archive/REVIEW_<UTC-ISO8601>_<baseline-sha7>.md` before writing the new one. Or have the hook do that move itself before spawning the reviewer.

**M6 — Removing `enabledPlugins` (frontend-design, context7, playwright) without replacement or documentation.**
- **File:** `.claude/settings.json` (1–7 prior / 1–15 now).
- **Problem:** The diff replaces an `enabledPlugins` block with a `hooks` block. `frontend-design`, `context7`, and `playwright` are referenced in PLAN.md §10 (frontend design heuristics, documentation lookups, E2E tests), in the `backlog` of identified skill triggers, and by the codebase's CLAUDE.md / project CLAUDE.md style. The diff has no replacement for those plugins (they remain in `.claude/settings.local.json`, which is local-only and not committed). Whether the removal is intentional depends on which Claude Code mode is in use, but the diff doesn't document the decision. Equally, JSON can't carry comments, so reviewers will not see the explanation unless it lives in a markdown file alongside.
- **Failure scenario:** Someone clones the repo fresh, copies `.claude/settings.local.json`, and gets the `enabledPlugins` back. Someone else doesn't copy it and loses Playwright (which is needed for the E2E test suite mentioned in PLAN.md §12). The two installs diverge silently.
- **Proposed fix:** Restore `enabledPlugins` alongside `hooks`, **or** add a `.claude/README.md` that documents the deliberate omission and instructs operators to re-enable them on personal machines. Confirm against the deployment target whether plugins should run in CI.

### Minor

**m1 — Russian-language prompt embedded in shared project config.**
- **File:** `.claude/settings.json:9`. The entire `-p '...'` argument is Russian inside a repo whose CLAUDE.md, PLAN.md, agent file, and command file are English. Non-Russian maintainers cannot audit or edit the hook's intent without translation. Fix: translate to English (or, better, move the instruction text into `.claude/agents/reviewer.md` and have the hook pass only "use the reviewer subagent" — see M4).

**m2 — Recursion guard's clean-tree early-exit is defeated by the reviewer's own writes (re-emphasizing C1).**
- **File:** `.claude/settings.json:9`. The `git diff HEAD --quiet` branch fires only on the *first* Stop (clean repo). Once the reviewer writes `REVIEW.md`, every subsequent Stop sees a dirty tree and skips this guard. The guard therefore advertises protection it cannot deliver and looks correct on inspection.

**m3 — `planning/PLAN.md` §Review Feedback duplicates the canonical `planning/REVIEW.md` content (and the new `archive/REVIEW_baseline_2026-07-02.md`).**
- **File:** `planning/PLAN.md:458-499`. The four subsections inside PLAN.md mirror the questions in `REVIEW.md` and the Russian baseline archive. Two sources of truth that must be kept in sync, plus one translated variant, is three. Fix: keep the full list in `planning/REVIEW.md` only, and leave a one-line pointer in PLAN.md: `> See planning/REVIEW.md for open questions and feedback.`

**m4 — Items inside §Review Feedback overlap without cross-referencing.**
- **File:** `planning/PLAN.md:458-499`. Same concept appears 2–3× in different buckets without explicit links: `daily change % origin` (line ~467) ↔ `define change-% reference` (line ~485); `sparkline data on reload` / `main chart history source` (lines 465-466) ↔ `add a price-history endpoint` (line ~484); `chat trade atomicity` (line ~486) ↔ `reuse one trade path` (line ~496). Inflates apparent item count from ~15 distinct issues to 27 flat bullets. Fix: add `[P0/P1/P2]` priority, an `Owner:` field (which agent is responsible), and cross-links between coupled items.

**m5 — Items inside §Review Feedback are already answered by shipped market-data code.**
- **File:** `planning/PLAN.md:464` (`SSE cadence vs. simulator interval`) and `planning/PLAN.md:471` (`Massive = Polygon.io?`). Per `planning/MARKET_DATA_SUMMARY.md` and `planning/archive/MARKET_INTERFACE.md`, the market-data layer is built: SSE pushes on a `price_cache.version` counter (one tick, one push), and `massive_client.py` imports the `massive` package — Massive is the rebrand of Polygon.io. The section asks the question without noting the answer exists. Fix: rewrite §6 prose to describe the implemented cadence (or change those bullets to "resolved; update PLAN.md prose").

**m6 — `doc-review` slash command overlap with the Stop hook is unnamed.**
- **File:** `.claude/commands/doc-review.md:1`. Two review entry points now exist: a manual slash command that **appends** to a specified planning doc, and an automatic hook that **overwrites** `REVIEW.md`. They use different output destinations, different triggers, and different behaviors (`append` vs `overwrite`). Neither file says which is primary. Add a one-line header to each pointing to the other.

**m7 — `planning/archive/REVIEW_pass4_2026-07-02.md` and `REVIEW_pass5_pre_2026-07-02.md` are byte-identical (MD5 `2d675fc57b7d8c3b64ca24ec91ebd99b`).**
- **File:** `planning/archive/REVIEW_pass5_pre_2026-07-02.md`. The `pass5_pre` name and the duplicate contents indicate a mid-session rename or copy that was never finished. The `_pre` suffix is meaningless to a future reader (pre what?). Delete the duplicate, or rename the surviving one to something date-stable (e.g., `REVIEW_pass5_2026-07-02.md`) so future archive renames have a working pattern.

**m8 — Typo "simlify" in `doc-review.md`.**
- **File:** `.claude/commands/doc-review.md:1`. Cosmetic. Fix to `simplify`.

**m9 — `--allowedTools` includes `Task`, which the reviewer subagent doesn't need.**
- **File:** `.claude/settings.json:9`. Granting `Task` widens attack surface (sub-agent delegation) without a documented use. Trim to exactly the four the reviewer needs until a concrete need appears.

**m10 — Subagent `model: opus` cost is unconditional.**
- **File:** `.claude/agents/reviewer.md:5`. Opus is the most expensive Claude model on the menu. Every Stop fires this subagent when the guard lets it through (and the guard is brittle per C1). Even with C1 fixed, opus on every commit is a budget issue for a student-driven project. Consider letting the subagent inherit the parent's model (omit `model:`), and hard-coding opus only for high-stakes reviews.

### Suggestion

- **S1 —** Gate the hook behind an env var (`[ -n "$FINALLY_NO_REVIEW" ] && exit 0`) so CI and focused debugging sessions can opt out.
- **S2 —** Extract the one-liner into `.claude/hooks/stop-reviewer.{sh,ps1}` and call that from `settings.json`. Far more readable, testable, and lintable than an escaped JSON string.
- **S3 —** Add a self-describing header block to every generated `REVIEW.md` (`Baseline: <sha>`, `Date: <UTC>`, `Diff scope: <files>`) so historical reviews are traceable without reading M5's archive convention.
- **S4 —** Add a `.claude/README.md` that documents the layout (`agents/`, `commands/`, `hooks/`, `skills/`) and the rule of thumb for adding new automation.
- **S5 —** When you fix C2, add a `tests/` smoke test (or at least a `bash` script) that invokes the reviewer against a known-bad diff and asserts the file is updated.
- **S6 —** When you fix M6, prefer restoring `enabledPlugins` and keeping them enabled; the project demonstrably uses `playwright` for §12 E2E, and shipping without it is a regression masked by the small diff.

---

## 3. Strengths

- The **Stop-hook auto-review concept** is the right automation for a project whose entire coordination model is "agents read/write `planning/`." Anything that tightens the loop between "code change" and "review of that change" is worth the small amount of plumbing.
- The **two-stage guard concept** (recursion flag + clean-tree check) shows the author anticipated the loop risk — it just isn't robust enough yet.
- The **`## Review Feedback` section in PLAN.md** is well-organized (Questions / Clarifications / Feedback / Opportunities), cites specific sections of PLAN.md (§6, §7, §9), and is honest about the spec's own gaps. Several of its items surface real ambiguities (e.g., watchlist ∪ positions for SSE — the single most concrete correctness bug in the section).
- The new `.claude/{agents,commands}/` files are in the **right locations** for their roles (subagent + slash command), and the **archive snapshots** at least create an audit trail (M5 notwithstanding).
- **No product code changed**, so blast radius is limited to tooling — which is exactly the right surface to iterate on first.
- The **immediate-previous review pass** made the reviewer write its own output (the present `REVIEW.md` in this tree is English, not the original Russian), even with the broken toolset — proving the human-in-the-loop fallback in this session kept things moving.

---

## 4. Verification Checklist

- **C1 + M3:** Run a Stop with a clean repo and a payload containing `"stop_hook_active": true` (space) — confirm guard exits. Then run a Stop with a dirty tree — confirm exactly one child spawns. Add the lock file and verify a Stop during a running review produces zero children. Add `timeout` and verify it fires on a hung child.
- **C2:** Run the reviewer subagent directly (no `-p` override) and confirm it can `Write` a file and run `Bash("git status")`. If the agent's `tools:` wins, both fail; if `--allowedTools` wins, both succeed. Pick the winning layer and align the other.
- **C3:** `claude --help | grep -A2 allowedTools` to confirm the accepted syntax. Run a reviewer on a working tree with untracked files and confirm `Bash(git diff:*)` is granted.
- **M1:** On a Linux checkout, run the hook and `ls -l planning/` — confirm one file only, named `REVIEW.md`. Confirm `git status` shows a single modified path.
- **M2:** On Windows PowerShell, fire Stop with a dirty tree. If `grep: command not found` or similar appears, the hook never produced useful output. Document which runner is in use.
- **M5:** Confirm a pre-existing `REVIEW.md` is moved to `planning/archive/REVIEW_<UTC>_<sha7>.md` before the new one is written, not silently overwritten.
- **M6:** `git grep "playwright\|context7\|frontend-design"` to map every dependency on the removed plugins. Confirm removal does not break §10 design heuristics or §12 E2E.

---

## 5. Verdict

**REQUEST CHANGES (borderline BLOCK).** The concept is sound and the surface area is small, but the Stop hook ships with one **Critical** loop/cost risk (C1), two **Critical** correctness issues that, together, mean the feature probably does not run end-to-end today (C2 demonstrates this empirically via the previous review pass having to be inlined by the parent; C3 means the git tools the reviewer needs may not be granted at all), and a handful of Majors. Fix C1, C2, C3, M1, M2, and M3 before enabling this hook anywhere that spends real API budget.

---

## 6. Recommended Action Plan (ordered)

1. **C1** — whitespace-tolerant `stop_hook_active` regex (`grep -qE '"stop_hook_active"\s*:\s*true'`) **plus** an independent `.claude/.reviewer.lock` file with `trap rm EXIT`. Stop relying on `git diff --quiet` as the anti-recursion net.
2. **C2** — make `reviewer.md` the single source of truth: `tools: Read, Glob, Grep, Write, Bash`. Drop the divergent `--allowedTools` list from the hook.
3. **C3** — rewrite `--allowedTools` as one fully-quoted, comma-separated value; verify against `claude --help`; smoke-test that the reviewer can run `git diff`.
4. **M1** — change the hook prompt from `planning/review.md` to `planning/REVIEW.md` to match the rest of the project.
5. **M2** — determine the hook runner's shell on Windows; convert to a script file (`stop-reviewer.ps1` + `stop-reviewer.sh`) if PowerShell is in play.
6. **M3** — add `timeout`, log to `.claude/logs/reviewer.log` (gitignored).
7. **M5 + m7** — instruct the reviewer (or the hook wrapper) to archive the prior `REVIEW.md` to `planning/archive/REVIEW_<UTC>_<sha7>.md` before writing the new one. Delete the duplicate `REVIEW_pass5_pre_*.md` and rename `REVIEW_pass4_*.md` to a date-stable name.
8. **m4 + m5** — collapse the §Review Feedback items into ~15 distinct issues, mark priority + owner, and update PLAN.md prose for questions already answered by the shipped market-data layer.
9. **M6 + S6** — restore or document the `enabledPlugins` removal; confirm Playwright is needed for §12 E2E.
10. **M4 + m6 + m8 + m9 + m10 + S1-S5** — cleanups; safe to roll into the same PR as #1-#9.
# Code Review — Working Tree vs `14550e1 "Ready for Teams"`

**Date:** 2026-07-02
**Reviewer:** `reviewer` subagent (opus)
**Baseline commit:** `14550e1` "Ready for Teams"
**Diff scope:** `git diff HEAD` (2 modified) + untracked (`.claude/agents/`, `.claude/commands/`, `planning/REVIEW.md`)
**Note:** This overwrites a previous `planning/REVIEW.md` (a ~292-line Russian-language review). That prior content is intentionally replaced per the hook's design — see finding **M6** on why blind overwrite is itself a problem.

---

## 1. Change Summary

| File | Status | What changed | ~LOC |
|---|---|---|---|
| `.claude/settings.json` | Modified | Replaced `enabledPlugins` block with a `hooks.Stop` command that pipes stdin → `grep` recursion guard → `git diff HEAD --quiet` early-exit → spawns `claude -p '<Russian prompt>' --allowedTools ... > /dev/null 2>&1` | ~15 |
| `planning/PLAN.md` | Modified | Appended `## Review Feedback` (Questions / Clarifications / Feedback / Opportunities to Simplify), lines 458–499 | ~43 |
| `.claude/agents/reviewer.md` | Untracked | New subagent def: `tools: Read, Glob, Grep`, `model: opus`, body "review PLAN.md, write to REVIEW.md" | 8 |
| `.claude/commands/doc-review.md` | Untracked | Slash command to review a planning doc and append a section (typo "simlify") | 1 |
| `planning/REVIEW.md` | Untracked | Pre-existing prior review; being overwritten | ~292 |

Infrastructure/documentation only. No product source code changed.

---

## 2. Findings by Severity

### Critical

**C1 — Stop-hook recursion guard depends entirely on a brittle substring match; realistic payloads bypass it → infinite `claude -p` spawns / cost burn.**
- **File:** `.claude/settings.json:9`
- **Problem:** The only recursion brake other than `git diff HEAD --quiet` is:
  ```sh
  echo "$input" | grep -q '"stop_hook_active":true' && exit 0
  ```
  The reviewer session writes `planning/REVIEW.md`, so after it finishes the working tree is *still dirty* — `git diff HEAD --quiet` returns non-zero (dirty) and does **not** exit. That means the only thing standing between this and an infinite loop is the `stop_hook_active` grep. The literal pattern `"stop_hook_active":true` has **no tolerance for whitespace**. Claude Code's Stop hook JSON commonly serializes as `"stop_hook_active": true` (space after colon). If the real payload has that space, the grep never matches, the guard never fires, and every Stop re-spawns a fresh reviewer that dirties the tree again → unbounded recursion, each iteration a full opus session.
- **Failure scenario:** Payload = `{"stop_hook_active": true, ...}`. `grep -q '"stop_hook_active":true'` → no match → continue. `git diff HEAD --quiet` → tree dirty (REVIEW.md just rewritten) → continue → spawn another `claude -p`. Repeat until the user manually commits or kills it. Direct, uncapped API spend.
- **Proposed fix:** (a) Make the pattern whitespace-tolerant: `grep -qE '"stop_hook_active"\s*:\s*true'`; AND (b) do not rely on that alone — add an independent filesystem lock so a running reviewer can never spawn a child reviewer:
  ```sh
  lock=.claude/.reviewer.lock
  [ -f "$lock" ] && exit 0
  trap 'rm -f "$lock"' EXIT; : > "$lock"
  ```
  AND (c) since the reviewer itself dirties the tree, the `git diff HEAD --quiet` guard cannot be the safety net — the lock is mandatory. Whichever guard you keep, verify empirically that a single Stop produces exactly one child session.

### Major

**M1 — Filename case mismatch: hook writes `planning/review.md`, canonical file is `planning/REVIEW.md`.**
- **File:** `.claude/settings.json:9` vs existing `planning/REVIEW.md`
- **Problem:** The prompt says `запиши результаты ревью в файл planning/review.md` (lowercase). The agent body (`reviewer.md:8`) and the real file say `planning/REVIEW.md`. On Windows/NTFS the filesystem is case-insensitive so the write lands on the same file — but Git tracks case, so committing can produce a phantom rename `REVIEW.md → review.md` and cross-platform CI (Linux) would create two distinct files. This is an ambiguity that will bite the moment anyone commits the output on a case-sensitive host.
- **Failure scenario:** Reviewer writes `planning/review.md` on Linux runner; repo now has both `REVIEW.md` (old) and `review.md` (new); tooling that reads `REVIEW.md` shows stale content.
- **Proposed fix:** Change the hook prompt to `planning/REVIEW.md` to match the existing file and the agent body.

**M2 — Tool authority conflict: agent frontmatter grants `Read, Glob, Grep`; the hook passes `... Read Glob Grep Write Task` (plus Bash). The reviewer cannot write its own output under the agent's own limits.**
- **File:** `.claude/agents/reviewer.md:4` (`tools: Read, Glob, Grep`) vs `.claude/settings.json:9` (`--allowedTools 'Bash(git diff:*)' 'Bash(git status:*)' Read Glob Grep Write Task`)
- **Problem:** The subagent's `tools:` list omits `Write` and `Bash`, yet its entire job is to *write* `REVIEW.md` and (per hook) run `git diff`. **This exact conflict manifested in this very run:** the reviewer was executed under `tools: Read, Glob, Grep` and therefore could not Write the review file or run git — content had to be handed back as text. Whichever layer wins, the two sources of truth disagree, and if the agent frontmatter is authoritative the feature is simply broken (reviewer can never persist output).
- **Failure scenario:** Hook fires → reviewer runs with agent's `Read/Glob/Grep` → attempts Write `REVIEW.md` → denied → no file produced → and because output is swallowed (M3) nobody notices.
- **Proposed fix:** Make the agent frontmatter the single source of truth and give it what it needs: `tools: Read, Glob, Grep, Write, Bash`. Then simplify the hook to `claude -p '<prompt>'` (or a subagent invocation) without a divergent `--allowedTools` list. Confirm which layer the CLI treats as authoritative and align both.

**M3 — All reviewer output and errors are discarded (`> /dev/null 2>&1`) with no timeout → silent failures.**
- **File:** `.claude/settings.json:9`
- **Problem:** `claude -p ... > /dev/null 2>&1` swallows stdout+stderr. If the reviewer crashes (missing `claude` on PATH, auth error, tool-denied per M2, network failure), there is zero signal — the only symptom is an unchanged `REVIEW.md`. There is also no `timeout`, so a hung child can wedge the Stop indefinitely.
- **Failure scenario:** Reviewer errors on first OpenRouter call; user sees session "stop" complete normally; assumes review ran; ships unreviewed changes.
- **Proposed fix:** Redirect to a gitignored log and bound the runtime:
  ```sh
  timeout 300 claude -p '...' >> .claude/reviewer.log 2>&1 || echo "reviewer failed $(date)" >> .claude/reviewer.log
  ```

**M4 — `--allowedTools` argument tokens contain spaces and are unquoted-splittable → git tool grants likely mis-parsed.**
- **File:** `.claude/settings.json:9`
- **Problem:** `'Bash(git diff:*)' 'Bash(git status:*)' Read Glob Grep Write Task` — the specifier `Bash(git diff:*)` contains a space inside the parens. Depending on how the CLI consumes the argv vector vs. re-splitting, `Bash(git diff:*)` may be read as `Bash(git` + `diff:*)`. The remaining bare tokens (`Read Glob Grep Write Task`) are passed as separate argv entries, which only works if the flag accepts repeated values; many CLIs expect a single comma-separated string.
- **Failure scenario:** git commands the reviewer needs (`git diff`, `git status`) are not actually permitted → reviewer can't inspect the diff it was asked to review, or the flag rejects the malformed token entirely.
- **Proposed fix:** Use one comma-separated, fully-quoted value and verify against the installed CLI's help:
  ```sh
  --allowedTools "Bash(git diff:*),Bash(git status:*),Read,Glob,Grep,Write"
  ```

**M5 — Reviewer scope conflict: agent body restricts to PLAN.md; hook asks for the whole diff.**
- **File:** `.claude/agents/reviewer.md:8` ("You review the file planning/PLAN.md and write your feedback to planning/REVIEW.md") vs `.claude/settings.json:9` ("Просмотри изменения ... git diff HEAD").
- **Problem:** The persistent subagent system prompt says "review PLAN.md," but the hook's `-p` prompt says "review the git diff." These can pull the model in different directions (narrow doc review vs. full working-tree review). In this run the launching message widened scope to the whole diff, but the baseline agent file remains PLAN.md-only.
- **Proposed fix:** Broaden the agent body to "You review the changes requested (a diff, a planning doc, or specified files) and write structured feedback to `planning/REVIEW.md`," so the hook prompt and agent definition agree.

**M6 — Every Stop overwrites `planning/REVIEW.md`, destroying prior reviews with no archival.**
- **File:** `.claude/settings.json:9` + `.claude/agents/reviewer.md:8`
- **Problem:** The prior `REVIEW.md` (a substantial review that referenced the market-data subsystem, `stream.py`, `cache.py`, etc.) is wholesale replaced each run. History is lost; there is no timestamped archive as `planning/archive/` uses elsewhere. On a repo whose CLAUDE.md explicitly values `planning/archive`, silent clobbering is a regression in traceability.
- **Proposed fix:** Instruct the reviewer to move any existing `REVIEW.md` to `planning/archive/REVIEW_<UTC timestamp>.md` before writing, or append dated sections. At minimum add a header with baseline commit + timestamp so each review is self-identifying.

### Minor

**m1 — Russian-language prompt embedded in shared project config.** `.claude/settings.json:9`. The Stop prompt is entirely in Russian inside a repo whose docs (CLAUDE.md, PLAN.md, both new command/agent files) are English. Non-Russian maintainers cannot audit or edit the hook's intent. Fix: translate to English or, better, move the instruction into `reviewer.md` and have the hook invoke the subagent by name only.

**m2 — Removing `enabledPlugins` (frontend-design, context7, playwright) with no comment.** `.claude/settings.json:1-7` (prior). No remaining references to `enabledPlugins`/`frontend-design`/`playwright` were found in `.claude/`, so nothing in-repo breaks, but the removal is undocumented and unrelated to adding a review hook. If any workflow relied on those plugins (Playwright for the E2E tests in §12, context7 for docs) this is a silent capability loss. Fix: restore them alongside `hooks`, or note the intentional removal in the commit message. JSON can't carry comments, so document externally.

**m3 — `git diff HEAD --quiet` early-exit is defeated by the reviewer's own writes.** `.claude/settings.json:9`. Because the reviewer dirties the tree (writes REVIEW.md), this guard can never be the anti-recursion mechanism it appears to be; it only prevents the *first* spawn when the tree is clean. Reinforces C1 — do not treat it as a safety net.

**m4 — `PLAN.md` "Review Feedback" duplicates the canonical `REVIEW.md` content.** `planning/PLAN.md:458-499`. The four subsections mirror the review file, creating two divergent sources of truth that must be updated together. Fix: keep the full list in `REVIEW.md` and leave a one-line pointer in PLAN.md (`> See planning/REVIEW.md for open questions and feedback`).

**m5 — Typo "simlify" in the slash command.** `.claude/commands/doc-review.md:1` ("opportunities to simlify"). Cosmetic; fix to "simplify".

**m6 — `doc-review` command and the Stop hook now define two overlapping review entry points** (manual slash command that *appends to the doc* vs. automatic hook that *overwrites REVIEW.md*). They use different targets and different behaviors. Document which is primary to avoid confusion.

### Suggestion

- **S1 —** Gate the hook behind an env var (`[ -n "$FINALLY_NO_REVIEW" ] && exit 0`) so CI and focused debugging sessions can opt out.
- **S2 —** Extract the long single-line command into `.claude/hooks/stop-reviewer.sh` and call that from `settings.json`; far more readable and testable than the escaped one-liner.
- **S3 —** Add a header block to `REVIEW.md` output (baseline commit, timestamp, diff scope) so each generated review is self-describing (supports M6).
- **S4 —** The PLAN.md feedback items themselves are good but lack priority markers/owners; consider `[P0/P1/P2]` tags so downstream agents can triage.

---

## 3. Strengths

- Auto-review-on-Stop is a genuinely useful quality gate, and the two-stage guard (recursion flag + clean-tree check) shows the author anticipated the loop risk — it just isn't robust enough yet.
- The new `PLAN.md` Review Feedback section is well-organized (Questions / Clarifications / Feedback / Opportunities), cites specific sections (§6, §7, §9), and is honest about the spec's own gaps.
- Subagent + slash-command + hook are cleanly separated in the right `.claude/` locations.
- No product code touched, so blast radius is limited to tooling.

---

## 4. Verification Checklist (per Major)

- **C1/M3:** With `"stop_hook_active": true` (space after colon) in a mock payload, confirm the guard exits. Then run a real session with a dirty tree and confirm exactly ONE child `claude -p` spawns (add the lock file and watch it). Confirm `timeout` fires on a hung child.
- **M1:** On a Linux checkout, run the hook and confirm output lands in `planning/REVIEW.md` (uppercase), not a second `review.md`; `git status` shows one modified file.
- **M2:** Run the reviewer and confirm it can actually Write the file and run `git diff` under whatever tool-authority resolution the CLI uses. (Currently it cannot under the agent's `Read/Glob/Grep` — this run is the proof.)
- **M4:** `claude --help` / dry-run to confirm `--allowedTools` accepts the `Bash(git diff:*)` token form; verify git tools are actually granted (reviewer can call `git diff`).
- **M5:** Trigger via hook and confirm the reviewer reviews the full diff, not just PLAN.md.
- **M6:** Confirm a pre-existing `REVIEW.md` is archived (or dated-appended), not silently clobbered.

---

## 5. Verdict

**REQUEST CHANGES** (borderline BLOCK on C1). The concept is sound and the surface is small, but the Stop hook has one Critical loop/cost risk (C1) and several Major correctness issues that, together, mean the feature likely does not run end-to-end today: the agent's own `tools` list forbids the Write it needs (M2 — demonstrated live in this run), the target filename case is inconsistent (M1), the `--allowedTools` tokens are likely mis-parsed (M4), and all failures are swallowed (M3). Fix C1/M1/M2/M3/M4 before enabling this hook anywhere that spends real API budget.

---

## 6. Recommended Action Plan (ordered)

1. **C1** — add an explicit lock file + whitespace-tolerant `stop_hook_active` regex; stop relying on `git diff --quiet` as the anti-recursion net. (Unblocks safe testing of everything else.)
2. **M2** — set `reviewer.md` frontmatter to `tools: Read, Glob, Grep, Write, Bash` and make it the single source of truth; drop the divergent `--allowedTools` list (or align it exactly).
3. **M1** — fix the hook path to `planning/REVIEW.md`.
4. **M4** — rewrite `--allowedTools` as one quoted comma-separated value; verify against the CLI.
5. **M3** — redirect output to a gitignored log + add `timeout`.
6. **M5 / M6** — broaden the agent scope wording; add archival of the prior `REVIEW.md`.
7. **Minor/Suggestion** — translate the Russian prompt (m1), document/restore `enabledPlugins` removal (m2), collapse PLAN.md duplication to a pointer (m4), fix "simlify" typo (m5), extract the hook to a script (S2).
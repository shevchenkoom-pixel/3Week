# Code Review — Working Tree vs `14550e1 "Ready for Teams"`

**Дата:** 2026-07-02
**Reviewer:** reviewer-субагент (opus)
**Baseline commit:** `14550e1` "Ready for Teams"
**Diff scope:** 2 modified (`.claude/settings.json`, `planning/PLAN.md`) + untracked (`.claude/agents/reviewer.md`, `.claude/commands/doc-review.md`, `planning/REVIEW.md`, `planning/archive/REVIEW_*`)

Это повторное ревью того же набора изменений. Предыдущий отчёт (`planning/REVIEW.md`, ~95 строк в текущей версии) прочитан. Ниже подтверждаю актуальность прежних находок, помечаю устранённое и добавляю новые наблюдения.

---

## 1. Change Summary

| File | Status | What changed |
|---|---|---|
| `.claude/settings.json` | Modified | `enabledPlugins` заменён на `hooks.Stop`: single-line `command`, который читает stdin → grep-guard на `stop_hook_active` → `git diff HEAD --quiet` → спавнит `claude -p '<Russian prompt>' --allowedTools ... > /dev/null 2>&1` |
| `planning/PLAN.md` | Modified | Добавлена секция `## Review Feedback` (строки 458–499): Questions / Clarifications / Feedback / Opportunities to Simplify |
| `.claude/agents/reviewer.md` | Untracked | Субагент: `tools: Read, Glob, Grep`, `model: opus`, тело «review PLAN.md, write to REVIEW.md» |
| `.claude/commands/doc-review.md` | Untracked | Slash-команда ревью planning-дока (опечатка «simlify») |
| `planning/REVIEW.md` | Untracked | Канонический отчёт предыдущих прогонов (перезаписывался каждым Stop) |
| `planning/archive/REVIEW_*.md` | Untracked | 4 архивных отчёта прошлых проходов |

Только инфраструктура/документация. Продуктовый код не тронут.

---

## 2. Findings by Severity

### Critical

**C1 — Recursion guard хрупкий; реалистичный payload обходит его → бесконечные спавны `claude -p`.** `.claude/settings.json:9`. По-прежнему актуально. Единственный тормоз кроме `git diff HEAD --quiet` — это `grep -q '"stop_hook_active":true'`. Паттерн не терпит пробела: реальный JSON хука Claude Code обычно сериализуется как `"stop_hook_active": true` (пробел после двоеточия). При таком payload grep не срабатывает. А поскольку reviewer сам пишет `REVIEW.md`, дерево остаётся грязным → `git diff HEAD --quiet` тоже не даёт exit → спавнится новый reviewer → безлимитная рекурсия, каждый виток — полная opus-сессия. Фикс: (a) `grep -qE '"stop_hook_active"\s*:\s*true'`; (b) обязательный файловый lock, т.к. `git diff --quiet` в принципе не может быть anti-recursion-сеткой (см. m3); (c) эмпирически убедиться, что один Stop = ровно один дочерний процесс.

**C2 — Hook command is not portable to the environments this project targets.** `.claude/settings.json:9`. Подтверждено. Команда предполагает POSIX `sh` с `cat`, `grep`, `git`, `claude` в `PATH`. Основной шелл в этом окружении — Windows PowerShell (см. env), а §11 отгружает приложение в Linux Docker image, где CLI `claude` не установлен. `input=$(cat)` и `> /dev/null 2>&1` не валидны в `cmd.exe`/PowerShell. Где бы ни отсутствовал `claude`, pipeline всё равно запускается на каждом Stop и тихо падает (вывод подавлен). Фикс: `command -v claude >/dev/null || exit 0` preflight, задокументировать требуемый рантайм, и закрыть хук env-gate'ом для Docker/CI.

### Major

**M1 — Несовпадение регистра имени файла: хук пишет `planning/review.md`, канонический файл `planning/REVIEW.md`.** `.claude/settings.json:9` vs `.claude/agents/reviewer.md:8`. Актуально (предыдущий отчёт также помечал). На Windows/NTFS попадёт в тот же файл, но на case-sensitive хосте (Linux CI) создастся второй файл, а Git может показать фантомный rename. Текущая запись в эту `review.md` (вместо `REVIEW.md`) — это выполнение пожелания пользователя из задачи; фикс на следующей итерации — стандартизировать регистр повсюду (рекомендую lowercase `review.md`, раз уж именно так сейчас используется).

**M2 — Конфликт полномочий инструментов: frontmatter агента даёт `Read, Glob, Grep`, но задача — ПИСАТЬ отчёт.** `.claude/agents/reviewer.md:4` vs `.claude/settings.json:9` (`--allowedTools ... Read Glob Grep Write Task`). Актуально и подтверждено в этом самом прогоне: reviewer запущен под `tools: Read, Glob, Grep`, не имеет Write, и потому возвращает отчёт текстом, а не пишет файл. Если авторитетен frontmatter — фича сломана (reviewer никогда не сохранит вывод). Фикс: сделать frontmatter единственным источником истины — `tools: Read, Glob, Grep, Write, Bash` — и убрать расходящийся `--allowedTools`.

**M3 — Весь вывод и ошибки reviewer выбрасываются (`> /dev/null 2>&1`), нет `timeout` → тихие сбои.** `.claude/settings.json:9`. Актуально. При падении (нет `claude` в PATH, auth error, tool-denied по M2, сеть) сигнала ноль — симптом лишь неизменённый `REVIEW.md`. Зависший child может застопорить Stop навсегда. Фикс: `timeout 300 claude -p '...' >> .claude/reviewer.log 2>&1 || echo "reviewer failed $(date)" >> .claude/reviewer.log`.

**M4 — Токены `--allowedTools` содержат пробелы и разбиты на отдельные argv → грант git-инструментов, вероятно, парсится неверно.** `.claude/settings.json:9`. Актуально. `'Bash(git diff:*)'` содержит пробел внутри скобок; `Read Glob Grep Write Task` переданы как отдельные токены — работает только если флаг принимает повторяющиеся значения, тогда как многие CLI ждут одну comma-separated строку. Риск: `git diff`/`git status`, нужные reviewer'у, фактически не разрешены. Фикс: `--allowedTools "Bash(git diff:*),Bash(git status:*),Read,Glob,Grep,Write"` и проверить против установленного CLI.

**M5 — Конфликт scope: тело агента ограничивает PLAN.md, хук просит весь diff.** `.claude/agents/reviewer.md:8` vs `.claude/settings.json:9`. Актуально. System-prompt субагента говорит «review PLAN.md», а `-p` промпт хука — «review git diff HEAD». Разнонаправленность. Фикс: расширить тело агента до «review the requested changes (diff, planning doc, or specified files) and write structured feedback to `planning/REVIEW.md`».

**M6 — Частично устранено (downgrade к Minor-риску).** Предыдущий отчёт помечал, что каждый Stop перезаписывает `REVIEW.md` без архивации. Сейчас в `planning/archive/` присутствуют 4 файла (`REVIEW_baseline_…`, `REVIEW_pass4_…`, `REVIEW_pass5_pre_…`, `REVIEW_pre_user_request_…`) — т.е. архивация выполняется, но **вручную/внешне**, а не самим хуком. Хук/агент по-прежнему не содержат инструкции архивировать прежний `REVIEW.md` (и эту `review.md`) перед перезаписью. Фикс остаётся: встроить в reviewer перенос существующего файла в `planning/archive/REVIEW_<UTC>.md` или дописывать датированные секции.

### Minor

**m1 — Русскоязычный промпт в общем конфиге проекта.** `.claude/settings.json:9`. Репозиторий англоязычный (CLAUDE.md, PLAN.md, оба новых `.claude`-файла). Не-русскоязычные мейнтейнеры не смогут аудитить/править хук. Фикс: перевести на английский или перенести инструкцию в `reviewer.md` и вызывать субагент по имени.

**m2 — Удаление `enabledPlugins` (context7, playwright и т.д.) без комментария.** `.claude/settings.json`. Не связано с добавлением хука. Playwright нужен для E2E (§12), context7 — для доков. В `.claude/` ссылок не найдено, так что в репо ничего не ломается, но это тихая потеря возможностей. Фикс: восстановить рядом с `hooks` или зафиксировать намеренность в commit message (JSON не несёт комментариев).

**m3 — `git diff HEAD --quiet` early-exit побеждён собственными записями reviewer.** `.claude/settings.json:9`. Reviewer пишет файл отчёта, дерево грязное → guard предотвращает только первый спавн на чистом дереве, но не рекурсию. Усиливает C1: не считать его защитной сеткой.

**m4 — `PLAN.md` «Review Feedback» дублирует содержимое `REVIEW.md`.** `planning/PLAN.md:458-499`. Два расходящихся источника истины. Это дублирование частично by design — `.claude/commands/doc-review.md` явно предписывает дописывать секцию в сам док, тогда как хук пишет в отдельный файл. То есть две команды преследуют разные модели (append-in-doc vs separate-file). Фикс: определить единый канон и в PLAN.md оставить указатель `> See planning/REVIEW.md`.

**m5 — Опечатка «simlify» в slash-команде.** `.claude/commands/doc-review.md:1` («opportunities to simlify»). Фикс: «simplify».

**m6 — Два перекрывающихся entry-point ревью.** `doc-review` (ручной, append в док) vs Stop-хук (авто, overwrite `REVIEW.md`/`review.md`). Разные цели и поведение. Документировать, какой основной.

**m7 (новое) — `doc-review.md` использует `$ARGUMENTS`, но не проверяет пустой ввод.** `.claude/commands/doc-review.md:1`. Если аргумент не передан, команда попытается ревьюить файл с пустым именем. Стоит указать дефолт (например, `PLAN.md`) или явно требовать аргумент.

### Suggestion

- **S1** — Gate хука через env-переменную (`[ -n "$FINALLY_NO_REVIEW" ] && exit 0`), чтобы CI и отладочные сессии могли отключаться.
- **S2** — Вынести длинную one-line команду в `.claude/hooks/stop-reviewer.sh` — читаемее и тестируемее, чем экранированный one-liner в JSON.
- **S3** — Добавить в вывод отчёта header-блок (baseline commit, timestamp, diff scope) для самоидентификации каждого прохода.
- **S4** — Пункты PLAN.md Review Feedback хороши, но без приоритетов/владельцев; добавить теги `[P0/P1/P2]`.
- **S5** — 27 PLAN.md-буллетов — это готовые решения, конвертировать их в явные decisions в соответствующих разделах (§6/§7/§9/§10), чтобы downstream-агенты не перерешали заново.

---

## 3. Strengths

- Auto-review-on-Stop — реально полезный quality gate; двухступенчатый guard (recursion-flag + clean-tree) показывает, что автор предвидел риск петли — просто он пока недостаточно надёжен.
- Секция PLAN.md Review Feedback хорошо структурирована (Questions / Clarifications / Feedback / Opportunities), точно ссылается на разделы (§2, §5, §6, §7, §9, §10, §11, §12) — ссылки корректны — и честно вскрывает пробелы спеки (SSE-cadence, источник истории графиков, определение change-%, atomicity чат-трейдов).
- Subagent + slash-command + hook чисто разнесены по правильным путям `.claude/`.
- Продуктовый код не тронут — радиус поражения ограничен тулингом.
- Архивные отчёты в `planning/archive/` показывают складывающуюся дисциплину версионирования ревью (частично закрывает прежний M6).

---

## 4. Verification Checklist (per Major)

- **C1/m3:** Подать mock-payload с `"stop_hook_active": true` (пробел после двоеточия) и убедиться, что guard делает exit. Затем запустить реальную сессию с грязным деревом и подтвердить, что спавнится РОВНО один child. Проверить срабатывание `timeout` на зависшем child.
- **C2:** Запустить команду хука на хосте без `claude` CLI и на Windows PowerShell; убедиться, что она no-op'ит корректно, а не падает; подтвердить, что harness маршрутизирует Stop-хуки через Git Bash на этом Windows-хосте.
- **M1:** На case-sensitive FS прогнать два ревью-пасса и проверить, существуют ли оба файла (`review.md` и `REVIEW.md`).
- **M2:** Вызвать reviewer строго через его `.claude/agents/reviewer.md`-определение (только Read/Glob/Grep) и подтвердить, может ли он вообще выполнить `git diff` и Write.
- **M3:** Триггернуть хук и сравнить формат/язык вывода с этим структурированным английским отчётом.
- **M4:** `claude --help` / dry-run: проверить, что `--allowedTools` принимает форму токена `Bash(git diff:*)` и что git-инструменты действительно выданы.
- **M5:** Триггернуть через хук и подтвердить, что reviewer ревьюит весь diff, а не только PLAN.md.
- **M6:** Подтвердить, что предсуществующий отчёт архивируется САМИМ хуком/агентом, а не вручную.

---

## 5. Verdict

**REQUEST CHANGES** (пограничный BLOCK по C1/C2). Концепция здравая, поверхность маленькая, но Stop-хук несёт один-два Critical риска (C1 петля/расходы, C2 непереносимость) и набор Major-проблем корректности, которые вместе означают, что фича, вероятно, не отрабатывает end-to-end сегодня: собственный `tools`-список агента запрещает нужный ему Write (M2 — подтверждено вживую в этом прогоне), регистр целевого имени файла несогласован (M1), токены `--allowedTools` вероятно мис-парсятся (M4), а все ошибки проглатываются (M3). Исправить C1/C2/M1/M2/M3/M4/M5 до включения хука где-либо, где тратится реальный API-бюджет.

---

## 6. Recommended Action Plan (ordered)

1. **C1** — явный lock-файл + whitespace-tolerant regex `stop_hook_active`; перестать полагаться на `git diff --quiet` как на anti-recursion-сетку.
2. **C2** — `command -v claude || exit 0` preflight + документирование рантайма + env-gate для Docker/CI.
3. **M2** — выставить frontmatter `reviewer.md` в `tools: Read, Glob, Grep, Write, Bash` и сделать его единственным источником истины; убрать расходящийся `--allowedTools`.
4. **M1** — стандартизировать регистр (рекомендую lowercase `review.md`, раз уж именно так в текущем задании).
5. **M4** — переписать `--allowedTools` в одну quoted comma-separated строку; проверить против CLI.
6. **M3** — перенаправить вывод в gitignored-лог + добавить `timeout`.
7. **M5 / M6** — расширить формулировку scope агента; встроить архивацию прежнего отчёта в сам хук (сейчас архивация ручная).
8. **m1/m2/m5/m7** — перевести русский промпт, задокументировать/восстановить удаление `enabledPlugins`, исправить «simlify», обработать пустой `$ARGUMENTS`.
9. **S2/S3/S5** — вынести хук в скрипт, добавить header-блок в отчёт, конвертировать 27 PLAN.md-буллетов в decisions.

---

**Изменения статуса относительно прошлого прогона (`planning/review.md` до перезаписи):**

- **C1, C2, M1–M5** — всё ещё актуальны.
- **M6** — частично устранён (архивные файлы в `planning/archive/` существуют, но архивация выполняется вручную, не хуком). Понижен до Minor-уровня риска (не Major).
- **m1–m3** — подтверждены.
- **m4** — переформулирован с учётом двумоделевой природы (append-in-doc для `doc-review`, overwrite `REVIEW.md`/`review.md` для Stop-хука); изначально трактовался просто как дублирование.
- **m5, m6** — объединены в одну мысль о двух entry-point; m6 — новое (отсутствует в прошлом отчёте).
- **m7** — новое (не было в прошлом отчёте; это наблюдение текущего прогона).
- **s1 (suggestion из прошлого отчёта)** — частично покрыт m4-M6 в новой формулировке; оставлен как S5.

Релевантные файлы:
- `C:\Users\User\Downloads\Final 3 Week\finally\.claude\settings.json`
- `C:\Users\User\Downloads\Final 3 Week\finally\.claude\agents\reviewer.md`
- `C:\Users\User\Downloads\Final 3 Week\finally\.claude\commands\doc-review.md`
- `C:\Users\User\Downloads\Final 3 Week\finally\planning\PLAN.md` (строки 458–499)
- `C:\Users\User\Downloads\Final 3 Week\finally\planning\REVIEW.md` (uppercase, канонический)
- `C:\Users\User\Downloads\Final 3 Week\finally\planning\review.md` (lowercase, этот файл)

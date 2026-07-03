# Code Review — Git Diff HEAD

**Дата:** 2026-07-02
**Рецензент:** reviewer-субагент (opus)
**Область ревью:** все изменения с момента последнего коммита (14550e1 "Ready for Teams")
**Ветка:** main

---

## 1. Сводка изменений

В рабочей копии присутствуют следующие незакоммиченные изменения:

| Файл | Тип | Содержание |
|------|------|-----------|
| `.claude/settings.json` | modified | Удалён блок `enabledPlugins` (frontend-design, context7, playwright), добавлен блок `hooks.Stop`, запускающий reviewer-субагента при незакоммиченных изменениях после остановки сессии. |
| `planning/PLAN.md` | modified | Добавлена секция "Review Feedback" (43 строки) с четырьмя подразделами: Questions, Clarifications, Feedback, Opportunities to Simplify. |
| `.claude/agents/reviewer.md` | untracked | Новое определение субагента `reviewer` (6 строк). |
| `.claude/commands/doc-review.md` | untracked | Новая slash-команда `doc-review` (1 строка). |
| `planning/REVIEW.md` | untracked | Предыдущий ревью-отчёт (существующий файл). |

**Объём изменений:** небольшой — инфраструктурный (CI/agent setup) и документационный. Кода продукта не затронуто. Суммарный объём правок в отслеживаемых файлах: ~58 строк изменений + 2 новых файла конфигурации.

---

## 2. Находки по степени серьёзности

### Critical (блокеры)

**Отсутствуют.** Никаких ошибок, способных немедленно сломать работу приложения, в диффе нет.

---

### Major (требуют исправления до слияния)

#### M1. Stop-хук может зациклиться и сожрать всю квоту API

- **Файл:** `.claude/settings.json`, строка 9
- **Проблема:** Хук запускает `claude -p ...` (новый процесс Claude) при каждой остановке основной сессии, если есть незакоммиченные изменения. Сам reviewer, вызванный через `claude -p`, после своей остановки тоже триггерит Stop-хук, но его результат уже записан в файл и коммитить его должен человек — поэтому формально `git diff HEAD --quiet` после первого прохода вернёт false (reviewer не коммитит свои результаты). Это приводит к **рекурсивному вызову** на каждой остановке до тех пор, пока пользователь не закоммитит вручную или не очистит diff. Кроме того, рекурсия пройдёт через `stop_hook_active:true` — но Claude **всё равно** записывает это поле, а хук по сути проверяет, что вызов уже происходит из хука. Однако `input=$(cat)` читает stdin текущего процесса хука, а Stop-хук может получать JSON с `stop_hook_active:true` уже после первой итерации — защита ненадёжна, и при неудачном парсинге хук запустит ещё один `claude -p`. В худшем случае — бесконечный цикл расхода квоты.
- **Предлагаемое исправление:**
  1. Сделать защиту от рекурсии явной: проверить наличие файла-маркера (например, `.claude/.reviewer.lock`) и выходить, если он существует.
  2. Либо использовать `matcher` для Stop-хука, чтобы он срабатывал только при финальном завершении, а не на каждой паузе.
  3. Лимит на число рекурсий: после N неудачных попыток (проверка через файл-счётчик) — отключать.
  4. Альтернатива: запускать ревью через фоновый процесс (`nohup`) с `disown`, чтобы он не висел как дочерний процесс Claude и не триггерил повторный Stop.

#### M2. Небезопасное подавление ошибок в Stop-хуке

- **Файл:** `.claude/settings.json`, строка 9
- **Проблема:** Команда заканчивается на `> /dev/null 2>&1`, что **полностью глушит любой вывод** и stderr запускаемого `claude -p`. Если ревью-процесс упадёт (например, из-за проблем с PATH, отсутствия Node.js, сетевой ошибки при первом вызове OpenRouter), пользователь не увидит никакого уведомления — кроме как отсутствия обновлённого `planning/REVIEW.md`. Это маскирует сбои и делает отладку невозможной. Кроме того, `claude -p` сам по себе может зависнуть — у хука нет таймаута.
- **Предлагаемое исправление:**
  1. Записать вывод в лог-файл, например `> /tmp/claude-reviewer.log 2>&1` или в файл внутри проекта (с gitignore).
  2. Добавить `timeout` через `timeout 300 claude -p ...` чтобы не зависать бесконечно.
  3. Сделать возврат кода ошибки видимым — например, `if ! claude -p ...; then echo "Reviewer failed" >> "$log"; fi`.

#### M3. `--allowedTools` синтаксис некорректен

- **Файл:** `.claude/settings.json`, строка 9
- **Проблема:** Используется флаг `--allowedTools` (camelCase) с аргументами в виде `'Bash(git diff:*)' 'Bash(git status:*)' Read Glob Grep Write Task`. Корректный флаг в Claude CLI — **`--allowedTools`** (это допустимо) **или** `--tools` (для whitelist на уровне утилит), но синтаксис аргументов с пробелами и подкомандами через пробел — это **поверхностное разделение по whitespace**. Если шелл разделит аргументы по пробелам, каждый токен в кавычках станет отдельным аргументом, и `Bash(git diff:*)` с пробелом внутри скобок может быть интерпретирован неправильно. Конкретнее: `'Bash(git diff:*)'` содержит пробел, что при shell-разделении приведёт к `Bash(git` и `diff:*)` как двум аргументам. Скорее всего, Claude CLI ожидает один CSV-токен или разделение через запятую.
- **Предлагаемое исправление:** использовать безопасное экранирование и проверить фактический синтаксис CLI:
  ```bash
  claude -p '...' --allowedTools "Bash(git diff:*),Bash(git status:*),Read,Glob,Grep,Write,Task"
  ```
  или передать каждый аргумент отдельно, если CLI поддерживает множественные `--allowedTools`.

#### M4. Хук пишет в файл с маленькой буквы (`review.md`), но файл существует с заглавной (`REVIEW.md`)

- **Файл:** `.claude/settings.json`, строка 9
- **Проблема:** В тексте промпта написано: `запиши результаты ревью в файл planning/review.md` (строчная `r`). Однако:
  1. Существующий файл называется `planning/REVIEW.md` (заглавная).
  2. На Windows файловые системы NTFS регистронезависимы (но PowerShell при `Write` создаст файл с тем регистром, который передан — фактически создастся `planning/review.md`, отдельный от `REVIEW.md`).
  3. **Git на Windows по умолчанию регистронезависим** — он будет считать их одним файлом, что приведёт к конфликту имён при коммите.
- **Предлагаемое исправление:** стандартизировать имя файла. Рекомендуется `planning/REVIEW.md` (соответствует существующему файлу и общепринятой конвенции markdown). Исправить в `settings.json`:
  ```
  запиши результаты ревью в файл planning/REVIEW.md
  ```

#### M5. Хук не запускается при пустом diff из-за ошибки в pipeline

- **Файл:** `.claude/settings.json`, строка 9
- **Проблема:** Конвейер `input=$(cat); echo "$input" | grep -q '"stop_hook_active":true' && exit 0; ...` использует `echo "$input"` без `-e`, что означает, что если входной JSON содержит escape-последовательности или двойные кавычки с экранированием, шаблон может не совпасть. Например, реальный payload может быть `{"stop_hook_active":true}` без пробелов, но может быть и `{"stop_hook_active": true, ...}` — **с пробелом после двоеточия**. `grep -q '"stop_hook_active":true'` (без пробела) не совпадёт. Это сломает защиту от рекурсии.
- **Предлагаемое исправление:** использовать более робастный паттерн:
  ```bash
  echo "$input" | grep -qE '"stop_hook_active"\s*:\s*true'
  ```

---

### Minor (желательно исправить)

#### m1. Промпт ревьюеру на русском в кросс-платформенном конфиге

- **Файл:** `.claude/settings.json`, строка 9
- **Проблема:** Промпт на русском языке в кросс-платформенном конфиге проекта. Это создаёт проблемы:
  1. Сам `claude -p` (Anthropic API) обрабатывает любой текст одинаково, но в логах и при отладке англоязычный промпт универсальнее.
  2. Если над проектом работает нерусскоязычная команда, промпт становится непрозрачным.
  3. При будущей ротации субагентов смешение языков снижает переиспользуемость.
- **Предлагаемое исправление:** перевести промпт в субагент `.claude/agents/reviewer.md`, а из хука вызывать только `claude -p "reviewer"`. Сейчас же весь промпт вшит в хук, что нарушает SRP — хук должен только запускать, а что именно делать — определяться в определении субагента.

#### m2. `stop_hook_active` проверка — слишком ранний выход при первом вызове

- **Файл:** `.claude/settings.json`, строка 9
- **Проблема:** Логика хука:
  ```
  echo "$input" | grep -q '"stop_hook_active":true' && exit 0
  ```
  Это останавливает выполнение, **если хук уже активен**. Однако при первой остановке поле может быть как `true`, так и `false` в зависимости от того, является ли это блокирующим Stop-вызовом. Документация Anthropic говорит, что `stop_hook_active: true` ставится при рекурсивных вызовах. То есть защита **правильная по задумке**, но **ненадёжна по реализации** (см. M5).
- **Предлагаемое исправление:** использовать файл-маркер (см. M1) вместо парсинга JSON stdin.

#### m3. Хук жёстко завязан на субагента `reviewer`, но определение субагента в `.claude/agents/reviewer.md` неполное

- **Файл:** `.claude/agents/reviewer.md`, строки 1-9
- **Проблема:** Определение субагента содержит:
  ```
  tools: Read, Glob, Grep
  ```
  Но хук передаёт `--allowedTools 'Bash(git diff:*)' 'Bash(git status:*)' Read Glob Grep Write Task`. Это включает `Bash` и `Write` и `Task`, которых **нет** в tools субагента. Поведение Claude CLI при таком несоответствии неочевидно:
  - Если `--allowedTools` ограничивает — он перекрывает `tools`.
  - Если `tools` в агенте ограничивает — он перекрывает `--allowedTools`.
  
  В любом случае — это конфликт двух источников правды. Также `model: opus` в субагенте, но запуск через `claude -p` может использовать модель родительской сессии, если не указана явно.
- **Предлагаемое исправление:** синхронизировать списки инструментов. Рекомендуется в субагенте указать полный набор: `Read, Glob, Grep, Write, Bash`, и в хуке не дублировать `--allowedTools`, либо наоборот — убрать `tools` из определения субагента и полностью полагаться на флаг.

#### m4. Определение `reviewer` субагента ограничено PLAN.md

- **Файл:** `.claude/agents/reviewer.md`, строка 8
- **Проблема:** В тексте промпта написано: `You review the file planning/PLAN.md and write your feedback to planning/REVIEW.md`. Это жёсткое ограничение, но хук передаёт указание ревьюить весь `git diff HEAD`. Возникает противоречие:
  - Если субагент следует своему `description` — он будет читать только `PLAN.md`.
  - Если субагент следует промпту из хука — он будет ревьюить весь дифф.
  
  Хук формально должен победить (явный `claude -p` переопределяет), но внутренний системный промпт субагента может всё равно ограничить поведение.
- **Предлагаемое исправление:** обобщить описание субагента до `You review changes in the project (files, diffs, docs) and write feedback to planning/REVIEW.md` — либо оставить специализацию, но явно расширить область: `You review planning documents and code changes`.

#### m5. Промпт хука ссылается на файл `planning/review.md` (см. M4) и неоднозначно использует путь

- **Файл:** `.claude/settings.json`, строка 9
- **Проблема:** Файл `planning/REVIEW.md` уже существует (предыдущий ревью-отчёт, 9718 байт). Хук, запуская ревьюера, **перезапишет** существующий файл целиком, потеряв прежний контекст. Если предыдущее ревью содержит важные находки (например, по market data subsystem), они исчезнут.
- **Предлагаемое исправление:** дать ревьюеру инструкцию либо архивировать предыдущий `REVIEW.md` (например, в `planning/archive/REVIEW_<timestamp>.md`), либо явно дописывать с датой — в любом случае сохранить историю. В текущем промпте нет указания на это.

#### m6. Дублирование секции "Review Feedback" в PLAN.md

- **Файл:** `planning/PLAN.md`, строки 458-499
- **Проблема:** Секция `## Review Feedback` в PLAN.md **полностью дублируется** по содержанию (с минимальными отличиями) с уже существующим `planning/REVIEW.md`. Это:
  1. Нарушает принцип единого источника правды (Single Source of Truth).
  2. Создаёт риск рассинхронизации — два файла придётся обновлять вместе.
  3. Делает `REVIEW.md` избыточным, либо PLAN.md — избыточным.
- **Предлагаемое исправление:** один из двух файлов должен быть каноническим. Поскольку `REVIEW.md` уже существует и упоминается в `planning/MARKET_DATA_SUMMARY.md`/CLAUDE.md, рекомендуется:
  - В PLAN.md оставить **только короткое** упоминание: `> See planning/REVIEW.md for the open questions and feedback.`
  - В `REVIEW.md` — держать полный список вопросов и фидбэка, обновлять его из review-сессий.

---

### Suggestion (улучшения, не блокеры)

#### S1. Сделать Stop-хук условным через переменную окружения

- **Файл:** `.claude/settings.json`
- **Предлагаемое исправление:** разрешить отключение хука через env, например:
  ```bash
  [ -z "$DISABLE_REVIEWER_HOOK" ] || exit 0
  ```
  Это полезно для отладки и для CI-сессий, где ревью не нужно.

#### S2. Использовать формат heredoc для длинного промпта в хуке

- **Файл:** `.claude/settings.json`, строка 9
- **Проблема:** Промпт вшит в одну строку с экранированием кавычек — трудно читать и поддерживать.
- **Предлагаемое исправление:** вынести промпт в отдельный файл `.claude/agents/reviewer-prompt.txt` и читать его через `$(cat .claude/agents/reviewer-prompt.txt)`.

#### S3. Добавить пример payload в PLAN.md §6 для устранения неоднозначности

- **Файл:** `planning/PLAN.md`, §6
- **Контекст:** Вопрос "SSE cadence vs. simulator interval" уже **фактически решён** в коде (`backend/app/market/stream.py` и `cache.py` используют единый `version` counter и шлют снапшот всех тикеров на изменение версии). PLAN.md этого не отражает.
- **Предлагаемое исправление:** обновить §6 PLAN.md, указав, что SSE пушит карту всех тикеров при изменении `price_cache.version`, и привести пример JSON.

#### S4. Задокументировать heartbeat в PLAN.md

- **Файл:** `planning/PLAN.md`, §6
- **Контекст:** Вопрос "SSE heartbeat" в `### Feedback` отмечен как **рекомендация**, но реализации нет (см. `stream.py:62-85` — нет периодических `:keepalive`). Рекомендация остаётся открытой.
- **Предлагаемое исправление:** либо реализовать heartbeat в `stream.py` (например, `yield ": keepalive\n\n"` каждые 15-30с), либо явно пометить в PLAN.md как отложенное решение.

#### S5. Уточнить контракт `daily change %`

- **Файл:** `planning/PLAN.md`, §2, §10
- **Контекст:** Вопрос остаётся открытым. Текущая реализация `PriceUpdate.change_percent` (см. `models.py:24-28`) — это tick-to-tick процент, а не "daily".
- **Предлагаемое исправление:** в PLAN.md добавить определение: "Daily change % = (current_price - seed_price) / seed_price * 100", и зафиксировать в `PriceUpdate` новое поле `session_open` или `session_change_percent`.

#### S6. Добавить `GET /api/history/{ticker}` (high-value для "visually stunning" demo)

- **Файл:** `planning/PLAN.md`, §8, §10
- **Контекст:** Фидбэк в PLAN.md это уже предлагает. `PriceCache` сейчас хранит только `previous_price` (см. `cache.py:11-21`), без истории.
- **Предлагаемое исправление:** добавить ring buffer (`collections.deque(maxlen=N)`) в `PriceCache`, и endpoint `/api/history/{ticker}?limit=N`.

#### S7. Задокументировать "Massive = Polygon.io" в §5 PLAN.md

- **Файл:** `planning/PLAN.md`, §5
- **Контекст:** В коде `backend/app/market/massive_client.py` использует пакет `massive`, что и есть бывший Polygon.io. Неоднозначность устранена фактически.
- **Предлагаемое исправление:** в §5 заменить "Massive (Polygon.io)" на "Massive (formerly Polygon.io)".

#### S8. Использовать `.env` или `pyproject` для конфигурации хука вместо shell

- **Файл:** `.claude/settings.json`
- **Предлагаемое исправление:** минимально — добавить комментарий (если JSON позволяет) или вынести в `.claude/hooks.d/stop-reviewer.sh` для читаемости.

#### S9. Добавить в `REVIEW.md` поле "Дата" / "Версия diff"

- **Файл:** `planning/REVIEW.md`
- **Проблема:** Текущий `REVIEW.md` (предыдущий) содержит только заголовок и структуру, без явной даты и коммита, против которого ревью.
- **Предлагаемое исправление:** в новом ревью добавить `**Commit:** 14550e1` и `**Diff:** HEAD~N..HEAD` для трассировки.

---

## 3. Анализ качества секции "Review Feedback" в PLAN.md

### Положительные стороны

1. **Хорошая категоризация** — четыре подраздела (Questions, Clarifications, Feedback, Opportunities to Simplify) разделяют неопределённости по типу действия: "решить" vs "уточнить" vs "сделать" vs "упростить".
2. **Конкретные ссылки на секции** — каждый пункт ссылается на конкретные параграфы PLAN.md (`§6`, `§7`, `§9`, `§11`), что облегчает навигацию.
3. **Самокритичность** — автор открыто признаёт неоднозначности собственного документа, что полезно для следующих агентов.
4. **Actionable** — пункты не абстрактные, а предлагают конкретные шаги (например, "rename `db/` to `data/`").

### Замечания

1. **Дублирование с `REVIEW.md`** — см. m6. Секция Review Feedback должна жить в одном месте.
2. **Не указаны приоритеты** — все пункты выглядят равнозначными. Рекомендуется добавить маркеры `[P0]`/`[P1]`/`[P2]` или колонку "Impact × Effort" для принятия решений.
3. **Нет владельцев** — кто из агентов (Backend, Frontend, Market Data, DevOps) должен ответить на каждый вопрос? Без этого секция — список пожеланий, а не план работ.
4. **Нет статуса** — пункты не отмечены как "open"/"resolved"/"wont-fix". По мере проработки это становится важно.

### Соответствие существующему стилю PLAN.md

Стилистически секция соответствует остальному документу (markdown-заголовки, буллеты, жирные лейблы). Вписывается гармонично. Нет синтаксических ошибок markdown.

---

## 4. Соответствие проектным конвенциям

| Аспект | Статус | Комментарий |
|--------|--------|-------------|
| Markdown структура PLAN.md | OK | Стиль соответствует остальному документу. |
| Именование файлов | Проблема | `review.md` vs `REVIEW.md` — см. M4. |
| Согласованность с `backend/CLAUDE.md` | OK | Не затрагивает backend-конвенции. |
| Согласованность с `MARKET_DATA_SUMMARY.md` | Частично | Вопросы §6 уже решены в коде, но PLAN.md это не отражает — см. S3, S4. |
| Использование субагентов | OK | Создан `reviewer.md` субагент, согласовано с `.claude/agents/`. |
| Конфигурация в `.claude/settings.json` | Проблема | Удаление `enabledPlugins` без замены — потеря функциональности (см. ниже). |

### Удаление `enabledPlugins` без замены

- **Файл:** `.claude/settings.json`, строки 1-7 (было)
- **Проблема:** Были включены плагины `frontend-design`, `context7`, `playwright`. Они удалены без комментария или замены. Если эти плагины использовались другими процессами или CI — это регрессия.
- **Предлагаемое исправление:** проверить, не используются ли эти плагины где-то ещё (`grep -r "frontend-design" .claude/`), и либо оставить их, либо добавить комментарий в git commit.

---

## 5. Тестирование и приёмка

### Что нужно проверить перед мержем

1. **Регрессионный тест Stop-хука:** запустить Claude-сессию, сделать изменение, дождаться остановки, проверить, что:
   - `planning/REVIEW.md` обновился.
   - Рекурсии нет (только один вызов `claude -p`).
   - `git diff HEAD --quiet` после ревью остаётся false (ревьюер не коммитит).
2. **Тест на пустой diff:** запустить Claude без изменений — хук не должен срабатывать.
3. **Тест на существующий REVIEW.md:** убедиться, что предыдущий ревью не теряется (см. m5).
4. **Тест на Windows регистр:** проверить, что при вызове `Write planning/REVIEW.md` vs `Write planning/review.md` git корректно их различает (или нет).

---

## 6. Вердикт

**Общий статус:** требует доработки (REQUEST CHANGES).

**Резюме:**
- Сама идея авто-ревью через Stop-хук — здравый подход к повышению качества.
- Однако текущая реализация содержит **5 Major проблем**, две из которых (M1 рекурсия, M4 регистр файла) потенциально блокируют нормальную работу и могут вызвать неожиданные расходы API.
- Документационная часть (секция Review Feedback в PLAN.md) концептуально хороша, но дублирует существующий `REVIEW.md` и не помечает приоритеты/статусы.

**Рекомендуемый план действий:**
1. **Сначала** — исправить M1, M4, M5 (рекурсия, регистр файла, надёжность парсинга).
2. **Затем** — синхронизировать определение `reviewer` субагента с промптом хука (m3, m4).
3. **Потом** — добавить heartbeat и устранить дублирование (m6, S3, S4).
4. **Опционально** — реализовать price-history endpoint (S6) и session-open в `PriceUpdate` (S5) для закрытия двух крупнейших открытых вопросов из PLAN.md.

**Готовность к мержу:** 60% — после исправления M1, M4, M5 можно мержить.

---

# Code Review — Git Diff HEAD (Pass 2, English)

**Дата:** 2026-07-02
**Рецензент:** reviewer-субагент (opus), вызван через основную сессию
**Контекст:** Перезапуск ревью с расширенным фокусом по запросу пользователя (см. prompt основной сессии). Предыдущий (русскоязычный) блок сохранён выше как baseline.
**Замечание по процессу:** у субагента `reviewer` в `tools` указаны только Read/Glob/Grep (см. `.claude/agents/reviewer.md:4`), поэтому он не смог записать REVIEW.md сам — текст ниже вставлен основной сессией после его финального сообщения. Это та самая несогласованность `tools` vs `--allowedTools`, уже отмеченная как `m3`.

## Summary

The appended `## Review Feedback` section in `planning/PLAN.md` (lines 460-499) is genuinely high quality: nearly every item pinpoints a real, still-unresolved ambiguity in the still-to-be-built sections (§7-§12), with correct section anchors and concrete recommendations. A few items are slightly over-broad or already answered by the implemented market-data layer. The biggest structural weaknesses are (1) no prioritization or ownership — 27 flat items with no blocker/nice-to-have signal, and (2) a handful of real gaps the section misses (see below). The `settings.json` Stop hook is well-formed JSON but has real self-recursion, quoting, and filename-casing risks. The `doc-review.md` slash command overlaps heavily with the reviewer agent but serves a distinct manual/interactive purpose.

## Findings on the PLAN.md Review Feedback section

### Accurately identified (real gaps, actionable)

- **daily change % origin** (line 467) — Correct and important. The simulator has no trading day; frontend and backend will diverge without a defined baseline. Pairs correctly with the Feedback item at line 485.
- **Main chart history source** (line 466) — Correct. §10 promises "price over time" but the only persisted history is `portfolio_snapshots` (portfolio value, not per-ticker). This is a genuine spec hole.
- **"All tickers known to the system" = watchlist ∪ positions** (line 476) — Excellent catch. A held-but-unwatched ticker would show no live price and break P&L. This is the single most concrete correctness bug the section surfaces.
- **Lazy init timing "startup or first request"** (line 477) and its simplify twin (line 495) — Correct; §7 genuinely says both. Real race between market task and first request.
- **user_id vs id on users_profile** (line 478) — Accurate reading of §7; the "all tables include user_id" intro really does contradict the `users_profile.id` PK.
- **Chat trade atomicity / per-trade outcomes** (line 486) — Strong, actionable, ties directly to the `actions` JSON column and the "reuse one trade path" item (line 496).
- **Idempotency of watchlist adds** (line 487) — Concrete API-contract decision (200 vs 409) driven by the real UNIQUE constraint in §7.
- **Ticker validation / allowed universe** (line 488) — Real: simulator needs seed data per §6, so arbitrary symbols can't just be added. Well-targeted.
- **.env required key** (line 480) — Correct contradiction between §5 (required) and §9 (LLM_MOCK path). Trivially resolvable, worth stating.
- **Structured output transport** (line 479) — Legitimate; affects §12 error-handling design.

### Vague or over-broad

- **Chat concurrency & history window** (line 468) — Bundles two distinct questions (prompt history cap vs. concurrent-request race on cash/positions). The concurrency race is the important one and deserves to be its own item; the history-window question is minor. Splitting would sharpen it.
- **Auth/exposure** (line 470) — Legitimate concern but phrased as an open question with no recommended resolution, unlike most other items. Either state "cloud = demo only, document the risk" or drop it; as written it's the least actionable Question.
- **"Trade validation for LLM fractional/again"** (line 469) — The title is garbled ("fractional/again" is meaningless) even though the body is a valid question about off-watchlist trades. Cosmetic but sloppy.

### Already resolved by implemented code (stale relative to reality)

- **SSE cadence vs simulator interval** (line 464) and **Massive = Polygon.io** (line 471) — Per the existing REVIEW.md (S3, S7) and `MARKET_DATA_SUMMARY.md`, the market-data layer is already built: SSE pushes on a version counter, and `massive_client.py` uses the Massive (formerly Polygon.io) package. These aren't wrong to ask, but they should be marked "answered in implementation; update PLAN.md prose" rather than posed as open questions. Flag: the section reviews PLAN.md in isolation without reconciling against the completed component.

### Redundant / overlapping (within the section)

- Line 485 (define change-% reference) restates line 467 (daily change % origin). One is the Question, one is the Feedback — acceptable as "problem then recommendation," but they should cross-reference.
- Line 484 (price-history endpoint) answers the questions at lines 465 and 466. Same pattern — fine, but not flagged as linked.
- Line 496 (reuse one trade path) and line 486 (chat trade atomicity) overlap substantially.
- Net: the four-bucket structure (Questions/Clarifications/Feedback/Simplify) causes the same underlying issue to appear 2-3 times across buckets with no linkage. Not wrong, but inflates the apparent item count and hides that there are really ~15 distinct issues, not 27.

## Missing items (real gaps the section does not catch)

1. **Sell-to-zero position lifecycle.** §7 positions table has a UNIQUE row per ticker, but nothing states whether selling the full quantity deletes the row or leaves quantity=0. This affects the positions table, heatmap, and the watchlist∪positions union. Not mentioned anywhere.
2. **avg_cost recomputation on buys / realized P&L on sells.** §7 stores `avg_cost` and §12 mentions "P&L calculations," but the spec never defines the averaging formula on additional buys, nor whether realized P&L is tracked anywhere (there's no realized-P&L column or table). The section flags unrealized P&L display but misses that realized P&L has no home.
3. **Portfolio total_value definition.** `portfolio_snapshots.total_value` — is it cash + market value of positions? Priced off which cache value? Undefined, and it directly drives the P&L chart. Not raised.
4. **Fractional-share rounding / currency precision.** REAL quantities and prices (§7) with no rounding policy invites float drift in cash balance over many trades. Unaddressed.
5. **SSE for tickers with no cache entry yet.** When a brand-new ticker is added to the watchlist, what does the stream/first history call return before the simulator seeds it? Related to but not covered by the ticker-validation item.
6. **Chat message persistence ordering vs. action execution failure.** §9 steps 6-7 store the message and executed actions, but ordering under a mid-execution failure isn't specified. The atomicity item covers trades, not the message-record integrity.
7. **CORS/same-origin assumption in dev.** §10 asserts same-origin `/api/*`, but during frontend dev (Next dev server on a different port, not the static export) this breaks. Minor, but a predictable dev-experience gap.

## Findings on `.claude/settings.json` hook

- **Well-formed JSON:** Yes. Valid `hooks.Stop[].hooks[]` shape with `type: command`.
- **Self-perpetuating loop risk (real):** The embedded prompt spawns `claude -p ...` whenever `git diff HEAD` is non-empty. The reviewer writes `planning/REVIEW.md` but does not commit, so the diff stays non-empty. The only guard is `grep -q '"stop_hook_active":true'`. If that field arrives with a space (`"stop_hook_active": true`) or differently formatted, the guard misses and the child invocation itself triggers another Stop hook → recursion. Recommend a more robust match (`grep -qE '"stop_hook_active"\s*:\s*true'`) plus a filesystem lock/marker as a belt-and-suspenders guard. This matches M1/M5 in the existing REVIEW.md.
- **Platform mismatch (important):** The `command` is POSIX shell (`input=$(cat)`, `grep -q`, `&& exit 0`, `> /dev/null 2>&1`, `/dev/null`). The environment's primary shell is Windows PowerShell. Unless the Claude hook runner explicitly routes `command` hooks through Git Bash on this machine, `input=$(cat)` and `/dev/null` will not behave under PowerShell. This is the highest-impact practical risk and should be verified on the target box.
- **`--allowedTools` quoting:** Arguments `'Bash(git diff:*)' 'Bash(git status:*)' Read Glob Grep Write Task` are passed space-separated. Under a POSIX shell the single-quoted tokens survive as single args, but the CLI's expected format (space-separated repeated values vs. comma-separated) should be confirmed; a CSV form (`"Bash(git diff:*),Bash(git status:*),Read,Glob,Grep,Write,Task"`) is safer.
- **Tool-set contradiction:** The hook grants `Bash`, `Write`, `Task`, but `.claude/agents/reviewer.md:4` declares only `tools: Read, Glob, Grep`. Whichever source wins, the reviewer either can't write REVIEW.md (if the agent's list wins) or can Bash despite the agent spec (if the flag wins). This is a live inconsistency — indeed, in this very invocation the subagent received only Read/Glob/Grep and could not Write.
- **Filename casing:** The prompt says `planning/review.md` (lowercase) while the actual file is `planning/REVIEW.md`. On case-insensitive Windows/NTFS this may resolve to the same file, but git can treat them as distinct — risk of a phantom second file. Standardize on `REVIEW.md`.
- **Silent failure:** `> /dev/null 2>&1` swallows all output and stderr with no timeout, masking crashes/hangs. Recommend logging to a gitignored file and wrapping in a timeout.
- **Regression — dropped `enabledPlugins`:** The diff removes the `enabledPlugins` block (frontend-design, context7, playwright) with no replacement. Confirm this is intentional and not a silent loss of tooling.
- **Localization:** The embedded prompt is Russian in an otherwise-English, potentially shared config. Cosmetic, but reduces reusability; better to move the prompt into the agent definition and have the hook call it by name.

## Findings on `.claude/commands/doc-review.md`

Single line: `Review the documentation file in the planning folder called $ARGUMENTS and add questions, clarifications or feedback to a new section at the end, along with any opportunities to simlify`.

- **Complements rather than duplicates the agent.** This is a manual, user-invoked slash command that takes an arbitrary filename argument and *appends in place* to that doc. The reviewer agent/hook is automatic, diff-scoped, and writes to a separate `REVIEW.md`. Different trigger, different target, different scope — reasonable to keep both.
- **It is the likely origin of the PLAN.md section.** The four-bucket output (Questions / Clarifications / feedback / Opportunities to Simplify) exactly matches the PLAN.md §Review Feedback structure, confirming this command produced that section. Good traceability.
- **Nits:** typo "simlify"; `$ARGUMENTS` with no validation; the "append a new section at the end" behavior conflicts philosophically with the hook's "write to REVIEW.md" — worth a one-line note in each so future agents know which to use when.

## Recommended priorities

1. **Fix the hook's platform + loop safety** (PowerShell-vs-POSIX viability, robust `stop_hook_active` match + lock marker, `REVIEW.md` casing, tool-list reconciliation with the agent). These can cause runaway API spend or a no-op hook — resolve before relying on it.
2. **Resolve the correctness-affecting spec items** the section correctly raised: watchlist ∪ positions for price cache/SSE (476), single init trigger (495/477), one shared trade path + per-trade atomicity (486/496), daily-change baseline (467/485).
3. **Add the missing spec items**, especially position sell-to-zero lifecycle, avg_cost/realized-P&L formula, and `total_value` definition — these block the portfolio/P&L work and aren't captured anywhere yet.
4. **Add prioritization + ownership metadata** to the PLAN.md section (P0/P1/P2 and responsible agent) and cross-link the duplicated Question/Feedback pairs, so the 27 flat bullets collapse into ~15 tracked decisions.
5. **Reconcile already-implemented items** (SSE cadence 464, Massive naming 471) by updating PLAN.md prose to match the shipped market-data layer instead of leaving them as open questions.

## Process note

The task asked me to write `planning/REVIEW.md`, but the reviewer subagent's available toolset is Read/Glob/Grep only — the same tool-list contradiction flagged above prevented it from writing the file, so this review was delivered inline and the main session appended it here.

---

## Сводка по файлам

- `C:\Users\User\Downloads\Final 3 Week\finally\.claude\settings.json` — основной источник проблем (M1–M5, m1, m2, S1, S2).
- `C:\Users\User\Downloads\Final 3 Week\finally\.claude\agents\reviewer.md` — несогласованность с хуком (m3, m4).
- `C:\Users\User\Downloads\Final 3 Week\finally\planning\PLAN.md` — секция Review Feedback (m6, S3–S7).
- `C:\Users\User\Downloads\Final 3 Week\finally\planning\REVIEW.md` — перезаписывается хуком (m5), нужна защита истории.
- `C:\Users\User\Downloads\Final 3 Week\finally\.claude\commands\doc-review.md` — OK, но не проверено интеграционно.
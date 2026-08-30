# Canvas в Cursor Ultra

Коротко: **Canvas в Cursor — это живой мини-интерфейс рядом с чатом**, а не картинка и не чат. Агент (в том числе Grok) собирает дашборд, отчёт или обзор PR, ты открываешь его как отдельную вкладку, потом можешь открыть снова и пересобрать на свежих данных.

Скриншот с пунктом **Canvas** в тёмном сайдбаре — это Cursor, не grok.com.

```
  Чат агента                  Canvas (отдельная вкладка)
  -----------------           --------------------------------
  "покажи инцидент            |  Ошибки  |  p95  |  12 failing |
   за 2 часа"                 |--------------------------------|
                              |  [график]     [таблица]        |
                              |  [diff]       [callout]        |
                              --------------------------------
```

---

## Не путать с другими «Canvas»

| Название | Где | Что это | Сейчас |
|---|---|---|---|
| **Cursor Canvas** | Cursor IDE, с 3.1 (15 апр 2026) | React-артефакт `.canvas.tsx` рядом с чатом | Актуально. Это оно. |
| **Grok Studio** | grok.com, апр 2025 | Сплит-экран для доков/кода/игр | Официально снят. FAQ: «Use Grok Build instead» |
| **Canvas for writing** | страница x.ai/grok | Длинный текст с правками | Маркетинговый пункт, не IDE |
| **Imagine Agent infinite canvas** | grok.com/imagine | Бесконечный холст картинок/видео | Другой продукт |
| **ChatGPT Canvas / Claude Artifacts** | чат OpenAI / Anthropic | Документ/превью в чате | Похожая идея, другая среда |

Grok в Cursor Ultra — это **модель**. Canvas — **поверхность Cursor**. Модель пишет `.canvas.tsx`, Cursor его рисует.

---

## Какие Canvas бывают

Три слоя. Скачивать «движок Canvas» не нужно: он уже в Cursor 3.1+.

```
  [1] Движок Cursor          уже стоит
        |
        +-- встроенный скилл /canvas
        |
  [2] Плагины Marketplace    ставишь сам
        |-- Docs Canvas
        |-- PR Review Canvas
        |-- Hex  (скилл hex-to-canvas)
        +-- Atlassian (Jira sprint dashboard)
        |
  [3] Свои скиллы            пишешь в репо
        +-- .cursor/skills/<имя>/SKILL.md
```

| Тип | Что даёт | Как появляется |
|---|---|---|
| Обычный Canvas | Таблицы, графики, карточки, diff, todo | Агент сам решает **или** ты пишешь `/canvas` |
| Docs Canvas | Документация репо: оглавление, архитектура, API | Плагин `docs-canvas` |
| PR Review Canvas | Дифф, сгруппированный по важности | Плагин `pr-review-canvas` |
| Hex Canvas | Цифры из Hex + локальный git/MCP | Плагин `hex`, скилл `hex-to-canvas` |
| Atlassian Canvas | Спринт / Jira / Confluence как дашборд | Плагин `atlassian` |
| Свой Canvas-скилл | Один и тот же отчёт каждый раз | Файл `SKILL.md` в проекте |

Из чего собирается любой Canvas (официальный SDK `cursor/canvas`):

| Группа | Компоненты |
|---|---|
| Вёрстка | `Stack`, `Row`, `Grid`, `Card`, `Divider`, `Spacer` |
| Текст | `H1` `H2` `H3`, `Text`, `Code`, `Link` |
| Данные | `Stat`, `Table`, `Pill`, `UsageBar`, `Swatch` |
| Графики | `BarChart`, `LineChart`, `PieChart` |
| Код | `DiffView`, `DiffStats`, `TodoList` |
| Формы | `Button`, `Select`, `TextInput`, `Toggle`, `Checkbox` |
| Хуки | `useHostTheme`, `useCanvasState`, `useCanvasAction` |

Правила движка (из встроенного скилла Canvas):

- один файл `.canvas.tsx`
- импорт **только** из `cursor/canvas`
- данные **вшиты**, без `fetch()` и сети
- пустые заглушки запрещены: нет данных — Canvas не делают

---

## Для чего

Canvas нужен, когда ответ **будешь смотреть ещё раз**, а не прочитаешь и забудешь.

| Бери Canvas | Оставь обычный чат |
|---|---|
| Много строк, цифр, графиков | Короткий факт |
| Данные из нескольких MCP (Datadog + Sentry + git) | Один фикс в файле |
| Аудит, отчёт, обзор PR, инцидент | «поправь этот баг» |
| Повторяющийся отчёт раз в неделю | Разовое сообщение / черновик |

Встроенный скилл Cursor говорит прямо: если ловишь себя на markdown-таблице — почти всегда нужен Canvas.

---

## Где взять и как добавить

Скачивать Canvas как zip **нельзя**. Это не шаблон Figma. Добавляешь скилл или плагин.

### 1. Уже есть (ничего ставить)

В чате агента:

```
/canvas
```

Или обычным языком:

```
сделай canvas: дашборд падающих тестов за последние 24 часа
```

Открыть список:

```
Command Palette  →  View: Open Canvas
```

(Windows/Linux: `Ctrl+Shift+P`. Mac: `Cmd+Shift+P`.)

### 2. Официальные плагины Canvas

| Плагин | Команда | Страница |
|---|---|---|
| Docs Canvas | `/add-plugin docs-canvas` | [cursor.com/marketplace/cursor/docs-canvas](https://cursor.com/marketplace/cursor/docs-canvas) |
| PR Review Canvas | `/add-plugin pr-review-canvas` | [cursor.com/marketplace/cursor/pr-review-canvas] | 
| Hex | `/add-plugin hex` | [cursor.com/marketplace/hex](https://cursor.com/marketplace/hex) |
| Atlassian | `/add-plugin atlassian` | [cursor.com/marketplace/atlassian/atlassian](https://cursor.com/marketplace/atlassian/atlassian) |

Через UI:

```
Сайдбар  →  Customize  →  найти плагин  →  Install
         (проект или user)
```

Каталог: [cursor.com/marketplace](https://cursor.com/marketplace), секция **Canvas**.
Сообщество MCP/плагинов: [cursor.directory](https://cursor.directory).
Исходники официальных плагинов: [github.com/cursor/plugins](https://github.com/cursor/plugins).

### 3. Свой повторяемый Canvas

Положи скилл в репо (виден всей команде и cloud-агентам):

```
.cursor/skills/weekly-incidents/SKILL.md
```

Или только себе на этой машине:

```
~/.cursor/skills/weekly-incidents/SKILL.md
```

Каркас `SKILL.md`:

```markdown
---
name: weekly-incidents
description: Дашборд инцидентов за неделю. Использовать, когда просят weekly incidents или postmortem overview.
---

# Weekly incidents

Собери данные из Datadog/Sentry/git и отрисуй Cursor Canvas.

## Layout
- 4 Stat сверху
- график ошибок по часам
- таблица топ-инцидентов
- callout с тем, что чинить первым
```

В скилле обычно четыре части: **когда срабатывать**, **какой layout**, **откуда данные**, **как форматировать**.

Локальный плагин для отладки: `~/.cursor/plugins/local/<имя-плагина>`, потом Reload Window.

Cloud Agents **не копируют** твои `~/.cursor/skills`. Для облака клади скилл в репо.

---

## Как пользоваться

### Цикл

```
  ты пишешь запрос
          |
          v
  агент решает: Canvas лучше текста?     ---нет---> обычный ответ
          |да  (или ты написал /canvas)
          v
  появляется .canvas.tsx
          |
          v
  клик по карточке в конце ответа
          |
          +-- смотришь отрисовку
          +-- просишь поменять layout
          +-- для мелочи правишь source
          +-- «пересобери на свежих данных»
          |
          v
  Canvas остаётся в списке воркспейса
          |
          +-- Publish  →  ссылка команде (если команда + платный план)
```

### Три входа

| Откуда | Что делать |
|---|---|
| Только что создали | Карточка в конце ответа агента |
| Позже, тот же проект | `View: Open Canvas` в палитре |
| Agents Window | вкладка Canvas в new tab menu |

Важно с форума Cursor (июнь 2026, ответ сотрудника): **список старых Canvas надёжнее открывается в IDE/Editor View**, не в Agents Window.

Не открывай `.canvas.tsx` двойным кликом в дереве файлов — увидишь сырой код, не картинку. Нужен **Open Canvas** или карточка в чате.

### Ultra

| Действие | Ultra |
|---|---|
| Создавать / открывать / пересобирать Canvas | Да. Создание не привязано к тарифу |
| Publish ссылки команде | Да, **если ты в team**. Планы: Pro / Teams / Enterprise (Ultra входит) |
| Publish на бесплатном аккаунте | Нет |
| Legacy Privacy Mode | Блокирует шаринг |
| Админ команды | Может выключить Shared Canvases |

Шаринг с 3.5 (20 мая 2026): кнопка **Publish** на тулбаре Canvas → snapshot в браузере → список в Dashboard → Shared Canvases. Это snapshot, не «живой пересчёт». Чтобы цифры были свежие у коллеги — либо Publish ещё раз, либо скилл в репо, и коллега генерит сам.

### Design Mode

Внутри Canvas можно ткнуть элемент и попросить правку без длинного описания. Это быстрее, чем «сдвинь третью карточку».

### Готовые промпты

```
/canvas разбери падающий деплой: логи, тесты, последний diff. группируй причины.

сделай PR review canvas по этому диффу: сначала логика, потом бойлерплейт.

docs canvas: как устроен этот сервис, оглавление, диаграмма, таблица API.

пересобери этот canvas на данных за последние 7 дней и покажи, откуда цифры.
```

---

## Лучшие актуальные кейсы (лето 2026)

Сначала четыре кейса, которые Cursor сам использует внутри. Потом то, что реально ставят из Marketplace.

| # | Кейс | Зачем Canvas, а не чат | Как включить |
|---|---|---|---|
| 1 | Инцидент | Datadog + Sentry + локальные логи на одном графике | MCP этих сервисов + `/canvas` |
| 2 | Обзор большого PR | Группировка по важности, не плоский diff | `/add-plugin pr-review-canvas` |
| 3 | Разбор eval / прогонов | Кластеры фейлов вместо сотен request id | свой скилл, как у Cursor |
| 4 | Длинный эксперимент агента | Видно гипотезу и прогресс, пока крутится | Canvas + при желании `/loop` |
| 5 | Онбординг / архитектура репо | Кликнул оглавление, а не wall of markdown | `/add-plugin docs-canvas` |
| 6 | Продуктовые цифры + код | Hex даёт метрики, репо даёт контекст | `/add-plugin hex` → `hex-to-canvas` |
| 7 | Стендап / спринт | Jira не как простыня тикетов | `/add-plugin atlassian` |
| 8 | Повторяемый weekly-отчёт | Один промпт, тот же layout | свой `SKILL.md` в `.cursor/skills/` |

Практическое правило: если отчёт нужен через месяц — упакуй в скилл. Если нужен один раз — хватит `/canvas`.

---

## Ресерч отдельно

Дата среза: **30 августа 2026**. X MCP в этой сессии был сломан (tools unavailable). Reddit API отдал 403.

### 1) X

Прямой поиск постов через X API здесь недоступен. Что удалось проверить без него:

| Источник | Что видно |
|---|---|
| Официальный блог Cursor, 15 апр 2026 | Анонс: агент отвечает Canvas, не простынёй текста. Кейсы: инцидент, PR, eval, autoresearch. Скилл Docs Canvas назван в том же посте. [cursor.com/blog/canvas](https://cursor.com/blog/canvas) |
| Changelog 3.1, 15 апр 2026 | Interactive canvases в Agents Window рядом с terminal / browser / git. [cursor.com/changelog/04-15-26](https://cursor.com/changelog/04-15-26) |
| Changelog 3.5, 20 мая 2026 | Shared Canvases: ссылка на snapshot, read-only в Dashboard, Pro/Teams/Enterprise. [cursor.com/changelog/shared-canvases](https://cursor.com/changelog/shared-canvases) |
| Агрегаторы, цитирующие X (Beating / KuCoin flash) | 16 апр 2026: новость о Canvas 3.1 разошлась как «агент рисует React-интерфейс вместо markdown». Это вторичка, не первоисточник. |

Вывод по X: публичный шум слабый. Основной канал — блог и changelog Cursor, не треды пользователей.

Отдельно: в X много постов про **Imagine Agent canvas** у Grok (май 2026, аккаунт @imagine). Это **не** Canvas Cursor. Если искать «Grok canvas» в X, почти всё будет про картинки/видео.

### 2) Reddit

Запрос к `reddit.com/r/cursor` и `old.reddit.com` вернул **403**. Индекса по живым тредам r/cursor / r/grok по Cursor Canvas 3.1 в открытом поиске почти нет.

Живое сообщество по этой фиче — **официальный форум**, не Reddit:

| Тред | Когда | Суть |
|---|---|---|
| [How to open previously created canvases](https://forum.cursor.com/t/how-to-open-previously-created-canvases/162242) | июн 2026 | Закрыл вкладку — Canvas не удалился. Открывать: карточка в чате или `View: Open Canvas`. Сотрудник Cursor: список в IDE View, **не** в Agents Window (на 3.6.31). |
| [Can not view canvas](https://forum.cursor.com/t/can-not-view-canvas/165543) | 2026 | Двойной клик по файлу = сырой TSX. Нужен Open / Open Canvas / карточка. Preview-кнопки как у Markdown нет. |
| [Unable to open TSX Canvas](https://forum.cursor.com/t/unable-to-open-tsx-canvas/159886) | 2026 | На Windows клик по пути `C:\...` в чате ломает URI. Обход: открывать из списка Canvas, не из markdown-ссылки. |
| [Canvas not loading](https://forum.cursor.com/t/canvas-not-loading/160656) | 2026 | Локальный preview-сервер / прокси / `localhost`. |
| [Canvas fully broken in WSL and devcontainers](https://forum.cursor.com/t/cursor-canvas-is-fully-broken-in-wsl-and-devcontainers/168522) | 2026 | Рендер пустой, source живой. Причина: `remote.localPortHost=allInterfaces` → `http://0.0.0.0`. Ставить `localhost`. |

Вывод по сообществу: люди чаще спрашивают **как открыть уже созданный Canvas**, чем «какие крутые кейсы». Фича работает, UX открытия сырой.

### 3) Другие источники

| Источник | Зачем смотреть |
|---|---|
| [Документация Canvases](https://cursor.com/docs/agent/tools/canvas) | Как работает, шаринг, скиллы |
| [Документация Skills](https://cursor.com/docs/skills) | `/canvas` — встроенный скилл |
| [Документация Plugins](https://cursor.com/docs/plugins) | Hex Canvas и Atlassian Canvas как prebuilt |
| [xAI FAQ](https://docs.x.ai/grok/faq) | Grok Studio снят, это не Cursor Canvas |
| GitHub [cursor/plugins](https://github.com/cursor/plugins) | `docs-canvas` skill |
| GitHub [atlassian-mcp-server](https://github.com/atlassian/atlassian-mcp-server/blob/main/skills/jira-sprint-dashboard-canvas/SKILL.md) | Как Atlassian рисует спринт в Canvas |
| Встроенный скилл `~/.cursor/skills-cursor/canvas/SKILL.md` | Точные правила генерации |
| AI Catchup, проверка 26 авг 2026 | Полезные поправки: Canvas сохраняется, шаринг с 3.5, source можно править |

Hacker News по запросу «Cursor canvases 3.1» отдельного треда не дал. Обсуждение Canvas там в основном про ChatGPT Canvas 2024, не про Cursor.

---

## Частые осечки

```
  хочу картинку     →  это не Canvas, это Imagine / генерация картинок
  хочу поправить код →  обычный агент, не Canvas
  пустой экран WSL  →  remote.localPortHost = localhost
  вижу TSX, не UI   →  Open Canvas, не двойной клик
  коллега не видит  →  нужен Publish + team; иначе только твой список
  cloud-агент «не знает» скилл  →  скилл должен лежать в репо, не в ~/.cursor
```

---

## Источники (первичные)

1. https://cursor.com/docs/agent/tools/canvas
2. https://cursor.com/blog/canvas
3. https://cursor.com/changelog/04-15-26
4. https://cursor.com/changelog/shared-canvases
5. https://cursor.com/docs/skills
6. https://cursor.com/docs/plugins
7. https://cursor.com/marketplace  (секция Canvas)
8. https://docs.x.ai/grok/faq  (Grok Studio no longer supported)
9. https://forum.cursor.com/t/how-to-open-previously-created-canvases/162242

# 20. Форум

Двухуровневый. KindEditor локально. `sanitize-html` на сервере. Загрузка картинок: `POST /api/forum/upload` → `sharp` (max 1200×1200, WebP/JPEG) → `/uploads/forum/YYYY/MM/`. FEN в постах отдельно. Модерация: скрытие/удаление, закрытие/закрепление. Таблицы: `forum_sections`, `forum_topics`, `forum_posts`, `forum_attachments`.

---

# 21. Уведомления

`notifications`. Дублирование в ЛС от `system_bot` (id=0). WS `notification.new` + колокольчик. Типы: турниры, вызовы, матчи, рейтинг, отпуск, ЧС, командные, системные.

---

# 22. Чёрный список

Приватный, бессрочный, симметричный. Запрещает ЛС, чат партии, персональные вызовы. Разрешает турниры, общий чат, форум, профиль. Уведомления нейтральные.

---

# 23. Боты

Stockfish на клиенте (JS/WASM). Пока классика. `BotConfig`: `variantId`, `isEnabled`, `engine`, `level`, `updatedAt`. Админ может включить для других вариантов. Партии — вне рейтинга.

---

# 24. Админка

Все действия — `admin`/`moderator` по правам. **Audit log отсутствует.**

## 24.1. Настройки сайта
Название, описание, лого, maintenance, регистрация, локаль.

## 24.2. Пользователи
Поиск/фильтры, бан/разбан, блокировки, смена роли (только admin), ручная корректировка рейтинга, сессии, отпускной баланс.

## 24.3. Партии — расширенные права admin

- **Просмотр любой партии** (включая Dark Chess — полностью).
- **Правка FEN / gameData / таймеров** с валидацией модуля.
- **Просмотр полной нотации** (для Dark Chess — все ходы обоих).
- **Откат к ходу N** (восстановление из снапшота + доигрывание).
- **Вставка хода** (`admin_override: true`).
- **Удаление последнего хода** (= откат на 1).
- **Принудительный результат** (`1-0`/`0-1`/`0.5-0.5`, `resultReason`).
- **Правка результата завершённой партии** — с **откатом рейтингов** через `rating_snapshots`.
- **Принудительная сдача** за игрока.
- **Пауза/возобновление таймеров**, добавление/убавление времени.
- **Перезапуск партии** — старая попытка в `game_history`, новая с теми же параметрами, рейтинги откатываются, стендинги пересчитываются.
- **Удаление партии** — только без привязки к турниру/матчу.

**REST:** `GET/PATCH /api/admin/games/:id`, `POST /api/admin/games/:id/{force-result|rollback|insert-move|restart|pause|resume}`, `DELETE /api/admin/games/:id`.

## 24.4. Индивидуальные турниры — расширенные права admin

- **Создание/редактирование** по типам (перманентный / именной / ЧП / Олимпиада / круговой / Battle Random Setup).
- При создании playoff-типов — участники: степень двойки, мин. 8.
- **Правка после старта запрещена** — только через перезапуск.
- **Управление участниками**: снятие, добавление, дисквалификация.
- **Корректировка пар и результатов** (через права на партии).
- **Пересоздание пары** (аннулирование, создание новой). **Пересчёт стендингов.**
- **Принудительное завершение партии** (см. 24.3).
- **Принудительное завершение этапа** (все незавершённые → `no_show`/`timeout`, стендинги пересчитываются).
- **Принудительное завершение турнира** — все партии завершаются, турнир `finished`, подиум (сервер считает по стендингам, **админ может переопределить**), рейтинги начисляются.
- **Перезапуск этапа** — аннулирование партий этапа, **откат рейтингов** за этап, пересоздание пар, турнир возвращается в «этап идёт».
- **Перезапуск всего турнира** — старая попытка архивируется в `tournament_history`, новая создаётся, **откат рейтингов** за прошлую попытку.
- **Экспорт** CSV/JSON (стендинги, пары, результаты, подиум).
- **Управление календарём именных** (CRUD + загрузка картинок `ima` 250×250 PNG).

**REST:** `GET/POST/PATCH/DELETE /api/admin/tournaments`, `POST /api/admin/tournaments/:id/{force-finish|restart-stage|restart}`, `POST /api/admin/tournaments/:id/pairs/:pairId/override-result`, `GET /api/admin/tournaments/:id/export`, `GET/POST/PATCH/DELETE /api/admin/named-tournaments-calendar`, `POST /api/admin/named-tournaments-calendar/:imid/icon`.

## 24.5. Командные турниры и матчи — расширенные права admin

- **Командные турниры**: создание/редактирование, объявления, управление регистрациями, правка составов за капитанов, отмена замены запасным, перезапуск этапа/турнира с откатом рейтингов (команда + игроки), принудительное завершение (с учётом командного зачёта 1/0/0,5), экспорт.
- **Командные матчи**: правка параметров до принятия, правка составов за капитанов, принудительное завершение партий/досок/матча, перезапуск матча (аннулирование всех партий, откат рейтингов, пересоздание), перезапуск отдельной доски.

**REST:** `PATCH /api/admin/team-matches/:id`, `POST /api/admin/team-matches/:id/{lineups|force-finish|restart}`, `POST /api/admin/team-matches/:id/boards/:boardNumber/restart`, `POST /api/admin/team-tournaments/:id/{lineups|force-finish|restart-stage|restart}`, `POST /api/admin/team-tournaments/:id/substitutions/:subId/cancel`.

## 24.6. Команды
Просмотр, редактирование, роспуск, смена капитана, корректировка рейтинга.

## 24.7. Варианты и модули
Список, вкл/выкл, sandbox, deprecate, загрузка модулей, reload, capabilities, board size, piece set.

## 24.8. КВ
CRUD, назначение турнирам/вызовам, `category_override`.

## 24.9. Контент
Статьи, help, модерация библиотеки расстановок.

## 24.10. Новости
CRUD.

## 24.11. Боты
Вкл/выкл, уровни.

## 24.12. Уведомления
Очередь, повторная отправка.

## 24.13. Иконки турниров
Назначение FontAwesome-иконок типам турниров, загрузка PNG 250×250 для именных.

---

# 25. REST API — обзор

| Группа | Эндпоинты |
|---|---|
| Auth | `POST /api/auth/{register|login|refresh|logout|forgot|reset}`, `GET /api/auth/oauth/{yandex|google}` + callback |
| Users | `GET /api/users/me`, `PATCH /api/users/me`, `GET /api/users/:id`, `GET /api/users/:id/{stats|ratings|setups}` |
| Leaderboards | `GET /api/leaderboards/:variantId` |
| Vacations | `GET /api/vacations/me`, `POST /api/vacations`, `DELETE /api/vacations/:id` |
| Time controls | `GET /api/time-controls` |
| Variants | `GET /api/variants`, `GET /api/variants/:id` |
| Games | `GET /api/games/:id`, `GET /api/games/:id/moves`, `POST /api/games/:id/{series|resign|draw|setup}` |
| Setups | `POST /api/setups`, `GET /api/setups/:id`, `GET /api/setups/me`, `POST/DELETE /api/setups/:id/favorite`, `GET /api/setups/:id/stats` |
| Challenges | `GET/POST /api/challenges/games`, `POST /api/challenges/games/:id/accept`, `DELETE /api/challenges/games/:id`; аналогично matches |
| Matches | `GET /api/matches/:id`, `GET /api/matches/:id/games` |
| Tournaments | `GET /api/tournaments`, `GET /api/tournaments/:id`, `POST /api/tournaments/:id/register`, `DELETE`, `GET /:id/{standings|pairs|bracket|podium|export}` |
| Named | `GET /api/named-tournaments`, `GET /api/named-tournaments/:imid` |
| Teams | `GET/POST /api/teams`, `GET/PATCH /api/teams/:id`, `POST/DELETE /api/teams/:id/members`, `GET /api/teams/:id/{matches|tournaments|ratings}` |
| Team matches | `POST /api/team-matches`, `POST /api/team-matches/:id/accept`, `POST /api/team-matches/:id/lineups`, `GET /api/team-matches`, `GET /api/team-matches/:id` |
| Team tournaments | `GET /api/team-tournaments`, `GET /api/team-tournaments/:id`, `POST /api/team-tournaments/:id/register`, `POST /api/team-tournaments/:id/lineup`, `GET /api/team-tournaments/:id/standings` |
| Messages | `GET /api/messages`, `POST /api/messages`, `PATCH /api/messages/:id/read` |
| Blacklist | `GET/POST /api/blacklist`, `DELETE /api/blacklist/:userId` |
| Notifications | `GET /api/notifications`, `PATCH /api/notifications/:id/read`, `PATCH /api/notifications/read-all` |
| Chat | `GET /api/chats`, `GET /api/chats/:id/messages`, `POST /api/chats/:id/messages`, `POST /api/chats/game/:gameId`, `POST /api/chats/team/:teamId` |
| Forum | `GET /api/forum/sections`, `GET /api/forum/sections/:id/topics`, `GET /api/forum/topics/:id`, `POST /api/forum/topics`, `POST /api/forum/topics/:id/posts`, `PATCH/DELETE`, `POST /api/forum/upload` |
| News | `GET /api/news` |
| Admin | `/api/admin/*` (см. 24) |
| Health | `GET /api/health` |

---

# 26. WebSocket

## 26.1. Подключение
`/ws`. JWT в `handshake.auth.token` или `Authorization: Bearer`. Гость — без auth (только `chat:global`). После подключения — `hello`.

## 26.2. Комнаты
`game:<id>`, `chat:global`, `chat:team:<id>`, `tournament:<id>`, `team-match:<id>`, `team-tournament:<id>`, `user:<id>`, `notifications:<id>`.

## 26.3. Клиент → сервер
`ping`, `game:join/leave/move/series/skip/setup/resign/draw`, `chat:join/leave/message.send/edit/delete/reaction.add/remove/typing`, `tournament:join/leave`, `team-match:join/leave`, `team-tournament:join/leave`.

## 26.4. Сервер → клиент
`hello`, `pong`, `game.full/state/series/finished/error`, `chat.message.new/edited/deleted`, `chat.reaction.added/removed`, `chat.typing`, `notification.new`, `challenge.accepted/cancelled`, `match.created`, `team-match.created/accepted/lineups_updated/finished`, `team-tournament.registration.opened/closed/started/stage_finished/finished/cancelled`, `tournament.registration.opened/closed`, `tournament.started/pair.created/finished/cancelled/stage_restarted/restarted/force_finished`, `admin.game.*`, `admin.match.*`, `admin.team-match.*`, `server.maintenance`.

## 26.5. Fog of War
`getVisibleState` per-player. Скрытые поля никогда не уходят. Нотация на клиенте — только свои ходы; ходы соперника — только факт.

---

# 27. Планировщик

| Задача | Периодичность |
|---|---|
| Сброс отпусков | 1 января |
| Открытие записи именных (за 7 дней) | ежедневно |
| Старт именных (при наборе 7) | ежедневно + повтор |
| ЧП (1 апр/июл/окт/янв) | ежеквартально |
| Олимпиада (1 дек) | ежегодно |
| Перманентные (автостарт, min 8) | по настройке |
| Таймауты вызовов | каждые N минут |
| Автоактивация отпусков | ежедневно |
| Завершение зависших партий | ежедневно + каждые 5 минут |
| Таймауты расстановки (-2) | каждую минуту |
| Очистка токенов/сессий | ежедневно |
| Командные турниры: старт/продление/отмена | ежедневно |
| Командные матчи: автостарт по дате | ежедневно + каждые 15 минут |

Все задачи идемпотентны через BullMQ job IDs.

---

# 28. Безопасность

JWT + refresh, bcrypt (12). Helmet, JSON Schema, `sanitize-html`, rate limiting. CORS white-list. Модули — только admin, валидация, без FS/network. Maintenance не блокирует admin/health. Админка: `ADMIN_ENABLED` + `ADMIN_IP_WHITELIST`.

---

# 29. Нефункциональные требования

Синхронизация ходов < 200 мс. 100–500 одновременных игроков. Горизонтальное масштабирование (несколько Node.js, sticky по `game_id`, Redis pub/sub). Индексы на частых запросах. Кэш рейтингов, лидербордов, статистики. Изоляция ошибок модулей.

---

# 30. Клиент (Vue 3)

## 30.1. Стек
Vue 3 + Vite + Pinia + Vue Router. FontAwesome 7.3 Pro, KindEditor — локально. Без CDN.

## 30.2. Дизайн
Адаптивный. Две темы (`light|dark`). Фиксированная панель меню. «Бутерброд», лого, аватар с dropdown (войти/регистрация/восстановление — модалки; ЛК/настройки/статистика/выход). Основное меню — горизонталь с dropdown; для гаджетов — offcanvas.

**Главная**: таблица вызовов (одна кнопка, таб выбора вида), бегущая строка новостей (≤7 дней), быстрый старт (bullet/blitz/rapid/classic), лидерборды, текущие турниры, ближайшие именные (с картинками `ima` и tooltip).

## 30.3. Структура
```
client/src/
├── main.js, App.vue
├── router/, stores/ (auth, user, games, chat, notifications, theme)
├── api/, ws/
├── components/ (layout, board, game, challenges, teams, tournaments, chat, forum, ui)
├── views/ (Home, Game, Profile, Team, Tournament, NamedTournament, TeamMatch, TeamTournament, Forum, Chat, Messages, Settings, Admin)
├── variants/
└── assets/
```

## 30.4. Доска
SVG. Любые размеры и наборы фигур. Клиентская валидация для подсветки, серверная — финальная. Подсветка: последний ход, выбранная, легальные, шах, мат. Drag & drop + клик. Нотация, таймеры. Карман (крэзи), кубик (BoneChess), серия (Progressive), туман (Dark Chess). Кнопки «Да»/«Нет»/«Пропустить» по контексту.

## 30.5. Клиентские модули вариантов
Vue-плагин. Регистрирует компоненты, подсветку, особые кнопки, стили. Загружается по `GET /api/variants`.

## 30.6. Страницы
- **Главная**, **Игра**, **Профиль**, **Команда** (табы «Матчи», «Турниры»), **Индивидуальные турниры** (с иконками типа), **Именные** (календарь с картинками `ima` 250×250 PNG, tooltip при наведении), **Командные турниры**, **Командные матчи**, **Форум**, **Чат** (общий/командный/партии), **ЛС**, **Настройки**, **Админка** (`/admin`).
- **Список турниров**: иконки типов (18.12), фильтры, табы.

## 30.7. Offcanvas
Меню, новости, общий чат, уведомления. Чисто клиентская логика.

## 30.8. Уведомления
Колокольчик, WS `notifications:<id>`, счётчик, dropdown.

---

# 31. Структура проекта

```
crazy-chess/
├── package.json, pnpm-workspace.yaml, .env
├── prisma/schema.prisma
├── server/src/ (config, auth, users, teams, games, variants, tournaments, named-tournaments, team-tournaments, team-matches, challenges, matches, setups, chat, messages, forum, notifications, news, time-controls, vacations, blacklist, bots, admin, jobs, ws)
├── server/modules/variants/ (classic, chess960, battle, crazyhouse, crazybattle, crazy960, magicchess, suicide, battlesuicide, bonechess, bt-bonechess, progressive, bt-progressive, r-progressive, darkchess)
├── client/ (см. 30.3)
├── static/ (vendor/fontawesome-pro, vendor/kindeditor, modules, assets, icons/named)
└── uploads/ (forum, avatars)
```

---

# 32. Развёртывание (без Docker, systemd)

| Сервис | systemd unit |
|---|---|
| Nginx | `nginx.service` |
| PostgreSQL | `postgresql.service` |
| Redis | `redis-server.service` |
| Node.js | `crazy-chess.service` |
| BullMQ | `crazy-chess-worker.service` |

Nginx: TLS, HTTP/2, `/static/`, `/uploads/`, прокси `/api/` и `/ws/`. Логи — journald. Бэкапы `pg_dump` по cron. Деплой: git pull → pnpm install → pnpm build:client → prisma migrate deploy → systemctl reload crazy-chess.

---

# 33. Этапы разработки

1. Инфраструктура (PG `chess_n`, Redis, Nginx, Fastify, Prisma, health, systemd).
2. Auth + OAuth.
3. Роли, пользователи, настройки, maintenance, новости.
4. Модульная система (реестр, загрузка, reload, Classic + Chess960).
5. Партии, WS, таймеры, рейтинг (с `rating_snapshots`).
6. Вызовы, матчи, быстрый старт, автостарт, гостевые.
7. Все варианты (Battle, CrazyHouse, CrazyBattle, Crazy960, MagicChess, Suicide, BattleSuicide, BoneChess, BT-BoneChess, Progressive, BT-Progressive, R-Progressive, Dark Chess).
8. Индивидуальные турниры (перманентные, именные с календарём и картинками, ЧП, Олимпиада, круговые, Battle Random Setup) + иконки типов + планировщик.
9. Команды, командные матчи.
10. Командные турниры.
11. Админские права по партиям/матчам/турнирам (правка, откат, перезапуск, force-finish).
12. Чат (общий/командный/партии, ЛС).
13. Форум (KindEditor, sharp).
14. Уведомления, ЧС.
15. Админка (полная).
16. Библиотека расстановок + статистика (для Battle Random Setup).
17. Боты/Stockfish + BotConfig.
18. Клиент: доска, модули, страницы, темы, адаптив, offcanvas, иконки турниров, tooltip картинок именных.
19. Hardening, e2e, нагрузочное.
20. Прод.

---

# Приложение A. Таблицы БД

`users`, `site_settings`, `ratings`, `rating_snapshots`, `vacations`, `vacation_balances`, `time_controls`, `variant_modules`, `games`, `game_snapshots`, `game_history`, `setups`, `user_favorite_setups`, `game_setups`, `challenge_games`, `challenge_matches`, `matches`, `tournaments`, `tournament_history`, `tournament_registrations`, `tournament_pairs`, `tournament_standings`, `tournament_placements`, `named_tournaments_calendar`, `teams`, `team_members`, `team_ratings`, `team_matches`, `team_match_lineups`, `team_match_games`, `team_tournaments`, `team_tournament_registrations`, `team_tournament_lineups`, `team_tournament_standings`, `chats`, `chat_members`, `chat_messages`, `message_reactions`, `personal_messages`, `forum_sections`, `forum_topics`, `forum_posts`, `forum_attachments`, `notifications`, `blacklist`, `bot_configs`, `news`.

**Без** `admin_audit_log`.

---

# Приложение B. КВ — полный каталог

**27 записей** (ID 1, 2, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29).

| Категория | ID |
|---|---|
| Пуля | 25, 27, 28 |
| Блиц | 26, 29, 10, 17 |
| Рапид | 18, 11, 12 |
| Классика | 8, 9 |
| Переписка fixed | 23, 24, 6, 7, 5 |
| Переписка Fischer | 13, 14, 16, 15 |
| Переписка per-move | 1, 2 |
| Контроль на ход | 19, 20, 21, 22 |

Ключевые: 13 (3+1=4), 14 (3д+2ч), 25 (1 мин), 28 (2 мин), 10 (5 мин). `comment` — отображаемое имя; расчёты — по `kv_time/addition/t_max`.

---

# Приложение C. WS-события

**Комнаты:** `game:<id>`, `chat:global`, `chat:team:<id>`, `tournament:<id>`, `team-match:<id>`, `team-tournament:<id>`, `user:<id>`, `notifications:<id>`.

**Сервер → клиент:** `hello`, `pong`, `game.full/state/series/finished/error`, `chat.message.new/edited/deleted`, `chat.reaction.added/removed`, `chat.typing`, `notification.new`, `challenge.accepted/cancelled`, `match.created`, `team-match.created/accepted/lineups_updated/finished`, `team-tournament.registration.opened/closed/started/stage_finished/finished/cancelled`, `tournament.registration.opened/closed`, `tournament.started/pair.created/finished/cancelled/stage_restarted/restarted/force_finished`, `admin.game.updated/restarted/finished`, `admin.match.updated/restarted/finished`, `admin.team-match.updated/restarted/finished/lineups_updated`, `server.maintenance`.

**Клиент → сервер:** `ping`, `game:join/leave/move/series/skip/setup/resign/draw`, `chat:join/leave/message.send/edit/delete/reaction.add/remove/typing`, `tournament:join/leave`, `team-match:join/leave`, `team-tournament:join/leave`.

---

# Приложение D. Сводная таблица вариантов

| Вариант | Slug | Карман | Расстановка | Кубик | Серии | Туман | Цель | Особое |
|---|---|---|---|---|---|---|---|---|
| Classic | `classic` | — | — | — | — | — | мат | — |
| Chess960 | `chess960` | — | случайная | — | — | — | мат | 960 |
| Battle | `battle` | — | да | — | — | — | мат | сохранённые/избранные |
| CrazyHouse | `crazyhouse` | да | — | — | — | — | мат | `h6=B` |
| CrazyBattle | `crazybattle` | да | да | — | — | — | мат | Battle + CrazyHouse |
| Crazy960 | `crazy960` | да | случайная | — | — | — | мат | 960 + CrazyHouse |
| MagicChess | `magicchess` | — | — | — | — | — | мат | превращения по вертикалям (FEN) |
| Suicide | `suicide` | — | — | — | — | — | проиграть | `=K` |
| BattleSuicide | `battlesuicide` | — | да | — | — | — | проиграть | Battle + Suicide |
| BoneChess | `bonechess` | — | — | да | — | — | взять короля | «Да/Нет/Пропустить», `N-`, `dice` |
| BT-BoneChess | `bt-bonechess` | — | да | да | — | — | взять короля | Battle + BoneChess, `N-` |
| Progressive | `progressive` | — | — | — | да | — | мат | серия целиком, `{ep}` |
| BT-Progressive | `bt-progressive` | — | да | — | да | — | мат | Battle + Progressive |
| R-Progressive | `r-progressive` | — | случайная | — | да | — | мат | 960 + Progressive |
| Dark Chess | `darkchess` | — | — | — | — | да | взять короля | ходы соперника скрыты |

---

# Приложение E. Формат `games.moves`

**Классические / 960 / Battle / MagicChess / Suicide / BattleSuicide / Dark Chess:**
```json
[{ "san": "e2-e4" }, { "san": "e7-e5" }, { "san": "Ng1-f3" }]
```

**Крэзи:**
```json
[{ "san": "e2-e4" }, { "san": "h6=B" }, { "san": "h6=B+" }]
```

**BoneChess / BT-BoneChess:**
```json
[
  { "san": "e2-e4", "dice": "p", "from": "e2", "to": "e4", "skipped": false },
  { "san": "Ng8-f6", "dice": "n", "from": "g8", "to": "f6", "skipped": false },
  { "san": "N-", "dice": "n", "from": null, "to": null, "skipped": true }
]
```

**Progressive:**
```json
[
  { "moveNumber": 1, "series": ["e2-e4"] },
  { "moveNumber": 2, "series": ["e7-e5", "Ng8-f6"] },
  { "moveNumber": 3, "series": ["e5xd6"], "ep": "d6" }
]
```

---

# Приложение F. Матрица «тип турнира → формат → КВ → участники → периодичность»

| Тип | Формат | КВ | Участники | Периодичность |
|---|---|---|---|---|
| **Перманентный** | плей-офф | KV 13 или KV 14 | степень двойки, min 8 | автостарт, 2 типа постоянно |
| **Именной** | швейцарка | KV 13 | min 7 | по календарю (33 записи) |
| **ЧП** | плей-офф | KV 13 | по умолч. 16, степень двойки, min 8 | 1 апр/июл/окт/янв |
| **Олимпиада** | плей-офф | KV 13 | по умолч. 16, степень двойки, min 8 | 1 декабря |
| **Круговой standalone** | круговой | KV 13 | min 5 | вручную админом |
| **Battle Random Setup** | плей-офф/швейцарка/круговой | KV 13 | по формату | вручную админом |
| **Командный** | круговой поэтапный | из комбобокса (по умолч. KV 13) | мин. 4 команды | вручную админом |

---

# Приложение G. Календарь именных турниров

33 записи с полями `imid`, `nam`, `dt`, `ima`. `ima` — номер картинки (например, `"3465"`), файл `/static/icons/named/3465.png`, **250×250 PNG**, открывается **при наведении мышки** (tooltip) на иконку/превью турнира. Админ управляет календарём через `GET/POST/PATCH/DELETE /api/admin/named-tournaments-calendar` и загружает картинки через `POST /api/admin/named-tournaments-calendar/:imid/icon`. Публично — `GET /api/named-tournaments`.

---

# Приложение H. Иконки типов турниров

| Тип | Иконка (по умолчанию) | Настройка |
|---|---|---|
| Перманентный | `fa-infinity` | admin |
| Именной | картинка `ima` из календаря (250×250 PNG, tooltip) | per-record |
| ЧП | `fa-trophy` | admin |
| Олимпиада | `fa-medal` | admin |
| Круговой | `fa-arrows-rotate` | admin |
| Battle Random Setup | `fa-shuffle` | admin |
| Командный | `fa-users` | admin |

Отображаются в списке турниров и на странице турнира. Кастомные картинки для именных — из `/static/icons/named/`.

---

**Конец ТЗ.**

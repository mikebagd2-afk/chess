# ТЕХНИЧЕСКОЕ ЗАДАНИЕ
## Crazy Chess 2.0 — полная платформа (сервер + клиент)

**Статус:** проект с нуля. Финальная версия.
**Область:** монолитный сервер (REST + WebSocket + игровое ядро + админка) + клиентское SPA.
**Источник истины:** данный документ.

---

# 1. Общие сведения

## 1.1. Назначение
Онлайн-платформа шахмат с поддержкой классических и нестандартных вариантов. Сервер отдаёт REST API, WebSocket, игровую логику, админ-API и статику. Клиент — SPA, отдаётся с того же Nginx.

## 1.2. Принципы
- **Монолит**: REST и WebSocket в одном Node.js-процессе.
- **API-first**: OpenAPI 3.1 фиксируется до реализации.
- **Модульность вариантов**: JS-модули; ядро не знает правил.
- **Всё управление — через админку**.
- **Всё локально, без CDN**: FontAwesome 7.3 Pro, KindEditor, шрифты, JS-библиотеки.
- **БД `chess_n`** (конфиг через `.env`).
- **Без Docker**: systemd units.
- **Роли**: `guest` (не в БД), `player`, `moderator`, `admin`.
- **Audit log отсутствует.**
- **Название сайта** — из `site_settings.site_name`.
- **Режим обслуживания** — из админки.
- **Любые размеры доски и наборы фигур** — в составе модуля.
- **Максимально расширяемая админка.**
- **Новые виды шахмат — загрузкой модулей из админки.**

---

# 2. Технологический стек

| Компонент | Решение |
|---|---|
| Runtime | Node.js 24 LTS |
| Пакетный менеджер | pnpm |
| HTTP-фреймворк | Fastify 5.x |
| WebSocket | `@fastify/websocket` |
| ORM | Prisma 6.x |
| БД | PostgreSQL 18, `chess_n` |
| Кэш/сессии/очереди/pub-sub | Redis |
| Правила | `chess.js` + модули |
| Валидация | JSON Schema + zod |
| OpenAPI | `@fastify/swagger` |
| Планировщик | `node-cron` + BullMQ |
| Auth | JWT + refresh, bcrypt (cost 12) |
| OAuth | Yandex ID, Google (флаги) |
| Изображения | `sharp` |
| Защита | `@fastify/helmet`, `@fastify/rate-limit`, `sanitize-html` |
| Статика | Nginx из `/static/` |
| Клиент | Vue 3 + Vite + Pinia + Vue Router |
| Иконки | FontAwesome 7.3 Pro, локально |
| Редактор форума | KindEditor, локально |
| Развёртывание | systemd |

## 2.1. `.env`
```env
NODE_ENV=production
PORT=3000
DB_HOST=127.0.0.1
DB_PORT=5432
DB_NAME=chess_n
DB_USER=chess_user
DB_PASSWORD=***
DATABASE_URL=postgresql://${DB_USER}:${DB_PASSWORD}@${DB_HOST}:${DB_PORT}/${DB_NAME}?schema=public
REDIS_URL=redis://127.0.0.1:6379
JWT_ACCESS_SECRET=***
JWT_REFRESH_SECRET=***
JWT_ACCESS_TTL=15m
JWT_REFRESH_TTL=30d
OAUTH_YANDEX_ENABLED=false
OAUTH_YANDEX_CLIENT_ID=***
OAUTH_YANDEX_CLIENT_SECRET=***
OAUTH_GOOGLE_ENABLED=false
OAUTH_GOOGLE_CLIENT_ID=***
OAUTH_GOOGLE_CLIENT_SECRET=***
ADMIN_ENABLED=true
ADMIN_IP_WHITELIST=127.0.0.1,10.0.0.0/8
SITE_DEFAULT_NAME=Crazy Chess
STATIC_ROOT=/var/www/crazy-chess/static
UPLOADS_ROOT=/var/www/crazy-chess/uploads
MODULES_ROOT=/opt/crazy-chess/modules
```

---

# 3. Роли и доступ

| Роль | В БД | Права |
|---|---|---|
| **guest** | нет | Публичные read-only. Гостевые вызовы. Чтение `chat:global`. Просмотр турниров/матчей/форума/профилей. |
| **player** | да | Всё как guest + игра, рейтинговые вызовы, матчи, турниры, чат, форум, ЛС, ЧС, команды, настройки. Может принять гостевой вызов (unrated). |
| **moderator** | да | Всё как player + модерация чата/форума (скрытие/удаление сообщений и постов, закрытие/закрепление тем). |
| **admin** | да | Полный доступ: пользователи, роли, баны, сессии, партии (правка/перезапуск/force-result), турниры (индивидуальные и командные, правка/перезапуск этапов/force-finish), матчи (индивидуальные и командные, правка/перезапуск), варианты/модули, КВ, контент, новости, боты, настройки, maintenance, команды, календарь именных. |

**Ограничения:** `moderator` не может менять роли, банить, управлять вариантами/турнирами/КВ/настройками/командами/партиями/матчами. Смена роли — только `admin`. JWT содержит роль; после смены — повторный вход. Для админки — сверка с БД раз в N минут.

---

# 4. Пользователи и аутентификация

## 4.1. `User`
`id`, `login`, `email`, `password_hash`, `role`, `full_name`, `country`, `city`, `slogan`, `avatar_path`, `status` (`active|banned|blocked`), `ban_until`, `ban_reason`, `created_at`, `last_seen_at`, `settings JSONB` (`theme`, `board_theme`, `piece_set`, `notifications`, `locale`).

## 4.2. Auth
`POST /api/auth/{register|login|refresh|logout|forgot|reset}`. OAuth: `GET /api/auth/oauth/{yandex|google}` + `/callback`. OAuth включается флагами; выключен — 404.

## 4.3. Сессии
Refresh в Redis: `refresh:<userId>:<jti>`. Админ видит активные сессии и разлогинивает. Access `jti` — blacklist при logout.

## 4.4. Гость
Временный guest-id в Redis (`guest:<uuid>`, TTL 24 ч). Читает общий чат (WS без auth). Создаёт/принимает гостевые вызовы. В турнирах не участвует, в ЛС/форуме/командах — нет.

---

# 5. Настройки сайта, режим обслуживания, новости

## 5.1. `site_settings` (singleton)
`site_name`, `site_description`, `logo_path`, `maintenance_mode`, `maintenance_message`, `registration_open`, `default_locale`, `updated_at`, `updated_by`.

## 5.2. Режим обслуживания
Публичные REST → `503` с `maintenance_message`. Админ/health доступны. Новые WS отклоняются, активные получают `server.maintenance`.

## 5.3. Новости
`news`: `id`, `title`, `body`, `author_id`, `published_at`, `is_active`. Публично `GET /api/news`. На главной — бегущая строка (≤7 дней) под фиксированной панелью.

---

# 6. Модульная система вариантов

## 6.1. Manifest (`module.json`)
```json
{
  "id": "classic",
  "version": "1.0.0",
  "name": "Классические шахматы",
  "board": { "width": 8, "height": 8 },
  "pieces": "standard",
  "capabilities": [],
  "entry": "index.js"
}
```

`pieces`: `standard` | `capablanca` | `custom`.
**Capabilities:** `hasReserve`, `hasSetupPhase`, `hasRandomSetup`, `hasProgressiveSeries`, `hasDice`, `hasMagicSquares`, `suicideWinCondition`, `fogOfWar`.

## 6.2. Интерфейс `VariantRules`
```ts
export interface VariantRules {
  readonly id: string;
  readonly version: string;
  readonly board: { width: number; height: number };
  readonly capabilities: ReadonlyArray<VariantCapability>;
  initialState(config: VariantConfig): VariantState;
  legalMoves(state: VariantState): Move[];
  applyMove(state: VariantState, move: Move): VariantState;
  applySeries?(state: VariantState, moves: Move[]): VariantState;
  isGameOver(state: VariantState): GameOver | null;
  getVisibleState(state: VariantState, playerColor: 'w'|'b'): VariantState;
  validateSetup?(setup: unknown, color: 'w'|'b'): boolean;
  dataSchema: ZodType<VariantData>;
}
```

## 6.3. Клиентский модуль
`client/index.js` (Vue-плагин: подсветка, панели, кнопки) + `client/style.css`. Собирается в `/static/modules/<slug>/`.

## 6.4. `variant_modules`
`id`, `isEnabled`, `isSandbox`, `status`, `displayName`, `description`, `icon`, `sortOrder`, `version`, `baseVariantId`, `allowedTimeControls Json?`, `capabilities Json`, `boardWidth`, `boardHeight`, `pieceSet`, `manifest Json`, `createdAt`, `updatedAt`.

## 6.5. Загрузка / reload
`POST /api/admin/variants/upload` (zip + manifest, валидация: id, semver, интерфейс, capabilities whitelist, без native, ≤10 MB). Атомарная распаковка. `POST /api/admin/variants/reload` — Redis `variants:reload`. `POST /api/admin/variants/:id/{enable|disable|sandbox|deprecate}`. **Pinned версии** (`variantVersion` в партии).

---

# 7. Варианты и правила

## 7.1. Classic
Стандартные правила. `chess.js`.

## 7.2. Chess960
Случайная расстановка (слоны разных цветов, король между ладьями). Рокировка по 960.

## 7.3. Battle
- **Фаза -2**: расстановка на своих четырёх горизонталях.
- Много сохранённых вариантов; при старте — новая / своя / из «избранных» (свои + чужие).
- Новая расстановка скрыта, пока не «засвечена» в партии.
- **Просрочка**: проигрывает не расставившийся; оба — ничья.

## 7.4. CrazyHouse
Классические ходы. Взятые → карман. Выставление по 7.16.

## 7.5. CrazyBattle
Battle + CrazyHouse.

## 7.6. Crazy960
Chess960 + CrazyHouse. Превращённая пешка при немедленном взятии → пешка в карман; позже — превращённая фигура.

## 7.7. MagicChess
- Заколдованные вертикали: a/h→ладья, b/g→конь, c/f→слон (кроме пешки, ферзя, короля). При уходе — превращение заново.
- Пешка на последней: a/h→R, b/g→N, c/f→B, d/e→любая на выбор.
- Рокировка: ладья не превращается. Цель — мат.
- Нотация обычная, превращение в FEN.

## 7.8. Suicide
Цель — проиграть. Взятия обязательны. Нет шаха/мата/рокировки/взятия на проходе. Превращение в любую фигуру, включая короля (`=K`).

## 7.9. BattleSuicide
Battle + Suicide.

## 7.10. BoneChess
- Кубик. Первые 4 полухода — конь/пешка. Ход только выпавшей фигурой, иначе пропуск.
- Рокировок/шаха/мата/пата нет. Цель — взять короля.
- Превращение и взятие на проходе — классические. Король может идти на атакованное поле.
- Кнопки: «Да» / «Нет» / «Пропустить».
- Нотация хода — полная. Пропуск — `N-` (`P-`, `N-`, `B-`, `R-`, `Q-`, `K-`).
- В БД: `{ san, dice, from, to, skipped }`.

## 7.11. BT-BoneChess
Battle + BoneChess. Кармана нет. Всё как в 7.10 + фаза -2.

## 7.12. Progressive
- Серии 1, 2, 3… Шах — только последним ходом серии.
- Прогрессивный мат: если уйти от шаха можно только шахом в ответ — проигрыш.
- Взятие на проходе — только в следующей серии соперника; в нотации `e5xd6` без `e.p.`, факт — `{ep: 'd6'}`.
- Пат — ничья. 10 серий подряд без ходов пешкой (суммарно) — ничья.
- Отправка — только целиком по «Да». «Нет» — отмена последнего хода серии.
- Формат `games.moves`: `[{moveNumber, series: [...], ep?}]`. Невалидная серия — `400`, отклоняется целиком.

## 7.13. BT-Progressive
Battle + Progressive.

## 7.14. R-Progressive
Chess960 + Progressive.

## 7.15. Dark Chess
- Туман войны. Цель — взять короля. Шаха/мата нет. Рокировка из-под шаха. Взятие на проходе — есть.
- `getVisibleState` фильтрует. Скрытые поля никогда не уходят.
- **Нотация на клиенте во время партии**: только свои ходы; ходы соперника — только факт «сделал ход». Полная нотация — после завершения.

## 7.16. Общие правила крэзи
К `crazyhouse`, `crazybattle`, `crazy960` + любым с `hasReserve: true` (BT-BoneChess — **нет**):
1. Пешку нельзя на 1/8.
2. С шахом — можно.
3. С матом — нельзя (мат = нет закрытия ни с доски, ни из кармана).
4. Нотация: `h6=B`, `h6=B+`. `h6=B#` невозможен.

---

# 8. Состояния партии

| Состояние | Описание |
|---|---|
| **-2** | Расстановка (Battle-варианты). 1 мин (bullet/blitz/rapid) / 2 суток (длинные КВ). Проигрывает не расставившийся; оба — ничья. |
| **-1** | Игра. |
| **0** | Победа чёрных. |
| **0.5** | Ничья. |
| **1** | Победа белых. |

---

# 9. Нотация (полная, LAN)

## 9.1. Общий формат
`Nb1-c3`, `Bf1-c4`, `Ra1-a4`, `Qd1-h5`, `Ke1-e2`, `e2-e4`, `Nb1xc3`, `e4xd5`, `e7-e8=Q/R/N/B/K`, `+`, `#`, `O-O`, `O-O-O`, `e5xd6` (без `e.p.`).

## 9.2. Крэзи
`h6=B`, `h6=B+`. `h6=B#` — нет.

## 9.3. BoneChess / BT-BoneChess
Ход — полная нотация. Пропуск — `N-`. В БД: `{ san, dice, from, to, skipped }`.

## 9.4. Progressive
`[{moveNumber: 1, series: ['e2-e4']}, ...]`. При взятии на проходе: `{moveNumber, series: [...], ep: 'd6'}`.

## 9.5. MagicChess
Обычная нотация; превращение — в FEN. Превращение пешки — `e7-e8=R/N/B/Q`.

## 9.6. Dark Chess
На клиенте во время партии — только свои ходы.

## 9.7. Battle-расстановка
FEN в `gameData` / `setups`.

## 9.8. Кнопки
| Вариант | Кнопки |
|---|---|
| Classic, 960, Battle, Magic, Suicide, BattleSuicide, Dark, CrazyHouse, CrazyBattle, Crazy960 | «Да» / «Нет» |
| Progressive, BT-Progressive, R-Progressive | «Да» / «Нет» (серия целиком) |
| BoneChess, BT-BoneChess | «Да» / «Нет» / «Пропустить» |

---

# 10. Партии

## 10.1. `Game`
`id`, `variantId`, `variantVersion`, `timeControlId`, `whiteId`, `blackId`, `whiteGuestId`, `blackGuestId`, `state`, `currentFen`, `gameData JSONB`, `moves JSONB`, `clockWhiteMs`, `clockBlackMs`, `lastMoveAt`, `setupDeadlineAt`, `ratingWhiteStart`, `ratingBlackStart`, `ratingDeltaWhite`, `ratingDeltaBlack`, `resultReason`, `tournamentId`, `teamMatchId`, `matchId`, `isSandbox`, `isRated`, `createdAt`, `finishedAt`.

## 10.2. Хранение
`games.moves` JSONB — массив ходов/серий. `game_snapshots` каждые 50 ходов. Hot/cold: Redis `game:{id}` — кэш; PG — истина.

## 10.3. Таймеры
Серверные. В PG: `clockWhiteMs`, `clockBlackMs`, `lastMoveAt`. Планировщик раз в N минут → `timeout`. Фаза -2 — `setupDeadlineAt`.

## 10.4. Ошибки
`400 variant_data_corrupt`, `409 game_finished`, `403 not_your_turn`.

---

# 11. Рейтинг

- Elo по `variantId` (игроки) и `team_ratings` (команды).
- Старт 1550. K — 40/20/10.
- Гостевые/sandbox — вне рейтинга. Турнирные — рейтинговые.
- Фиксация `ratingWhiteStart`, `ratingBlackStart`.
- Ручная корректировка — только admin.
- **`rating_snapshots`** (user_id, variant_id, team_id, rating, snapshot_at, reason) — для отката при перезапуске/правке.

---

# 12. Отпуска

30 дней/год. Сброс 1 января. Округление `floor(actualHours / 24 + 0.5)`. `POST /api/vacations`, `DELETE /api/vacations/:id`. Защита от штрафов, исключение из автоподбора. Таблицы `vacations`, `vacation_balances`.

---

# 13. Каталог КВ (`time_controls`)

Поля: `id`, `kv_time` (сек), `addition` (сек), `t_max` (сек), `comment`, `category`, `is_challenge`, `is_active`, `category_override`.

## 13.1. Полный каталог (27 записей)

**Пуля:** 25 (1 мин), 27 (1м+5с), 28 (2 мин).
**Блиц:** 26 (3 мин), 29 (3м+10с), 10 (5 мин), 17 (5м+10с=5м).
**Рапид:** 18 (10м+30с=10м), 11 (15 мин), 12 (30 мин).
**Классика:** 8 (1 час), 9 (2 часа).
**Переписка fixed:** 23 (1дн/партия=12ч), 24 (2дн/партия=1дн), 6 (Неделя=3,5дн), 7 (10 дней=5дн), 5 (Месяц=15дн).
**Переписка Fischer:** 13 (**3+1=4**, KV 13), 14 (**3д+2ч**, KV 14), 16 (5+1), 15 (5+1=10).
**Переписка per-move:** 1 (1дн/ход), 2 (3дн/ход).
**Контроль на ход:** 19 (1м/ход), 20 (3м/ход), 21 (5м/ход), 22 (10м/ход).

`comment` — отображаемое имя; расчёты по `kv_time/addition/t_max`. Админ может добавлять/редактировать. Публично: `GET /api/time-controls`.

---

# 14. Вызовы и матчи (индивидуальные)

## 14.1. Вызов на партию
Вариант, КВ, цвет (`white|black|random`). Рейтинговый/гостевой. Виден в списке. **Автостарт** при полном совпадении (вариант + КВ + рейтинговость + цвет) — оба вызова удаляются.

## 14.2. Гостевые
`player` → unrated — может взять `guest` или `player`. `guest` → гостевой — может взять `guest` или `player`. `isRated=false`.

## 14.3. Матч (индивидуальный)
Чётное число партий (макс 10). Цвета чередуются. В battle — чередуется первый ход. Рейтинг — по каждой. При равенстве — ничья.

## 14.4. Быстрый старт
Пресеты: bullet/blitz/rapid/classic.

## 14.5. ЧС
Нельзя создать/принять персональный вызов игроку из ЧС.

## 14.6. Страница «Вызовы»
Таблица как у Lichess на главной, с табом выбора вида.

---

# 15. Команды

## 15.1. Модели
- `teams`: `id`, `name`, `tag`, `captain_id`, `logo_path`, `description`, `created_at`.
- `team_members`: `team_id`, `user_id`, `role`, `joined_at`.
- `team_ratings`: `team_id`, `variant_id`, `rating`, `updated_at` (старт 1550).

## 15.2. Создание
`player` создаёт → капитан. Приглашения (ЛС). Капитан управляет составом.

## 15.3. Рейтинг
По варианту. Меняется: по завершении матча, по завершении этапа турнира.

---

# 16. Командные матчи

## 16.1. Создание
Капитан А → вызов команде Б: N досок, вид, КВ, дата старта (≥ неделя). Название «Х vs У 28.11.2026».

## 16.2. Принятие
Капитан Б принимает. Оба формируют составы по доскам (комбобокс). Один игрок — одна доска. Замены без ограничений. Дедлайн — ≥ неделя до старта.

## 16.3. Игра
Каждая доска — 2 партии разным цветом, стартуют одновременно. Battle — справедливый первый ход. Рейтинг: команды — по завершении матча, игроки — по каждой партии.

## 16.4. Просмотр
Архив всегда. Табы на странице команды: стартующие / текущие / завершённые.

## 16.5. Отдельная страница
Стартующие/текущие/завершённые. Видна всем, включая гостей.

---

# 17. Командные турниры

## 17.1. Создание
Только admin, за 2 недели. Параметры: название, вид, КВ (из комбобокса; по умолч. KV 13), количество игроков от команды. Объявление — новости + общий чат.

## 17.2. Регистрация
ЛС капитанам со ссылкой. Кнопка «Участвуем» — только капитанам. Состав по доскам + запасной (дедлайн ≥ неделя). Замена запасным — **один раз за турнир на команду**.

> **Игроки на досках не меняются в течение турнира.** Если игрок заявлен за первой доской — он играет все партии турнира за первой доской. Исключение — замена запасным. После замены игрок, которого заменили, дальше в турнире не участвует.

До старта состав виден только команде.

## 17.3. Формат
Круговой, поэтапный, все против всех.

> **Этап** — все партии игроков двух команд друг против друга: каждая доска играет две партии (разным цветом), все партии этапа стартуют одновременно.

## 17.4. Старт / отмена
Минимум 4 команды. Меньше — продление 2 недели. Затем — отмена и удаление.

## 17.5. Зачёт

> Очки считаются **поэтапно**. По сумме баллов за этап:
> - больше у команды А → **1 очко в таблицу** команде А, **0** — команде Б;
> - больше у команды Б → **0** команде А, **1** — команде Б;
> - равенство → **0,5 : 0,5**.
>
> **Общий итог** — сумма этапных итогов. **Деление мест возможно** при равенстве очков по итогам всех этапов.
>
> **Баранка** (неявка на доску) — проигрыш игроку на этой доске, идёт в сумму баллов этапа.

## 17.6. Рейтинг
Команды — заморожен на старте, меняется по завершении этапа. Игроки — по каждой партии.

## 17.7. Страница
Стартующие/текущие/завершённые. Видна всем.

---

# 18. Индивидуальные турниры

## 18.1. Общие
Создаются из админки. Автостарт идемпотентен. Все партии рейтинговые.

## 18.2. Перманентные
- **Формат**: плей-офф на вылет.
- **КВ**: KV 13 или KV 14 (два постоянных).
- **Участники**: степень двойки, **мин. 8** (по умолч. 8; админ может 16/32/64).
- Автостарт при достижении целевого. После завершения — сразу запись на следующий.
- При недоборе — продление, затем аннулирование.

## 18.3. Именные (швейцарка)
- **Формат**: швейцарка.
- **КВ**: только **KV 13**.
- **Участники**: мин. **7**.
- **Запись**: открывается **за 7 дней** до даты из календаря.
- **Автостарт**: при наборе минимума (7) в день старта. При недоборе — продление до 2 недель от даты. Если за 2 недели не набрано — аннулирование.

### 18.3.1. Календарь именных турниров (33 записи)

| imid | Название | Дата | Картинка |
|---|---|---|---|
| 1 | Новый Год | 01.01 | 3465 |
| 2 | Монте-Карло | 15.01 | 3536 |
| 3 | Татьянин день | 25.01 | 3552 |
| 4 | Сталинградская битва | 02.02 | 1119 |
| 5 | День Валентина | 14.02 | 3649 |
| 6 | День защитника Отечества | 23.02 | 1166 |
| 7 | Международный женский день | 08.03 | 2568 |
| 8 | Молнии Зевса | 17.03 | 3749 |
| 9 | День смеха | 01.04 | 2632 |
| 10 | День космонавтики | 12.04 | 327 |
| 11 | Битва Титанов | 26.04 | 2746 |
| 13 | День Победы | 09.05 | 349 |
| 14 | Троянский Конь | 19.05 | 4027 |
| 16 | День защиты детей | 01.06 | 388 |
| 17 | День России | 12.06 | 4130 |
| 18 | Козырной Туз | 19.06 | 2850 |
| 19 | День молодёжи | 27.06 | 1679 |
| 20 | День семьи, любви и верности | 08.07 | 2883 |
| 21 | Полтавское сражение | 10.07 | 2895 |
| 22 | День шахмат | 20.07 | 496 |
| 23 | День ВДВ | 02.08 | 2967 |
| 24 | Колесо Фортуны | 14.08 | 3024 |
| 25 | День знаний | 01.09 | 711 |
| 27 | Бородинское сражение | 08.09 | 3099 |
| 28 | День смайла | 19.09 | 767 |
| 29 | Куликовская битва | 21.09 | 6952 |
| 30 | День учителя | 05.10 | 1967 |
| 31 | Русская рулетка | 15.10 | 3253 |
| 32 | День народного единства | 04.11 | 2084 |
| 33 | Лавровый Венок | 19.11 | 2153 |
| 34 | Предновогодний | 01.12 | 940 |
| 35 | День Героев Отечества | 09.12 | 3439 |
| 26 | Курская битва | 23.08 | 3063 |

> **Поле `ima`** — номер картинки (например, `"3465"`), файл `/static/icons/named/3465.png`. **Размер 250×250 PNG.** На клиенте: иконка/превью в списке именных турниров; **при наведении мышки открывается tooltip с картинкой**. Админ загружает картинки через админку; в календаре хранится только номер.

## 18.4. Чемпионат портала (ЧП)
- **Формат**: плей-офф.
- **КВ**: только KV 13.
- **Участники**: по умолч. 16, степень двойки, **мин. 8** (админ может изменить).
- **Периодичность**: 1 апр / 1 июл / 1 окт / 1 янв.
- При недоборе — продление 2 недели, затем аннулирование.

## 18.5. Олимпиада
- **Формат**: плей-офф.
- **КВ**: только KV 13.
- **Участники**: по умолч. 16, степень двойки, **мин. 8** (админ может изменить).
- **Периодичность**: 1 декабря (ежегодно).
- При недоборе — продление 2 недели, затем аннулирование.
- **Отличие от ЧП** — только периодичность и название.

## 18.6. Круговые (standalone)
- **Формат**: круговой.
- **КВ**: только KV 13.
- **Участники**: мин. 5.
- Создаётся вручную админом.

## 18.7. Battle Random Setup (новый тип)
Только для Battle-вариантов (`battle`, `crazybattle`, `battlesuicide`, `bt-bonechess`, `bt-progressive`).
- **Расстановка не запрашивается.** Сервер подбирает автоматически.
- **Кандидаты**: `is_published = true`, `stats_total_uses >= 10` (настройка).
- **Ранжирование**: по **score rate** `(wins + 0.5*draws) / total_uses`.
- **Пул**: топ-50 (настройка).
- **Для каждой пары**: случайно две **разные** расстановки (`whiteSetupId != blackSetupId`).
- Партия стартует **сразу в -1**. Справедливость первого хода — стандартная.
- **Настройки**: `randomSetupMinUses` (10), `randomSetupPoolSize` (50), `randomSetupRanking` (`score_rate`).
- **Формат**: админ выбирает (плей-офф / швейцарка / круговой). По умолчанию — плей-офф.
- **КВ**: KV 13 (по умолчанию; админ может изменить).
- **Минимум**: по формату.
- Если в пуле < 2 расстановок — турнир не стартует (ждёт накопления), админ уведомляется.

## 18.8. Плей-офф
Одиночные партии на вылет. Сетка по `targetPlayers` (степень двойки, bye при недоборе). Ничьи — случайный перевод (`randomInt`, seed в `gameData`). Podium: 1, 2, 3, 3.

## 18.9. Швейцарка
`targetRounds = max(3, ceil(log2(N)) + 1)`. Buchholz по завершённым. Bye: `result='bye'`, `winnerId=byeUser`, `gameId=null`, +1 очко. Завершение при `maxRound >= targetRounds`.

## 18.10. Справедливость первого хода
Battle-варианты: первый ход случайно, `firstMovesCount`. В паре — у кого меньше; при равенстве — случайно. В турнирах, матчах, командных.

## 18.11. Схема
`Tournament`: `id`, `name`, `type`, `variantId`, `timeControlId`, `format`, `targetPlayers`, `minPlayers`, `registrationStartAt`, `startAt`, `state`, `createdBy`, `isActive`, `scheduleCron`, `createdAt`, `finishedAt`, `namedImid?`, `randomSetupMinUses?`, `randomSetupPoolSize?`, `randomSetupRanking?`.

`TournamentRegistration`, `TournamentPair`, `TournamentStanding`, `TournamentPlacement`, `NamedTournamentCalendar`.

## 18.12. Иконки для типов турниров
| Тип | Иконка (по умолчанию) |
|---|---|
| Перманентный | `fa-infinity` |
| Именной | картинка `ima` из календаря (250×250 PNG, tooltip при наведении) |
| ЧП | `fa-trophy` |
| Олимпиада | `fa-medal` |
| Круговой | `fa-arrows-rotate` |
| Battle Random Setup | `fa-shuffle` |
| Командный | `fa-users` |

Иконки отображаются в списке турниров и на странице турнира. Настройка через админку.

---

# 19. Чат

## 19.1. Общий
WS `chat:global`. Гость читает, `player`+ пишет. `chat.message.new/edited/deleted`, `chat.reaction.*`, `chat.typing`.

## 19.2. Командный
WS `chat:team:<id>`. Только члены. `chat_type='team'`.

## 19.3. Партии
WS `game:<id>`. Только участники. `chat_type='game'`.

## 19.4. ЛС (без WS)
REST: `GET/POST /api/messages`, `PATCH /api/messages/:id/read`. Уведомление через `notification.new`. `personal_messages`. ЧС блокирует.

## 19.5. Эмодзи
Только эмодзи, без картинок.

---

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

# Дизайн-система Crazy Chess 2.0
## Спецификация для реализации на Vue 3 + Vite + Pinia

**Стиль:** современный, «шахматный минимализм» с акцентом на игровой процесс. Не перегружен, но узнаваем. Вдохновение: Lichess (чистота), chess.com (игривость), Crazy-chess.ru (бренд).

---

## 1. Дизайн-токены

### 1.1. Цвета — светлая тема (`data-theme="light"`)

```css
--bg-base: #F7F8FA;           /* фон страницы */
--bg-surface: #FFFFFF;         /* карточки, панели */
--bg-surface-2: #F1F3F7;       /* вложенные блоки */
--bg-elevated: #FFFFFF;        /* модалки, dropdown */
--bg-overlay: rgba(15, 18, 25, 0.55);

--text-primary: #0F1219;
--text-secondary: #4B5563;
--text-muted: #9CA3AF;
--text-inverse: #FFFFFF;

--border-subtle: #E5E7EB;
--border-default: #D1D5DB;
--border-strong: #9CA3AF;

--accent: #7C3AED;             /* «crazy» фиолетовый */
--accent-hover: #6D28D9;
--accent-soft: rgba(124, 58, 237, 0.10);
--accent-contrast: #FFFFFF;

--success: #10B981;
--danger: #EF4444;
--warning: #F59E0B;
--info: #3B82F6;

--board-light: #F0D9B5;
--board-dark: #B58863;
--board-highlight: rgba(124, 58, 237, 0.35);
--board-last-move: rgba(255, 196, 0, 0.35);
--board-check: rgba(239, 68, 68, 0.45);
```

### 1.2. Цвета — тёмная тема (`data-theme="dark"`)

```css
--bg-base: #0D0F14;
--bg-surface: #151922;
--bg-surface-2: #1C212D;
--bg-elevated: #1F2532;
--bg-overlay: rgba(0, 0, 0, 0.65);

--text-primary: #F3F4F6;
--text-secondary: #B0B7C3;
--text-muted: #6B7280;
--text-inverse: #0F1219;

--border-subtle: #252B38;
--border-default: #2F3644;
--border-strong: #4B5563;

--accent: #A78BFA;
--accent-hover: #8B5CF6;
--accent-soft: rgba(167, 139, 250, 0.12);
--accent-contrast: #0D0F14;

--success: #34D399;
--danger: #F87171;
--warning: #FBBF24;
--info: #60A5FA;

--board-light: #9E9E9E;
--board-dark: #5E5E5E;
--board-highlight: rgba(167, 139, 250, 0.45);
--board-last-move: rgba(255, 196, 0, 0.40);
--board-check: rgba(248, 113, 113, 0.50);
```

> Переключение темы — через `data-theme` на `<html>` + CSS-переменные. Без перерендера Vue. Сохраняется в `localStorage` и `user_settings.theme`.

### 1.3. Типографика

| Роль | Шрифт | Размер | Вес |
|---|---|---|---|
| UI (основной) | Inter | 14px / 1.5 | 400–600 |
| Заголовок H1 | Inter | 28–32px / 1.2 | 700 |
| H2 | Inter | 22–24px | 600 |
| H3 | Inter | 18px | 600 |
| Мелкий | Inter | 12px | 500 |
| Нотация / таймеры | JetBrains Mono | 14–20px | 600 |
| Игровые цифры (таймер) | JetBrains Mono | 28–48px | 700 |

Шрифты — локально: `/static/fonts/inter/`, `/static/fonts/jetbrains-mono/`. `font-display: swap`.

### 1.4. Сетка и отступы

- Базовая единица: **4px**.
- Отступы: `4 / 8 / 12 / 16 / 24 / 32 / 48 / 64`.
- Скругления: `--radius-sm: 6px`, `--radius-md: 10px`, `--radius-lg: 14px`, `--radius-xl: 20px`, `--radius-full: 9999px`.
- Тени (light): `--shadow-sm: 0 1px 2px rgba(15,18,25,.06)`, `--shadow-md: 0 4px 12px rgba(15,18,25,.08)`, `--shadow-lg: 0 12px 32px rgba(15,18,25,.12)`.
- Тени (dark): усиленные на 20–30%.

### 1.5. Брейкпоинты

| Точка | Диапазон | Контейнер |
|---|---|---|
| `xs` (mobile) | 0–639px | 100% – 16px |
| `sm` (tablet) | 640–1023px | 100% – 24px |
| `md` (laptop) | 1024–1439px | 1200px |
| `lg` (desktop) | 1440–1919px | 1320px |
| `xl` (wide) | 1920+ | 1440px |

---

## 2. Компоненты (общие)

### 2.1. Кнопки

- **Primary** — accent-фон, белый текст. Hover — `--accent-hover`.
- **Secondary** — `bg-surface-2`, border-default, текст primary.
- **Ghost** — прозрачный, hover — `accent-soft`.
- **Danger** — red-фон.
- **Size:** `sm` (32px), `md` (40px), `lg` (48px).
- **States:** default, hover, active, focus-ring (2px accent), disabled (opacity .4, cursor not-allowed), loading (спиннер слева).

### 2.2. Поля ввода
- Высота 40px. Border 1px `border-default`. Focus — `accent` border + 2px soft-shadow.
- Ошибка — `danger` border + helper-text.
- Иконка слева/справа (FontAwesome).

### 2.3. Модалки
- Overlay `bg-overlay`, blur 4px.
- Карточка: `bg-elevated`, radius-lg, shadow-lg, max-width 520px (sm) / 720px (md).
- Анимация: fade + scale-in 180ms.
- Фокус-trapping, Esc закрывает.

### 2.4. Тосты
- Справа сверху, стопка. Auto-dismiss 4s. Типы: success / danger / warning / info.

### 2.5. Tooltip
- Тёмный фон `#111827`, белый текст 12px, radius-sm, стрелка. Появление 120ms. Используется для иконок именных турниров (картинка 250×250 внутри).

### 2.6. Скелетоны
- Shimmer-анимация, `bg-surface-2`. Для карточек, списков, таблиц.

### 2.7. Tab-панель
- Горизонтальная, underline-индикатор (accent). Активный таб — `text-primary` + accent-линия снизу 2px.
- Скролл на мобильных.

### 2.8. Badge / Pills
- Круглые/скруглённые метки: variant badge, rating badge, status badge (live / upcoming / finished).

---

## 3. Глобальный layout

### 3.1. Header (фиксирован, 64px, sticky top)

**Состав слева → справа:**

1. **«Бутерброд»** (только ≤1023px) — иконка `fa-bars`, открывает offcanvas.
2. **Лого + название сайта** (≥1024px) — логотип 32×32 + текст `site_name` (из настроек). Клик → `/`.
3. **Основное меню** (≥1024px):
   - Играть ▾ — Быстрая игра, Вызовы, Создать вызов, Матч, Игра с ботом.
   - Турниры ▾ — Индивидуальные, Именные, Командные, Battle Random Setup.
   - Команды ▾ — Моя команда, Все команды, Командные матчи, Командные турниры.
   - Сообщество ▾ — Форум, Общий чат, Новости.
   - Рейтинги — лидерборды по видам.
4. **Справа:**
   - Иконка `fa-bell` (уведомления) + badge непрочитанных.
   - Кнопка «Создать игру» (primary, ≥640px) — открывает модал быстрого старта.
   - **Аватар** (или иконка `fa-user` для гостя) → dropdown:
     - Гость: Войти / Зарегистрироваться / Восстановить пароль (модалки).
     - Игрок: ЛК, Профиль, Настройки, Статистика, Команда (если есть), **Выйти**.
   - Переключатель темы (иконка солнца/луны, `fa-sun` / `fa-moon`).

**Стили:** `bg-surface`, `border-bottom 1px border-subtle`, height 64px, padding 0 24px (16px на mobile). На скролле — добавляется `shadow-md`.

### 3.2. News Ticker (под header, не фиксирован)

- Высота 40px, `bg-surface-2`, `border-bottom`, бегущая строка.
- Иконка `fa-bullhorn` (accent) слева, текст 13px, скорость 40px/сек. Пауза при hover.
- Только новости **≤7 дней**.
- На mobile — 36px, шрифт 12px, скорость ниже.

### 3.3. Offcanvas (для ≤1023px)

- Выезжает слева, ширина 280px (mobile) / 320px (tablet), overlay.
- Внутри: лого, навигация (аккордеон по разделам), переключатель темы, кнопки Войти/Регистрация (для гостя).
- Закрытие по тапу вне / Esc / кнопке X.
- Анимация 240ms ease-out.

### 3.4. Футер (простой)

- 48px, `bg-surface-2`, `border-top`, мелкий текст 12px: копирайт, ссылки (Правила, Помощь, О проекте), переключатель темы, `site_name`.

---

## 4. Главная страница (`/`)

### 4.1. Layout (desktop ≥1024px)

```
┌─────────────────────────────────────────────────────────┐
│ Header (fixed)                                           │
├─────────────────────────────────────────────────────────┤
│ News Ticker                                              │
├─────────────────────────────────────────────────────────┤
│ ┌─────────────────────┬─────────────────────────────┐   │
│ │                     │                             │   │
│ │  Main Column (2/3)  │  Side Column (1/3)          │   │
│ │                     │                             │   │
│ │  [Quick Pair]       │  [Leaderboards]             │   │
│ │  [Challenges]       │  [Upcoming Named]           │   │
│ │  [Current Tourneys] │  [Online Players]           │   │
│ │  [Recent Games]     │  [News list]                │   │
│ │                     │                             │   │
│ └─────────────────────┴─────────────────────────────┘   │
│ Footer                                                   │
└─────────────────────────────────────────────────────────┘
```

Контейнер: max-width 1320px, padding 24px. Gap 24px. Сетка: `grid-template-columns: 1fr 360px`.

### 4.2. Блок «Quick Pair»

Карточка `bg-surface`, radius-lg, padding 20px. Заголовок «Быстрая игра» + таб вида шахмат (горизонтальный скролл по активным вариантам).

Под табом — 4 крупные кнопки-плитки (2×2 на tablet, 1×4 на desktop):

| Плитка | Иконка | Подпись | KV |
|---|---|---|---|
| Пуля | `fa-bolt` | 1+0 / 2+0 / 1+5 | по клику — меню КВ |
| Блиц | `fa-fire` | 3+0 / 5+0 / 3+10 | … |
| Рапид | `fa-gauge-high` | 10+0 / 15+0 | … |
| Классика | `fa-chess-clock` | 1ч / 2ч | … |

Каждая плитка — `bg-surface-2`, hover — `accent-soft` + accent border. По клику — модалка выбора КВ (список доступных для этого вида) → создание вызова.

Под плитками — ссылка «Все варианты →».

### 4.3. Блок «Вызовы» (Lichess-style)

Заголовок + фильтр-табы: **Все / Пуля / Блиц / Рапид / Классика / Переписка**. Справа — переключатель «Все виды / текущий вид».

Таблица:

| Игрок | Рейтинг | Вид | КВ | Цвет | Действие |
|---|---|---|---|---|---|
| Alex (аватар) | 1720 | Классика | 3+1=4 | Случайный | [Принять] |
| Maria | 1580 | CrazyHouse | 5+0 | Белые | [Принять] |
| … | | | | | |

- Строки 56px, hover — `bg-surface-2`.
- **Гость** видит только гостевые вызовы (бейдж «Guest»).
- **Игрок** видит все + кнопку «Принять» (accent).
- Свои вызовы — с пометкой «Мой» + кнопка «Отменить».
- **Автостарт** (совпадение) — строка подсвечивается accent-soft за 1с и исчезает (переход в игру).
- На mobile — карточки вместо строк, кнопка «Принять» на всю ширину.
- Empty state: «Пока нет вызовов. Создайте свой!» + кнопка.

### 4.4. Блок «Текущие турниры»

Горизонтальная карусель карточек (на mobile — вертикальный стек). Карточка 320×180px:
- Иконка типа (18.12) в углу.
- Название, вид, КВ, число участников.
- Статус-бейдж: `Регистрация` (зелёный), `Идёт` (accent + пульс), `Завершён` (серый).
- Прогресс-бар заполнения (для регистрации).
- Кнопка «Подробнее».

Для именных — карточка содержит **превью картинки 250×250** и tooltip при наведении.

### 4.5. Sidebar

**Leaderboards:**
- Таб вида, топ-10, строка: место, аватар, ник, рейтинг, дельта (▲/▼).
- Ссылка «Все рейтинги →».

**Upcoming Named Tournaments:**
- 3 ближайших именных. Карточка с **иконкой/превью 250×250 PNG** (tooltip при наведении), название, дата, число участников, кнопка «Участвовать» (если открыта запись).

**Online Players:**
- Число онлайн (сверху), список первых 10 (аватар + ник), ссылка «Все →».

**News list:**
- 5 последних новостей, каждая — заголовок (2 строки max), дата. Клик → модалка с полным текстом.

### 4.6. Мобильная версия

- Одна колонка. Quick Pair — 2×2 плитки. Вызовы — карточки. Турниры — вертикальный стек. Sidebar — ниже, в виде аккордеонов.

---

## 5. Игровая страница (`/game/:id`)

### 5.1. Layout (desktop)

```
┌──────────────────────────────────────────────────────────┐
│ Header                                                   │
├──────────────────────────────────────────────────────────┤
│ ┌────────────────────────────────────┬─────────────────┐ │
│ │                                    │                 │ │
│ │  Board Area                        │  Right Panel    │ │
│ │  ┌──────────────────────┐          │  [Players]      │ │
│ │  │ Opponent Info        │          │  [Timer]        │ │
│ │  │ [avatar] Nick 1700   │          │  [Move List]    │ │
│ │  ├──────────────────────┤          │  [Pocket/Dice]  │ │
│ │  │                      │          │  [Chat]         │ │
│ │  │      BOARD           │          │  [Actions]      │ │
│ │  │    (SVG 8×8 или N×M) │          │                 │ │
│ │  │                      │          │                 │ │
│ │  ├──────────────────────┤          │                 │ │
│ │  │ My Info              │          │                 │ │
│ │  │ [avatar] Me 1650     │          │                 │ │
│ │  └──────────────────────┘          │                 │ │
│ │                                    │                 │ │
│ └────────────────────────────────────┴─────────────────┘ │
└──────────────────────────────────────────────────────────┘
```

Сетка: `grid-template-columns: minmax(0,1fr) 380px`, gap 24px, padding 24px.

### 5.2. Доска

- SVG-рендер. Максимальная ширина — `min(100%, 720px)`, центрируется.
- Соотношение 1:1. На mobile — на всю ширину минус 16px.
- Клетки: чередование `board-light` / `board-dark`. Координаты a–h / 1–8 — по краям (12px, text-muted).
- Подсветка:
  - выбранная фигура — accent border 2px,
  - легальные ходы — accent-soft круг 30% / ring для взятия,
  - последний ход — `board-last-move`,
  - шах — `board-check` на клетке короля + пульс.
- Фигуры — SVG (набор из модуля варианта). Drag & drop (плавно, 200ms) + клик.
- **Карман (крэзи)**: два горизонтальных ряда над/под доской. Каждая фигура 40×40, drag на доску. Счётчик рядом с фигурой.
- **Кубик (BoneChess)**: панель над доской — «Выпало: [иконка коня]» + кнопка «Пропустить» (если нет ходов).
- **Серия (Progressive)**: под доской — «Серия 3/3: e2-e4, Ng1-f3, [ход]». Кнопки «Да» / «Нет».
- **Туман (Dark Chess)**: скрытые клетки — `bg-overlay` с pattern (тёмные полосы). Ходы соперника в нотации — «…» вместо SAN.

### 5.3. Панель игроков и таймер

Сверху/снизу от доски — строка игрока:
- Аватар 40px (клик → профиль).
- Ник + страна (флаг).
- Рейтинг (badge).
- **Таймер** — JetBrains Mono 28–32px, `bg-surface-2`, radius-md. Под 30с — warning, под 10с — danger + пульс.
- Индикатор взятых фигур (для крэзи — карман).
- Статус (готов / думает / оффлайн).

**Активный игрок** — accent-полоска слева.

### 5.4. Правая панель (табы)

Табы: **Ход / Чат / Настройки**.

**Ход:**
- Список ходов в две колонки (белые / чёрные), JetBrains Mono 14px. Клик — просмотр прошлых позиций (стрелки ← →).
- Кнопки навигации: ⏮ ◀ ▶ ⏭.
- Статус: «Ход белых», «Шах!», «Мат», «Ничья».
- Для Progressive — список серий с номерами.
- Для BoneChess — последний выпавший кубик + история.

**Чат:**
- Лента сообщений (`bg-surface-2`, radius-md). Аватар 24px, ник, время, текст (эмодзи разрешены).
- Поле ввода внизу + кнопка эмодзи + «Отправить».
- Для Dark Chess — чат партии работает как обычно.

**Настройки:**
- Тема доски, набор фигур, звук (вкл/выкл), автоподсветка, координаты, анимация.

### 5.5. Кнопки действий (под доской)

Для обычных вариантов:
- **«Сдаться»** (danger ghost).
- **«Предложить ничью»** (secondary).
- **«Да»** / **«Нет»** — для хода / серии.

Для BoneChess: **«Да»** (primary), **«Нет»** (secondary), **«Пропустить»** (warning, активна только при отсутствии ходов).

Кнопки крупные (48px), на mobile — фиксированы снизу (sticky).

### 5.6. Мобильная версия

- Доска на всю ширину.
- Инфо игрока — компактно (аватар 32px, ник, рейтинг, таймер крупно).
- Табы «Ход / Чат / Настройки» — ниже доски.
- Кнопки действий — sticky bottom.
- Карман / кубик / серия — над доской компактно.

---

## 6. Профиль (`/profile/:id`)

### 6.1. Header профиля

- Обложка (градиент accent → soft, 160px).
- Аватар 96px (с border 4px `bg-surface`), ник, страна, слоган, `full_name`.
- Кнопки: «Вызвать» (primary), «Написать» (secondary), «Добавить в ЧС» (ghost, danger).
- Бейджи: роль (admin/mod), отпуск (icon `fa-umbrella-beach`), онлайн.
- Табы: **Обзор / Партии / Турниры / Команда / Расстановки / Статистика**.

### 6.2. Обзор

- Рейтинги по видам (карточки в сетке 2×N): вид, иконка, рейтинг, дельта за месяц, мини-график (sparkline).
- Блиц-статистика: партий, побед, поражений, ничьих, winrate.
- Последние 5 партий — строки (соперник, результат, вид, дата).

### 6.3. Партии

- Фильтр: вид, результат, дата.
- Таблица: дата, соперник, вид, КВ, результат, рейтинг-дельта. Клик → игра.

### 6.4. Расстановки

- Сетка карточек расстановок: FEN-превью (мини-доска), winrate, uses, кнопка «В избранное».

### 6.5. Мобильная версия

- Обложка ниже (100px). Аватар 64px. Табы — горизонтальный скролл. Рейтинги — вертикальный стек.

---

## 7. Команда (`/team/:id`)

### 7.1. Header

- Лого команды 80×80 (radius-lg), название, тег, описание, капитан.
- Статистика: участников, рейтинг по видам (badge-сетка), матчей сыграно, турниров.
- Кнопки: «Вызвать на матч» (только капитан), «Покинуть» / «Вступить».

### 7.2. Табы

**Состав** — сетка карточек участников (аватар, ник, роль-бейдж «капитан», рейтинг по активному виду).

**Матчи** — список матчей, фильтр: стартующие / текущие / завершённые. Каждый матч — карточка: «Х vs У 28.11.2026», вид, КВ, статус, результат. Клик → страница матча (доски, партии, составы).

**Турниры** — аналогично. Для капитана: кнопка «Участвуем» + форма состава (доски + запасной) для открытых турниров.

**Рейтинги** — таблица по видам (рейтинг команды, участников).

**Чат** — WS-комната команды (только для участников).

### 7.3. Страница командного матча (`/team-match/:id`)

- Header: «Х vs У 28.11.2026», вид, КВ, статус.
- Таблица досок: № доски | Игрок А | Игрок Б | Партия 1 | Партия 2 | Результат. Каждая партия — ссылка.
- Итог: сумма баллов, победитель.

### 7.4. Страница командного турнира (`/team-tournament/:id`)

- Header: название, вид, КВ, N игроков от команды, статус.
- Таблица участников-команд (рейтинг, очки).
- Сетка/таблица этапов.
- Для капитана: «Участвуем» + форма состава.

---

## 8. Турниры

### 8.1. Список турниров (`/tournaments`)

- Табы: **Индивидуальные / Именные / Командные / Battle Random Setup**.
- Фильтр: тип (перманентный / ЧП / Олимпиада / круговой / именной), статус (регистрация / идёт / завершён).
- Сетка карточек (3 колонки desktop, 2 tablet, 1 mobile). Карточка:
  - Иконка типа (18.12) / для именных — **картинка 250×250 PNG** (превью, tooltip при hover).
  - Название, вид, КВ, участники (X/Y).
  - Статус-бейдж.
  - Прогресс-бар (для регистрации).
  - Кнопка «Подробнее».

### 8.2. Страница турнира (`/tournament/:id`)

- Header: название + иконка типа, вид, КВ, формат, участники, статус.
- Вкладки: **Инфо / Участники / Пары / Таблица / Сетка / Экспорт**.
- Инфо: описание, расписание, правила.
- Участники: список (аватар, ник, рейтинг, статус).
- Пары: список (раунд, белые, чёрные, результат).
- Таблица: стендинги (место, игрок, очки, Buchholz).
- Сетка (playoff): визуальная сетка.
- Для админа — кнопки: «Редактировать», «Перезапустить этап», «Принудительно завершить».

### 8.3. Именной турнир (`/named-tournament/:imid`)

- Header с большой картинкой 250×250 (или баннером) + название + дата.
- Описание, участники, история.
- Кнопка «Участвовать» (если открыта запись).

---

## 9. Форум (`/forum`)

### 9.1. Список секций

- Сетка карточек секций (2–3 колонки): иконка, название, описание, число тем, последний пост.

### 9.2. Секция (`/forum/section/:id`)

- Таблица тем: название, автор, ответов, просмотров, последний пост.
- Кнопка «Новая тема» (primary, для авторизованных).

### 9.3. Тема (`/forum/topic/:id`)

- Посты: аватар, ник, дата, тело (sanitized HTML от KindEditor), реакции (если есть), кнопки «Цитировать» / «Ответить» (для авторизованных).
- Пагинация.
- Внизу — KindEditor (локальный) + кнопка «Отправить».
- FEN-блоки — отдельный компонент с мини-доской.

---

## 10. Чат и ЛС

### 10.1. Общий чат (offcanvas справа)

- Открывается иконкой `fa-comments` в header (badge непрочитанных).
- Ширина 360px, overlay на mobile.
- Лента сообщений + поле ввода. Гость — только чтение (поле disabled с подсказкой «Войдите, чтобы писать»).

### 10.2. Командный чат

- Встроен в страницу команды (таб «Чат»).
- Лента + поле ввода + эмодзи-пикер.

### 10.3. ЛС (`/messages`)

- Двухколоночный layout: список диалогов (280px) + окно диалога.
- На mobile — список → окно (по клику).
- Без WS — обновление по polling / кнопке «Обновить», уведомление через колокольчик.

---

## 11. Настройки (`/settings`)

- Табы: **Профиль / Внешний вид / Уведомления / Безопасность / Отпуск / ЧС**.
- Внешний вид: тема (light/dark/auto), доска (набор), фигуры (набор), звук, анимация, координаты.
- Уведомления: чекбоксы по типам.
- Безопасность: смена пароля, активные сессии (список + разлогин).
- Отпуск: баланс (30 дней/год), активные отпуска, календарь.
- ЧС: список, добавить/удалить.

---

## 12. Админка (`/admin`)

Отдельный layout: сайдбар 260px + контент. Сайдбар — разделы (Настройки сайта, Пользователи, Партии, Турниры, Командные турниры/матчи, Команды, Варианты, КВ, Контент, Новости, Иконки турниров, Боты, Уведомления).

- Таблицы с фильтрами и пагинацией.
- Модалки для правки.
- Опасные действия — с подтверждением (двойной клик / ввод названия).
- Для партий/турниров — расширенные панели с кнопками «Перезапуск», «Откат», «Force-finish».

---

## 13. Адаптивность — сводка

| Элемент | ≤639 (mobile) | 640–1023 (tablet) | ≥1024 (desktop) |
|---|---|---|---|
| Header | 56px, бургер, без меню, аватар | 64px, бургер, меню в offcanvas | 64px, лого + меню + аватар |
| News ticker | 36px, скорость ниже | 40px | 40px |
| Главная | 1 колонка, sidebar внизу аккордеоном | 1 колонка, sidebar ниже | 2 колонки (1fr 360px) |
| Доска | 100% ширины | min(100%, 560px) | min(100%, 720px) |
| Правая панель игры | под доской (табы) | под доской (табы) | рядом 380px |
| Кнопки действий | sticky bottom | inline | inline |
| Карточки турниров | 1 колонка | 2 колонки | 3 колонки |
| Команда | 1 колонка, табы-скролл | 2 колонки | 3 колонки |
| Форум | 1 колонка | 2 колонки | 3 колонки |
| Админка | сайдбар → offcanvas | сайдбар 220px | сайдбар 260px |

---

## 14. Анимации и микроинтеракции

- **Ход фигуры** — 200ms ease-out (перемещение SVG).
- **Подсветка хода** — fade 150ms.
- **Модалки** — fade + scale-in 180ms.
- **Offcanvas** — slide 240ms ease-out.
- **Тосты** — slide + fade 200ms.
- **Тема** — переход `background-color` / `color` 200ms (не на всех элементах, чтобы не было «мерцания»).
- **Пульс таймера** — при <10с.
- **Пульс «Идёт»** у турнира — 2s loop.
- **Скелетоны** — shimmer 1.5s loop.
- **Tooltip картинки именного турнира** — fade-in 120ms, задержка 200ms.

---

## 15. Доступность

- Контраст текста ≥ 4.5:1 (WCAG AA).
- Focus-ring — 2px accent, `outline-offset: 2px`.
- Все интерактивные элементы — доступны с клавиатуры (Tab).
- ARIA-атрибуты: `aria-label`, `aria-live` (для таймеров, тостов), `role`.
- Модалки — `role="dialog"`, `aria-modal="true"`, focus-trap.
- prefers-reduced-motion — отключает анимации.
- Alt-тексты для аватаров / картинок турниров.

---

## 16. Иконки и картинки

- **FontAwesome 7.3 Pro** — локально, через `<i>` или Vue-компонент.
- **Картинки именных турниров** — 250×250 PNG, `/static/icons/named/{ima}.png`. В списке — 48×48 превью (object-fit: cover, radius-md). Tooltip при hover — картинка 250×250.
- **Аватары** — 40/64/96px, radius-full.
- **Логотипы команд** — 80px, radius-lg.
- **Обложки профиля** — градиент (accent → soft) или загруженная картинка.
- **Фоны игры** — `bg-base` с лёгким радиальным градиентом accent-soft в углу (опционально, тонко).

---

## 17. Что отдать в разработку

1. **Дизайн-токены** — CSS-переменные (`:root`, `[data-theme="dark"]`).
2. **Компоненты** (Vue): `AppHeader`, `Offcanvas`, `NewsTicker`, `Button`, `Modal`, `Tooltip`, `Toast`, `Tab`, `Badge`, `Skeleton`, `Board`, `Timer`, `MoveList`, `Pocket`, `Dice`, `Series`, `FogOverlay`, `ChallengeRow`, `TournamentCard`, `NamedTournamentCard`, `TeamCard`, `MatchCard`, `ChatPanel`, `ForumPost`, `Pagination`, `ThemeToggle`.
3. **Страницы** (Vue Router): Home, Game, Profile, Team, TeamMatch, TeamTournament, Tournaments, Tournament, NamedTournament, Forum, ForumSection, ForumTopic, Chat (offcanvas), Messages, Settings, Admin (с подстраницами).
4. **Иконки** — FontAwesome Pro, локально.
5. **Шрифты** — Inter, JetBrains Mono (локально).
6. **Анимации** — CSS + Vue Transition.
7. **Responsive** — через CSS Grid / Flex + медиа-запросы (или Tailwind, если решите).

---

## 18. Резюме

Дизайн строится на:
- **Чистоте** (много воздуха, чёткая сетка, минимум декора).
- **Игровом фокусе** (доска — центр, панели вторичны).
- **Двух темах** через CSS-переменные.
- **Адаптиве** от 320px до 1920px+.
- **Локальных ресурсах** (шрифты, иконки, KindEditor, FontAwesome).
- **Современных паттернах** (offcanvas, sticky header, tooltip с картинкой, скелетоны, тосты).
- **Доступности** (WCAG AA, клавиатура, reduced-motion).


# ДОПОЛНЕНИЕ К ТЗ (v5) — Групповой формат именных турниров

**Статус:** финальная версия. Заменяет разделы 18.3 и 18.3.2 из предыдущих версий ТЗ. Флаг `useGroupFormat` **отсутствует** (не нужен).

---

## 1. Изменения в разделе 11 (Рейтинг)

### 1.1. Правило фиксации рейтинга — для ВСЕХ турниров и матчей

> При старте любого турнира или матча для каждого участника (игрока и команды) сохраняется **снимок рейтинга** (`frozen_start_rating`).
>
> Все партии внутри турнира/матча рассчитываются по Elo **от снимка**, а не от текущего live-рейтинга.
>
> **Дельта** каждой партии = `K × (результат − ожидание_от_frozen)`. Эта дельта **применяется к live-рейтингу**, который меняется с каждой партией.
>
> Итог: live-рейтинг последовательно обновляется, но «расчётная точка» для каждой партии — `frozen_start_rating`.

### 1.2. Область применения
- Все индивидуальные турниры: перманентные, именные, ЧП, Олимпиада, круговые, Battle Random Setup.
- Все командные турниры.
- Все матчи (индивидуальные и командные).

### 1.3. Для команд
- `team_ratings` фиксируется на старте турнира/матча.
- **Командные турниры:** рейтинг команды обновляется **только по завершении этапа**.
- **Командные матчи:** рейтинг команды обновляется **только по завершении матча**.

### 1.4. Для игроков
- Live-рейтинг обновляется **по каждой партии** (с использованием `frozen_start_rating` для расчёта).

---

## 2. Раздел 18.3 (Именные турниры) — замена вводного абзаца

> Именные турниры проводятся в формате **швейцарки**.
>
> **Правило выбора формата при старте турнира — автоматическое, без флага админа:**
> - **N ≤ 12** → **сразу финал**: одна стандартная швейцарка (один этап = финал). Группового этапа нет.
> - **N > 12** → **групповой формат**: `n = ceil((N − 2) / 10)` групп по швейцарке + финальная швейцарка (детали — в 18.3.2).
>
> **Остальные правила (запись за 7 дней, минимум 7 игроков, продление на 2 недели при недоборе, аннулирование, КВ 13) — без изменений.**

---

## 3. Раздел 18.3.2 (новый) — Групповой формат именных турниров

### 3.1. Условие применения

| N (записавшихся) | Формат |
|---|---|
| **N ≤ 12** | Стандартная швейцарка (один этап = финал). Группового этапа нет. |
| **N > 12** | Групповой формат: **n групп** по швейцарке + финальная швейцарка. |

**Число групп:**
- `n = ceil((N − 2) / 10)`.
- N = 13…22 → n = 2
- N = 23…32 → n = 3
- N = 33…42 → n = 4
- N = 43…52 → n = 5
- N = 53…62 → n = 6
- и т.д.

### 3.2. Распределение по группам

- Игроки сортируются по `frozen_start_rating` (снимок на момент старта турнира).
- Распределение **«змейкой»**:
  - 1-й по рейтингу → группа 1,
  - 2-й → группа 2,
  - …,
  - n-й → группа n,
  - (n+1)-й → группа n,
  - (n+2)-й → группа n−1,
  - …,
  - 2n-й → группа 1,
  - 2n+1-й → группа 1,
  - и т.д.
- Цель — **сбалансировать группы по силе**.

### 3.3. Групповой этап

- В каждой группе — **полноценная швейцарка**.
- `targetRounds = max(3, ceil(log2(размер группы)) + 1)` — **независимо для каждой группы**.
- **Buchholz** считается **внутри группы**.
- **Пары** формируются **только внутри группы** (не между группами).
- **Bye** (если нечётное число в группе) — по общим правилам швейцарки: `result='bye'`, `winnerId=byeUser`, `gameId=null`, +1 очко, `gamesPlayed` не инкрементится.

### 3.4. Выход в финал

- Из каждой группы в финал проходят **первые 3 места** по очкам (после завершения группового этапа).
- **При равенстве очков на 3-м месте** — **все игроки с этим результатом** проходят в финал.
- **Итоговое число финалистов:**
  - при n = 2 → **≥ 6** (по 3 из каждой группы; при равенствах — больше);
  - при n = 3 → **≥ 9**;
  - при n = 4 → **≥ 12**;
  - при n = 5 → **≥ 15**;
  - при n = 6 → **≥ 18**;
  - в общем случае — **≥ 3 × n** (фактически может быть больше).

### 3.5. Финальный этап

- Финалисты играют **финальную швейцарку**.
- `targetRounds = max(3, ceil(log2(финалистов)) + 1)`.
  - 6 финалистов → 3 раунда.
  - 9 → 4 раунда.
  - 12 → 4 раунда.
  - 15 → 4 раунда.
  - 18 → 5 раундов.
- **Buchholz** — по общим правилам швейцарки (внутри финала).
- **Одна общая таблица** финала.
- **Podium:** 1, 2, 3, 3 (как в обычной швейцарке).
- **Победитель финала** — победитель турнира.

### 3.6. Рейтинг

- **Все партии турнира — рейтинговые** (как обычные турнирные партии именных).
- **Партии группового этапа и финала равнозначны** для рейтинга.
- Действует общее правило фиксации (п.1): Elo рассчитывается от `frozen_start_rating`, live-рейтинг обновляется по каждой партии.
- **Рейтинг не «обнуляется» между этапами** — продолжается непрерывно.

### 3.7. Отображение на клиенте (страница турнира)

**Табы страницы турнира:**
- «Инфо»
- **«Группы»** (только при `groupCount > 1`)
- **«Финал»**
- «Участники»
- «Партии»

**Таб «Группы»:**
- `n` карточек-таблиц (по одной на группу).
- В каждой таблице: место, игрок, очки, Buchholz, статус («Финалист» — зелёный бейдж / «Выбыл»).
- Над таблицами — сводка: «N участников · n групп · X финалистов».

**Таб «Финал»:**
- Одна общая таблица финалистов.
- Если финал ещё не начался — сообщение «Финал начнётся после группового этапа».
- По завершении — podium.

**Карточка турнира в списке (`tournaments.html`):**
- При `groupCount > 1` — бейдж **«Групповой»** (иконка `fa-layer-group`) рядом с названием.
- Прогресс-индикатор: «Групповой этап: X из Y раундов» → «Финал: X из Y раундов».

### 3.8. Сроки и правила
- Запись — за 7 дней до даты из календаря.
- Минимум для старта — **7 игроков**.
- При недоборе — **продление на 2 недели**, затем **аннулирование**.
- **КВ — только KV 13** (без изменений).
- Все партии — рейтинговые.

---

## 4. Раздел 18.11 (Схема `Tournament`) — изменения

### 4.1. Новые поля `Tournament`
- `groupCount` **int?** — фиксируется автоматически при старте (n, если N > 12; иначе `null`).
- `finalistsCount` **int?** — итоговое число финалистов (после разрешения равенств; иначе `null`).

### 4.2. Расширение `tournament_standings`
- Новое поле **`stage`** — enum:
  - `'group_1'`, `'group_2'`, …, `'group_n'` — для стендингов групп,
  - `'final'` — для стендингов финала.
- При N ≤ 12 — единственный stage `'final'` (как раньше).

### 4.3. Связи
- `tournament_standings.tournament_id` → `Tournament.id`.
- `tournament_standings.stage` — определяет, к какой группе/финалу относится запись.

---

## 5. Приложение F (матрица турниров) — обновление строки «Именной»

| Поле | Значение |
|---|---|
| **Формат** | Швейцарка. При N ≤ 12 — один этап (сразу финал). При N > 12 — групповой формат: `n = ceil((N−2)/10)` групп по швейцарке + финал (по **3 лучших** из каждой группы; при равенстве — все). |
| **КВ** | только KV 13 |
| **Минимум участников** | 7 |
| **Запись** | за 7 дней |
| **Продление при недоборе** | до 2 недель |
| **Аннулирование** | если за 2 недели не набрано 7 |
| **Рейтинг** | рейтинговый (frozen start rating) |
| **Отображение группового формата** | бейдж «Групповой» на карточке; табы «Группы» + «Финал» на странице |

---

## 6. Сводная таблица поведения

| N (записавшихся) | Формат | Групп (n) | Финалистов (мин.) |
|---|---|---|---|
| ≤ 12 | Швейцарка (один этап = финал) | — | N |
| 13–22 | Группы + финал | 2 | **≥ 6** (по 3 из каждой) |
| 23–32 | Группы + финал | 3 | **≥ 9** (по 3 из каждой) |
| 33–42 | Группы + финал | 4 | **≥ 12** (по 3 из каждой) |
| 43–52 | Группы + финал | 5 | **≥ 15** (по 3 из каждой) |
| 53–62 | Группы + финал | 6 | **≥ 18** (по 3 из каждой) |

**При равенствах** число финалистов может быть больше указанного минимума.

---

## 7. Влияние на другие разделы ТЗ

**Без изменений:**
- 18.2 (перманентные) — плей-офф, групповой формат не применяется.
- 18.4 (ЧП) — плей-офф.
- 18.5 (Олимпиада) — плей-офф.
- 18.6 (круговые standalone) — круговой.
- 18.7 (Battle Random Setup) — по выбранному формату (плей-офф/швейцарка/круговой), групповой формат не применяется.
- 18.8 (плей-офф), 18.9 (швейцарка) — механика без изменений.
- 16 (командные матчи) — без изменений.
- 17 (командные турниры) — без изменений.

**Меняется:**
- **11 (Рейтинг)** — правило фиксации явно распространено на все турниры/матчи (п.1).
- **18.3 (Именные)** — добавлен групповой формат (п.2).
- **18.3.2 (новый)** — детали группового формата (п.3).
- **18.11 (Схема)** — поля `groupCount`, `finalistsCount`, `stage` в `tournament_standings` (п.4).
- **Приложение F** — строка «Именной» (п.5).
- **Клиент** — табы «Группы»/«Финал» на `tournament.html`, бейдж «Групповой» на карточке в списке (п.3.7).

---

**Конец дополнения v5.**

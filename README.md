# Wordstat Weekly Parser Function

Cloud Function для регулярного сбора weekly-динамики из Yandex Wordstat API и записи результата в YDB.

Функция работает как production ETL-контур:

1. читает активные фразы из `phrases`;
2. рассчитывает последние полные недели;
3. создает или продолжает `parser_run`;
4. создает очередь задач в `parser_tasks`;
5. обрабатывает задачи батчами;
6. получает данные из Wordstat API;
7. перезаписывает данные за нужный диапазон в `wordstat_weekly_dynamics`;
8. обновляет статусы задач и запуска;
9. при необходимости отправляет уведомления в Telegram.

---

## Назначение функции

Эта функция предназначена для режима weekly rolling.

Она не грузит всю историю с фиксированной даты. Она каждый запуск пересчитывает последние `WEEKS_BACK` полных недель и обновляет данные за этот диапазон.

По умолчанию:

```env
RUN_TYPE=WORDSTAT_WEEKLY
PERIOD_TYPE=PERIOD_WEEKLY
WEEKS_BACK=4
```

То есть функция обновляет последние 4 завершенные недели.

---

## Как работает запуск

### 1. Расчет периода

Функция берет текущую дату в UTC, находит последнюю завершенную неделю и строит диапазон из `WEEKS_BACK` полных недель.

Пример:

если текущая дата попадает на неделю, которая еще не закончилась, эта неделя не берется в работу.

---

### 2. Чтение активных фраз

Фразы берутся из таблицы `phrases`.

Фильтр:

```sql
WHERE is_active = true
```

Используются поля:

- `phrase_id`
- `phrase_text`
- `is_active`

Если активных фраз нет, функция создает `parser_run`, сразу завершает его со статусом `SUCCESS` и возвращает сообщение `No active phrases found`.

---

### 3. Проверка уже загруженного диапазона

Если включено:

```env
SKIP_IF_RANGE_COMPLETE=true
```

функция проверяет, полностью ли уже загружен нужный диапазон по всем активным фразам, регионам и devices.

Если данные уже есть, новый `parser_run` не создается, Wordstat API не дергается, функция возвращает:

```json
{
  "status": "SKIPPED_ALREADY_LOADED"
}
```

Важно: проверка пропуска работает только при `PHRASES_LIMIT=0`.

---

### 4. Создание или продолжение parser_run

Функция ищет незавершенный запуск:

```sql
run_type = RUN_TYPE
status = "RUNNING"
```

Если такой запуск есть, функция продолжает его.

Если такого запуска нет:

1. создает новый `run_id`;
2. создает запись в `parser_runs`;
3. создает задачи в `parser_tasks` по всем активным фразам;
4. отправляет Telegram-уведомление о старте, если уведомления включены.

---

### 5. Батчевая обработка задач

За один вызов функция берет не все задачи, а ограниченный батч:

```env
BATCH_LIMIT=10
```

Это нужно, чтобы:

- не упереться в лимиты Wordstat API;
- не превысить timeout Cloud Function;
- безопасно продолжать обработку следующими вызовами по триггеру.

Задача берется в работу, если она находится в одном из статусов:

- `PENDING`;
- `FAILED`, но `attempt < MAX_ATTEMPTS`.

---

### 6. Запросы в Wordstat API

Для каждой задачи функция делает запросы по комбинациям:

```text
phrase × region × device
```

Например, если:

```env
WORDSTAT_REGIONS=213
WORDSTAT_DEVICES=DEVICE_ALL
```

на одну фразу будет один запрос.

Если указать несколько регионов или devices через запятую, количество запросов на одну фразу вырастет.

---

### 7. Запись в YDB

Перед записью функция удаляет старые строки за тот же диапазон:

```text
phrase_id + region_id + device + period_type + period_start range
```

После этого вставляет свежие строки в `wordstat_weekly_dynamics`.

Это дает безопасную rolling-перезапись последних недель без дублей.

---

### 8. Завершение запуска

После обработки батча функция считает статусы задач.

Возможные итоговые статусы:

| Статус | Значение |
|---|---|
| `RUNNING` | Есть задачи, которые еще можно обработать. Следующий запуск продолжит тот же `run_id`. |
| `SUCCESS` | Все задачи успешно завершены. |
| `PARTIAL_SUCCESS` | Часть задач успешна, часть завершилась ошибкой. |
| `FAILED` | Все задачи завершились ошибкой или произошла критическая ошибка. |
| `SKIPPED_ALREADY_LOADED` | Диапазон уже полностью загружен, API не вызывался. |

---

## Используемые таблицы YDB

### `phrases`

Источник активных фраз.

Минимально необходимые поля:

```text
phrase_id
phrase_text
is_active
```

---

### `parser_runs`

Лог запусков функции.

Используется для:

- хранения `run_id`;
- фиксации статуса запуска;
- подсчета успешных и ошибочных фраз;
- хранения количества записанных строк;
- сохранения текста ошибки.

---

### `parser_tasks`

Очередь задач по фразам.

Используется для:

- батчевой обработки;
- повторных попыток;
- продолжения запуска между вызовами функции;
- фиксации ошибок на уровне конкретной фразы.

---

### `wordstat_weekly_dynamics`

Фактовая таблица weekly-динамики Wordstat.

Используемые поля:

```text
phrase_id
region_id
device
period_start
period_end
period_type
shows
share
run_id
loaded_at
```

Рекомендуемый primary key:

```sql
PRIMARY KEY (
    phrase_id,
    region_id,
    device,
    period_type,
    period_start
)
```

---

## Переменные окружения

Переменные окружения нужны, чтобы не хранить секреты, параметры инфраструктуры и режимы запуска прямо в коде.

---

# Обязательные переменные

## 1. API-ключ Wordstat / Search API

Нужно указать одну из переменных:

```env
WORDSTAT_API_KEY=...
```

Допустимые fallback-варианты:

```env
SEARCH_API_KEY=...
YANDEX_API_KEY=...
API_KEY=...
```

Рекомендуемый вариант:

```env
WORDSTAT_API_KEY=...
```

Лучше использовать именно его, чтобы по названию было понятно, за что отвечает ключ.

---

## 2. Folder ID Yandex Cloud

Нужно указать одну из переменных:

```env
YC_FOLDER_ID=...
```

Fallback-вариант:

```env
FOLDER_ID=...
```

Рекомендуемый вариант:

```env
YC_FOLDER_ID=...
```

---

## 3. Подключение к YDB

Есть два варианта.

### Вариант A — через connection string

```env
YDB_CONNECTION_STRING=grpcs://ydb.serverless.yandexcloud.net:2135/...
```

Если эта переменная задана, `YDB_ENDPOINT` и `YDB_DATABASE` не нужны.

---

### Вариант B — через endpoint и database

```env
YDB_ENDPOINT=grpcs://ydb.serverless.yandexcloud.net:2135
YDB_DATABASE=/ru-central1/...
```

Если `YDB_CONNECTION_STRING` не задан, эти две переменные обязательны.

---

# Условно обязательные переменные

Эти переменные нужны не всегда, а только при включении соответствующей функции.

## Telegram-уведомления

Чтобы включить уведомления:

```env
TELEGRAM_NOTIFICATIONS_ENABLED=true
TELEGRAM_BOT_TOKEN=...
TELEGRAM_CHAT_ID=...
```

Если:

```env
TELEGRAM_NOTIFICATIONS_ENABLED=false
```

или переменная вообще не задана, Telegram отключен и `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` можно не указывать.

---

# Рекомендуемые переменные

Эти переменные лучше явно указать в Cloud Function, даже если в коде есть дефолты. Так проще понимать, в каком режиме работает функция.

## Режим запуска

```env
RUN_TYPE=WORDSTAT_WEEKLY
PERIOD_TYPE=PERIOD_WEEKLY
```

`RUN_TYPE` используется для поиска незавершенного `parser_run`.

`PERIOD_TYPE` передается в Wordstat API и записывается в таблицу динамики.

---

## Глубина rolling-обновления

```env
WEEKS_BACK=4
```

Количество последних полных недель, которые функция будет обновлять.

Для регулярного weekly-режима текущий безопасный вариант:

```env
WEEKS_BACK=4
```

---

## Регионы

```env
WORDSTAT_REGIONS=213
```

Можно указать несколько регионов через запятую:

```env
WORDSTAT_REGIONS=213,1,2
```

Fallback-переменная:

```env
WORDSTAT_REGION_IDS=213
```

Рекомендуемый вариант:

```env
WORDSTAT_REGIONS=213
```

---

## Devices

```env
WORDSTAT_DEVICES=DEVICE_ALL
```

Можно указать несколько devices через запятую:

```env
WORDSTAT_DEVICES=DEVICE_ALL,DEVICE_DESKTOP,DEVICE_PHONE,DEVICE_TABLET
```

Важно: чем больше devices, тем больше запросов к Wordstat API.

---

## Батч задач

```env
BATCH_LIMIT=10
```

Сколько задач из `parser_tasks` обрабатывается за один вызов функции.

Для регулярного weekly-режима безопасный дефолт:

```env
BATCH_LIMIT=10
```

Если функция работает стабильно и не упирается в лимиты API / timeout, значение можно повышать осторожно.

---

## Количество попыток

```env
MAX_ATTEMPTS=3
```

Максимальное количество попыток обработки одной задачи.

---

## Защита от повторного запуска по уже загруженному диапазону

```env
SKIP_IF_RANGE_COMPLETE=true
```

Если диапазон уже полностью загружен, функция не создает новый `parser_run` и не дергает Wordstat API.

Для регулярного rolling-режима рекомендуется оставить:

```env
SKIP_IF_RANGE_COMPLETE=true
```

---

# Опциональные переменные

## Ограничение количества фраз для тестов

```env
PHRASES_LIMIT=0
```

Значения:

| Значение | Поведение |
|---|---|
| `0` | брать все активные фразы |
| `5` | взять только 5 активных фраз |
| `10` | взять только 10 активных фраз |

Важно: `PHRASES_LIMIT` нужен только для тестов.

В production должно быть:

```env
PHRASES_LIMIT=0
```

---

## Таймаут Wordstat API

```env
WORDSTAT_TIMEOUT_SECONDS=60
```

Сколько секунд ждать ответ от Wordstat API на один HTTP-запрос.

---

## Количество retry при ошибках Wordstat API

```env
WORDSTAT_MAX_RETRIES=3
```

Функция повторяет запрос при временных ошибках:

- `429`;
- `500`;
- `502`;
- `503`;
- `504`.

---

## Базовая пауза между retry

```env
WORDSTAT_RETRY_BASE_SLEEP_SECONDS=1.0
```

Пауза растет экспоненциально:

```text
1.0 сек → 2.0 сек → 4.0 сек
```

---

## Максимальная длина текста ошибки

```env
MAX_ERROR_MESSAGE_LENGTH=4000
```

Используется, чтобы не раздувать `error_message` в `parser_runs` и `parser_tasks`.

---

## Тип region_id в YDB

```env
YDB_REGION_ID_TYPE=Utf8
```

Допустимые значения:

```text
Utf8
Uint32
Uint64
Int32
Int64
```

В текущей схеме рекомендуется:

```env
YDB_REGION_ID_TYPE=Utf8
```

---

## Тип shows в YDB

```env
YDB_SHOWS_TYPE=Uint64
```

Допустимые значения:

```text
Uint32
Uint64
Int32
Int64
```

Рекомендуемый вариант:

```env
YDB_SHOWS_TYPE=Uint64
```

---

## Тип loaded_at в YDB

```env
YDB_LOADED_AT_TYPE=Datetime
```

Допустимые значения:

```text
Datetime
Timestamp
```

В текущей схеме рекомендуется:

```env
YDB_LOADED_AT_TYPE=Datetime
```

---

## Названия таблиц

Если используются стандартные названия таблиц, эти переменные можно не задавать.

```env
TABLE_PHRASES=phrases
TABLE_RUNS=parser_runs
TABLE_TASKS=parser_tasks
TABLE_WEEKLY_DYNAMICS=wordstat_weekly_dynamics
```

Их стоит задавать только если:

- таблицы лежат под другими именами;
- используется отдельный тестовый контур;
- нужно развести dev / prod таблицы.

---

## Telegram: максимальная длина сообщения

```env
TELEGRAM_MESSAGE_MAX_LENGTH=3900
```

Telegram имеет ограничения на размер сообщения, поэтому длинные ошибки обрезаются.

---

## Telegram: уведомление о пропуске запуска

```env
TELEGRAM_NOTIFY_ON_SKIP=false
```

Если поставить:

```env
TELEGRAM_NOTIFY_ON_SKIP=true
```

функция будет отправлять Telegram-сообщение даже тогда, когда запуск пропущен из-за уже загруженного диапазона.

---

## Метаданные проекта для Telegram

```env
PROJECT_NAME=wordstat-parser
PROJECT_ENV=prod
```

Используются только в Telegram-сообщениях.

Примеры:

```env
PROJECT_ENV=dev
PROJECT_ENV=prod
```

---

# Рекомендуемый набор переменных для production

Минимально нормальный набор для weekly rolling:

```env
WORDSTAT_API_KEY=...
YC_FOLDER_ID=...

YDB_CONNECTION_STRING=...

RUN_TYPE=WORDSTAT_WEEKLY
PERIOD_TYPE=PERIOD_WEEKLY

WORDSTAT_REGIONS=213
WORDSTAT_DEVICES=DEVICE_ALL

WEEKS_BACK=4
PHRASES_LIMIT=0
BATCH_LIMIT=8
MAX_ATTEMPTS=3
SKIP_IF_RANGE_COMPLETE=true

YDB_REGION_ID_TYPE=Utf8
YDB_SHOWS_TYPE=Uint64
YDB_LOADED_AT_TYPE=Datetime

PROJECT_NAME=wordstat-parser
PROJECT_ENV=prod
```

Если подключение к YDB задается не через `YDB_CONNECTION_STRING`, тогда вместо него:

```env
YDB_ENDPOINT=...
YDB_DATABASE=...
```

---

# Рекомендуемый набор переменных с Telegram

```env
WORDSTAT_API_KEY=...
YC_FOLDER_ID=...

YDB_CONNECTION_STRING=...

RUN_TYPE=WORDSTAT_WEEKLY
PERIOD_TYPE=PERIOD_WEEKLY

WORDSTAT_REGIONS=213
WORDSTAT_DEVICES=DEVICE_ALL

WEEKS_BACK=4
PHRASES_LIMIT=0
BATCH_LIMIT=8
MAX_ATTEMPTS=3
SKIP_IF_RANGE_COMPLETE=true

YDB_REGION_ID_TYPE=Utf8
YDB_SHOWS_TYPE=Uint64
YDB_LOADED_AT_TYPE=Datetime

TELEGRAM_NOTIFICATIONS_ENABLED=true
TELEGRAM_BOT_TOKEN=...
TELEGRAM_CHAT_ID=...
TELEGRAM_NOTIFY_ON_SKIP=false
TELEGRAM_MESSAGE_MAX_LENGTH=3900

PROJECT_NAME=wordstat-parser
PROJECT_ENV=prod
```

---

# Тестовый запуск Telegram

Функция поддерживает отдельный тестовый event:

```json
{
  "telegram_test": true
}
```

Если Telegram включен и переменные заданы корректно, функция отправит тестовое сообщение и вернет:

```json
{
  "statusCode": 200,
  "body": "Telegram test notification sent"
}
```

---

# Пример успешного ответа функции

```json
{
  "run_id": "uuid",
  "status": "SUCCESS",
  "created_new_run": true,
  "from_date": "2026-04-20",
  "to_date": "2026-05-17",
  "period_type": "PERIOD_WEEKLY",
  "regions": ["213"],
  "devices": ["DEVICE_ALL"],
  "phrases_limit": 0,
  "batch_limit": 8,
  "max_attempts": 3,
  "skip_if_range_complete": true,
  "batch_tasks_loaded": 8,
  "batch_success": 8,
  "batch_failed": 0,
  "batch_rows_written": 32,
  "remaining_retryable_tasks": 0,
  "phrases_total": 8,
  "phrases_success": 8,
  "phrases_failed": 0,
  "rows_written": 32,
  "error_message": ""
}
```

---

# Эксплуатационные заметки

## Функция может завершиться со статусом RUNNING

Это нормально.

`RUNNING` означает, что за один вызов обработан только текущий батч, а в `parser_tasks` остались задачи.

Следующий вызов функции продолжит тот же `run_id`.

---

## Для регулярного режима нужен Timer Trigger

Рекомендуемая логика:

- запускать функцию по расписанию;
- `BATCH_LIMIT` держать таким, чтобы функция не упиралась в timeout;
- если задач много, триггер будет постепенно добивать очередь.

---

## Не увеличивать BATCH_LIMIT резко

Рост `BATCH_LIMIT` увеличивает:

- количество запросов к Wordstat API;
- длительность выполнения функции;
- риск timeout;
- риск упереться в rate limit.

Повышать значение лучше постепенно.

---

## Не использовать PHRASES_LIMIT в production

`PHRASES_LIMIT` полезен для теста, но в боевом режиме он может создать ложное ощущение, что диапазон обработан не полностью или обработан только частично.

В production:

```env
PHRASES_LIMIT=0
```

---

## Если нужно принудительно пересобрать последние недели

Можно временно поставить:

```env
SKIP_IF_RANGE_COMPLETE=false
```

Тогда функция создаст новый запуск и перезапишет данные за последние `WEEKS_BACK` недель.

После ручного перезапуска лучше вернуть:

```env
SKIP_IF_RANGE_COMPLETE=true
```

---

# Короткая памятка

Обязательно:

```env
WORDSTAT_API_KEY=...
YC_FOLDER_ID=...
YDB_CONNECTION_STRING=...
```

или:

```env
WORDSTAT_API_KEY=...
YC_FOLDER_ID=...
YDB_ENDPOINT=...
YDB_DATABASE=...
```

Желательно явно:

```env
RUN_TYPE=WORDSTAT_WEEKLY
PERIOD_TYPE=PERIOD_WEEKLY
WORDSTAT_REGIONS=213
WORDSTAT_DEVICES=DEVICE_ALL
WEEKS_BACK=4
BATCH_LIMIT=8
MAX_ATTEMPTS=3
SKIP_IF_RANGE_COMPLETE=true
PHRASES_LIMIT=0
```

Telegram — только если нужны уведомления:

```env
TELEGRAM_NOTIFICATIONS_ENABLED=true
TELEGRAM_BOT_TOKEN=...
TELEGRAM_CHAT_ID=...
```

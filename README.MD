# Habit Tracker API

[![CI](https://github.com/Gadjimgmd44/habit-tracker/actions/workflows/ci.yml/badge.svg)](https://github.com/Gadjimgmd44/habit-tracker/actions/workflows/ci.yml)

REST API для создания и отслеживания привычек с расписанием по дням недели, JWT-аутентификацией, подсчётом серий выполнения и изоляцией данных каждого пользователя.

Проект построен на асинхронном FastAPI и PostgreSQL: он подходит как практический backend-проект, API для мобильного или веб-клиента и основа для дальнейшего расширения.

## Содержание

- [Технологический стек](#технологический-стек)
- [Возможности](#возможности)
- [API](#api)
- [Быстрый запуск через Docker](#быстрый-запуск-через-docker)
- [Локальная разработка](#локальная-разработка)
- [Настройка переменных окружения](#настройка-переменных-окружения)
- [Тестирование](#тестирование)
- [Архитектура проекта](#архитектура-проекта)
- [Как работает streak](#как-работает-streak)
- [Структура каталогов](#структура-каталогов)
- [CI/CD](#cicd)
- [Roadmap](#roadmap)

## Технологический стек

| Технология | Назначение |
|---|---|
| **Python 3.13** | Основной язык проекта |
| **FastAPI** | Асинхронный REST API-фреймворк |
| **PostgreSQL 16** | Основная реляционная база данных |
| **SQLAlchemy 2.0** | Асинхронный ORM для работы с моделями и БД |
| **asyncpg** | Асинхронный драйвер PostgreSQL |
| **Alembic** | Версионирование и применение миграций |
| **Pydantic v2** | Валидация входных и выходных данных |
| **PyJWT** | Создание и проверка JWT-токенов |
| **bcrypt** | Безопасное хэширование паролей |
| **pytest / pytest-asyncio / httpx** | Интеграционные и unit-тесты |
| **Docker Compose** | PostgreSQL и приложение в изолированных контейнерах |
| **GitHub Actions** | Автоматические lint, format check, миграции и тесты |
| **Ruff** | Проверка качества кода и форматирование |
| **Poetry** | Управление зависимостями и виртуальным окружением |

## Возможности

### Аутентификация

- регистрация пользователя с уникальным email;
- авторизация по OAuth2-compatible форме `username` / `password`;
- выдача bearer JWT access-токена;
- хэширование пароля через bcrypt;
- проверка активности пользователя;
- защита всех маршрутов привычек.

### Привычки

- создание привычки с названием, описанием и расписанием;
- получение списка собственных привычек;
- получение, редактирование и удаление одной привычки;
- дни недели задаются строками `Mon`, `Tue`, `Wed`, `Thu`, `Fri`, `Sat`, `Sun`;
- дни сортируются по порядку недели и не могут повторяться;
- пользователь не может читать или изменять привычки другого пользователя.

### Выполнение и статистика

- отметка привычки выполненной на текущую дату;
- повторная отметка за один день запрещена;
- выполнение запрещено в не запланированный день;
- отмена выполнения за текущий день;
- статистика по сериям и истории выполнений.

## API

Базовый префикс всех маршрутов: `/api/v1`.

Интерактивная документация Swagger UI доступна по адресу:

- <http://localhost:8888/docs> — при запуске через Docker;
- <http://localhost:8000/docs> — при локальном запуске через uvicorn.

### Аутентификация

| Метод | Маршрут | Описание |
|---|---|---|
| `POST` | `/api/v1/auth/register` | Создать пользователя |
| `POST` | `/api/v1/auth/login` | Получить JWT-токен |

Пример регистрации:

```bash
curl -X POST http://localhost:8888/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"secret123"}'
```

Пример входа:

```bash
curl -X POST http://localhost:8888/api/v1/auth/login \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=user@example.com&password=secret123"
```

Ответ содержит `access_token` и `token_type`:

```json
{
  "access_token": "eyJ...",
  "token_type": "bearer"
}
```

### Привычки

Все маршруты ниже требуют заголовок:

```http
Authorization: Bearer <access_token>
```

| Метод | Маршрут | Описание |
|---|---|---|
| `GET` | `/api/v1/habits` | Список привычек текущего пользователя |
| `POST` | `/api/v1/habits` | Создать привычку |
| `GET` | `/api/v1/habits/{habit_id}` | Получить одну привычку |
| `PATCH` | `/api/v1/habits/{habit_id}` | Обновить привычку |
| `DELETE` | `/api/v1/habits/{habit_id}` | Удалить привычку |
| `POST` | `/api/v1/habits/{habit_id}/complete` | Отметить выполнение за сегодня |
| `DELETE` | `/api/v1/habits/{habit_id}/complete` | Снять отметку за сегодня |
| `GET` | `/api/v1/habits/{habit_id}/stats` | Получить статистику привычки |

Пример создания привычки:

```bash
curl -X POST http://localhost:8888/api/v1/habits \
  -H "Authorization: Bearer <access_token>" \
  -H "Content-Type: application/json" \
  -d '{"title":"Утренняя зарядка","description":"15 минут","days":["Mon","Wed","Fri"]}'
```

Ограничения данных:

- `title`: от 1 до 100 символов после удаления пробелов по краям;
- `description`: не более 500 символов или `null`;
- `days`: минимум один уникальный день из `Mon..Sun`.

## Быстрый запуск через Docker

### Требования

- Docker Engine или Docker Desktop;
- Docker Compose v2;
- OpenSSL или Python — для генерации секретного ключа.

### Запуск

```bash
git clone https://github.com/Gadjimgmd44/habit-tracker.git
cd habit-tracker
cp .env.example .env
```

В файле `.env` замените значение `SECRET_KEY` на случайную строку:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

Запустите PostgreSQL, миграции и API:

```bash
docker compose up -d --build
```

Docker Compose выполнит следующие шаги:

1. Запустит PostgreSQL 16 и дождётся его готовности.
2. Соберёт образ приложения.
3. Применит миграции через сервис `migrate`.
4. Запустит API после успешного завершения миграций.

Проверка приложения:

- Swagger UI: <http://localhost:8888/docs>
- API: <http://localhost:8888/api/v1>
- PostgreSQL пробрасывается на хостовый порт `5433`.

Просмотреть логи:

```bash
docker compose logs -f app
```

Остановить контейнеры:

```bash
docker compose down
```

Удалить контейнеры вместе с данными PostgreSQL:

```bash
docker compose down -v
```

## Локальная разработка

### Требования

- Python 3.11–3.13;
- Poetry 2.x;
- Docker или локально установленный PostgreSQL.

### Установка

```bash
poetry install --with dev
cp .env.example .env
```

Укажите секретный ключ и параметры PostgreSQL в `.env`.

Запустите только PostgreSQL через Docker:

```bash
docker compose up -d postgres
```

Создайте тестовую базу — подробнее в разделе [Тестирование](#тестирование). Затем примените миграции:

```bash
poetry run alembic upgrade head
```

Запустите сервер с автоперезагрузкой:

```bash
poetry run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Форматирование и lint:

```bash
poetry run ruff format app/ tests/
poetry run ruff check app/ tests/
poetry run ruff format --check app/ tests/
```

## Настройка переменных окружения

Пример `.env.example`:

```dotenv
POSTGRES_USER=habit_user
POSTGRES_PASSWORD=habit_pass
POSTGRES_DB=habit_db
POSTGRES_HOST=localhost
POSTGRES_PORT=5433

DEBUG=true
SECRET_KEY=replace-with-a-random-secret
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

| Переменная | Назначение | Значение для Docker |
|---|---|---|
| `POSTGRES_USER` | Пользователь PostgreSQL | `habit_user` |
| `POSTGRES_PASSWORD` | Пароль PostgreSQL | `habit_pass` |
| `POSTGRES_DB` | Основная база данных | `habit_db` |
| `POSTGRES_HOST` | Адрес PostgreSQL | Локально `localhost`, в Compose — `postgres` |
| `POSTGRES_PORT` | Порт PostgreSQL | Локально `5433`, внутри Compose — `5432` |
| `SECRET_KEY` | Ключ подписи JWT | Обязательное случайное значение |
| `ALGORITHM` | Алгоритм JWT | `HS256` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Срок жизни access-токена | Например, `30` |
| `DEBUG` | Показывать SQL-запросы SQLAlchemy | `true` для разработки, `false` для production |

> Никогда не используйте пример `SECRET_KEY` в реальной среде и не храните production-секреты в git.

## Тестирование

В проекте есть **36 тестов**: unit-тесты расчёта streak и интеграционные тесты FastAPI с реальной PostgreSQL-базой.

Для тестов используется отдельная база `habit_db_test`, поэтому перед первым запуском создайте её:

```bash
docker compose up -d postgres
docker exec -it habit_tracker_db psql -U habit_user -d habit_db -c "CREATE DATABASE habit_db_test;"
```

Если база уже существует, команда выдаст соответствующее сообщение — это не требует дополнительных действий.

Запуск тестов:

```bash
poetry run pytest tests/ -v
```

Основные группы тестов:

- `test_auth.py` — регистрация, вход, нормализация email, ошибки пароля и JWT-защита;
- `test_habits.py` — CRUD, валидация, сортировка и проверка дубликатов дней, изоляция данных;
- `test_streak.py` — расчёт streak, отметки выполнения и статистика;
- `test_health.py` — доступность базы данных и ASGI-клиента.

Fixture `conftest.py` создаёт таблицы перед тестами и очищает их после каждого тестового сценария.

## Архитектура проекта

Проект использует послойную архитектуру:

```text
HTTP-запрос
    ↓
api/v1 — маршруты и HTTP-ответы
    ↓
services — бизнес-правила
    ↓
repositories — запросы к данным
    ↓
models — SQLAlchemy-модели
    ↓
PostgreSQL
```

Зависимости передаются через FastAPI `Depends`, а работа с БД выполняется асинхронно. SQLAlchemy-сессия создаётся на каждый запрос и автоматически закрывается после завершения операции.

### Назначение слоёв

- `api/v1` — обработка HTTP-запросов, статус-кодов и сериализации ответов;
- `core` — конфигурация, JWT, dependency-инъекция и пользовательские исключения;
- `db` — движок SQLAlchemy, async-сессии и подключение к БД;
- `models` — таблицы и связи доменной области;
- `schemas` — Pydantic-модели входных и выходных данных;
- `repositories` — низкоуровневый CRUD и выборки из базы;
- `services` — бизнес-логика и проверки прав;
- `migrations` — Alembic-миграции схемы базы данных;
- `tests` — unit- и интеграционные тесты.

## Как работает streak

Система различает фактическую серию до сегодняшнего дня и серию для отображения:

### `current_streak`

Текущая серия рассчитывается до **вчерашнего дня**, потому что сегодняшний день ещё может не завершиться.

Алгоритм идёт назад по календарю:

1. пропускает не запланированные дни;
2. для запланированного дня ищет запись выполнения;
3. при первом пропущенном запланированном дне серия прекращается;
4. проверка начинается с учётом даты создания привычки.

Незапланированный день не разрывает серию.

### `display_streak`

Отображаемая серия равна `current_streak + 1`, если привычка уже выполнена сегодня. Если отметки за сегодня нет, возвращается обычное значение `current_streak`.

### `best_streak`

Максимальная серия за всю историю привычки. Расчёт выполняется по всем дням с записями выполнения, с учётом расписания и даты создания привычки.

### Дополнительные поля статистики

- `today_completed` — выполнена ли привычка сегодня;
- `today_scheduled` — запланирована ли привычка на сегодня;
- `total_completions_history` — общее количество записей выполнения за всю историю.

Все операции с датами выполняются в часовом поясе сервера. В текущей версии пользовательские часовые пояса и время сервера не учитываются — для production-требуется отдельная логика timezone и желательно хранить UTC-даты.

## Структура каталогов

```text
habit-tracker/
├── .github/
│   └── workflows/
│       └── ci.yml                 # lint, format check, миграции и тесты
├── app/
│   ├── api/
│   │   └── v1/
│   │       ├── auth.py            # маршруты регистрации и входа
│   │       ├── habits.py          # маршруты привычек и выполнения
│   │       └── router.py          # общий префикс /api/v1
│   ├── core/
│   │   ├── config.py             # переменные окружения и DATABASE_URL
│   │   ├── deps.py               # получение текущего пользователя
│   │   ├── exceptions.py         # доменные исключения
│   │   └── security.py           # JWT и хэширование паролей
│   ├── db/
│   │   ├── base.py               # базовый класс SQLAlchemy
│   │   └── session.py            # engine и async-session factory
│   ├── models/
│   │   ├── user.py               # модель пользователя
│   │   ├── habit.py              # модель привычки
│   │   └── habit_log.py          # запись выполнения привычки
│   ├── repositories/
│   │   ├── user.py               # операции с пользователями
│   │   ├── habit.py              # операции с привычками
│   │   └── habit_log.py          # операции с отметками выполнения
│   ├── schemas/
│   │   ├── user.py               # схемы пользователя
│   │   ├── token.py              # схема JWT-токена
│   │   └── habit.py              # схемы привычек и статистики
│   ├── services/
│   │   ├── auth.py               # регистрация и аутентификация
│   │   ├── habit.py              # логика CRUD привычек
│   │   ├── habit_log.py          # выполнение и отмена выполнения
│   │   └── streak.py             # расчёт серий
│   └── main.py                   # создание FastAPI-приложения
├── migrations/
│   ├── versions/                 # ревизии миграций Alembic
│   └── env.py                    # конфигурация окружения миграций
├── tests/
│   ├── conftest.py               # fixtures и тестовая PostgreSQL-сессия
│   ├── test_auth.py
│   ├── test_habits.py
│   ├── test_streak.py
│   └── test_health.py
├── .env.example                  # шаблон переменных окружения
├── alembic.ini                   # конфигурация Alembic
├── docker-compose.yml            # PostgreSQL, миграции и приложение
├── Dockerfile                    # двухэтапная сборка Python-приложения
├── pyproject.toml                # зависимости, pytest и Ruff
└── README.MD
```

## CI/CD

GitHub Actions запускает workflow на каждый push и pull request в ветку `main`.

CI выполняет:

1. запуск PostgreSQL 16;
2. установку Python 3.13 и Poetry;
3. установку зависимостей;
4. `ruff check app/ tests/`;
5. `ruff format --check app/ tests/`;
6. применение `alembic upgrade head`;
7. запуск всех pytest-тестов.

Бейдж CI вверху README обновляется для последнего запуска workflow и показывает, проходит ли проверка.

## Roadmap

- [ ] Refresh-токены и обновление access-токена;
- [ ] Учет часовых поясов пользователей;
- [ ] Полноценное логирование через Loguru;
- [ ] Пагинация и сортировка для `/habits`;
- [ ] Soft delete привычек;
- [ ] Сброс/восстановление пароля;
- [ ] Ограничение частоты запросов;
- [ ] Роли и административный API;
- [ ] Покрытие кода отчётом coverage;
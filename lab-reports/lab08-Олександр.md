# Звіт з лабораторної роботи №8
**Тема:** Контейнеризація проєкту  
**Студент:** Биков Олександр  
**Група:** Іпз-22  
**Предметна область:** Інтернет-магазин верхнього одягу «Теплий Сезон»  
**Форма виконання:** Командна (Частина 1 — 50%)  
*(Робилось з Участю ШІ)*

---

## 1. Мета роботи

Набути практичних навичок контейнеризації вебзастосунку Flask із файловою
базою SQLite за допомогою Docker, навчитися писати оптимізований
багатоетапний `Dockerfile`, організовувати збереження даних через volumes,
керувати конфігурацією через змінні середовища та готувати застосунок до
розгортання в production-середовищі.

---

## 2. Особистий внесок у командну роботу (Частина 1 — 50%)

У рамках командного розподілу (50 % / 50 %) мною реалізовано **контейнеризацію
самого застосунку та базову оркестрацію**:

1. **Багатоетапний `Dockerfile`:**
   - Stage `builder` на базі `python:3.12-slim` створює ізольоване
     віртуальне середовище `/opt/venv` та встановлює залежності.
   - Stage `runtime` копіює **лише готовий venv** і код застосунку, тому в
     фінальний образ не потрапляють компілятори, кеш `pip` і тимчасові файли.
   - `requirements.txt` копіюється окремим шаром **до** коду — зміна будь-якого
     `.py`-файлу не інвалідує кеш встановлення залежностей.
   - Створено непривілейованого користувача `app` (uid/gid 1001); застосунок
     не працює від root.
   - `Gunicorn` запускається з `--preload`, тому `models.init_db()` виконується
     один раз у master-процесі, а не в кожному worker-і.
   - Вбудований `HEALTHCHECK` перевіряє `/health` засобами стандартної
     бібліотеки Python (у `slim`-образі немає `curl`).

2. **Конфігурація через змінні середовища (`app.py`):**
   - `SECRET_KEY`, `DATABASE_PATH`, `FLASK_ENV`, `TRUST_PROXY`,
     `WEB_CONCURRENCY`, `GUNICORN_THREADS` читаються з `os.environ`.
   - Збережено сумісність із локальним запуском: без змінних використовуються
     значення за замовчуванням (`db.sqlite` у корені проєкту).
   - Додано `ProxyFix` (вмикається `TRUST_PROXY=1`), щоб за Nginx коректно
     визначалися IP клієнта та схема запиту.
   - Каталог для БД створюється автоматично, тому шлях можна змінити без
     ручного `mkdir`.

3. **Endpoint `GET /health`:**
   - перевіряє не лише відповідь Flask, а й доступність SQLite
     (`SELECT 1 FROM products LIMIT 1`);
   - повертає `200` та `{"status":"ok","database":"ok","environment":"..."}`
     або `503`, якщо БД недоступна.

4. **Розділення залежностей:**
   - `requirements.txt` — тільки production (Flask, Flasgger, Gunicorn);
   - `requirements-dev.txt` — production + pytest, pytest-cov, coverage.
   Це зменшує образ і прибирає тестові пакети з runtime.

5. **`.dockerignore`:**
   - виключає `.git`, `.venv`, `__pycache__`, `.env`, `*.sqlite`, логи,
     тести, звіти та файли самого Docker;
   - зменшує build context і не дає секретам потрапити в образ.

6. **Docker Compose (dev + prod):**
   - `compose.yaml` — сервіс `app`, іменований volume `shop-data`,
     healthcheck, `restart: unless-stopped`, `init: true`,
     `security_opt: no-new-privileges`, ротація логів `json-file`;
   - `compose.override.yaml` — development: `flask run --debug`, bind mount
     коду, швидший healthcheck; застосовується автоматично;
   - `compose.prod.yaml` — production: Gunicorn, `restart: always`,
     read-only коренева ФС + tmpfs `/tmp`, збільшений retention логів.

7. **Документація `DOCKER.md`:**
   - архітектурна схема (mermaid), таблиця файлів і рішень;
   - інструкції dev/prod-запуску, таблиця змінних середовища;
   - робота з volume, ручний backup через `sqlite3.backup()`;
   - healthcheck, логи, корисні команди, troubleshooting.

8. **Матеріали для напарника:**
   - `lab-reports/TODO_LAB08_FOR_TEAMMATE.md` — покрокова інструкція на другу
     половину: Nginx reverse proxy, backup/restore, логування, troubleshooting,
     звіт і питання на захист.

---

## 3. Архітектура контейнерного середовища

```mermaid
flowchart LR
    U[Браузер / Postman] -->|localhost:5000| A

    subgraph Docker["Docker Compose"]
        A["app<br/>python:3.12-slim<br/>Gunicorn + Flask<br/>uid 1001"]
        V[("volume shop-data<br/>/app/data/db.sqlite")]
        A --- V
    end

    A -.->|"GET /health кожні 30 с"| H[HEALTHCHECK]

    N["Nginx :8080<br/>(Частина 2)"] -.-> A
    B["backup<br/>(Частина 2)"] -.-> V
    B -.-> F[("./backups<br/>db-*.sqlite.gz")]
```

Потік запиту в development: браузер → опублікований порт `5000` → Flask
dev-сервер у контейнері → SQLite у volume. У production (після Частини 2):
браузер → Nginx `:8080` → Gunicorn `app:5000` → SQLite у volume.

---

## 4. Структура Dockerfile

| Директива / блок | Призначення |
| :--- | :--- |
| `ARG PYTHON_VERSION=3.12` | єдина версія Python для обох стадій |
| `FROM python:3.12-slim AS builder` | полегшений образ для збірки venv |
| `COPY requirements.txt ./` + `RUN pip install` | окремий кешований шар залежностей |
| `FROM python:3.12-slim AS runtime` | чистий фінальний образ |
| `ENV PYTHONUNBUFFERED=1` | логи Gunicorn одразу потрапляють у stdout |
| `ENV DATABASE_PATH=/app/data/db.sqlite` | БД завжди у volume |
| `RUN groupadd/useradd ... uid 1001` | non-root користувач |
| `COPY --from=builder /opt/venv /opt/venv` | переносимо лише venv, без build-залежностей |
| `COPY --chown=app:app . .` | код одразу з правильним власником |
| `USER app` | процеси не мають root-прав |
| `HEALTHCHECK ... /health` | Docker знає стан застосунку |
| `CMD gunicorn ... --preload` | production-сервер; init_db один раз |

**Чому це оптимізовано:**

- Багатоетапна збірка прибирає з runtime-образу все, що потрібно лише для
  встановлення пакетів.
- Кешування шарів: поки `requirements.txt` не змінився, `pip install` не
  виконується повторно навіть після зміни коду.
- `.dockerignore` зменшує контекст збірки (`.venv`, `.git`, тести, БД).
- `slim`-база суттєво менша за повний `python:3.12`, але містить усе потрібне
  для wheel-пакетів Flask.
- Один процес Gunicorn + threads замість `flask run` у production.

---

## 5. Docker Compose: development і production

| Аспект | `docker compose up` (dev) | `-f compose.yaml -f compose.prod.yaml` |
| :--- | :--- | :--- |
| Сервер | `flask run --debug` | Gunicorn (`WEB_CONCURRENCY` воркерів) |
| Код | bind mount `.:/app` | копія в образі |
| Restart | `unless-stopped` | `always` |
| ФС контейнера | read-write | `read_only` + tmpfs `/tmp` |
| Healthcheck | 15 с, 5 спроб | 30 с, 3 спроби |
| Логи | 10 МБ × 3 | 20 МБ × 5 |
| Призначення | розробка, hot reload | стабільне розгортання |

`docker compose up` автоматично накладає `compose.override.yaml`. Явна
передача `-f` вимикає це автопідхоплення, тому production-команда не отримує
dev-сервер і bind mount.

---

## 6. Змінні середовища

| Змінна | Типове значення | Призначення |
| :--- | :--- | :--- |
| `SECRET_KEY` | `dev-secret-key-change-me` | підпис сесій Flask; у prod змінюється |
| `FLASK_ENV` | `production` | режим роботи, відображається в `/health` |
| `DATABASE_PATH` | `/app/data/db.sqlite` | шлях до SQLite у контейнері |
| `TRUST_PROXY` | `0` / `1` у prod | довіра `X-Forwarded-*` від Nginx |
| `WEB_CONCURRENCY` | `2` (prod `4`) | кількість Gunicorn worker-ів |
| `GUNICORN_THREADS` | `4` | потоків на worker |
| `GUNICORN_TIMEOUT` | `60` | таймаут запиту, с |
| `APP_PORT` | `5000` | порт на хості |
| `IMAGE_TAG` | `latest` | тег образу |

Значення задаються у `.env` (шаблон — `.env.example`, сам `.env` у
`.gitignore`). Усі змінні мають безпечні defaults, тому `docker compose up`
працює одразу після клонування репозиторію.

---

## 7. SQLite у контейнері: чому volume

Контейнерна файлова система ефемерна: після `docker compose down` або
перезбирання образу всі зміни всередині контейнера зникають. Тому БД винесено
в іменований volume:

```yaml
volumes:
  - shop-data:/app/data
```

- У Dockerfile каталог `/app/data` створюється і передається користувачу
  `app` (uid 1001) — контейнер пише туди без root.
- Volume ініціалізується правами з образу, тому після першого запуску
  SQLite-файл створюється коректно.
- Дані зберігаються при `restart`, `down`, `build`, `up --build`.
- Видаляються лише явно: `docker compose down -v`.

Окремо передбачено коректне резервне копіювання: не `cp` файлу (ризик
отримати неузгоджений стан під час запису), а `sqlite3.Connection.backup()`,
який робить консистентний знімок. Автоматизація цього процесу — Частина 2.

Для навчального навантаження SQLite достатньо; обмеження — паралельні записи,
тому `WEB_CONCURRENCY` тримається в межах 2–4.

---

## 8. Health check і логи

`GET /health` перевіряє БД і повертає:

```json
{"status": "ok", "database": "ok", "environment": "production"}
```

Docker виконує перевірку кожні 30 с; після 3 невдалих спроб контейнер
позначається `unhealthy`. У Частині 2 це дозволить Nginx чекати на
`condition: service_healthy`.

Логи: Gunicorn пише access/error у stdout/stderr, Docker збирає їх драйвером
`json-file` з обмеженням `max-size: 10m`, `max-file: 3` (у prod — 20 МБ × 5).
Це запобігає переповненню диска логами.

---

## 9. Команди запуску

```powershell
# Development
docker compose up --build
docker compose logs -f app
docker compose down

# Production
docker compose -f compose.yaml -f compose.prod.yaml up -d --build
docker compose -f compose.yaml -f compose.prod.yaml ps
docker compose -f compose.yaml -f compose.prod.yaml logs -f

# Діагностика
docker compose config
docker inspect --format "{{json .State.Health}}" outerwear-shop-app
docker compose exec app python -c "import sqlite3; print(sqlite3.connect('/app/data/db.sqlite').execute('SELECT COUNT(*) FROM products').fetchone())"
```

---

## 10. Перевірка

| Перевірка | Результат |
| :--- | :--- |
| Синтаксис `compose.yaml`, `compose.override.yaml`, `compose.prod.yaml` | YAML валідний; `docker compose config` — OK |
| Локальні тести застосунку | `95 passed` (`pytest`, тимчасова БД) |
| `GET /health` через Flask test client | `200`, `{"status":"ok","database":"ok"}` |
| Головна сторінка та API | `200` / `200` |
| Конфігурація БД поза коренем проєкту | каталог створюється, БД ініціалізується |
| `docker compose up --build` | образ `outerwear-shop:latest` (235 МБ) зібрано, контейнер `Up (healthy)` |
| `http://localhost:5000/` | `200 OK` |
| `http://localhost:5000/apidocs/` | `200 OK` |
| `http://localhost:5000/health` | `200`, `{"status":"ok","database":"ok"}` |
| Збереження даних | після `docker compose restart` — 20 товарів у БД |
| Production-конфігурація | Gunicorn запущено, `/health` → `environment: production` |
| Логи контейнера | Gunicorn access/error у `docker compose logs`, ротація `json-file` |

Середовище перевірки: Docker 29.10.1, Docker Compose v5.8.1,
Windows + Docker Desktop.

---

## 11. Висновки

У ході роботи застосунок повністю контейнеризовано: створено оптимізований
багатоетапний образ на `slim`-базі, налаштовано non-root користувача,
healthcheck, ротацію логів і збереження SQLite у volume. Конфігурація
винесена у змінні середовища, а Compose розділено на development та
production. Це забезпечує відтворюваність середовища, швидкий старт
(`docker compose up`) та готовність до production-розгортання. Друга половина
роботи (Nginx, автоматичний backup/restore) реалізується напарником за
інструкцією `TODO_LAB08_FOR_TEAMMATE.md`.

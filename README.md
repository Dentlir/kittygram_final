# Kittygram — контейнеризация и CI/CD

## Описание проекта

**Kittygram** — веб-приложение (социальная сеть для владельцев котиков), позволяющее пользователям регистрироваться, публиковать фотографии и карточки своих питомцев, указывать их окрас, год рождения и достижения, а также просматривать и редактировать собственные записи.

В данном проекте настроены:
- запуск всех компонентов приложения в Docker-контейнерах с помощью Docker Compose (`db`, `backend`, `frontend`, `gateway`);
- хранение данных PostgreSQL, статики и пользовательских медиафайлов в именованных Docker volumes (`pg_data`, `static`, `media`);
- маршрутизация запросов через Nginx (`gateway`) с проксированием `/api/` и `/admin/` на Gunicorn и раздачей статики и медиафайлов;
- автоматическое тестирование, проверка стиля кода (`ruff`, `ruff format`, `pycodestyle`), сборка и публикация образов на Docker Hub и отправка уведомлений в Telegram через GitHub Actions.

## Стек технологий

- **Backend:** Python 3.9, Django 3.2, Django REST Framework, Djoser, Gunicorn
- **Frontend:** React 17, Node.js 18
- **База данных:** PostgreSQL 13 (с опцией переключения на SQLite для быстрой локальной отладки)
- **Веб-сервер / Gateway:** Nginx 1.22
- **Контейнеризация и CI/CD:** Docker, Docker Compose, GitHub Actions, Docker Hub, Telegram Bot API
- **Качество кода:** Ruff, pycodestyle, pre-commit

## Подготовка файла `.env`

Скопируйте шаблон [.env.example](.env.example) в `.env` в корневой директории проекта и заполните значения переменных:

```bash
cp .env.example .env
```

Описание переменных окружения:

| Переменная | Описание | Пример значения |
| :--- | :--- | :--- |
| `POSTGRES_DB` | Имя базы данных PostgreSQL | `kittygram` |
| `POSTGRES_USER` | Имя пользователя PostgreSQL | `kittygram_user` |
| `POSTGRES_PASSWORD` | Пароль пользователя PostgreSQL | `kittygram_password` |
| `DB_HOST` | Хост базы данных (`db` для Docker Compose) | `db` |
| `DB_PORT` | Порт PostgreSQL | `5432` |
| `SECRET_KEY` | Секретный ключ Django | `your-secret-key` |
| `DEBUG` | Режим отладки (`True` или `False`) | `False` |
| `ALLOWED_HOSTS` | Разрешённые хосты через запятую | `127.0.0.1,localhost` |
| `USE_SQLITE` | Использовать SQLite вместо PostgreSQL (`True` / `False`) | `False` |
| `DOCKER_USERNAME` | Логин на Docker Hub (для `docker-compose.production.yml`) | `your_dockerhub_username` |

## Локальный запуск в Docker

1. Клонируйте репозиторий и перейдите в директорию проекта:
   ```bash
   git clone https://github.com/<your-username>/kittygram_final.git
   cd kittygram_final
   ```
2. Создайте и заполните файл `.env` на основе `.env.example`.
3. Соберите и запустите контейнеры:
   ```bash
   docker compose up --build -d
   ```
   При старте контейнер `backend` автоматически применяет миграции, собирает статику в общий volume `static` и запускает Gunicorn.
4. Откройте приложение в браузере:
   - Сайт Kittygram: `http://localhost:9000/`
   - API: `http://localhost:9000/api/`
   - Админ-панель: `http://localhost:9000/admin/`
5. (Опционально) Создайте суперпользователя:
   ```bash
   docker compose exec backend python manage.py createsuperuser
   ```

Для запуска из готовых образов с Docker Hub используйте:
```bash
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d
```

## Настройка CI/CD в GitHub Actions

В настройках репозитория GitHub (`Settings → Secrets and variables → Actions`) добавьте секреты:

- `DOCKER_USERNAME` — логин на Docker Hub;
- `DOCKER_PASSWORD` — пароль или Access Token от Docker Hub;
- `TELEGRAM_TO` — ID вашего Telegram-чата;
- `TELEGRAM_TOKEN` — токен вашего Telegram-бота.

При `push` в любую ветку автоматически запускаются проверки `ruff`, `ruff format`, `pycodestyle`, тесты бэкенда (с PostgreSQL 13) и тесты фронтенда. При `push` в ветку `main` (или `master`) после успешных тестов собираются и обновляются образы `kittygram_backend`, `kittygram_frontend`, `kittygram_gateway` на Docker Hub и отправляется уведомление в Telegram.

## Pre-commit хуки (опционально)

Для автоматической проверки и форматирования кода перед каждым коммитом:
```bash
pip install pre-commit
pre-commit install
```

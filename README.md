# Kittygram

Практическая работа № 4. Django, React, PostgreSQL 13, Nginx и GitHub Actions.
Исходный код приложения взят из [шаблона Яндекс Практикума](https://github.com/yandex-praktikum/kittygram_final).

## Локальный запуск

Файл `.env` создаётся из `.env.example`. При первом запуске задайте уникальные
`POSTGRES_PASSWORD` и `DJANGO_SECRET_KEY`. Compose использует тот же пароль
при создании БД и при подключении Django. Файл `.env` исключён из Git.

```sh
docker compose up --build -d
docker compose ps -a
```

- Приложение — http://localhost:9000/kittygram/
- Админка — http://localhost:9000/kittygram/admin/
- Для доступа в админку создайте учётную запись командой
  `docker compose exec backend python manage.py createsuperuser`.

Backend применяет миграции и собирает статику Django при запуске. Frontend
записывает собранные файлы в том `static` и завершается с кодом 0. Gateway
раздаёт эти файлы и изображения из `media` и проксирует API и админку в
backend. База данных хранится в `pg_data`. Команда `docker compose down`
сохраняет тома.

## Проверки

```sh
docker compose exec -T backend python manage.py test
docker compose run --rm --no-deps -e CI=true frontend npm test -- --watchAll=false --runInBand
ruff check backend
actionlint
cmp .github/workflows/main.yml kittygram_workflow.yml
```

`tests.yml` содержит адреса локального стенда. Тесты проверки файлов запускаются
из корня проекта после установки `backend/requirements.txt` командой
`pytest tests/test_files.py -k 'not edu_provisioning_id'`.
Остальные тесты шаблона требуют публичных адресов HTTPS, Docker Hub и
идентификатора учебного сервера.

## Workflow и запуск готовых образов

Workflow в `.github/workflows/main.yml` рассчитан на push в `main`. Он
собирает контейнеры, запускает Ruff, Django на PostgreSQL и тест React,
а затем загружает три образа. Если внешний реестр не настроен, workflow
поднимает временный Docker Registry на loopback интерфейсе раннера.
`kittygram_workflow.yml` — копия workflow для проверки задания.

Для Docker Hub предусмотрены переменная `DOCKERHUB_USERNAME` и секрет
`DOCKERHUB_TOKEN`. Для уведомления нужны секреты `TELEGRAM_BOT_TOKEN` и
`TELEGRAM_CHAT_ID`. В локальном прогоне вместо Docker Hub можно указать
`KITTYGRAM_IMAGE_PREFIX=localhost:5050/pr4` в переменных запуска `act`.
`KITTYGRAM_CI_PORT` позволяет запустить CI рядом с основным стендом.

```sh
IMAGE_PREFIX=localhost:5050/pr4 GATEWAY_PORT=9001 \
  docker compose -p kittygram-release -f docker-compose.production.yml pull
IMAGE_PREFIX=localhost:5050/pr4 GATEWAY_PORT=9001 \
  docker compose -p kittygram-release -f docker-compose.production.yml up -d
```

Для совместной работы с Taski добавьте маршруты из
`deploy/kittygram.nginx.conf` в существующий блок `server` Nginx.
Они направляют `/kittygram/` на порт 9000, а корневой маршрут обслуживает Taski.

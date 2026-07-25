# laravel_docker

Docker-окружение для локальной разработки на Laravel: nginx + PHP-FPM + MySQL + Redis + Memcached + Adminer + Mailpit + workspace-контейнер для CLI-разработки (composer, npm, artisan).

## Состав

| Сервис      | Что делает                                              | Порт (хост)         |
|-------------|----------------------------------------------------------|----------------------|
| `web_server`| nginx, отдаёт статику и проксирует `.php` в php-fpm       | 80, 443              |
| `php`       | PHP-FPM, исполняет код Laravel                            | внутренний (9000)    |
| `db`        | MySQL 8.0                                                  | 3306                 |
| `redis`     | Redis 7 (кэш/очереди/сессии)                               | внутренний           |
| `memcached` | Memcached                                                   | внутренний           |
| `adminer`   | Веб-интерфейс для БД                                       | 8080                 |
| `mailpit`   | Перехват почты для разработки (SMTP + веб-интерфейс)       | 8025 (UI), 1025 (SMTP)|
| `workspace` | Контейнер для CLI: composer, npm/yarn/pnpm, git, zsh, artisan | — (запускается вручную)|

---

## 1. Требования

- Docker Engine + Docker Compose v2 (`docker compose`, не `docker-compose`)
- Свободные порты 80, 443, 3306, 8025, 8080 на хосте (либо поменяйте в `.env`)

---

## 2. Первый запуск

### 2.1. Клонировать репозиторий с docker-окружением
```bash
git clone https://github.com/At0m1c/laraveldocker laravel_docker
cd laravel_docker
```

### 2.2. Настроить `.env`
Скопируйте пример (если его ещё нет) и отредактируйте:
```bash
cp .env.example .env   # если есть пример, иначе просто правьте .env
```

Ключевые переменные:
```env
COMPOSE_PROJECT_NAME=laravel   # имя проекта в docker (влияет на имена контейнеров/volume)
PHP_VERSION=php83              # версия для контейнера php (FPM)
PHP_WORKSPACE_VERSION=8.3      # версия для workspace (CLI)
NODE_VERSION=22.11.0
WEB_SERVER_TYPE=nginx
DB_SERVER_TYPE=mysql
MYSQL_DATABASE=laravel
MYSQL_USER=laravel
MYSQL_PASSWORD=secret
MYSQL_ROOT_PASSWORD=secret
INTERFACE=0.0.0.0              # на каком интерфейсе публиковать порты (127.0.0.1 — если не нужен доступ извне)
SITE_PATH=./www                # куда положить код Laravel-приложения
```

> ⚠️ **Смените пароли** (`MYSQL_PASSWORD`, `MYSQL_ROOT_PASSWORD`) хотя бы на что-то не `secret`, особенно если `INTERFACE=0.0.0.0` (порт БД торчит наружу).

### 2.3. Положить/создать Laravel-приложение
Папка, указанная в `SITE_PATH` (по умолчанию `./www`), монтируется в контейнеры как `/var/www/laravel`.

**Вариант А — у вас уже есть проект:**
```bash
git clone <репозиторий_вашего_laravel_проекта> www
```

**Вариант Б — создать новый проект с нуля через workspace:**
```bash
docker compose --profile workspace up -d workspace
docker compose exec workspace bash

# внутри контейнера:
composer create-project laravel/laravel .
exit
```
(команда создаст Laravel прямо в `/var/www/laravel`, то есть в вашей `./www` на хосте)

### 2.4. Поднять окружение
```bash
docker compose up -d
```
Это поднимет `php`, `web_server`, `db`, `redis`, `memcached`, `adminer`, `mailpit`. Контейнер `workspace` **не стартует автоматически** — у него `profiles: [workspace]`, запускается отдельно (см. ниже).

### 2.5. Настроить Laravel `.env` внутри проекта
Зайдите в workspace и настройте подключение к БД по именам сервисов из docker-сети (не `localhost`!):
```bash
docker compose --profile workspace up -d workspace
docker compose exec workspace bash

cp .env.example .env
php artisan key:generate
```

В `www/.env` (Laravel-проекта) укажите:
```env
DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=laravel
DB_PASSWORD=secret

CACHE_STORE=redis
SESSION_DRIVER=redis
QUEUE_CONNECTION=redis
REDIS_HOST=redis
REDIS_PORT=6379

MAIL_MAILER=smtp
MAIL_HOST=mailpit
MAIL_PORT=1025
MAIL_ENCRYPTION=null
```
(значения `DB_USERNAME`/`DB_PASSWORD`/`DB_DATABASE` должны совпадать с корневым `.env` docker-compose)

### 2.6. Миграции
```bash
docker compose exec workspace php artisan migrate
```

### 2.7. Проверка
- Сайт: http://localhost (или http://laravel.local, если пропишете в `/etc/hosts`)
- Adminer (БД): http://localhost:8080 — Система: MySQL, Сервер: `db`, Логин/пароль как в `.env`
- Mailpit (письма): http://localhost:8025

---

## 3. Повседневные команды

### Запуск/остановка
```bash
docker compose up -d              # поднять всё, кроме workspace
docker compose down                # остановить и удалить контейнеры (volume останутся)
docker compose down -v             # + удалить volume (БД будет стёрта!)
docker compose restart web_server  # перезапустить один сервис
```

### Работа с workspace (composer/npm/artisan)
```bash
docker compose --profile workspace up -d workspace
docker compose exec workspace bash
```
Внутри доступны: `composer`, `php`, `npm`/`yarn`/`pnpm`, `git`, `zsh` (шелл по умолчанию), `artisan` через `php artisan ...`.

Можно и без входа в интерактивный шелл — разово:
```bash
docker compose exec workspace php artisan migrate
docker compose exec workspace composer install
docker compose exec workspace npm run build
```

### Логи
```bash
docker compose logs -f php
docker compose logs -f web_server
```
Логи также пишутся на хост в `./logs/{php,nginx,db}` (смонтированы volume’ами).

### Пересборка после правки Dockerfile
```bash
docker compose build php
docker compose build workspace
docker compose up -d
```

---

## 4. Как что-то добавить/поменять

### Сменить версию PHP
1. В `.env` меняете `PHP_VERSION` (для php-fpm контейнера) и/или `PHP_WORKSPACE_VERSION` (для CLI).
2. `docker compose build php workspace`
3. `docker compose up -d`

> Убедитесь, что образ `phpdockerio/php:$PHP_WORKSPACE_VERSION-cli` (и аналог для `php` сервиса) действительно существует под нужную версию.

### Добавить PHP-расширение
Отредактируйте нужный `Dockerfile` (для runtime — `php/Dockerfile` вашего PHP_VERSION, для CLI — `workspace/Dockerfile`), допишите пакет в список `apt-get install`, например:
```dockerfile
php$PHP_WORKSPACE_VERSION-imagick \
```
Пересоберите:
```bash
docker compose build workspace
docker compose up -d
```

### Изменить php.ini
Файл `workspace/php.ini` копируется в `/etc/php/$PHP_WORKSPACE_VERSION/cli/conf.d/90-custom.ini`. Для FPM-контейнера ищите аналогичный `php.ini` в папке `php/`.

### Добавить npm-пакет глобально в workspace
В `workspace/Dockerfile`:
```dockerfile
RUN npm install --global npm yarn pnpm@latest-10 <ваш-пакет>
```
Пересоберите workspace.

### Поменять nginx-конфиг
Правьте `nginx/conf/default.conf` (виртуальный хост), `nginx/conf/nginx.conf` (глобальные настройки), `nginx/conf/upstream.conf` (адрес php-fpm). После правки:
```bash
docker compose restart web_server
```
(пересборка не нужна — конфиги просто копируются, но раз образ уже собран, для новых конфигов нужен `docker compose build web_server && docker compose up -d`, если вы не подмонтировали их как volume; сейчас они COPY-ятся в образ на этапе билда)

### Добавить домен
Пропишите в `nginx/conf/default.conf` в `server_name`, добавьте домен в `/etc/hosts` на хосте:

### Добавить ещё один сервис (например Elasticsearch)
В `docker-compose.yml` добавьте блок по аналогии с `redis`/`memcached`:
```yaml
elasticsearch:
    image: elasticsearch:8.15.0
    networks:
        - laraveldock
    environment:
        - discovery.type=single-node
    restart: unless-stopped
```

### Очистка кэша Laravel
```bash
docker compose exec workspace php artisan config:clear
docker compose exec workspace php artisan cache:clear
docker compose exec workspace php artisan view:clear
```

---

## 5. Структура volume и что где хранится

- `./www` (или ваш `SITE_PATH`) → `/var/www/laravel` — код проекта, монтируется в `php`, `web_server`, `workspace`.
- `./logs/{php,nginx,db}` — логи сервисов, доступны с хоста.
- Docker volume `db` — данные MySQL (переживают `docker compose down`, стираются только через `down -v`).
- Docker volume `redis` — данные Redis.
- `~/.ssh` монтируется в workspace (`ro`) — чтобы `git clone`/`git push` по SSH работал без повторного ввода ключей.

---

## 6. Известные нюансы

- Порт БД (`3306`) торчит наружу на `${INTERFACE}` — если не нужен внешний доступ, поставьте `INTERFACE=127.0.0.1`.
- Контейнер `db` собирается из `./mysql/Dockerfile` (не готовый образ) — если добавляли `script.sql` под гранты для конкретного пользователя, проверьте, что имя пользователя там совпадает с `MYSQL_USER` из `.env`.
- `workspace` не стартует с `docker compose up -d` без флага `--profile workspace` — это осознанно, чтобы не гонять лишний контейнер, если он не нужен постоянно.
- `www-data` внутри контейнеров пересоздан с `uid=1000` — совпадает с большинством Linux-хостов по умолчанию, чтобы не было проблем с правами на файлы. Если на вашем хосте другой uid — поправьте `usermod -u XXXX www-data` в Dockerfile’ах.

---

## 7. Полезные команды одной строкой

```bash
# Полный сброс окружения (удалит БД!)
docker compose down -v && docker compose up -d

# Зайти в MySQL напрямую
docker compose exec db mysql -u laravel -p laravel

# Composer install/update
docker compose exec workspace composer install
docker compose exec workspace composer update

# Фронтенд-сборка
docker compose exec workspace npm install
docker compose exec workspace npm run dev
docker compose exec workspace npm run build

# Очереди
docker compose exec workspace php artisan queue:work
```

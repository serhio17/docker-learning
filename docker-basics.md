# Docker та Docker Compose — основні команди (Linux)

Короткий шпаргалковий посібник: від першого запуску контейнера до роботи з compose-проєктами.

---

## 1. Перевірка встановлення та статус

| Команда | Опис |
|---|---|
| `docker --version` | Показує версію Docker CLI. |
| `docker compose version` | Показує версію Docker Compose (v2, частина CLI). |
| `docker info` | Показує інформацію про демон: версію, backend, кількість контейнерів, диски. |
| `systemctl status docker` | Статус сервісу docker через systemd. |
| `sudo systemctl enable --now docker` | Запустити та увімкнути docker для автозапуску. |

## 2. Робота з образами (images)

| Команда | Опис |
|---|---|
| `docker pull nginx` | Завантажити образ з реєстру Docker Hub. |
| `docker pull ubuntu:22.04` | Завантажити образ з конкретним тегом (версією). |
| `docker images` | Список завантажених образів локально. |
| `docker image ls -a` | Аналог `docker images` (повний синтаксис). |
| `docker rmi nginx` | Видалити образ (не працює, якщо його використовують контейнери). |
| `docker image prune` | Прибрати всі «завислі» (dangling) образи — без тегів. |
| `docker build -t myapp:1.0 .` | Побудувати образ з Dockerfile в поточній папці і назвати його `myapp:1.0`. |

## 3. Запуск та керування контейнерами

| Команда | Опис |
|---|---|
| `docker run -d --name web -p 8080:80 nginx` | Запустити контейнер у фоновому режимі, назвати `web`, відобразити порт 8080 хоста на 80 контейнера. |
| `docker run --rm -it ubuntu:22.04 /bin/bash` | Запустити інтерактивний контейнер, який видалиться після виходу. |
| `docker ps` | Список активних контейнерів. |
| `docker ps -a` | Всі контейнери, включно зі зупиненими. |
| `docker ps --filter status=exited` | Тільки контейнери, які завершили роботу. |
| `docker stop web` | Гладко зупинити контейнер (SIGTERM, 10 с, потім SIGKILL). |
| `docker start web` | Запустити раніше створений контейнер знову. |
| `docker restart web` | Перезапустити контейнер. |
| `docker rm web` | Видалити зупинений контейнер. |
| `docker rm -f web` | Примусово видалити контейнер навіть якщо він працює. |
| `docker attach web` | Приєднатися до виводу працюючого контейнера (Ctrl+P, Ctrl+Q — від’єднатися). |
| `docker exec -it web bash` | Запустити команду (напр. shell) всередині працюючого контейнера. |
| `docker logs web` | Показати лог контейнера. |
| `docker logs -f --tail 100 web` | Останні 100 рядків логу + стежити в реальному часі. |
| `docker inspect web` | Повна JSON-інформація про контейнер (IP, порти, mount тощо). |
| `docker top web` | Процеси всередині контейнера. |
| `docker stats` | Миттєве споживання CPU/пам’яті контейнерами (Ctrl+C — вийти). |
| `docker update --restart=unless-stopped web` | Змінити політику автозапуску: завжди запускати разом з хостом. |
| `docker wait web` | Чекаємо, поки контейнер зупиниться, повертає код виходу. |

## 4. Файли та дані

| Команда | Опис |
|---|---|
| `docker cp web:/var/www/html/index.html ./` | Скопіювати файл **з** контейнера на хост. |
| `docker cp ./app.conf web:/etc/app/` | Скопіювати файл **на** хості у контейнер. |
| `docker run -v /host/path:/container/path ...` | Bind mount: спільна папка між хостом і контейнером. |
| `docker volume create data` | Створити іменований том Docker. |
| `docker volume ls` | Список томів. |
| `docker volume rm data` | Видалити том (остережно: дані зникають). |

## 5. Очищення та діагностика

| Команда | Опис |
|---|---|
| `docker system df` | Скільки місця займають образи, контейнери, томи. |
| `docker system prune` | Прибрати зупинені контейнери, сітки, dangling-образи. |
| `docker system prune -a --volumes` | Прибрати все, чим не користуються зараз (**видаляє й томи!**). |
| `docker logs --since 10m web` | Лог лише за останні 10 хвилин. |
| `docker events --since 1h` | Події Docker (запуск, зупинка, pull) за останню годину. |
| `journalctl -u docker -f` | Живий лог демона docker. |

## 6. Docker Compose

Файл `docker-compose.yml` описує всі сервіси проєкту. Команда `compose` виконується з папки з цим файлом.

### Старт/стоп

| Команда | Опис |
|---|---|
| `docker compose up -d` | Запустити всі сервіси у фоновому режимі. |
| `docker compose up -d --build` | Тільки що: ще й спочатку зібрати образи з Dockerfile. |
| `docker compose up -d web` | Запустити лише один конкретний сервіс (і його залежності). |
| `docker compose up` | Те саме, але на передньому плані — логи всіх сервісів одним потоком. |
| `docker compose up --scale worker=3` | Запустити, але сервіс `worker` — 3 інстанси. |
| `docker compose stop` | Зупинити всі сервіси (контейнери зберігаються). |
| `docker compose stop web` | Зупинити лише один сервіс. |
| `docker compose start web` | Знову запустити зупинений сервіс без пересоздання. |
| `docker compose down` | Зупинити **і видалити** контейнери та мережі проєкту. |
| `docker compose down -v` | Те саме + видалити томи (дані зникають!). |
| `docker compose down --remove-orphans` | При прибранні також видалити контейнери, яких вже немає в yml. |
| `docker compose restart` | Перезапустити всі сервіси. |
| `docker compose pull` | Перезавантажити образи за описом у yml. |
| `docker compose build` | Побудувати/перебудувати всі образи проєкту. |
| `docker compose build --no-cache web` | Пересібрати образ `web` без кешу. |

### Моніторинг

| Команда | Опис |
|---|---|
| `docker compose ps` | Статус контейнерів проєкту. |
| `docker compose ps -a` | Включно зі зупиненими. |
| `docker compose logs` | Логи всіх сервісів (Ctrl+C — вийти). |
| `docker compose logs -f web` | Живий лог одного сервісу. |
| `docker compose logs --tail 200 --since 30m` | Останні 200 рядків за 30 хвилин. |
| `docker compose config` | Показати фінальний конфіг yml (корисно для перевірки змінних, typos). |
| `docker compose top web` | Процеси сервісу. |
| `docker compose stats` | CPU/пам’ять за сервісами. |

### Робота всередині проєкту

| Команда | Опис |
|---|---|
| `docker compose exec web bash` | Shell всередині сервісу. |
| `docker compose exec web psql -U app` | Запустити одну команду всередині сервісу. |
| `docker compose run --rm web ./manage.py migrate` | Запустити разову задачу в окремому контейнері, видалити після. |
| `docker compose cp web:/var/log/app.log ./` | Копіювання файлів між контейнером і хостом. |

### Профілі та середовище

| Команда | Опис |
|---|---|
| `docker compose --profile test up -d` | Запустити додатково сервіси з профілем `test`. |
| `docker compose --env-file .env.local up -d` | Зчитати змінні з альтернативного `.env` файлу. |
| `docker compose -f docker-compose.dev.yml up -d` | Використати інший yml-файл (наприклад, для dev). |
| `docker compose -f a.yml -f a.override.yml up -d` | Налаштувати дві конфігурації — друга перевизначає першу. |

## 7. Типові сесії «першого дня»

```bash
# 1. Перевірити, що все працює
docker info
docker run --rm hello-world

# 2. Перший веб-контейнер
docker run -d --name web -p 8080:80 nginx
curl -I http://localhost:8080
docker logs web --tail 20
docker stop web && docker rm web

# 3. Перший compose-проєкт
mkdir myapp && cd myapp
# створити docker-compose.yml
docker compose up -d
docker compose ps
docker compose logs -f
docker compose down
```

---

### Дрібні поради

- **Ctrl+P, Ctrl+Q** — вийти з `attach` без зупинки контейнера.
- **Ctrl+C** — вийти з `logs -f`, `compose up` (на передньому плані).
- **`docker system prune`** — робити після кожного навчального тижня, щоб віртуалка не забивалась.
- Якщо контейнер «розлітається» одразу — дивіться `docker logs <name>` і `docker inspect <name>`.
- Назви команд: `docker compose` (v2, рекомендовано) vs старий `docker-compose` з дефісом.

---

## 8. Приклад `docker-compose.yml` — MySQL + phpMyAdmin

Один із найчастіших сценаріїв: база даних MySQL + веб-інтерфейс для роботи з нею (phpMyAdmin).

```yaml
services:
  mysql:
    image: mysql:8.0
    container_name: mysql_db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql
  phpmyadmin:
    image: phpmyadmin:latest
    container_name: phpmyadmin_ui
    restart: always
    depends_on:
      - mysql
    environment:
      PMA_HOST: mysql
      PMA_PORT: 3306
    ports:
      - "8080:80"
volumes:
  mysql_data:
```

### Розбір по рядках

#### `services:`
Кореневий блок: перелік усіх сервісів (контейнерів) проєкту. Кожен ключ під ним — назва сервісу, яку Docker Compose використовує для його ідентифікації (`docker compose up mysql`, `docker compose logs phpmyadmin` тощо).

#### Сервіс `mysql:`
Це назва сервісу в yml. Вона ж буде DNS-іменем у спільній мережі проєкту — тому phpMyAdmin згодом звернеться саме до `mysql`.

| Рядок                                         | Опис                                                                                                                                                                                                                           |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `image: mysql:8.0`                            | Який образ запускати: MySQL версії 8.0 з Docker Hub. Теґ фіксує велику версію — нові патчі завантажуються автоматично, 5.x чи 9.x — ні.                                                                                        |
| `container_name: mysql_db`                    | Примусова назва контейнера. Без цього compose генерує назву на кшталт `myapp-mysql-1`. Зручно, щоб писати просто `docker exec -it mysql_db mysql`.                                                                             |
| `restart: always`                             | Політика автозапуску: якщо контейнер зупинився (крах, перезавантаження хоста) — Docker знову його підніме. Інші варіанти: `no`, `on-failure`, `unless-stopped`.                                                                |
| `environment:`                                | Секція змінних середовища, що потрапляють у контейнер при старті. Для MySQL потрібні **до першого старту** — саме на них образ створює root-пароль і базу.                                                                     |
| `MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}` | Пароль користувача `root` для MySQL. `${VAR}` — підставляється зі змінної середовища хоста або з файла `.env` у папці проєкту (без `export`).                                                                                  |
| `MYSQL_DATABASE: ${MYSQL_DATABASE}`           | Назва бази, яку образ створить автоматично при першому запуску.                                                                                                                                                                |
| `MYSQL_USER: ${MYSQL_USER}`                   | Додатковий (не-root) користувач, якому дається доступ до бази з попереднього ряду.                                                                                                                                             |
| `MYSQL_PASSWORD: ${MYSQL_PASSWORD}`           | Пароль цього користувача.                                                                                                                                                                                                      |
| `ports:`                                      | Публікація портів. Формат `"<порт хоста>:<порт контейнера>"`.                                                                                                                                                                  |
| `- "3306:3306"`                               | Порт 3306 хоста проброшений на 3306 контейнера. Тепер `mysql://localhost:3306` з хоста потрапить у контейнер. Для розробки — ок; у продакшені краще цей рядок прибрати, щоб MySQL був доступний лише всередині мережі compose. |
| `volumes:`                                    | Секція томи — зберігання даних поза контейнером.                                                                                                                                                                               |
| `- mysql_data:/var/lib/mysql`                 | Іменований том `mysql_data` (об’явлений внизу у глобальному `volumes:`) прикріплений до `/var/lib/mysql` — стандартна папка даних MySQL. Після `docker compose down` дані баз живуть у томі; зникають лише при `down -v`.      |

#### Сервіс `phpmyadmin:`
Web-інтерфейс для керування MySQL через браузер.

| Рядок | Опис |
|---|---|
| `image: phpmyadmin:latest` | Завантажити останню версію phpMyAdmin. `latest` — плаваючий теґ: кожен `docker compose pull` може дати іншу версію, тому для стабільних середовищ краще фіксувати версію. |
| `container_name: phpmyadmin_ui` | Назва контейнера: `phpmyadmin_ui`. |
| `restart: always` | Те саме що й для mysql — автоматичний рестарт при падінні/реботі. |
| `depends_on:` | Порядок старту: compose спершу підніме `mysql`, потім `phpmyadmin`. ⚠️ Це **не** чекає, доки MySQL реально прийматиме з’єднання — лише створює контейнер. Для справжнього чекування в compose v2 є `condition: service_healthy` + `healthcheck`. |
| `- mysql` | Залежність саме від сервісу `mysql` (назва зверху). |
| `environment:` | Змінні для phpMyAdmin. |
| `PMA_HOST: mysql` | До якого хоста phpMyAdmin намагатиметься під’єднатись. `mysql` — DNS-ім’я сервісу в мережі compose, яке compose сам створює. Саме завдяки цьому phpMyAdmin бачить MySQL без IP і без публікації портів. |
| `PMA_PORT: 3306` | Порт на тому хості. Стандартний для MySQL, за замовчуванням уже 3306, але краще вказати явно. |
| `ports:` | Публікація портів. |
| `- "8080:80"` | Хост: 8080 → контейнер: 80 (phpMyAdmin слухає на 80). Після `up` інтерфейс відкривається за `http://localhost:8080`. |

#### `volumes:` (глобальний блок)
Об’явлення іменованих томів проєкту. Без цього рядка `mysql_data` у секції сервісу був би невалідним.

| Рядок | Опис |
|---|---|
| `mysql_data:` | Створює іменований том `mysql_data`. Місце зберігання: `/var/lib/docker/volumes/<project>_mysql_data/_data`. Дані переживають видалення контейнера, доки не видалимий сам том (`docker volume rm`, `docker compose down -v`). |

### Як запустити

1. Створити поруч із `docker-compose.yml` файл `.env`:

   ```env
   MYSQL_ROOT_PASSWORD=root_secret
   MYSQL_DATABASE=app_db
   MYSQL_USER=app
   MYSQL_PASSWORD=app_secret
   ```

2. Далі:

   ```bash
   docker compose up -d        # підняти все у фоні
   docker compose ps            # перевірити, що два сервіси Up
   docker compose logs -f       # дивитись логи
   ```

3. У браузері відкрити `http://localhost:8080`, увійти з `root` / `root_secret`.

4. Зупинити й прибрати:

   ```bash
   docker compose down        # контейнери зникнуть, том mysql_data — ні
   docker compose down -v     # зникне й том (дані БД вилучаться!)
   ```

### Що перевірити під час практики

- `docker compose ps` — обидва сервіси в стані `Up`.
- `docker compose logs mysql | tail -50` — лог першого запуску MySQL.
- `docker compose exec phpmyadmin_ui ping mysql` — перевірити мережу між контейнерами.
- `docker volume ls` — знайти том `mysql_data`.
- `docker compose down` → `docker compose up -d` → перевірити, що дані БД ще на місці (том живий).
- `docker compose down -v` → `docker compose up -d` → база порожня (том видалено).

[← К обзору](Home) · [Далее: 2. Устройство платформы →](Platform-Model)

# 1. Быстрый старт за 15 минут

Чтобы познакомиться с ISPF на своей рабочей машине, не нужно поднимать PostgreSQL, брокеры или внешнюю авторизацию. В локальном режиме всё хранится в одном файле встроенной базы H2.

---

## Шаг 1. Запустите сервер одним из трёх способов

### Способ А — Готовый переносной архив (проще всего)

1. Убедитесь, что установлена **Java (JDK) 25**.
2. Скачайте архив **`ispf-*-portable.zip`** со страницы [GitHub Releases](https://github.com/iot-solutions-ru/ispf/releases) и распакуйте его.
3. Запустите стартовый файл:
   - **Windows:** `start.bat`
   - **Linux / macOS:** `./start.sh`

После старта в папке `data/` автоматически создастся база `ispf-local.mv.db`, а веб-консоль станет доступна на **http://localhost:8080**.

### Способ Б — Контейнер Docker

```bash
docker pull ghcr.io/iot-solutions-ru/ispf-server:latest
docker run --rm -p 8080:8080 -v ispf-data:/opt/ispf/data ghcr.io/iot-solutions-ru/ispf-server:latest
```

Откройте **http://localhost:8080**.

### Способ В — Из исходного кода (для разработчиков)

Потребуются **JDK 25** и **Node.js 20+**:

```bash
# Терминал 1 — сервер API (профиль local, файловая H2)
./gradlew :packages:ispf-server:bootRun --args="--spring.profiles.active=local"

# Терминал 2 — фронтенд веб-консоли
cd apps/web-console && npm install && npm run dev
```

При запуске через Vite консоль открывается на порту **http://localhost:5173** (все запросы к `/api` и `/ws` автоматически проксируются на `:8080`).

---

## Шаг 2. Войдите в веб-консоль

На чистой базе уже созданы тестовые пользователи:

| Логин / пароль | Назначение |
|----------------|------------|
| **`admin` / `admin`** | Консоль администратора: дерево объектов, настройка драйверов, конструкторы экранов и процессов |
| **`operator` / `operator`** | Сразу открывает полноэкранное рабочее место дежурного оператора |

Войдите под **`admin` / `admin`**. Переключить язык интерфейса (**Русский / English**) можно в правом верхнем углу.

![Дерево объектов после первого входа](https://raw.githubusercontent.com/iot-solutions-ru/ispf/main/docs/assets/ispf-object-tree.png)

---

## Шаг 3. Посмотрите готовый пример в дереве объектов

Раскройте в левой панели ветку `root` → `platform`:

1. **`devices` → `demo-sensor-01`** — учебный датчик температуры. В правой панели свойств (**Inspector**) видны его переменные: `temperature` (текущая температура), `threshold` (порог срабатывания тревоги) и `alarmActive` (флаг аварии).
2. **`dashboards` → `demo-sensor`** (двойной клик) — откроется визуальный конструктор экрана с привязанными к датчику виджетами.
3. **`alert-rules` → `temperature-threshold-exceeded`** — правило тревоги, проверяющее превышение порога.
4. **`workflows` → `demo-alarm-handler`** (двойной клик) — схема процесса BPMN для обработки тревоги оператором.

---

## Шаг 4. Запустите опрос датчика и откройте пульт оператора

Запустите драйвер симулятора на `demo-sensor-01` прямо из панели устройства в консоли (или через API):

```bash
TOKEN=$(curl -s -X POST http://localhost:8080/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin"}' | jq -r .token)

curl -X POST "http://localhost:8080/api/v1/drivers/runtime/start?devicePath=root.platform.devices.demo-sensor-01" \
  -H "Authorization: Bearer $TOKEN"
```

Температура начнёт меняться по синусоиде. Когда значение поднимется выше уставки `threshold`, сработает тревога и появится запись в журнале событий.

Теперь откройте соседнюю вкладку браузера по адресу **http://localhost:8080?mode=operator** (или `:5173?mode=operator`): вы увидите чистый операторский экран без дерева настроек — именно так с системой работает сменный персонал.

---

**Подробная справка в репозитории:** [Быстрый старт](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/getting-started.md) · [Развёртывание в продакшене (PostgreSQL, Docker, Linux)](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/deployment.md).

**Следующий раздел:** **[2. Устройство платформы и модель объектов →](Platform-Model)**

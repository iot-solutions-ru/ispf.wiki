**English:** [Home](Home)

# ISPF

**Одна self-hosted система для площадки.** Устройства в сети, экраны оператора, аварии, история, производственный учёт и процессы между ними. Одно дерево объектов, один API, одна консоль — на вашем сервере или в вашем облаке.

Эта вики — короткая карта для читателя. Текст, который едет вместе с кодом, лежит в репозитории и остаётся источником правды:

- English (канон): [docs/en](https://github.com/iot-solutions-ru/ispf/tree/main/docs/en) · [каталог](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/readme.md)
- Русский: [docs/ru](https://github.com/iot-solutions-ru/ispf/tree/main/docs/ru) · [каталог](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/readme.md)
- Сайт: [ispf.ai](https://ispf.ai) · Демо: [demo.iot-solutions.ru](https://demo.iot-solutions.ru/) · Код: [iot-solutions-ru/ispf](https://github.com/iot-solutions-ru/ispf)

Ссылки ниже ведут на `main`. Документация релиза совпадает с файлами в теге этого релиза.

![Операторский HMI ISPF](https://raw.githubusercontent.com/iot-solutions-ru/ispf/main/docs/assets/ispf-operator-hmi.png)

## Идея

Устройство, дашборд, правило аварии, коррелятор и BPMN-процесс — узлы одного дерева. Со всеми ними говорят одним способом.

| Часть | Где живёт |
| --- | --- |
| Теги, экраны, аварии, процессы | Одно дерево объектов (`root.platform…`) |
| Оркестрация и логика двойника | Хаб **SINGLETON** (один на решение) или двойник **INSTANCE** |
| Датчики, ПЛК, симуляторы | Дочерние **DEVICE**: драйвер и телеметрия |
| Экран оператора площадки | React-приложение по адресу `/apps/<appId>/`, ставится как ui-pack |
| Как решение уезжает с ноутбука | `ispf pack` / deploy бандла или Application Git |

Логика живёт на платформе: модели, переменные, события, функции и процессы. Решение — это декларативная конфигурация, которую отгружают бандлом.

Дальше: [Архитектура](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/architecture.md) · [Модель объектов](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/object-model.md) · [Принципы приложений](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/application-principles.md)

## За 60 секунд

| Вопрос | Ответ |
| --- | --- |
| Где живёт решение? | Дерево объектов, один runtime |
| Куда класть логику? | Хаб SINGLETON или двойник INSTANCE |
| Как отгружать? | Бандл (`ispf pack` / deploy) и при необходимости ui-pack |
| На что смотреть? | Тяжёлая логика в виджетах, журнал событий MQTT на потоке, циклы binding — [anti-patterns](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/anti-patterns.md) |

Карта обучения (первый час, первое решение, по роли): [Обучение ISPF](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/learn.md).

## Попробовать (около 15 минут)

1. Скачайте `ispf-*-portable.zip` из [Releases](https://github.com/iot-solutions-ru/ispf/releases) (JDK 25).
2. Распакуйте и запустите `start.bat` (Windows) или `./start.sh` (Linux / macOS). В переносной сборке база — встроенная H2. PostgreSQL не нужен.
3. Откройте http://localhost:8080 и войдите как `admin` / `admin`.
4. Экраны оператора (тот же UI, без дерева администратора): http://localhost:8080?mode=operator
5. Пройдите демо, которое создаётся при первом старте: `devices.demo-sensor-01` → правило аварии по температуре → `dashboards.demo-sensor`.

Запуск из исходников, контейнер и следующие шаги: [Быстрый старт](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/getting-started.md).

## Куда дальше

| Я… | Читать |
| --- | --- |
| Учусь или учу | [Обучение](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/learn.md) |
| Пробую продукт | [Быстрый старт](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/getting-started.md) → [Оператор](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/operator-guide.md) |
| Собираю решение | [Разработчик решений](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/solution-developer-guide.md) · [Приложения](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/applications.md) · [Внешняя AI IDE](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/external-ide.md) |
| Подключаю OT / драйверы | [Драйверы](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/drivers.md) |
| Делаю HMI / SCADA | [Дашборды](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/dashboards.md) · [SCADA](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/scada.md) · [Виджеты](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/widgets.md) |
| Пишу выражения | [Язык выражений](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/expression-language.md) · [Привязки](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/bindings.md) |
| Аварии и процессы | [Автоматизация](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/automation.md) · [Workflows](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/workflows.md) |
| Разворачиваю и сопровождаю | [Развёртывание](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/deployment.md) · [Безопасность](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/security.md) |
| Правлю ядро | [Быстрый старт — вклад](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/getting-started.md) · [Тестирование](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/testing.md) · [ADR](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/decisions/readme.md) |

Полный каталог: [docs/ru/readme.md](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/readme.md).

## Что реально работает

**Поле и IoT.** Пакеты драйверов: Modbus, OPC UA, S7, MQTT, SNMP, BACnet, IEC-104, DNP3, JDBC и длинный хвост лабораторных кодеков. Зрелость по протоколам: [драйверы](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/drivers.md).

**SCADA и HMI.** Мнемосхемы в браузере, символ привязан к переменной, команда на устройство с того же экрана. Дашборды: тренды, таблицы, карты, таблицы-листы. Режим оператора — те же экраны без дерева администратора. [SCADA](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/scada.md) · [Дашборды](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/dashboards.md)

**Аварии и сменная работа.** Условие CEL на переменной порождает событие. Коррелятор может запустить BPMN-процесс. Процесс ждёт оператора, вызывает функцию или ветвится. [Автоматизация](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/automation.md) · [Workflows](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/workflows.md)

**История.** Экран читает последнее значение. Тренды и сменные отчёты читают историк. Локальный профиль — файловая H2. В промышленном контуре горячий ярус — PostgreSQL/Timescale, тёплый — ClickHouse, холодный экспорт — Parquet. [Ярусы историка](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/historian-tiers.md)

**MES и двойники.** Линии, смены, OEE, партии и диспетчеризация — конфигурация на дереве. Хаб INSTANCE — двойник со своей логикой (ферма, склад, магазин, площадка). Его экран оператора — ui-pack. [MES](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/mes.md) · [Маркетплейс](https://marketplace.ispf.ai)

**Ассистент.** Задачу пишут в консоли. Агент раскладывает устройства, экраны и правила, показывает каждый шаг и ждёт подтверждения, прежде чем записать. [AI development](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/ai-development.md)

## Репозиторий

```text
packages/          Ядро, CEL, драйверы, сервер (Spring Boot)
apps/web-console/  React: консоль администратора и оператора
examples/          Демо, эталоны MES и HVAC, лаборатории
docs/en, docs/ru   Канон на английском и русское зеркало
deploy/            Compose, VPS, edge
```

Стек: Java 25, Spring Boot 4, React 19, PostgreSQL. Лицензия: [GNU AGPL v3](https://github.com/iot-solutions-ru/ispf/blob/main/LICENSE), плюс опциональная [коммерческая двойная лицензия](https://github.com/iot-solutions-ru/ispf/blob/main/docs/ru/license.md).

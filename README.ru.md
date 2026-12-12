# Сервер бронирования переговорных комнат

[English](README.md)

Сервис на Kotlin и Spring Boot предоставляет [GraphQL API](src/main/resources/graphql/schema.graphqls) для [Android-клиента](https://github.com/Gribbirg/booking-conference-rooms-client-android). Можно посмотреть список переговорных, запросить встречи во всех комнатах или в одной и создать встречу через `addConference`.

## Локальный запуск

Понадобятся JDK 21, Gradle Wrapper из репозитория и PostgreSQL с клиентом `psql`. Создайте пустую локальную базу. Для инициализации нужны права на установку расширения `uuid-ossp` и создание таблиц.

1. Задайте для `psql` переменные окружения `PGHOST`, `PGPORT`, `PGDATABASE` и `PGUSER`.
2. Настройте Spring на ту же базу через переменные окружения `SPRING_DATASOURCE_URL` (например, `jdbc:postgresql://localhost:5432/booking`), `SPRING_DATASOURCE_USERNAME` и `SPRING_DATASOURCE_PASSWORD`.
3. Из корня репозитория создайте таблицы, один раз добавьте пять тестовых комнат и запустите сервер. В Windows используйте `.\gradlew.bat` вместо `./gradlew`.

```sh
psql -v ON_ERROR_STOP=1 -f src/main/resources/static/init.sql
psql -v ON_ERROR_STOP=1 -f src/main/resources/static/insert.sql
./gradlew bootRun
```

При следующих запусках достаточно `./gradlew bootRun`. Повторное выполнение `insert.sql` создаст дубликаты комнат.

## Проверка API

Команда `./gradlew build` компилирует и упаковывает сервис. Автоматических тестов пока нет. Откройте [GraphiQL](http://localhost:8888/graphiql) и выполните запрос к [GraphQL API](http://localhost:8888/graphql).

```graphql
query Rooms {
  conferenceRooms {
    id
    name
    floor
    maxPeople
  }
}
```

После первой загрузки данных запрос должен вернуть комнаты от Room A до Room E с их UUID. Передайте один из UUID в аргументе `roomId` запроса `conferencesByRoom`. Изначально расписание комнаты должно быть пустым.

При создании встречи укажите время со смещением относительно UTC и идентификатор существующей комнаты. Сервис не проверяет, что конец встречи позже начала и что встреча не пересекается с другими.

## Участие в разработке

Прочитайте [AGENTS.md](AGENTS.md) и [CONTRIBUTING.md](CONTRIBUTING.md). Создайте тематическую ветку от `master` и откройте pull request в `master` с описанием проверки. Слияние выполняется вручную после ревью.

См. [архитектуру](docs/architecture.md), [журнал решений](docs/decisions/README.md) и [историю изменений](CHANGELOG.md).

## CI и ручная доставка

Для каждого PR автоматически проверяются название ветки, заголовок и документация. При изменениях приложения дополнительно выполняется `bash ./gradlew --no-daemon build` без учётных данных для доставки. Развёртывание JAR на сервере выполняется только при ручном запуске [**Deploy booking service**](.github/workflows/deploy.yml) в GitHub Actions на ветке `master` (`workflow_dispatch`). Перед запуском проверьте ревизию и получателя. Открытие PR и отправка коммитов доставку не запускают.

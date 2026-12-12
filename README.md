# Conference room booking backend

[Русский](README.ru.md)

This Kotlin and Spring Boot service provides a [GraphQL API](src/main/resources/graphql/schema.graphqls) for the [Android client](https://github.com/Gribbirg/booking-conference-rooms-client-android). Clients can browse rooms, list meetings across all rooms or in one room, and create a meeting with `addConference`.

## Run locally

Use JDK 21, the included Gradle wrapper, and PostgreSQL with `psql`. Create an empty local database. The setup role needs permission to install `uuid-ossp` and create tables.

1. Set `PGHOST`, `PGPORT`, `PGDATABASE` and `PGUSER` for `psql`.
2. Point Spring at the same database. Set `SPRING_DATASOURCE_URL` (for example, `jdbc:postgresql://localhost:5432/booking`), `SPRING_DATASOURCE_USERNAME` and `SPRING_DATASOURCE_PASSWORD` in your environment.
3. From the repository root, initialize the tables, insert the five sample rooms once, then start the server. On Windows, use `.\gradlew.bat` in place of `./gradlew`.

```sh
psql -v ON_ERROR_STOP=1 -f src/main/resources/static/init.sql
psql -v ON_ERROR_STOP=1 -f src/main/resources/static/insert.sql
./gradlew bootRun
```

For subsequent starts, run only `./gradlew bootRun`. Repeating the insert creates duplicate rooms.

## Verify the API

Run `./gradlew build` to compile and package the service. There are no test sources yet. Open [GraphiQL](http://localhost:8888/graphiql) and run this query against [the GraphQL endpoint](http://localhost:8888/graphql).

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

A freshly seeded database should return Room A through Room E with UUIDs. Use one UUID as `roomId` in `conferencesByRoom` to check the room's schedule. It should initially be empty.

When creating meetings, supply timestamps with UTC offsets and an existing room ID. The service does not check whether the end follows the start or whether another meeting overlaps.

## Contributing

Read [AGENTS.md](AGENTS.md) and [CONTRIBUTING.md](CONTRIBUTING.md). Create a topic branch from `master`, include verification steps in a pull request targeting `master`, and merge manually after review.

See the [architecture](docs/architecture.md), [decision log](docs/decisions/README.md) and [changelog](CHANGELOG.md).

## CI and manual delivery

Pull requests automatically check naming and documentation. Changes to the application also run `bash ./gradlew --no-daemon build` without delivery credentials. JAR deployment to the VM requires a manual [**Deploy booking service**](.github/workflows/deploy.yml) run in GitHub Actions on `master` (`workflow_dispatch`). Review the revision and destination before starting it. Neither pushes nor pull requests deliver artifacts.

# Conference room booking architecture

## Runtime and contract

[BookingConferenceRoomsBackendApplication.kt](../src/main/kotlin/ru/mirea/bookingconferencerooms/BookingConferenceRoomsBackendApplication.kt) starts Spring Boot. Paths below refer to the [Kotlin package](../src/main/kotlin/ru/mirea/bookingconferencerooms/). [application.yaml](../src/main/resources/application.yaml) selects port 8888, enables GraphiQL and configures the PostgreSQL data source.

HTTP clients send GraphQL operations to `/graphql`. The [schema](../src/main/resources/graphql/schema.graphqls) defines the client contract. `config/ExtendedScalarTypeConfig.kt` registers the UUID and DateTime scalars from GraphQL Java Extended Scalars. Spring binds mutation arguments to `models/dto/ConferenceInput.kt`, which uses UUID for the room and OffsetDateTime for both timestamps.

## Request paths

| GraphQL field | Kotlin path | Database operation |
| --- | --- | --- |
| `conferenceRooms`, `conferenceRoom` | `controller/ConferenceRoomController.kt` → `service/ConferenceRoomService.kt` | `ConferenceRoomRepository.findAll` or `findById` on `conference_rooms` |
| `conferences`, `conferencesByRoom` | `controller/ConferenceController.kt` → `service/ConferenceService.kt` | `ConferenceRepository.findAll` or `findAllByRoomId` on `conferences` |
| `addConference` | `ConferenceController` → `ConferenceService.addConference` → `ConferenceInput.toEntity` | `ConferenceRepository.save` |
| `Conference.room` | `ConferenceController.getRoom` → `ConferenceRoomService.getById` | Separate room lookup by the stored `roomId` when the field is selected |

The Spring Data JPA interfaces in `repository/` use the entities in `models/Conference.kt` and `models/ConferenceRoom.kt`. A conference stores a room UUID. The field resolver supplies the nested GraphQL object. Selecting rooms for a list of meetings can trigger repeated lookups.

## Persistence boundaries

[init.sql](../src/main/resources/static/init.sql) installs `uuid-ossp` and creates both tables. [insert.sql](../src/main/resources/static/insert.sql) adds five rooms on every execution. These scripts live under static resources and require manual initialization.

- The mutation requires a name, author ID, start, end and room ID. The caller supplies the author ID. The service copies these fields directly into the entity without checking interval order or overlapping bookings.
- PostgreSQL enforces a foreign key for non-null room IDs. The SQL column permits null, while the entity and GraphQL `Conference.room` require a room. Keep every stored meeting linked to a valid room. The room service calls `findById(id).get()`, so a missing room raises an exception.
- The SQL timestamps have no time zone. The original offset cannot be recovered from those columns alone. Check round trips with explicit offsets when changing time handling.

## Verification

Follow the [local setup and room query](../README.md#run-locally). In a disposable database, select two room IDs, create a meeting in the first with `addConference` and request its `id`, `room { id }`, `startTime` and `endTime`. Check that `conferencesByRoom` returns the new ID only for the first room and that the returned times represent the intended instants. The schema has no delete mutation.

Record design changes and trade-offs in the [decision log](decisions/README.md).

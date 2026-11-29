# service-turns

Servicio de turnos y reservas del proyecto integrador 2026 (sistema distribuido de turnos).
Autora: Rivadeneira Marina.

Construye la disponibilidad de turnos combinando las agendas vigentes de service-catalog con las ocupaciones que informa la cátedra, y
gestiona el proceso de reserva de cada usuario: bloqueo temporal (hold), confirmación inicial por REST, pedido y envío del teléfono por
Kafka, y resultado final (confirmada, rechazada, vencida o inválida). Cada reserva pertenece al usuario que la inició. Se recupera de
mensajes duplicados o perdidos, vencimientos y reinicios. Es un caso de estudio académico con datos ficticios.

## Requisitos
- Java 21 y Docker con Docker Compose.
- openssl, para generar el secreto del JWT.
- **service-catalog** en ejecución: turns le pide los profesionales y sus agendas, y es quien registra a los usuarios y emite los JWT.
- Para reservar: acceso a la red de la cátedra (ZeroTier) y la cuenta técnica del proyecto, la misma que usa service-catalog.

## Configuración
1. Copiar el archivo de ejemplo: `cp .env.example .env`
2. Completar `JWT_SECRET` (obligatoria) con **el mismo valor que usa service-catalog**: `openssl rand -base64 64 | tr -d '\n'`
3. Para reservar, completar las variables `CATEDRA_*` con lo que devuelve la autenticación de la cuenta técnica: `id_token` para
   `CATEDRA_JWT_TOKEN`, y de `integration`: `groupId`, `kafkaBootstrapServers`, `kafkaConsumerGroupId`, `kafkaAppointmentActionsTopic`
   y `kafkaAppointmentPhoneTopic`. La URL base de la API la informa la cátedra.

| Variable | Obligatoria | Descripción |
|---|---|---|
| JWT_SECRET | Sí | Secreto Base64 (mínimo 64 bytes), el mismo que service-catalog |
| CATALOG_API_BASE_URL | Sí | URL de service-catalog (por defecto `http://localhost:8080`) |
| CATEDRA_API_BASE_URL, CATEDRA_JWT_TOKEN | Para reservar | API REST de la cátedra y JWT técnico |
| CATEDRA_GROUP_ID | Para enviar el teléfono | groupId técnico de la integración |
| CATEDRA_KAFKA_BOOTSTRAP_SERVERS, CATEDRA_KAFKA_CONSUMER_GROUP_ID | Para reservar | Kafka de la cátedra |
| CATEDRA_KAFKA_APPOINTMENT_ACTIONS_TOPIC, CATEDRA_KAFKA_APPOINTMENT_PHONE_TOPIC | Para reservar | Topics de eventos y del teléfono |
| POSTGRES_DB, POSTGRES_USER, POSTGRES_PASSWORD, POSTGRES_PORT | No | PostgreSQL propio del servicio (puerto 5433) |
| SERVER_PORT, APP_PORT | No | Puerto del servicio (8081) |
| TURNS_TIMEZONE | No | Zona horaria de atención |
| READ_RETRY_*, RECOVERY_*, *_TIMEOUT_MS | No | Reintentos, recuperación y tiempos de espera |
| CORS_ALLOWED_ORIGINS | No | Orígenes CORS permitidos (vacío: ninguno) |

## Ejecución con Docker
```bash
docker compose --profile app up -d --build
```
Levanta PostgreSQL y el servicio en `http://localhost:8081`. El servicio llama a service-catalog en el host (`host.docker.internal`) y usa
REST y Kafka de la cátedra con lo definido en `.env`. Para comprobar que está vivo: `curl -i http://localhost:8081/api/reservations`
responde 401.

| Acción | Comando |
|---|---|
| Ver estado | `docker compose ps` |
| Ver logs del servicio | `docker compose logs -f turns-service` |
| Detener (conserva los datos) | `docker compose --profile app down` |
| Borrar todo, incluidos los datos | `docker compose --profile app down -v` |

## Ejecución desde el IDE o con Maven
`docker compose up -d` levanta PostgreSQL y Kafka locales, sin el servicio. Después:
```bash
JWT_SECRET="<el mismo valor que service-catalog>" ./mvnw spring-boot:run
```
Sin las variables de la cátedra el servicio funciona, pero no puede reservar. Para reservar, agregar a la ejecución las variables
`CATEDRA_*`. No se carga el `.env` completo en la terminal: las variables vacías pisan los valores por defecto.

## Pruebas
```bash
docker compose up -d
./mvnw clean test
```
Las pruebas de integración usan el PostgreSQL y el Kafka del compose (puertos 5433 y 9095). La terminal no debe tener definidas las
variables de la cátedra ni `JWT_SECRET`: las pruebas usan su propia configuración (`src/test/resources/config`). Cada prueba borra
solo los datos que crea. La recuperación de reservas está apagada en las pruebas.

## API
Todas las rutas exigen `Authorization: Bearer <id_token>`, con el token que emite service-catalog (`POST /api/authenticate`).

| Método y ruta | Descripción |
|---|---|
| GET /api/availability?professionalId&date | Turnos libres de un profesional en una fecha (yyyy-MM-dd) |
| POST /api/reservations | Inicia la reserva y crea el bloqueo temporal (201; 200 si el pedido se repite) |
| GET /api/reservations?status= | Mis reservas, de la más nueva a la más vieja (hasta 100) |
| GET /api/reservations/{id} | Una reserva propia |
| POST /api/reservations/{id}/confirm | Confirmación inicial: la cátedra pide el teléfono (202) |
| POST /api/reservations/{id}/phone | Informa el teléfono (202); el resultado llega por Kafka |
| POST /api/reservations/{id}/cancel | Cancela una reserva confirmada; cuerpo opcional `{"reason": "..."}` |
| POST /api/reservations/{id}/refresh | Consulta a la cátedra el estado real y converge |

```bash
curl "http://localhost:8081/api/availability?professionalId=15&date=2026-12-07" -H "Authorization: Bearer <id_token>"
curl -X POST http://localhost:8081/api/reservations -H "Authorization: Bearer <id_token>" -H "Content-Type: application/json" \
  -d '{"professionalId":15,"date":"2026-12-07","startTime":"09:30","patientFirstName":"Juan","patientLastName":"Perez"}'
```
Los errores salen en `application/problem+json` con un `code` estable. La reserva de otro usuario responde 404.

## Estados de una reserva
| Estado | Significado |
|---|---|
| STARTED | Intención registrada; todavía sin bloqueo en la cátedra |
| HELD | Bloqueo temporal creado |
| WAITING_FOR_PHONE | Confirmación inicial aceptada |
| PHONE_REQUESTED | La cátedra pidió el teléfono |
| PHONE_SUBMITTED | Teléfono enviado; se espera el resultado |
| PHONE_REJECTED | Teléfono rechazado; se puede reenviar |
| CONFIRMED | Reserva confirmada (solo puede cancelarse) |
| CANCELLED, EXPIRED, INVALID, FAILED | Estados finales: no se reabren |

## Idempotencia y recuperación
Cada evento de Kafka se aplica en una transacción que registra su `eventId`, así que un mensaje repetido no cambia nada y uno tardío no
retrocede un estado final. Un job (al arrancar y cada 60 segundos) cierra los procesos que quedaron sin respuesta y reconcilia con la
cátedra los vencidos, de modo que se recupera un evento perdido.

## Estructura
```
src/main/java/.../turns
  domain/model, domain/port/in, domain/port/out, domain/exception   modelos, máquina de estados y puertos
  application/usecases, service, exception                          casos de uso y reconciliación
  infrastructure/persistence, client (catedra y catalog), kafka,    adaptadores: JPA, REST, Kafka,
    scheduling, security, web, config                                recuperación, seguridad y API
src/main/resources/db/migration                                     migraciones de Flyway
```

## Seguridad
El servicio expone HTTP, según lo acordado con la cátedra. Valida los JWT que emite service-catalog (HS512, secreto compartido) y toma la
identidad siempre del token. CORS no permite ningún origen por defecto.

## Documentación
Las decisiones de arquitectura (ADR), el modelo de datos, los diagramas, los contratos, la colección de Postman y las evidencias están en
el repositorio de documentación: https://github.com/mari-rivadeneira/project-docs
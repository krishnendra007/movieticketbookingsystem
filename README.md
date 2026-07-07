# Movie Ticket Booking System

A backend-only movie ticket booking system.

The application is built with Java, Spring Boot, MySQL, Redis, and Kafka. It supports admin catalog setup, pricing rules, show scheduling, seat inventory generation, customer booking with temporary Redis seat locks, booking confirmation, cancellation, and Kafka-based booking lifecycle events.

## Tech Stack

- Java 17
- Spring Boot 3.3.x
- Spring Web
- Spring Data JPA
- Spring Security
- JWT authentication
- MySQL 8
- Redis 7
- Kafka
- Flyway
- Maven
- Docker Compose
- JUnit 5 and Mockito

## Main Features

- Admin login with seeded admin user.
- Customer registration and login.
- Role-based access control for admin/customer APIs.
- City, theater, screen, and seat layout management.
- Movie management.
- Pricing rules by city, theater, seat type, and day type.
- Show creation with automatic `show_seats` inventory generation.
- Public show search and seat availability.
- Redis-backed temporary seat locking.
- Pending booking creation.
- Booking confirmation with final MySQL seat allocation.
- Booking cancellation.
- Scheduled expiry of unpaid pending bookings.
- Kafka events for booking lifecycle changes.
- Consistent validation and error responses.

## Architecture

The project is implemented as a modular monolith.

```text
Spring Boot REST API
  |
  |-- auth
  |-- user
  |-- catalog
  |-- theater
  |-- pricing
  |-- showing
  |-- booking
  |-- payment
  |-- refund
  |-- notification
  |-- common
  |
  |-- MySQL: source of truth
  |-- Redis: temporary seat locks
  |-- Kafka: async booking events
```

## Important Design Notes

- MySQL is the source of truth for confirmed seat allocation.
- Redis is used only for temporary seat locks with TTL.
- Kafka events are published after successful database transaction commit.
- A seat is not finally booked until booking confirmation updates `show_seats`.
- Show creation snapshots seat prices into `show_seats`.
- Pricing rule precedence is: theater rule, then city rule, then global rule.
- Payment gateway integration is not implemented; confirmation is direct for local testing.

## Local Prerequisites

- Docker Desktop running
- Java 17
- Maven
- `curl`
- `python3`, used only in command examples to extract JSON tokens

Check Java and Maven:

```bash
java -version
mvn -version
```

## Start Infrastructure

From project root:

```bash
cd /Users/krishnendra.sharma/personal-learning/learning
docker compose pull
docker compose up -d
docker compose ps
```

Expected containers:

```text
ticket-booking-mysql
ticket-booking-redis
ticket-booking-kafka
```

## Run Tests

```bash
mvn test
```

Expected result:

```text
BUILD SUCCESS
```

## Start Application

```bash
mvn spring-boot:run
```

The app starts on:

```text
http://localhost:8080
```

Health check:

```bash
curl http://localhost:8080/api/v1/health
```

## Default Admin User

The app seeds this admin user on startup:

```text
email: admin@ticketbooking.local
password: Admin@12345
```

## End-to-End Local Test Flow

### 1. Login as Admin

```bash
ADMIN_TOKEN=$(curl -s -X POST http://localhost:8080/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@ticketbooking.local","password":"Admin@12345"}' \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['data']['accessToken'])")

echo $ADMIN_TOKEN
```

### 2. Create City

```bash
curl -X POST http://localhost:8080/api/v1/admin/cities \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"Pune","state":"Maharashtra","country":"India"}'
```

Assume returned city id is `1`.

### 3. Create Theater

```bash
curl -X POST http://localhost:8080/api/v1/admin/theaters \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"cityId":1,"name":"PVR Phoenix","address":"Viman Nagar"}'
```

Assume returned theater id is `1`.

### 4. Create Screen

```bash
curl -X POST http://localhost:8080/api/v1/admin/screens \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"theaterId":1,"name":"Screen 1","screenType":"TWO_D"}'
```

Assume returned screen id is `1`.

### 5. Create Seat Layout

```bash
curl -X POST http://localhost:8080/api/v1/admin/screens/1/seats \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "rows": [
      {"rowLabel":"A","startNumber":1,"endNumber":5,"seatType":"REGULAR"},
      {"rowLabel":"B","startNumber":1,"endNumber":5,"seatType":"PREMIUM"}
    ]
  }'
```

### 6. Create Movie

```bash
curl -X POST http://localhost:8080/api/v1/admin/movies \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title":"Inception",
    "description":"Dream heist thriller",
    "language":"English",
    "durationMinutes":148,
    "certificate":"UA",
    "releaseDate":"2010-07-16"
  }'
```

Assume returned movie id is `1`.

### 7. Create Pricing Rules

Create weekday regular pricing:

```bash
curl -X POST http://localhost:8080/api/v1/admin/pricing-rules \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "cityId":1,
    "theaterId":1,
    "seatType":"REGULAR",
    "dayType":"WEEKDAY",
    "basePrice":200,
    "multiplier":1.0,
    "validFrom":"2026-01-01T00:00:00Z",
    "validTo":"2027-01-01T00:00:00Z"
  }'
```

Create weekday premium pricing:

```bash
curl -X POST http://localhost:8080/api/v1/admin/pricing-rules \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "cityId":1,
    "theaterId":1,
    "seatType":"PREMIUM",
    "dayType":"WEEKDAY",
    "basePrice":350,
    "multiplier":1.0,
    "validFrom":"2026-01-01T00:00:00Z",
    "validTo":"2027-01-01T00:00:00Z"
  }'
```

Optional weekend pricing:

```bash
curl -X POST http://localhost:8080/api/v1/admin/pricing-rules \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "cityId":1,
    "theaterId":1,
    "seatType":"REGULAR",
    "dayType":"WEEKEND",
    "basePrice":200,
    "multiplier":1.25,
    "validFrom":"2026-01-01T00:00:00Z",
    "validTo":"2027-01-01T00:00:00Z"
  }'
```

List pricing rules:

```bash
curl -H "Authorization: Bearer $ADMIN_TOKEN" \
  http://localhost:8080/api/v1/admin/pricing-rules
```

### 8. Create Show

Use a future weekday date/time. The example below is Wednesday, July 15, 2026. If you run this project after that date, change `startTime`, `endTime`, and the show search `date` to a future weekday.

```bash
curl -X POST http://localhost:8080/api/v1/admin/shows \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "movieId":1,
    "screenId":1,
    "startTime":"2026-07-15T10:00:00Z",
    "endTime":"2026-07-15T13:00:00Z"
  }'
```

Assume returned show id is `1`.

Show creation generates `show_seats` from the physical seat layout and snapshots prices from pricing rules.

### 9. Browse Public APIs

```bash
curl http://localhost:8080/api/v1/cities
curl http://localhost:8080/api/v1/movies
curl "http://localhost:8080/api/v1/shows?cityId=1&movieId=1&date=2026-07-15"
curl http://localhost:8080/api/v1/shows/1
curl http://localhost:8080/api/v1/shows/1/seats
```

### 10. Register Customer

```bash
CUSTOMER_TOKEN=$(curl -s -X POST http://localhost:8080/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Customer One","email":"customer1@test.com","phone":"9999999991","password":"password123"}' \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['data']['accessToken'])")

echo $CUSTOMER_TOKEN
```

### 11. Create Booking With Redis Seat Lock

First inspect seats:

```bash
curl http://localhost:8080/api/v1/shows/1/seats
```

Pick two `showSeatId` values from the response. Example:

```bash
curl -X POST http://localhost:8080/api/v1/bookings \
  -H "Authorization: Bearer $CUSTOMER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"showId":1,"showSeatIds":[1,2]}'
```

Copy the returned `bookingReference`.

Redis now contains temporary lock keys like:

```text
seat-hold:1:1
seat-hold:1:2
```

### 12. Inspect Redis Locks

Before confirmation:

```bash
docker exec -it ticket-booking-redis redis-cli keys '*'
```

Optional:

```bash
docker exec -it ticket-booking-redis redis-cli get seat-hold:1:1
```

The value should be the booking reference.

### 13. Confirm Booking

Replace `YOUR_BOOKING_REFERENCE` with the value returned from booking creation.

```bash
curl -X POST http://localhost:8080/api/v1/bookings/YOUR_BOOKING_REFERENCE/confirm \
  -H "Authorization: Bearer $CUSTOMER_TOKEN"
```

After confirmation:

- `show_seats` are marked `BOOKED`.
- Redis lock keys are released.
- Kafka event is published to `booking.confirmed`.

### 14. Verify Seat Availability

```bash
curl http://localhost:8080/api/v1/shows/1/seats
```

The booked seats should now have:

```json
"status": "BOOKED"
```

### 15. View Customer Bookings

```bash
curl http://localhost:8080/api/v1/bookings/me \
  -H "Authorization: Bearer $CUSTOMER_TOKEN"
```

Get one booking:

```bash
curl http://localhost:8080/api/v1/bookings/YOUR_BOOKING_REFERENCE \
  -H "Authorization: Bearer $CUSTOMER_TOKEN"
```

### 16. Cancel Booking

```bash
curl -X POST http://localhost:8080/api/v1/bookings/YOUR_BOOKING_REFERENCE/cancel \
  -H "Authorization: Bearer $CUSTOMER_TOKEN"
```

Cancellation:

- Marks booking `CANCELLED`.
- Releases seats back to available.
- Publishes `booking.cancelled`.

### 17. Check Kafka Topics

List topics:

```bash
docker exec -it ticket-booking-kafka kafka-topics --bootstrap-server localhost:9092 --list
```

Consume created events:

```bash
docker exec -it ticket-booking-kafka kafka-console-consumer \
  --bootstrap-server localhost:9092 \
  --topic booking.created \
  --from-beginning
```

Consume confirmed events:

```bash
docker exec -it ticket-booking-kafka kafka-console-consumer \
  --bootstrap-server localhost:9092 \
  --topic booking.confirmed \
  --from-beginning
```

Consume cancelled events:

```bash
docker exec -it ticket-booking-kafka kafka-console-consumer \
  --bootstrap-server localhost:9092 \
  --topic booking.cancelled \
  --from-beginning
```

Consume expired events:

```bash
docker exec -it ticket-booking-kafka kafka-console-consumer \
  --bootstrap-server localhost:9092 \
  --topic booking.expired \
  --from-beginning
```

## Testing Seat Lock Conflict

Create a booking for seats `[1,2]`, but do not confirm it.

Then register/login another customer and try to book the same seats:

```bash
CUSTOMER2_TOKEN=$(curl -s -X POST http://localhost:8080/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Customer Two","email":"customer2@test.com","phone":"9999999992","password":"password123"}' \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['data']['accessToken'])")

curl -X POST http://localhost:8080/api/v1/bookings \
  -H "Authorization: Bearer $CUSTOMER2_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"showId":1,"showSeatIds":[1,2]}'
```

Expected result:

```text
409 Conflict
SEAT_ALREADY_HELD
```

After 5 minutes, the Redis hold expires automatically. The scheduled expiry job also marks the pending booking as `EXPIRED`.

## Useful API Summary

### Auth

```text
POST /api/v1/auth/register
POST /api/v1/auth/login
```

### Admin

```text
POST /api/v1/admin/cities
GET  /api/v1/admin/cities
POST /api/v1/admin/theaters
PUT  /api/v1/admin/theaters/{theaterId}
POST /api/v1/admin/screens
POST /api/v1/admin/screens/{screenId}/seats
POST /api/v1/admin/movies
PUT  /api/v1/admin/movies/{movieId}
POST /api/v1/admin/pricing-rules
GET  /api/v1/admin/pricing-rules
POST /api/v1/admin/shows
PUT  /api/v1/admin/shows/{showId}/cancel
GET  /api/v1/admin/shows/{showId}/occupancy
```

### Public Browse

```text
GET /api/v1/cities
GET /api/v1/movies
GET /api/v1/movies/{movieId}
GET /api/v1/shows?cityId=&movieId=&date=
GET /api/v1/shows/{showId}
GET /api/v1/shows/{showId}/seats
```

### Customer Booking

```text
POST /api/v1/bookings
POST /api/v1/bookings/{bookingReference}/confirm
POST /api/v1/bookings/{bookingReference}/cancel
GET  /api/v1/bookings/{bookingReference}
GET  /api/v1/bookings/me
```

## Stop Local Environment

Stop Spring Boot with `Ctrl+C`.

Stop containers:

```bash
docker compose down
```

Stop containers and delete database volume:

```bash
docker compose down -v
```
# Ride-Hailing REST API

A Spring Boot back end for a ride-hailing service, with customers, captains, trips, payments and ratings.

Built by two people for a course at the German University in Cairo (2025).

## Design

- 31 REST endpoints in 5 controllers, with separate service and repository layers.
- Customers, captains, trips and payments are stored in PostgreSQL through JPA.
- Ratings are stored in MongoDB, because a rating can belong to a trip, a captain or a customer.
- Docker Compose starts the API, both databases and a MongoDB admin page.

| Path | Beyond create, read, update and delete |
|---|---|
| `/captain` | Filter by rating or licence number |
| `/customer` | Find by e-mail domain or phone prefix |
| `/trip` | Find by date range or captain |
| `/payment` | Find by trip or minimum amount |
| `/rating` | Find by rated entity or minimum score |

## Built with

Java 23, Spring Boot, Spring Data JPA, Spring Data MongoDB, PostgreSQL, MongoDB, Docker.

## Run it

```bash
./mvnw package -DskipTests
docker compose up --build
```

The API runs on `http://localhost:8080`. The database password in `docker-compose.yml` is for local use only.

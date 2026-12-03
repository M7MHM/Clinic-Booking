```
# Clinic-Booking

> Early learning project. It is no longer maintained. For my current, more complete work see [ParkingService](https://github.com/M7MHM/ParkingService) and [ChatHub](https://github.com/M7MHM/ChatHub).

A web API for booking clinic appointments, split into small services.

## Stack

- .NET, ASP.NET Core, Clean Architecture and CQRS (MediatR)
- PostgreSQL, Redis, RabbitMQ
- YARP reverse proxy as an API gateway
- Docker Compose

## Services

| Project | Purpose | Port |
| --- | --- | --- |
| `Clinic.Gateway` | Gateway routing to the services below | 5000 |
| `Clinic.Api` | Main API: patients, appointments, auth | 5001 |
| `Clinic.Notification.Api` | Consumes RabbitMQ events and handles notifications | 5002 |
| `Clinic.Application`, `Clinic.Domain`, `Clinic.Infrastructure` | Core layers | |
| `Clinic.Application.UnitTests` | Unit tests | |

## Run

~~~bash
echo "DB_PASSWORD=choose-a-password" > .env
docker compose up --build
~~~

Set your own `Jwt:Key` through configuration or an environment variable (`Jwt__Key`). Do not use the value in `appsettings.json`.
```

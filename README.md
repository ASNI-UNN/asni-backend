# АСНИ — Автоматизированная система научных исследований

Микросервисная backend-система для проведения опросов, сбора и анализа данных.

## Сервисы

| Сервис | Репозиторий | Описание |
|--------|-------------|----------|
| auth-service | [ASNI-UNN/auth-service](https://github.com/ASNI-UNN/auth-service) | Аутентификация, JWT, управление пользователями |
| survey-service | [ASNI-UNN/survey-service](https://github.com/ASNI-UNN/survey-service) | Опросы, вопросы, сбор ответов |
| data-storage-service | [ASNI-UNN/data-storage-service](https://github.com/ASNI-UNN/data-storage-service) | Загрузка и хранение Excel-датасетов |
| analytics-service | [ASNI-UNN/analytics-service](https://github.com/ASNI-UNN/analytics-service) | Агрегация и экспорт результатов |
| gateway-service | [ASNI-UNN/gateway-service](https://github.com/ASNI-UNN/gateway-service) | API Gateway (единая точка входа) |

## Запуск

```bash
docker compose up -d
```

После запуска API доступен на `http://localhost:8080`.  
Документация: [API.md](API.md)

## Стек

- Java 21 + Spring Boot 3.4
- Spring Cloud Gateway (WebFlux)
- PostgreSQL 16 (database per service)
- Redis 7 (JWT blacklist)
- Liquibase (миграции)
- Docker Compose

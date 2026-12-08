<div align="center">

# Stateless Authentication Template

A Spring Boot authentication starter built with **Kotlin** and **PostgreSQL**. Designed for clean 
domain boundaries, short-lived access tokens, and secure token rotation out of the box.

[![Kotlin](https://img.shields.io/badge/Kotlin-2.x-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.x-6DB33F?logo=springboot&logoColor=white)](https://spring.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Gradle](https://img.shields.io/badge/Gradle-Kotlin%20DSL-02303A?logo=gradle&logoColor=white)]()

</div>

## Automated Testing
Over **40** integration tests are included to ensure the project operates as intended. 

## Completely Free
Everything about this project is free to use under the [UNLICENSE](./LICENSE).

## Documented
API calls, database schemas, operations, all documented in [docs/](./docs).

## Included Guardrails

- **Rate limiting & caching:** Protects auth endpoints from brute-force traffic and reduces repeated lookup overhead.
- **Database migrations:** Manages schema evolution version-by-version with Flyway alongside PostgreSQL.
- **Testing & formatting:** Pre-configured integration testing (Testcontainers, Kotest, MockK) and code style checks (Spotless).


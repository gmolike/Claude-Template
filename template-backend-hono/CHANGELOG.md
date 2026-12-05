# Changelog

## [Unreleased]

### Added

- Initial Hono + Prisma project structure
- Zod validation middleware
- Error handling middleware
- Swagger/OpenAPI generation
- Docker Compose (API + PostgreSQL)
- CI/CD pipeline

### Removed

- Routen `POST /api/auth/login` und `POST /api/auth/register` samt Validatoren entfernt (SF-162); die Anmeldung folgt über global-login (SF-75, SF-168).

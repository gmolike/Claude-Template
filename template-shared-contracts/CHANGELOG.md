# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Initial contract structure with OpenAPI 3.1
- Common schemas (ErrorResponse, Pagination)
- Auth contract (Login, Register)
- Users contract (Profile CRUD)
- TypeScript codegen via openapi-typescript
- C# codegen via NSwag
- Validation pipeline with @redocly/cli

### Changed

- `openapi/auth.yaml`: note in `info.description` that no backend template implements the auth endpoints (SF-162)

# Repository Guidelines

## Project Structure & Module Organization

This is a full-stack personal blog system. `blog-backend/` contains the Spring Boot 3 API under `src/main/java/xyz/kuailemao`, mapper XML in `src/main/resources/mapper`, templates in `src/main/resources/templates`, and tests in `src/test/java`. `blog-frontend/kuailemao-blog/` is the public Vue 3 app; `blog-frontend/kuailemao-admin/` is the admin app. Both keep source in `src/`, with API clients, assets, components, router/store modules, and feature views or pages. Root `sql/` holds database scripts, `img/` screenshots, `webdav/` config, and `docker-compose.yml` service wiring.

## Build, Test, and Development Commands

- Backend: `cd blog-backend && mvn spring-boot:run` starts the API locally.
- Backend build/test: `cd blog-backend && mvn clean package` compiles, runs tests, and creates `target/*.jar`.
- Public frontend: `cd blog-frontend/kuailemao-blog && pnpm install && pnpm dev` starts Vite; `pnpm build` creates a production build.
- Admin frontend: `cd blog-frontend/kuailemao-admin && pnpm install && pnpm dev` starts Mist; `pnpm build`, `pnpm lint`, and `pnpm typecheck` validate output.
- Full stack: copy `.env.example` to `.env`, fill secrets, then run `docker compose up -d`.

## Coding Style & Naming Conventions

Backend code uses Java 17, Spring Boot, Lombok, MyBatis-Plus, and packages under `xyz.kuailemao`. Keep controllers, services, mappers, DTOs, VOs, entities, constants, and config classes in their existing packages. Use PascalCase for classes, camelCase for methods/fields, and suffix transfer types consistently, for example `ArticleDTO`.

Frontend code uses Vue 3 + TypeScript. Follow the existing single-file component style, feature folders, Pinia store modules, and API module naming. Run admin linting before PRs that touch `kuailemao-admin`.

## Testing Guidelines

Backend tests use Spring Boot test dependencies and belong in `blog-backend/src/test/java`; name new tests `*Tests.java` or `*Test.java`. Run `mvn test` for backend-only checks. The admin app includes Vitest dependencies but no test script is defined, so add one before relying on frontend unit tests in CI. Run frontend builds and admin `pnpm typecheck` for UI/API contract changes.

## Commit & Pull Request Guidelines

Commits follow conventional prefixes seen in history and commitlint config: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`, and `init`. Prefer scoped subjects such as `feat(docker): add WebDAV service`.

PRs should describe the change, list backend/frontend/database impact, link issues, and include screenshots or recordings for visible UI changes. Note any `.env`, Docker, SQL migration, or deployment steps reviewers must apply.

## Security & Configuration Tips

Do not commit real secrets from `.env`; update `.env.example` when adding configuration. Keep service credentials, OAuth keys, MinIO, RabbitMQ, Redis, and database values environment-driven.

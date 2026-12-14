# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> **Self-reminder:** After completing any task that introduces new endpoints, models, entities, exceptions, response outcomes, services, environment variables, or changes to auth/security flow — update this file to reflect those changes before ending the conversation.

## Build & Run Commands

```bash
# Build the project
./mvnw clean package

# Run the application
./mvnw spring-boot:run

# Run tests
./mvnw test

# Run a single test class
./mvnw test -Dtest=TestClassName

# Compile only
./mvnw compile
```

## Architecture

This is a Spring Boot 3.5.5 REST API for a collaborative note-taking application using Java 17.

### Package Structure

```
src/main/java/com/yx/note_app/
├── config/          - SecurityConfig, ScheduledTasks
├── controllers/     - UserController, NoteController, ShareNoteController
├── dto/             - DTOs (NoteDto, SharedNoteDto, base Dto)
├── enums/           - Permission, ResponseOutcome
├── exception/       - Custom exceptions + GlobalExceptionHandler
├── models/          - JPA entities (User, Note, SharedNote, RefreshToken)
├── repositories/    - Spring Data JPA interfaces
├── security/        - JWT filter, rate limiting filter, auth service, refresh token service, RefreshTokenCookieFactory
├── services/
│   ├── request/     - Request POJOs for each service
│   ├── response/    - Response POJOs (ApiResponse subclasses)
│   └── service/     - Business logic (all extend abstract Service<Req, Res>)
└── utils/
    ├── jwt/         - JwtUtils
    └── mapper/      - Model2Dto mappers (Note2NoteDto, SharedNote2SharedNoteDto)
```

---

## API Endpoints

### Public (no auth required)
| Method | Path | Service | Description |
|--------|------|---------|-------------|
| POST | `/api/users/signup` | SignUpService | Register new user |
| POST | `/api/users/login` | LogInService | Login, returns JWT in body + refresh token as HttpOnly cookie |
| POST | `/api/users/refresh` | RefreshTokenRequestService | Reads `refreshToken` cookie, rotates it (new cookie), returns new JWT. No request body. |
| POST | `/api/users/logout` | (controller → RefreshTokenService) | Reads `refreshToken` cookie, revokes that token, and returns a `Set-Cookie` that clears it (`Max-Age=0`). No request body. Idempotent — always 200 `SUCCESS`, even with a missing/unknown/already-revoked cookie. |

### Health (Spring Boot Actuator, no auth, not rate limited)
| Method | Path | Description |
|--------|------|-------------|
| GET | `/actuator/health` | Overall status (includes a DB check). Body is `{"status":"UP"}` only (`show-details=never`) |
| GET | `/actuator/health/liveness` | App-is-running probe, no DB check. Intended ALB target group health check path |
| GET | `/actuator/health/readiness` | Readiness probe |

Only `health` is exposed (`management.endpoints.web.exposure.include=health`). `SecurityConfig` allows these through via `anyRequest().permitAll()`. CloudFront only routes `/api/*` to the ALB, so these are not reachable from the public domain.

### Protected (requires `Authorization: Bearer <token>`)
| Method | Path | Service | Description |
|--------|------|---------|-------------|
| POST | `/api/notes` | AddNoteService | Create note (201) |
| GET | `/api/notes` | GetAllNotesService | Get all user's notes |
| GET | `/api/notes/{id}` | GetSingleNoteService | Get single note (owner only) |
| PATCH | `/api/notes/{id}` | UpdateNoteService | Update note title/content |
| DELETE | `/api/notes/{id}` | DeleteNoteService | Delete note (cascades shared records) |
| POST | `/api/shares` | ShareNoteToOthersService | Share note with user (201) |
| GET | `/api/shares/received` | GetAllSharedToMeService | Get all notes shared to me, sorted by the note's `dateModified` descending (latest-edited first — not by share-creation order) |
| GET | `/api/shares/{id}` | GetSingleSharedNoteService | Get single shared note (recipient only) |
| PATCH | `/api/shares/{id}` | EditSharedNoteService | Edit shared note (WRITE permission only) |
| GET | `/api/shares/note/{noteId}/users` | GetSharedToUsersService | List users note is shared to (owner only) |
| DELETE | `/api/shares/unshare` | UnshareNoteService | Batch-revoke access for one or more note/user pairs (owner only, all-or-nothing) |
| PATCH | `/api/shares/permissions` | UpdateShareNotePermissionService | Batch-change READ/WRITE permission for one or more note/user pairs (owner only, all-or-nothing) |

---

## Service Pattern

All services extend `Service<Request, Response>`:
- `execute(Request)` - entry point called by controllers
- `doService(Request)` - implement business logic here (abstract)
- `getUserUsingTheService()` - returns current authenticated `User` from security context

To create a new service:
1. Extend `Service<YourRequest, YourResponse>` — use the specific response class, not `ApiResponse`
2. Implement `doService()` with the specific return type matching the generic parameter
3. Annotate with `@org.springframework.stereotype.Service`
4. Add `@Transactional` on `doService()` for write operations, `@Transactional(readOnly = true)` for read-only operations

Throw custom exceptions for errors (handled globally by `GlobalExceptionHandler`).

### Authorization Helpers (base `Service` class)

Do NOT manually check ownership with `.equals()`. Use the centralized helpers inherited from `Service`:

| Method | Use when |
|--------|----------|
| `assertIsOwner(Note note)` | Current user must be the note's author |
| `assertIsRecipient(SharedNote sharedNote)` | Current user must be the shared-to user |
| `assertHasWritePermission(SharedNote sharedNote)` | Current user must be recipient AND have WRITE permission |

These throw `UnauthorizedException` automatically if the check fails.

---

## Models / Entities

### User
```
Table: users
- id: int (PK, auto-increment)
- username: String (unique, not null)
- password: String (BCrypt encoded)
- notes: List<Note> (OneToMany, cascade ALL)
- sharedNotes: List<SharedNote> (OneToMany, cascade ALL)
```

### Note
```
Table: notes
- id: int (PK)
- title: String (not null)
- content: String (TEXT)
- author: User (ManyToOne)
- sharedNotes: List<SharedNote> (OneToMany, cascade ALL)
- dateCreated: LocalDateTime (@PrePersist)
- dateModified: LocalDateTime (@PrePersist / @PreUpdate)
```

### SharedNote
```
Table: sharednotes
- id: int (PK)
- note: Note (ManyToOne)
- sharedToUser: User (ManyToOne)
- permission: Permission enum (READ | WRITE)
- Unique constraint: (note_id, shared_to_user_id)
```

### RefreshToken
```
Table: refreshtokens
- token: String (PK, UUID)
- user: User (ManyToOne, lazy)
- expiryDate: Instant
- revoked: boolean
- createdAt: Instant (@PrePersist)
- isExpired() / isRevoked() - helper methods
```

---

## DTOs & Responses

All responses extend `ApiResponse` which carries a `ResponseOutcome`.

| Class | Fields |
|-------|--------|
| `ApiResponse` | `responseOutcome` |
| `ErrorResponse` | `+ message, fieldErrors: Map<String,String>` |
| `LoginResponse` | `+ token (JWT)` — refresh token is NOT in the body; it is sent as the `refreshToken` HttpOnly cookie (`refreshToken` field is `@JsonIgnore`, used only internally to pass the value from service to controller) |
| `GetAllNoteResponse` | `+ notes: List<NoteDto>` |
| `GetSingleNoteResponse` | `+ noteDto` |
| `GetAllSharedToMeResponse` | `+ sharedNotes: List<SharedNoteDto>` |
| `GetSingleSharedNoteResponse` | `+ sharedNote` |
| `GetSharedToUsersResponse` | `+ sharedUsers: List<SharedUserDto>` |

**NoteDto**: `id, title, content, authorName, dateCreated, dateModified`
**SharedNoteDto**: `id, note: NoteDto, permission`
**SharedUserDto**: `username, permission`

Use `ResponseDirectory.buildSuccessResponse()` / `buildFailResponse(ResponseOutcome)` for constructing responses.

---

## Enums

### ResponseOutcome
Each value carries `(success: boolean, code, desc, httpStatus)`.

| Value | HTTP Status | Meaning |
|-------|-------------|---------|
| SUCCESS | 200 | OK |
| PROCESS_FAIL | 500 | Internal error |
| PARAM_ILLEGAL | 400 | Bad request params |
| VALIDATION_ERROR | 400 | Bean validation failed |
| USERNAME_EXIST | 409 | Duplicate username |
| USER_NOT_EXIST | 404 | User not found |
| PASSWORD_INVALID | 400 | Password format invalid |
| LOGIN_FAIL | 401 | Wrong credentials |
| TOKEN_INVALID | 401 | JWT invalid |
| REFRESH_TOKEN_INVALID | 401 | Refresh token invalid/expired/revoked |
| RATE_LIMIT_EXCEEDED | 429 | Too many requests |
| NOTE_NOT_EXIST | 404 | Note not found |
| NOTE_NOT_SHARED | 403 | Note not shared to user |
| NOTE_ALREADY_SHARED | 409 | Duplicate share |
| ACTION_NOT_ALLOWED | 403 | Not owner / no permission |

### Permission
`READ` - read-only access | `WRITE` - read + write access

---

## Exception Handling

`GlobalExceptionHandler` (`@RestControllerAdvice`) maps all exceptions to `ErrorResponse` + correct HTTP status automatically.

Custom exceptions (all extend `ApiException`):

| Exception | Static Factories | Default Outcome |
|-----------|-----------------|-----------------|
| `ResourceNotFoundException` | `noteNotFound(id)`, `userNotFound(username)`, `sharedNoteNotFound(id)`, `noteNotSharedToUser(noteId, username)` | NOTE_NOT_EXIST (404) |
| `UnauthorizedException` | `notOwner(username)`, `noEditPermission(username)` | ACTION_NOT_ALLOWED (403) |
| `DuplicateResourceException` | `usernameExists(username)`, `noteAlreadyShared(noteId, username)` | varies |
| `InvalidCredentialsException` | `loginFailed()` | LOGIN_FAIL (401) |
| `InvalidRefreshTokenException` | `expired()`, `invalid()`, `revoked()` | REFRESH_TOKEN_INVALID (401) |

Always throw these instead of returning error codes manually from services.

---

## Authentication & Security

### Filter Chain Order
1. `RateLimitingFilter` - rate limiting on auth endpoints
2. `JwtAuthenticationFilter` - validates JWT, sets SecurityContext
3. Spring Security filters

### JWT
- Library: `jjwt` 0.12.6
- Expiration: 15 min (configurable via `jwt.expiration-ms`, default 900000)
- Secret: `${JWT_SECRET}` (env var, Base64-encoded)
- Passed as: `Authorization: Bearer <token>`

### Refresh Token
- Storage: DB (`refreshtokens` table)
- Expiration: 7 days (configurable via `REFRESH_TOKEN_EXPIRATION_MS`, default 604800000)
- **Delivery**: sent to the client only as an **HttpOnly cookie** named `refreshToken` (never in the response body). Built by `RefreshTokenCookieFactory` (in `security/`).
  - `Set-Cookie` on `POST /api/users/login` and `POST /api/users/refresh` responses
  - `POST /api/users/refresh` takes **no body** — it reads the `refreshToken` cookie via `@CookieValue`; missing/blank cookie → `InvalidRefreshTokenException.invalid()` (401)
  - `POST /api/users/logout` takes **no body** — reads the `refreshToken` cookie, calls `RefreshTokenService.revokeRefreshToken(token)` (best-effort single-token revoke, no-op if missing/unknown/already-revoked), and responds with `RefreshTokenCookieFactory.clear()` (`Max-Age=0`, same attributes) to evict the cookie. Always 200 `SUCCESS`.
  - Cookie attributes: `HttpOnly`, `Secure` (configurable), `SameSite` (configurable), `Path` (configurable, default `/api/users`), `Max-Age` = refresh token TTL (or `0` on logout)
  - **dev profile**: `Secure=false`, `SameSite=Lax` — works over `http://localhost` and for a same-site frontend (`localhost:5173` → `localhost:8080`), and Postman sends it automatically via its cookie jar
  - **prod profile**: `Secure=true`, `SameSite=Lax` — frontend (S3) and API (ALB) are served from the same CloudFront domain, with CloudFront routing `/api/*` to the ALB, so requests are same-origin
- **Token rotation**: on each refresh, old token is revoked and a new one is issued (new cookie)
- **Security**: if a revoked token is used, ALL tokens for that user are immediately revoked
- Cleanup: scheduled daily at 3 AM via `ScheduledTasks`

### Rate Limiting
- Library: Bucket4j 8.10.1
- Applies to: `/api/users/signup`, `/api/users/login`, `/api/users/refresh`
- Limit: 10 requests/minute per IP
- IP detection: `X-Forwarded-For` header or remote address
- Response on exceeded: HTTP 429 + `RATE_LIMIT_EXCEEDED` outcome

### CORS (SecurityConfig)
- Allowed origins: `${cors.allowed-origins}` (set via env var — `http://localhost:3000` in dev, explicit URL in prod)
- Allowed methods: GET, POST, PUT, PATCH, DELETE, OPTIONS
- Credentials: true

---

## Repositories

| Repository | Notable Custom Methods |
|------------|----------------------|
| `UserRepository` | `findByUsername`, `existsByUsername` |
| `NoteRepository` | `findByAuthor`, `@Modifying updateNote(id, title, content)` |
| `ShareNoteRepository` | `findBySharedToUser`, `findByNoteIdAndSharedToUserId`, `existsByNoteIdAndSharedToUserId`, `@Modifying updateSharedNotePermission(id, permission)` |
| `RefreshTokenRepository` | `findByToken`, `@Modifying revokeAllByUser(user)`, `@Modifying deleteExpiredTokens(now)` |

---

## Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `DB_URL` | Yes | - | MySQL JDBC URL |
| `DB_USERNAME` | Yes | - | DB username |
| `DB_PASSWORD` | Yes | - | DB password |
| `JWT_SECRET` | Yes | - | Base64-encoded JWT signing key |
| `SPRING_PROFILES_ACTIVE` | Yes | - | Active profile: `dev` or `prod` |
| `REFRESH_TOKEN_EXPIRATION_MS` | No | 604800000 (7d) | Refresh token TTL |
| `cors.allowed-origins` | No (dev) / Yes (prod) | - | CORS allowed origin |
| `CORS_ALLOWED_ORIGINS` | Yes (prod) | - | Frontend URL for CORS in prod profile |
| `jwt.expiration-ms` | No | 900000 (15m) | JWT access token TTL |
| `REFRESH_COOKIE_PATH` | No | `/api/users` | `Path` attribute of the `refreshToken` cookie |
| `REFRESH_COOKIE_SECURE` | No (prod only) | `true` | `Secure` attribute of the `refreshToken` cookie. dev profile hard-codes `false`; prod defaults `true` |
| `REFRESH_COOKIE_SAME_SITE` | No (prod only) | `Lax` | `SameSite` attribute of the `refreshToken` cookie. dev profile hard-codes `Lax`; prod defaults `Lax` (same-origin via CloudFront) |

Set in `.env` for local dev. In prod (ECS on EC2), set in the ECS task definition, with secrets from SSM Parameter Store / Secrets Manager.

---

## Environment Profiles

| Profile | File | When used |
|---------|------|-----------|
| `dev` | `application-dev.properties` | Local development (SQL logging on, `ddl-auto=update`, DEBUG logging) |
| `prod` | `application-prod.properties` | AWS deployment (no SQL logging, `ddl-auto=validate`, Swagger disabled) |

Active profile is controlled by `SPRING_PROFILES_ACTIVE` env var.

- **`ddl-auto=update` (dev)**: auto-adds missing columns/tables but does NOT rename or drop — mismatched column names still require manual DB fix
- **`ddl-auto=validate` (prod)**: startup fails if schema doesn't match entities — protects against silent mismatches

---

## Database

MySQL via AWS RDS. Physical naming strategy is set to `PhysicalNamingStrategyStandardImpl` so entity/column names map literally (no snake_case conversion).

---

## Connection Pool (HikariCP)

Configured in `application.properties`:

| Setting | Value | Purpose |
|---------|-------|---------|
| `maximum-pool-size` | 10 | Max concurrent DB connections |
| `minimum-idle` | 5 | Warm connections kept at all times |
| `connection-timeout` | 10,000ms | Fail fast if pool exhausted |
| `idle-timeout` | 300,000ms | Close idle connections above min-idle after 5min |
| `max-lifetime` | 600,000ms | Retire connections after 10min — prevents stale connection errors from MySQL `wait_timeout` |

---

## N+1 Query Prevention

All paginated list queries use `JOIN FETCH` to avoid N+1:
- `NoteRepository.findByAuthor(user, pageable)` — fetches `author` in same query
- `ShareNoteRepository.findBySharedToUser(user, pageable)` — fetches `note`, `note.author`, and `sharedToUser` in same query

All `@ManyToOne` relations are `FetchType.LAZY` by default. Always use `JOIN FETCH` in queries that iterate over results.

---

## CI/CD (GitHub Actions)

`.github/workflows/ci-cd.yml`:
- **Pull request:** `./mvnw -B test` only.
- **Push to `main`:** tests, then (job `deploy`, GitHub environment `production`) build the image for `linux/amd64`, push it to ECR tagged with the commit SHA, copy the latest task definition of the family in `ECS_TASK_FAMILY` with only the image replaced, and deploy it to the ECS service, waiting for it to be stable (rolling update 100/200).
- **AWS access:** OIDC, no stored keys. The job assumes the role in the repo variable `AWS_DEPLOY_ROLE_ARN` (set under Settings → Secrets and variables → Actions → Variables). Env vars, secrets and sizing stay in the AWS task definition, not in the repo.
- **Target stack:** the workflow reads four more repo Variables, so switching stacks needs no commit: `ECR_REPOSITORY`, `ECS_CLUSTER`, `ECS_SERVICE`, `ECS_TASK_FAMILY`. Their values are the `backend_workflow_env` output of the Terraform stack (`note-infra`). `CONTAINER_NAME` stays hard-coded as `note-backend`.
- **Rollback:** point the ECS service at the previous task definition revision.

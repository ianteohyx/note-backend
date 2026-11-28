# I-Note Backend Design

> Personal reference for interviews and presentations — covers architecture, security, performance, and design decisions behind the I-Note collaborative note-taking REST API.

---

## Table of Contents

1. [Tech Stack](#tech-stack)
2. [Architecture](#architecture)
3. [Database Design](#database-design)
4. [Security Design](#security-design)
5. [API Design](#api-design)
6. [Performance & Efficiency](#performance--efficiency)
7. [Transaction Management](#transaction-management)
8. [Exception Handling](#exception-handling)
9. [Configuration & Environment](#configuration--environment)
10. [Containerization](#containerization)
11. [AWS Hosting](#aws-hosting)
12. [CI/CD (GitHub Actions)](#cicd-github-actions)

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Java 17 |
| Framework | Spring Boot 3.5.5 |
| Database | MySQL 8 (AWS RDS) |
| ORM | Spring Data JPA / Hibernate |
| Security | Spring Security + jjwt 0.12.6 |
| Connection Pool | HikariCP (built into Spring Boot) |
| Rate Limiting | Bucket4j 8.10.1 |
| API Docs | SpringDoc OpenAPI / Swagger UI |
| Build | Maven |

---

## Architecture

### Pattern: Generic Service Layer

Every business operation is encapsulated in its own service class that extends a shared abstract base:

```
Controller → Service<Request, Response> → Repository → MySQL
```

```java
public abstract class Service<Request extends ApiRequest, Response extends ApiResponse> {
    public Response execute(Request request)       // entry point from controller
    public abstract Response doService(Request)    // implement business logic here
    public User getUserUsingTheService()           // gets current authenticated user
    protected void assertIsOwner(Note note)        // centralized auth check
    protected void assertIsRecipient(SharedNote)   // centralized auth check
    protected void assertHasWritePermission(SharedNote) // centralized auth check
}
```

**Why this matters:**
- Every service is a single-responsibility class — easy to test, easy to extend
- Fully type-safe: `Service<AddNoteRequest, ApiResponse>` — compiler enforces correct request/response types
- Authorization logic centralized in base class — no duplicated `if (!owner.equals(user)) throw` scattered across services
- New services follow a consistent, predictable pattern

### Package Structure

```
com.yx.note_app/
├── config/        - Security config, scheduled tasks
├── controllers/   - HTTP layer only, no business logic
├── dto/           - Data transfer objects (what gets serialized to JSON)
├── enums/         - Permission (READ/WRITE), ResponseOutcome
├── exception/     - Custom exceptions + global handler
├── models/        - JPA entities
├── repositories/  - DB queries
├── security/      - JWT filter, rate limiting filter, refresh token service, refresh cookie factory, auth service
├── services/
│   ├── request/   - Input POJOs per service
│   ├── reponse/   - Output POJOs per service (sic — the package is spelled this way in the code)
│   └── service/   - Business logic (one class per operation)
└── utils/         - JWT utils, model-to-DTO mappers
```

**Key design principle:** Controllers only handle HTTP concerns (status codes, request parsing). All business logic lives in services. All DB access lives in repositories.

---

## Database Design

### Entity Relationship

```
User (1) ──────< Note (many)
User (1) ──────< SharedNote (many)
Note (1) ──────< SharedNote (many)
User (1) ──────< RefreshToken (many)
```

Deleting a note cascades to its shared records — both in JPA (`cascade = ALL` on `Note.sharedNotes`) and in the schema (`ON DELETE CASCADE` on the `sharednotes` foreign keys), so recipients never hold a dangling share.

### Tables

**users**
```
id          INT PK AUTO_INCREMENT
username    VARCHAR UNIQUE NOT NULL
password    VARCHAR NOT NULL  (BCrypt hashed, never plain text)
```

**notes**
```
id            INT PK AUTO_INCREMENT
title         VARCHAR NOT NULL
content       TEXT
authorId      INT FK → users.id
dateCreated   DATETIME
dateModified  DATETIME
```

**sharednotes**
```
id                INT PK AUTO_INCREMENT
note_id           INT FK → notes.id
shared_to_user_id INT FK → users.id
permission        ENUM('READ', 'WRITE') NOT NULL
UNIQUE(note_id, shared_to_user_id)     ← prevents duplicate shares
```

**refreshtokens**
```
token      VARCHAR PK  (UUID)
userId     INT FK → users.id
expiryDate DATETIME
revoked    BOOLEAN
createdAt  DATETIME
```

### Naming Strategy

Uses `PhysicalNamingStrategyStandardImpl` — column and table names map **literally** from entity field names (no automatic snake_case conversion). What you name it in Java is exactly what exists in MySQL.

### Relationships & Fetch Strategy

All `@ManyToOne` relations are `FetchType.LAZY` — nothing is loaded until explicitly accessed. This is intentional and correct — loading is controlled through `JOIN FETCH` in queries rather than letting Hibernate decide.

---

## Security Design

### Authentication Flow

```
1. POST /api/users/login
   → validate credentials (BCrypt password check)
   → generate JWT (15 min expiry)
   → generate Refresh Token (7 days, stored in DB)
   → JWT returned in the response body
   → refresh token returned as an HttpOnly Set-Cookie (never in the body)

2. Every protected request
   → client sends: Authorization: Bearer <JWT>
   → JwtAuthenticationFilter validates JWT
   → sets SecurityContext with authenticated user
   → request proceeds to controller

3. POST /api/users/refresh (when JWT expires, or on app start after a page reload)
   → no body — the browser sends the refreshToken cookie automatically
   → 401 if the cookie is missing
   → validate: not expired, not revoked, exists in DB
   → revoke old token, issue new refresh token (rotation)
   → issue new JWT
   → new JWT in the body, rotated refresh token in a new Set-Cookie

4. POST /api/users/logout
   → no body — reads the refreshToken cookie
   → revokes that refresh token in the DB (if it exists and isn't already revoked)
   → responds with an expired cookie (Max-Age=0) so the browser drops it
   → always 200 — idempotent, never fails on a missing/unknown/already-revoked token
```

### JWT

- Library: `jjwt` 0.12.6
- Expiry: **15 minutes** — short-lived intentionally, limits damage if stolen
- Signing key: `${JWT_SECRET}` — Base64-encoded, stored as env var (never in code)
- Stateless — server doesn't store JWTs, validated by signature only

### Refresh Token Delivery — HttpOnly Cookie

The refresh token is the long-lived credential (7 days), so it is delivered where JavaScript can't read it. `RefreshTokenCookieFactory` builds a `Set-Cookie` with:

| Attribute | Value | Why |
|-----------|-------|-----|
| `HttpOnly` | always | Script can't read it, so an XSS payload can't exfiltrate a 7-day credential |
| `Path` | `/api/users` | Only the refresh/logout endpoints ever receive the cookie — it isn't attached to note or share requests |
| `Max-Age` | 7 days | Matches the DB expiry (`jwt.refresh-expiration-ms`) |
| `Secure` | `false` in dev, `true` in prod | No HTTPS locally; required in prod |
| `SameSite` | `Lax` in dev and prod | In prod, CloudFront serves the frontend and routes `/api/*` to the backend on the same domain, so requests are same-origin; dev `localhost:5173` → `localhost:8080` is same-site. `Lax` blocks the cookie on cross-site sub-requests, which is stronger than `None` |

`LoginResponse.refreshToken` is `@JsonIgnore` — the service hands the token to the controller, and the controller moves it into the cookie, so it can never be serialized into a response body by accident. Path, `Secure` and `SameSite` are all overridable via env vars (see [Configuration](#configuration--environment)) — e.g. `SameSite=None` would be needed if the frontend were ever served from a different site than the API.

### Refresh Token Security — Token Rotation + Revoke-All

This is the most sophisticated part of the security design:

**Token Rotation:** Every `/refresh` call invalidates the old token and issues a brand new one. A refresh token can only be used once.

**Revoke-All on Reuse Detection:** If a refresh token that has already been used (revoked) is presented again — this signals a **stolen token attack**. The system immediately revokes ALL refresh tokens for that user, forcing a full re-login. This is the industry-standard defense against token theft.

```java
if (refreshToken.isRevoked()) {
    refreshTokenRepository.revokeAllByUser(user); // security response
    throw InvalidRefreshTokenException.revoked();
}
```

The `@Transactional(noRollbackFor = InvalidRefreshTokenException.class)` ensures the revoke-all write **commits to the DB even though an exception is thrown** — critical for this security measure to actually work.

**Logout:** `POST /api/users/logout` revokes the presented refresh token and clears the cookie. Without this, the still-valid cookie would silently re-authenticate the user on the next page load, so "logout" would only be cosmetic.

**Cleanup:** Expired tokens are purged daily at 3 AM via `@Scheduled` task.

### Password Security

- BCrypt hashing via Spring Security's `PasswordEncoder`
- Passwords are **never stored in plain text**, never logged
- Sensitive fields are excluded from logging

### Rate Limiting

- Library: Bucket4j (token bucket algorithm)
- Applied to: `/signup`, `/login`, `/refresh` — the auth endpoints most vulnerable to brute force
- Limit: **10 requests/minute per IP**
- IP detection: `X-Forwarded-For` header (handles reverse proxy / load balancer) with fallback to remote address
- Returns HTTP 429 with `RATE_LIMIT_EXCEEDED` outcome on breach

### Spring Security Filter Chain

Filters execute in this order on every request:

```
1. RateLimitingFilter     → blocks before auth if rate exceeded
2. JwtAuthenticationFilter → validates JWT, sets SecurityContext
3. Spring Security filters → enforces endpoint access rules
```

### CORS

- Configured per environment — `http://localhost:5173` (the Vite dev server) in dev, explicit `${CORS_ALLOWED_ORIGINS}` in prod
- Only the known frontend origin can make credentialed cross-origin requests — no wildcard
- Credentials: `true` — required so the browser will send the refresh-token cookie on cross-origin `/refresh` and `/logout` calls (and it is why a wildcard origin isn't allowed)
- In prod the browser calls the API through the same CloudFront domain as the frontend, so requests are same-origin and CORS doesn't come into play; `CORS_ALLOWED_ORIGINS` is still set (to the CloudFront URL) because the prod profile requires it

### CSRF

CSRF protection is disabled (`csrf.disable()`) and the app is stateless (`SessionCreationPolicy.STATELESS`). That's sound here because:

- Note and share endpoints authenticate with the `Authorization: Bearer` header, which a forged cross-site request cannot attach — there's no ambient credential for an attacker to ride
- The one ambient credential, the refresh cookie, is `HttpOnly`, scoped to `Path=/api/users`, and only honoured by `/refresh` and `/logout`
- A forged call to those two can't read the new JWT (CORS blocks the response) and can't touch notes; the worst it can do is revoke or rotate the victim's own refresh token

### Authorization — Entity-Level Ownership

Beyond authentication (who are you), the app enforces authorization (what can you do):

- Only a note's **author** can update, delete, share, unshare, or change permissions on it
- Only the **recipient** of a shared note can view or edit it (edit requires WRITE permission)
- Checks are centralized in the base `Service` class — not duplicated per service

---

## API Design

### RESTful Conventions

- Resources are nouns: `/api/notes`, `/api/shares`
- HTTP methods convey action: `GET` read, `POST` create, `PATCH` update, `DELETE` remove
- Correct status codes: `201` for creates, `200` for reads/updates, `404` not found, `403` forbidden, `409` conflict, `429` rate limited
- All responses follow a consistent envelope with `ResponseOutcome` (success flag, code, HTTP status)

### Endpoints Summary

| Method | Path | Who can call |
|--------|------|-------------|
| POST | `/api/users/signup` | Public |
| POST | `/api/users/login` | Public |
| POST | `/api/users/refresh` | Public (needs the `refreshToken` cookie; no body) |
| POST | `/api/users/logout` | Public (revokes the cookie's refresh token; idempotent, always 200) |
| POST | `/api/notes` | Authenticated |
| GET | `/api/notes` | Authenticated (own notes, paginated) |
| GET | `/api/notes/{id}` | Owner only |
| PATCH | `/api/notes/{id}` | Owner only |
| DELETE | `/api/notes/{id}` | Owner only |
| POST | `/api/shares` | Note owner only |
| GET | `/api/shares/received` | Authenticated (paginated) |
| GET | `/api/shares/{id}` | Recipient only |
| PATCH | `/api/shares/{id}` | Recipient with WRITE permission only |
| GET | `/api/shares/note/{noteId}/users` | Note owner only |
| DELETE | `/api/shares/unshare` | Note owner only (batch revoke — body `{ unshares: [{ noteId, sharedToUsername }] }`) |
| PATCH | `/api/shares/permissions` | Note owner only (batch update — body `{ updates: [{ noteId, sharedToUsername, permission }] }`) |

`GET /api/shares/note/{noteId}/users` returns each recipient with their permission (`sharedUsers: [{ username, permission }]`), so a client can render and edit permissions from a single call.

### Batch Endpoints

Unshare and permission-change take a **list** of items rather than one path-variable per user/note. A client editing several recipients at once makes one request instead of N, and the whole batch runs in a single transaction (see [Transaction Management](#transaction-management)) — if any item fails validation (unknown user, not the owner, not shared), nothing is applied.

### Pagination

List endpoints (`GET /api/notes`, `GET /api/shares/received`) are paginated using Spring Data's `Pageable` (`page` 0-indexed, `size` default 10). Response includes `page`, `size`, `totalElements`, `totalPages` — clients can navigate large datasets without loading everything.

Both lists are sorted by the note's `dateModified` descending (latest-edited first). `GET /api/shares/received` sorts on `note.dateModified`, not the share record's own id — sorting by share id would order by when the note was *shared*, not when it was last edited.

### API Documentation

Swagger UI auto-generated via SpringDoc OpenAPI. **Disabled in prod** (security) — only accessible in dev at `/swagger-ui.html`.

---

## Performance & Efficiency

### N+1 Query Problem — Solved

**What it is:** Fetching N records then firing 1 additional query per record to load a relation = N+1 total queries instead of 1.

**Example without fix:** Fetch 10 notes (1 query), then access `note.getAuthor().getUsername()` for each → 10 more queries = 11 total.

**Fix:** `JOIN FETCH` in JPQL queries loads related entities in the same SQL query:

```java
// NoteRepository — fetches author in same query as notes
@Query("SELECT n FROM Note n JOIN FETCH n.author WHERE n.author = :author")
Page<Note> findByAuthor(@Param("author") User author, Pageable pageable);

// ShareNoteRepository — fetches note, note.author, sharedToUser all at once
@Query("SELECT sn FROM SharedNote sn JOIN FETCH sn.note n JOIN FETCH n.author JOIN FETCH sn.sharedToUser WHERE sn.sharedToUser = :user")
Page<SharedNote> findBySharedToUser(@Param("user") User user, Pageable pageable);
```

**Why `JOIN FETCH` is safe here:** All fetched associations (`author`, `note`, `sharedToUser`) are `@ManyToOne` — not collections. `JOIN FETCH` on collections with pagination causes Hibernate to load everything into memory first, which is a different problem. `@ManyToOne` + `JOIN FETCH` + pagination is always safe.

The one query that does `LEFT JOIN FETCH` a *collection* is `findByIdWithSharedUsers` (a note with its shares and their users, for the "shared with" list). It's safe because it loads a single note and isn't paginated — the in-memory-pagination problem only bites when a collection fetch is combined with `Pageable`.

**Result:** List endpoints go from O(N) queries to O(1) regardless of page size.

### Connection Pooling (HikariCP)

Without pooling, every request opens and closes a new DB connection — expensive (TCP handshake, auth negotiation). HikariCP maintains a pool of pre-opened, reusable connections.

| Setting | Value | Why |
|---------|-------|-----|
| `maximum-pool-size` | 10 | Cap on concurrent DB connections |
| `minimum-idle` | 5 | Always 5 warm connections ready, no cold-start delay |
| `connection-timeout` | 10s | Fail fast instead of hanging 30s |
| `idle-timeout` | 5min | Reclaim idle connections above min-idle |
| `max-lifetime` | 10min | **Critical** — retires connections before MySQL's `wait_timeout` kills them, preventing stale connection errors on long-running deployments |

The `max-lifetime` setting is the most important. Without it, connections alive past MySQL's `wait_timeout` get silently closed on the DB side — HikariCP hands out a dead connection and the next request fails with a cryptic error.

### Lazy Loading

All `@ManyToOne` relations use `FetchType.LAZY`. Data is only fetched when explicitly needed. Combined with `JOIN FETCH` in queries, this gives precise control: nothing is loaded by accident, everything that's needed is loaded in one query.

---

## Transaction Management

`@Transactional` is placed on `doService()` in every service:

**Write services** → `@Transactional`
- Wraps the entire operation (read → validate → write) in a single DB transaction
- If anything fails mid-way, the whole thing rolls back — no partial state in the DB
- `@Modifying` queries in repositories join the outer service transaction (Spring's default `REQUIRED` propagation)

**Read services** → `@Transactional(readOnly = true)`
- Tells Hibernate to skip dirty checking (no need to track entity state for flushing)
- Can allow DB-level read optimizations

**Batch services — `UnshareNoteService`, `UpdateShareNotePermissionService`** → `@Transactional`
- The service loops over every item in the request inside one transaction
- A failure on any item (unknown user, not the owner, note not shared) throws and rolls back the whole batch — all-or-nothing, never a half-applied edit

**Special case — RefreshTokenRequestService** → `@Transactional(noRollbackFor = InvalidRefreshTokenException.class)`
- The revoke-all-on-stolen-token security measure fires a write then throws an exception
- Without `noRollbackFor`, Spring would roll back the revoke — defeating the security purpose
- This annotation ensures the revoke commits even when the exception propagates
- `RefreshTokenService.validateRefreshToken` carries the same annotation. Both are needed: the inner method joins the outer transaction, and without its own `noRollbackFor` the inner proxy would mark the shared transaction rollback-only as the exception passes through it

---

## Exception Handling

### Global Exception Handler

`@RestControllerAdvice` on `GlobalExceptionHandler` — one central place that catches all exceptions and maps them to the correct HTTP response. No try-catch blocks in controllers or services.

### Custom Exception Hierarchy

All custom exceptions extend `ApiException` which carries a `ResponseOutcome`:

```
ApiException
├── ResourceNotFoundException  (404) — note/user/sharedNote not found
│                                (`noteNotSharedToUser` uses `NOTE_NOT_SHARED`, which maps to 403)
├── UnauthorizedException      (403) — not owner, no write permission
├── DuplicateResourceException (409) — username exists, note already shared
├── InvalidCredentialsException (401) — wrong password
└── InvalidRefreshTokenException (401) — missing/expired/invalid/revoked token
```

The handler also covers two cases that aren't `ApiException`s:

- **Bean validation failures** (`@Valid` on request bodies) → `400` with `VALIDATION_ERROR` and a `fieldErrors` map of field → message, so clients can put each error next to its input
- **Anything unexpected** → logged with the stack trace, returned as a generic `500` `PROCESS_FAIL` with no internal detail leaked

A request with a missing/invalid/expired JWT never reaches the handler — Spring Security's authentication entry point answers `401` with `TOKEN_INVALID` directly.

Each exception has named static factory methods:
```java
ResourceNotFoundException.noteNotFound(id)
UnauthorizedException.notOwner(username)
InvalidRefreshTokenException.revoked()
```

This makes throw sites readable and consistent — no raw strings or magic numbers anywhere.

### ResponseOutcome Enum

Every API response carries a `ResponseOutcome` value with `(success, code, description, httpStatus)`. Controllers read the HTTP status directly from the outcome — the only hardcoded status is `201 Created` for successful create endpoints (signup, create note, share note).

---

## Configuration & Environment

### Environment Profiles

Spring profile system separates dev and prod config cleanly:

| | `application-dev.properties` | `application-prod.properties` |
|-|------------------------------|-------------------------------|
| SQL logging | ON | OFF |
| `ddl-auto` | `update` (auto-alter schema) | `validate` (crash if mismatch) |
| App log level | DEBUG | INFO |
| Swagger UI | Enabled | **Disabled** |
| CORS origin | `http://localhost:5173` | `${CORS_ALLOWED_ORIGINS}` |
| Refresh cookie `Secure` | `false` (no HTTPS locally) | `true` (`${REFRESH_COOKIE_SECURE}`) |
| Refresh cookie `SameSite` | `Lax` | `Lax` (`${REFRESH_COOKIE_SAME_SITE}`) |

Active profile set by `SPRING_PROFILES_ACTIVE` env var — `dev` in `.env` locally, `prod` on the server.

**`ddl-auto=validate` in prod** is a deliberate safety measure: if deployed code's entities don't match the DB schema, the app **refuses to start** rather than silently misbehaving or auto-altering production data.

### Secrets Management

All secrets live in environment variables — never hardcoded, never committed to git:

| Variable | What it is |
|----------|-----------|
| `DB_URL` | MySQL JDBC connection string |
| `DB_USERNAME` / `DB_PASSWORD` | DB credentials |
| `JWT_SECRET` | Base64-encoded signing key for JWT |
| `SPRING_PROFILES_ACTIVE` | `dev` or `prod` |
| `CORS_ALLOWED_ORIGINS` | Frontend URL (prod only) |
| `REFRESH_TOKEN_EXPIRATION_MS` | Optional — refresh token / cookie lifetime, default 7 days |
| `REFRESH_COOKIE_PATH` | Optional — cookie path, default `/api/users` |
| `REFRESH_COOKIE_SECURE` | Optional, prod — default `true` |
| `REFRESH_COOKIE_SAME_SITE` | Optional, prod — default `Lax` |

Locally loaded from `.env` via `spring-dotenv`. On AWS, set in the ECS task definition, with `DB_PASSWORD` and `JWT_SECRET` pulled from SSM Parameter Store / Secrets Manager.

---

## Containerization

### Why Docker at all

Companies ship containers, not raw JARs — a container bundles the app with its exact runtime (JRE, OS libraries), so "works on my machine" becomes "works anywhere Docker runs." It also decouples the server from needing Java, Maven or Node installed at all — only Docker.

### Multi-stage build — why two `FROM`s, not one

```dockerfile
FROM eclipse-temurin:17-jdk-jammy AS build   # full JDK + Maven — only used to compile
...
RUN ./mvnw -B clean package -DskipTests

FROM eclipse-temurin:17-jre-jammy AS run     # JRE only — no JDK, no Maven, no source
COPY --from=build /app/target/*.jar app.jar
```

The build stage (JDK + Maven + source + dependency cache) is discarded in its entirety once the build finishes — only the one file named in `COPY --from=build` crosses over into the final image. Verified directly: the running container has `java` but not `javac`, and `/app` contains only `app.jar` — no `pom.xml`, no `src/`, no `.mvn/`. Result: ~320MB instead of carrying the full JDK+Maven toolchain into production.

### Non-root DB user — the backend never connects as MySQL's root

`docker-compose.yml`'s `db` service creates a MySQL user scoped to just `DB_NAME` via `MYSQL_USER`/`MYSQL_PASSWORD` — the backend's `DB_URL` connects as that user, never as `root`. Confirmed via `SHOW GRANTS`: the scoped user gets `ALL PRIVILEGES` on its own database only (`GRANT ALL PRIVILEGES ON i-note-db.* ...`), with none of `root`'s server-wide capabilities (`FILE`, `SHUTDOWN`, `CREATE USER`, access to every other database on the instance). If the app's credentials ever leaked, the blast radius is "this one database," not "the whole MySQL instance." (Using `root` for this isn't just worse practice — it actively breaks the container: MySQL's startup script refuses `MYSQL_USER=root` outright, since `root` already exists as the server's built-in superuser.)

### Healthcheck — avoiding a startup-order race, not just "is MySQL up"

```yaml
healthcheck:
  test: ["CMD-SHELL", "mysql -u ${DB_USERNAME} -p${DB_PASSWORD} -e 'SELECT 1' ${DB_NAME}"]
```

Deliberately not a plain `mysqladmin ping`. MySQL's own entrypoint runs a brief internal bootstrap server (to create users/run init scripts) before restarting into the real one — a plain ping can succeed against that *temporary* server, reporting `healthy` moments before a restart `app`'s `depends_on: condition: service_healthy` would then race against. Logging in as the actual app user and querying the actual app database can only succeed once the final server is up **and** that user/grant genuinely exists — the same two things `app` itself needs, so "db reports healthy" and "app's connection will work" become the same guarantee instead of two things that could silently disagree.

### Separate frontend/backend repos

Frontend (`note-frontend`) and backend are deliberately kept as two repos, not merged into a monorepo — they share no build toolchain (Maven vs. npm) and can be released independently. Only the backend is a container in production; the frontend is a static build on S3 + CloudFront (see [AWS Hosting](#aws-hosting)).

### Production compose — image only, never `build:`

`docker-compose.prod.yml` runs only the backend `app` service from `image: ${BACKEND_IMAGE}` (the ECR image) — no `build:`, no `db` (RDS instead). It's for running the image directly with Docker on a server; under ECS the same settings live in the task definition instead. `pull_policy: missing` is deliberate: the explicit `docker compose pull` step is what fetches anything new, so `up` doesn't redundantly re-pull (and risk a hard failure if the registry is briefly unreachable).

## AWS Hosting

### Infrastructure

```
Browser
    │  one domain (CloudFront)
    ▼
CloudFront
  ├── /*      → S3 bucket (frontend static build, private, via Origin Access Control)
  └── /api/*  → ALB
                  │
                  ▼
            ECS service (ECS on EC2, ap-southeast-2)
              └── backend task: container pulled from ECR, port 8080
                  │
                  ▼ (private subnet)
            RDS MySQL 8 (ap-southeast-2)
```

All resources live in `ap-southeast-2`; CloudFront is global.

### Frontend — S3 + CloudFront

- The frontend is a static Vite build (`npm run build` → `dist/`) synced to a private S3 bucket. No frontend container in production.
- CloudFront serves it and also routes `/api/*` to the ALB, so the browser sees **one origin** for both the app and the API.
- **Why one origin matters:** requests are same-origin, so no CORS is involved, and the refresh cookie can be `SameSite=Lax` instead of `None`. HTTPS comes from CloudFront, which satisfies the cookie's `Secure` flag.

### ALB — Load Balancer

- CloudFront's `/api/*` origin. Forwards to a target group that ECS registers the backend tasks into automatically.
- Health checks the tasks and only sends traffic to healthy ones.
- Its security group only needs to accept traffic from CloudFront (the `com.amazonaws.global.cloudfront.origin-facing` managed prefix list).

### ECS on EC2 — Application Server

- The backend image is built for `linux/amd64`, pushed to **ECR**, and run by an **ECS service** on EC2 container instances (ECS-optimized AMI) — never built on the server.
- The **task definition** holds the image URI, port mapping (container port 8080), and environment: `SPRING_PROFILES_ACTIVE=prod`, `DB_URL`, `CORS_ALLOWED_ORIGINS`, etc. Secrets (`DB_PASSWORD`, `JWT_SECRET`) come from SSM Parameter Store / Secrets Manager, not plain values.
- The service keeps the desired number of tasks running and replaces crashed ones; a deploy is "push a new image → update the service."
- Logs go to CloudWatch Logs via the `awslogs` driver.
- Roles: the **instance role** (`AmazonEC2ContainerServiceforEC2Role`) lets the instance join the cluster; the **task execution role** lets ECS pull from ECR and read the secrets.

### RDS — Database

- Managed MySQL 8 on AWS RDS, in a private subnet — not publicly accessible
- Its security group allows port 3306 only from the backend's security group
- Backend connects via JDBC URL: `jdbc:mysql://<rds-endpoint>:3306/i-note-db`
- Schema is created once from `docker/schema.sql` (prod runs `ddl-auto=validate`, so the app never creates or alters tables itself)
- RDS handles automated backups, patching, and failover

### Why RDS over self-managed MySQL

- Automated daily backups with point-in-time recovery
- Multi-AZ failover option
- No operational overhead managing MySQL installation, updates, disk

## CI/CD (GitHub Actions)

### Pipeline

```
Pull request   ──► test            (./mvnw -B test)
Merge to main  ──► test ──► deploy (GitHub environment: production)
                              ├─ assume an AWS role through OIDC (no stored keys)
                              ├─ docker build for linux/amd64 → push to ECR, tag = commit SHA
                              ├─ copy the current task definition, replace only the image
                              └─ update the ECS service and wait until it is stable (rolling 100/200)
```

Defined in `.github/workflows/ci-cd.yml`. A pull request only runs the tests and never touches AWS; the `deploy` job runs only for a push to `main` and only if `test` passed.

### Why OIDC instead of AWS access keys

GitHub issues each deploy job a short-lived signed token that says which repo and environment it is running for. AWS trusts GitHub as an identity provider and swaps that token for temporary credentials of a role. Nothing long-lived is stored in GitHub, so there is no key to leak or rotate. The role's trust policy accepts only `repo:<owner>/note-backend:environment:production`, so a different repo, or a job that does not run in the `production` environment, cannot assume it.

### Least-privilege deploy role

The role can only push to the one ECR repository, register task definitions, update the one ECS service, and `iam:PassRole` the task execution role (restricted to ECS tasks). It has no access to RDS, S3, or IAM management. If the pipeline were compromised, the damage is limited to "deploy a bad image to this service."

### GitHub environment `production`

The deploy job declares `environment: production`. That name is what ends up in the OIDC token, so the trust policy can check it. It is also the place to add a required-reviewer approval or to restrict which branches may deploy. The AWS role ARN is stored as a repository **variable**, not a secret, because an ARN is not sensitive and the trust policy is what protects the role.

### Image tag is the commit SHA, not `latest`

Every image is pushed as `note-backend-app:<git sha>`. A deploy is traceable to an exact commit, each task definition revision points at a different immutable image, and a rollback is simply "run the previous revision." `latest` would be overwritten and hide which code is running.

### Task definition: copy the live one and replace only the image

The pipeline downloads the latest registered revision with `describe-task-definition`, replaces the image, and registers the result as a new revision. Environment variables, secrets (SSM), memory and ports stay exactly as configured in AWS, so the repo holds no copy of them that can drift. Trade-off: the task definition's settings are not reviewed in git.

### One deploy at a time

The deploy job uses a `concurrency` group with `cancel-in-progress: false`: a second deploy waits for the first, and a running deploy is never cancelled halfway. Pull request runs, by contrast, are cancelled when a newer commit arrives.

### What keeps a bad release from taking the app down

- **Rolling update (min 100 % / max 200 %)** keeps the old task serving until the new one is healthy in the target group.
- **Deployment circuit breaker with rollback** is on. After 3 failed task launches the deployment is marked failed and the service returns to the last good revision.
- **Health check grace period 400 s.** The app takes about 100 s to boot on this task size, and the target must then pass its checks; with the earlier 200 s grace, ECS killed the new task before it could turn healthy.
- **Target group health check:** `/actuator/health/liveness` (no DB check, so a DB blip does not take every task out of the load balancer), interval 15 s, healthy threshold 2, timeout 10 s, deregistration delay 30 s.
- **Manual rollback:** point the ECS service at the previous task definition revision.

### What the pipeline does not do

- It does not create or change infrastructure (ALB, ECS service, RDS, IAM). That is done in the AWS console.
- It does not touch the database schema (production runs `ddl-auto=validate`).
- The only test stage is the unit tests; there is no integration test against a real database before deploy.
- The frontend is a separate repo with its own pipeline (S3 sync + CloudFront invalidation).

### Clean shutdown: `exec` so the JVM is PID 1

The entrypoint is `ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS -jar app.jar"]`. `sh -c` is only there so `$JAVA_OPTS` gets expanded; `exec` makes `java` replace the shell and become PID 1, so ECS's SIGTERM reaches it and the app shuts down cleanly.

Without `exec`, `java` ran as a child of `sh` (PID 7 in the logs). `sh` does not forward signals, so every stop waited out the 30 s stop timeout and ended in SIGKILL (exit code 137). That also stretched every deploy and every failed-task cleanup. Note that exit 137 is *not* an out-of-memory sign here: the task has 512 MB with the heap capped at `-Xmx256m`.

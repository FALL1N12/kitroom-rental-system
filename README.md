# Kitroom: equipment rental management system

A Spring Boot web application where customers browse equipment, build a basket and rent items by the day, and
administrators manage stock, categories, users and returns.

Built for the DBS Advanced Web module (Java Spring Boot, relational database, security, testing, deployment).

## Quick start (development)

Requirements: JDK 17 or newer, Maven 3.9+ (or use your IDE's Maven support).

```bash
mvn spring-boot:run
```

Open http://localhost:8080. The `dev` profile is active by default: it uses an in-memory H2 database and loads
demo data. **These accounts exist in dev only:**

| Role     | Email                  | Password      |
|----------|------------------------|---------------|
| Admin    | admin@kitroom.local    | Admin123!     |
| Customer | customer@kitroom.local | Customer123!  |

Run the tests with `mvn test`.

## Running for real (PostgreSQL + Docker)

```bash
cp .env.example .env      # then edit the values
docker compose up --build
```

The `prod` profile reads everything from environment variables (`DB_URL`, `DB_USERNAME`, `DB_PASSWORD`,
`ADMIN_EMAIL`, `ADMIN_PASSWORD`, optional `PORT`, `LOG_FILE`, `SESSION_COOKIE_SECURE`). No secrets are in the code.
The first administrator is created from `ADMIN_EMAIL` / `ADMIN_PASSWORD` when the users table is empty.
Behind HTTPS, leave `SESSION_COOKIE_SECURE` at its default (`true`). `docker-compose.yml` sets it to `false` only
so login works over plain http on localhost.

Health check for load balancers: `GET /actuator/health`.

## Architecture

```
Browser -> Controller -> Service -> Repository -> Database
              |            |
          DTO forms    business rules + transactions
```

| Package      | Responsibility |
|--------------|----------------|
| `controller` | Handles web requests, binds and validates forms, picks the view. No business rules. |
| `service`    | Business rules and transactions (stock, pricing, ownership checks, returns). |
| `repository` | Spring Data JPA interfaces. |
| `model`      | JPA entities and enums. |
| `dto`        | Form objects with Bean Validation annotations. |
| `state`      | Session-scoped basket. |
| `security`   | Spring Security config, user lookup, login lock-out, auth audit logging. |
| `exception`  | Custom exceptions and the global handler. |
| `config`     | Start-up data (first admin, dev demo data). |

### Data model

```
User 1---* Rental 1---* RentalItem *---1 Equipment *---1 Category
```

`RentalItem` is the join entity that makes Rental and Equipment many-to-many. It copies the daily rate at the time
of renting, so later price changes don't alter old rentals.

## How the brief is covered

| Requirement | Where |
|---|---|
| Spring Boot backend | whole project, `pom.xml` |
| Clear architecture | controller / service / repository / model / dto layers (above) |
| Relational database | JPA + H2 (dev) / PostgreSQL (prod) |
| Multiple related entities | `User`, `Category`, `Equipment`, `Rental`, `RentalItem` |
| CRUD | Equipment and Category (full CRUD); Rentals (create via checkout, read, update via return/cancel); Users (read, enable/disable) |
| Input validation | Bean Validation on `*Form` classes, shown next to each field; business rules in services |
| User interface | Thymeleaf templates + one CSS file |
| State management | `RentalBasket` is session-scoped; flash attributes carry one-off messages across redirects |
| Authentication and authorisation | Spring Security form login, BCrypt, roles `ADMIN` and `CUSTOMER`, rules in `SecurityConfig` |
| Security controls | see the list below |
| Error handling and logging | `GlobalExceptionHandler`, friendly `error.html`, SLF4J logging, rolling log file in prod |
| Debugging and testing | `src/test`: Mockito unit tests, a `@DataJpaTest`, and MockMvc security tests |
| Git / version control | see "Suggested commit plan" |
| Deployment configuration | profiles, env vars, `Dockerfile`, `docker-compose.yml`, health endpoint |

### Security controls

- Passwords hashed with BCrypt; password policy enforced at registration.
- CSRF protection on (Thymeleaf adds the token to every POST form); logout is a POST.
- URL rules by role, plus ownership checks in `RentalService.getRental`. A customer asking for another customer's
  rental gets "not found" (prevents guessing ids).
- Public sign-up can only create `CUSTOMER` accounts.
- Form classes don't contain stock or version fields (prevents mass assignment).
- Output is escaped by Thymeleaf (`th:text`), which prevents XSS. Queries are parameterised by JPA.
- Login lock-out: 5 wrong passwords locks that account for 15 minutes. Trade-off: someone could lock another
  person out on purpose. Fine for this project, but a real system would also rate limit by IP.
- Security headers: Content-Security-Policy (no inline scripts), frame denial, referrer policy.
- Session cookie is HttpOnly and SameSite=Lax (and Secure in prod); session id changes on login.
- Errors never show stack traces to the browser. Log entries strip line breaks from usernames to stop log forging.
- Optimistic locking on `Equipment` (`@Version`) stops two customers taking the last unit at the same moment.

### Business rules

- Cost = daily rate x quantity x days (minimum 1 day). Rentals last at most 30 days and start today.
- A rental can't take more units than are in stock, and items under maintenance can't be rented.
- Checkout is one transaction: if any item fails, nothing is saved and no stock is taken.
- Marking a rental returned (admin) or cancelling it puts stock back. Customers can cancel only on the day of rental.
- Equipment that appears in rental history can't be deleted (set it to "Under maintenance" instead).
  A category that still contains equipment can't be deleted.
- Overdue = an active rental whose due date has passed (shown on the admin dashboard).

## Design decisions to be ready to explain

- **Why service classes?** Controllers stay thin, and rules like stock checks live in one place where they can be
  unit tested without a web server (`RentalServiceTest`).
- **Why DTO/form classes instead of binding entities?** Safer (no mass assignment) and the validation messages
  can be written for users.
- **Why store only ids and quantities in the session basket?** Prices and stock change; the database is read
  again at checkout so the customer is charged the current price.
- **Why `open-in-view=true`?** Templates read lazy relations (e.g. `equipment.category.name`). Turning it off is
  stricter, but then every query needs a `JOIN FETCH` or entity graph.
- **Why `ddl-auto=update` in prod?** Simple for a student project. A real system would use Flyway or Liquibase
  migrations and `ddl-auto=validate`.
- **Why Lombok?** Only `@Getter`/`@Setter`/`@AllArgsConstructor`, to avoid hundreds of lines of boilerplate.
  Install the Lombok plugin in your IDE if it isn't built in.

## Ideas if you have time left

- Late fees for overdue rentals; date-based availability (booking future dates) instead of "stock right now".
- Email confirmation, password reset, edit profile.
- Image upload for equipment.
- Flyway migrations; a GitHub Actions workflow that runs `mvn test`.
- More tests: controller tests for checkout, a Testcontainers test against PostgreSQL.

## Suggested commit plan

Commit as you build each part, with messages that say what and why. Reviewers read the history.

1. Initial Spring Boot project and .gitignore
2. Entities and repositories (Category, Equipment)
3. Equipment CRUD: service, controller, templates
4. Bean Validation and error messages on forms
5. Users, registration and Spring Security login
6. Roles and URL rules; admin-only pages
7. Rental, RentalItem and the session basket
8. Checkout and returns with business rules
9. Global exception handling and logging
10. Unit, repository and security tests (include the bug you found and fixed)
11. Dockerfile, prod profile, README

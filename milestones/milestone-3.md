# Milestone 3 — Spring Boot core: REST + JPA + database

**Weeks 5–6** · Sprint focus: **Spring Data JPA, PostgreSQL, validation, error handling — everything a real CRUD API needs.**

By the end of these two weeks, the mentee can stand up a Spring Boot app talking to PostgreSQL, with proper layering (controller → service → repository), validation, and centralized error handling.

---

## Learning objectives

- [ ] Connect a Spring Boot app to PostgreSQL
- [ ] Define JPA entities with the right annotations
- [ ] Write a Spring Data JPA repository — query methods + custom JPQL
- [ ] Use DTOs to separate the API contract from the database schema
- [ ] Validate request bodies with Bean Validation (`@Valid`)
- [ ] Centralize error handling with `@RestControllerAdvice`
- [ ] Use database migrations with Flyway
- [ ] Use Spring profiles (`dev`, `test`)

---

## Topics, in order

### Week 5 — Database, JPA, and persistence

1. **PostgreSQL setup** (½ day)
   - Install PostgreSQL locally (or run via Docker — recommended)
   - Connect with `psql` or DBeaver
   - Create a database and user

2. **Spring Data JPA basics** (2 days)
   - `@Entity`, `@Id`, `@GeneratedValue`, `@Column`
   - Spring Data `JpaRepository` — what you get for free
   - Query methods by name (`findByEmail`, `findByEmailAndStatus`)
   - Custom queries with `@Query` (JPQL)
   - Pagination and sorting (`Pageable`, `Page<T>`)
   - Connection-pooling basics (HikariCP is the default, don't tune it yet)

3. **Database migrations with Flyway** (1 day)
   - Why migrations matter (vs `ddl-auto=update`)
   - Naming convention: `V1__create_users_table.sql`
   - Flyway in Spring Boot — add the dependency, drop SQL in `db/migration/`
   - Running migrations on app startup

### Week 6 — Production hygiene

4. **Layering: controller → service → repository** (1 day)
   - Why three layers and not two
   - Controller's job: parse, validate, return
   - Service's job: orchestrate, enforce business rules, transactions
   - Repository's job: data access only

5. **DTOs and mapping** (1 day)
   - Why you should never return entities directly
   - Manual DTO mapping vs MapStruct
   - Request DTOs and response DTOs are different things

6. **Validation** (½ day)
   - `@Valid` on a `@RequestBody`
   - Annotations: `@NotNull`, `@NotBlank`, `@Email`, `@Min`, `@Max`, `@Size`, `@Pattern`
   - Custom validators (briefly)

7. **Error handling** (1 day)
   - `@RestControllerAdvice` and `@ExceptionHandler`
   - A consistent error response shape: `{ status, error, message, timestamp, path }`
   - Mapping framework exceptions to your shape (`MethodArgumentNotValidException`, `EntityNotFoundException`)

8. **Profiles and configuration** (½ day)
   - `application.yml` vs `application-dev.yml` vs `application-test.yml`
   - `@ConfigurationProperties` — type-safe config
   - **Never commit secrets** — use environment variables

---

## Resources

| Topic | Resource |
|---|---|
| Spring Data JPA | [Spring Data JPA reference](https://docs.spring.io/spring-data/jpa/reference/) — Chapter 4 (Repositories) |
| JPA in depth | "Java Persistence with Spring Data and Hibernate" by Catalin Tudose — Chapters 1–6 |
| Flyway | [Flyway Spring Boot docs](https://flywaydb.org/documentation/usage/plugins/springboot) |
| PostgreSQL basics | [PostgreSQL tutorial](https://www.postgresqltutorial.com/) — first 5 lessons |
| MapStruct | [MapStruct in Spring Boot — Baeldung](https://www.baeldung.com/mapstruct) |
| Error handling | [Error handling in Spring REST — Baeldung](https://www.baeldung.com/exception-handling-for-rest-with-spring) |

---

## Hands-on task — Bookmark Manager API

Single project this sprint. A REST API for personal bookmarks.

### Domain

- A **User** has many **Bookmarks**.
- A **Bookmark** has: `url`, `title`, `description`, `tags` (comma-separated string is fine for now), `createdAt`, `userId`.

### Endpoints (no auth yet — that's Milestone 4)

```
GET    /api/v1/users/{userId}/bookmarks                list (paginated)
GET    /api/v1/users/{userId}/bookmarks/{id}           get one
POST   /api/v1/users/{userId}/bookmarks                create
PATCH  /api/v1/users/{userId}/bookmarks/{id}           partial update
DELETE /api/v1/users/{userId}/bookmarks/{id}           delete
GET    /api/v1/users/{userId}/bookmarks?tag=java       filter by tag
```

### Required

- **PostgreSQL** in Docker via `docker-compose.yml`
- **Flyway migrations** — at least 2 versions (initial schema, then "add tags column")
- **Three layers** — controller, service, repository
- **DTOs** — `BookmarkRequest`, `BookmarkResponse`, separate from the entity
- **Validation** — `url` must be `@NotBlank` and match a URL regex; `title` `@NotBlank` and `@Size(max = 200)`
- **Pagination** — `GET` list takes `?page=0&size=20&sort=createdAt,desc`
- **Centralized error handling** — 404 for not found, 400 for validation errors, consistent JSON shape
- **At least 6 integration tests** using `@SpringBootTest` + Testcontainers (or H2 if Testcontainers is too much this sprint)

### Repo

`bookmark-api` — new repo on the mentee's GitHub. A `README.md` with:
- How to run (`docker-compose up`, `mvn spring-boot:run`)
- API examples (curl commands or Postman collection)
- Project structure summary

---

## DSA — 8 problems

Focus: **stacks, queues, and linked lists.**

- [ ] [20. Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) (Easy)
- [ ] [155. Min Stack](https://leetcode.com/problems/min-stack/) (Medium)
- [ ] [150. Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) (Medium)
- [ ] [22. Generate Parentheses](https://leetcode.com/problems/generate-parentheses/) (Medium)
- [ ] [739. Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) (Medium)
- [ ] [206. Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) (Easy)
- [ ] [21. Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) (Easy)
- [ ] [141. Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/) (Easy)

Cumulative: **24 problems**.

---

## Reading — *Atomic Habits*, Part 3: The 2nd Law (Make It Attractive)

- [ ] **Chapter 8** — How to Make a Habit Irresistible
- [ ] **Chapter 9** — The Role of Family and Friends in Shaping Your Habits
- [ ] **Chapter 10** — How to Find and Fix the Causes of Your Bad Habits

### Reflection prompts

1. **Temptation bundling** (Chapter 8): pair a habit you *want* with a habit you *like*. E.g., "I will solve a LeetCode problem (want) only while drinking my morning coffee (like)." Write yours.
2. **Tribe** (Chapter 9): identify *one* community to join — a tech Discord, a Twitter follow-list of Java engineers, a local Nairobi tech meetup. Join it. Report back what you learned.
3. **Reframing** (Chapter 10): pick a task in this sprint you're dreading (e.g. writing tests). Reframe it: "I *get* to write tests because future-me thanks past-me." Did the reframe change anything when you actually sat down?

---

## Mentor review checklist (end of Week 6)

### Bookmark API
- [ ] App runs end-to-end: `docker-compose up` → app boots → can curl all endpoints
- [ ] Flyway migrations apply on startup (verify with `psql`)
- [ ] All endpoints return correct status codes
- [ ] `POST` with invalid URL returns 400 with the validation error shape
- [ ] `GET` on non-existent ID returns 404 with the same shape
- [ ] Pagination works — `?page=0&size=5` returns 5 results, `page=1` returns the next batch
- [ ] Repositories use Spring Data — no raw JDBC, no entity-manager hacks
- [ ] Controller doesn't return entities (returns DTOs)
- [ ] At least 6 integration tests pass

### Concepts (live demo)
- [ ] Can explain the difference between `@Entity` and a DTO
- [ ] Can write a Spring Data query method on the spot (`findByXyzAndAbc`)
- [ ] Can name 3 reasons NOT to use `spring.jpa.hibernate.ddl-auto=update`
- [ ] Can explain when `@Transactional` is needed (and what `propagation = REQUIRED` means)

### Code quality
- [ ] No `System.out.println` — uses SLF4J logger
- [ ] No secrets in `application.yml` — uses env vars
- [ ] Constructor injection everywhere
- [ ] Field names follow Java conventions (camelCase)

### DSA
- [ ] 8/8 problems checked off (cumulative 24)
- [ ] Can explain the **monotonic stack** pattern (Daily Temperatures)
- [ ] Can implement linked-list reverse with both iterative and recursive approaches

### Reading
- [ ] All 3 chapters read
- [ ] Temptation bundling written down (and ideally being practiced)
- [ ] Has joined one community and shares one thing learned

---

## "Done when"

1. Bookmark API is **running on the mentor's machine** during the review (they git pull, run it, curl it)
2. Mentor signs off the full checklist
3. DSA cumulative = 24
4. Reading reflections shared

→ Next: [Milestone 4 — Spring Security + capstone project kickoff](milestone-4.md)

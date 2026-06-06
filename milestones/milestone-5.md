# Milestone 5 — Build the capstone, test it properly, Dockerize it

**Weeks 9–10** · Sprint focus: **replicate the vertical-slice pattern across the rest of the project, add real tests, Dockerize for portable runs.**

By the end of these two weeks, the capstone project should be functionally complete (all endpoints, all relationships), with meaningful test coverage and runnable via a single `docker compose up`.

---

## Learning objectives

- [ ] Replicate a layered Spring Boot pattern across multiple features without copy-paste sprawl
- [ ] Write integration tests with Testcontainers and a real Postgres
- [ ] Use `@DataJpaTest` and `@WebMvcTest` slice tests where appropriate
- [ ] Dockerize a Spring Boot app with a multi-stage build
- [ ] Use Docker Compose to bring up app + db together
- [ ] Use logging properly — structured, contextual, not noisy

---

## Topics, in order

### Week 9 — Build out the project

This week is mostly **building**, not new theory. Replicate the vertical-slice pattern from Milestone 4 across every feature in the design doc.

1. **Code reviews intensify** — every endpoint gets a PR; mentor reviews each
2. **Pair-programming session** — schedule one 1-hour session this week where mentor pair-codes one feature with the mentee
3. **Pause to learn:**
   - **Transactions in depth** (½ day): `@Transactional` — propagation, isolation, rollback rules. The self-invocation gotcha.
   - **Pagination & filtering** (½ day): query-by-example, specifications, dynamic filters. (Use Spring Data's `Specification` API for one endpoint.)

### Week 10 — Testing, Docker, polish

4. **Testing pyramid** (1 day)
   - Unit tests (fast, isolated, lots of them) — service layer with Mockito
   - Slice tests (`@WebMvcTest`, `@DataJpaTest`) — fast, focused
   - Integration tests (`@SpringBootTest` + Testcontainers) — slower, fewer, broader
   - Aim: ~70% line coverage on services, every controller has at least one slice test, every "happy path" has one integration test
   - **Don't aim for 100% coverage** — aim for meaningful coverage

5. **Testcontainers** (1 day)
   - What Testcontainers does (spins up real Postgres in Docker for tests)
   - `@Testcontainers` + `@Container` annotations
   - `@DynamicPropertySource` to wire the container URL into Spring

6. **Dockerize** (1 day)
   - Multi-stage Dockerfile: `eclipse-temurin:21-jdk-alpine` build stage, `eclipse-temurin:21-jre-alpine` runtime stage
   - `.dockerignore`
   - `docker compose up` brings up Postgres + app + (optionally) Redis
   - Health checks: Spring Boot Actuator `/actuator/health`

7. **Logging done well** (½ day)
   - SLF4J + Logback (default)
   - Structured logging — JSON output, with `logback-spring.xml`
   - Log levels: `DEBUG` in dev, `INFO` in prod
   - Contextual logging — include `userId`, `requestId` via MDC

---

## Resources

| Topic | Resource |
|---|---|
| Testcontainers | [Testcontainers Spring Boot docs](https://java.testcontainers.org/quickstart/junit_5_quickstart/) |
| `@Transactional` | [Spring Transactions — Baeldung](https://www.baeldung.com/spring-transactional-propagation-isolation) |
| Spring Data Specifications | [JPA Specifications — Baeldung](https://www.baeldung.com/rest-api-search-language-spring-data-specifications) |
| Docker multi-stage | [Docker docs — multi-stage builds](https://docs.docker.com/build/building/multi-stage/) |
| Actuator | [Spring Boot Actuator docs](https://docs.spring.io/spring-boot/docs/current/reference/html/actuator.html) |

---

## Capstone tasks

By the end of Week 10:

- [ ] All endpoints in the design doc are implemented and tested
- [ ] All relationships (`@OneToMany`, `@ManyToOne`, etc.) wired correctly and verified by an integration test
- [ ] Every service method has a unit test (use Mockito)
- [ ] Every controller has at least one slice test
- [ ] At least 5 integration tests with Testcontainers covering happy paths
- [ ] One `Specification`-backed search endpoint (e.g. `?search=foo&from=2025-01-01`)
- [ ] `docker compose up` brings up Postgres + app, `curl localhost:8080/actuator/health` returns 200
- [ ] Logback configured with JSON output and MDC `requestId`
- [ ] `README.md` updated with: setup, run, test, API examples (or link to Postman collection)

---

## DSA — 10 problems

Focus: **heaps, sorting, binary search.** Slightly heavier sprint since the project is now mostly building.

- [ ] [703. Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/) (Easy)
- [ ] [1046. Last Stone Weight](https://leetcode.com/problems/last-stone-weight/) (Easy)
- [ ] [973. K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/) (Medium)
- [ ] [215. Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) (Medium)
- [ ] [704. Binary Search](https://leetcode.com/problems/binary-search/) (Easy)
- [ ] [74. Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/) (Medium)
- [ ] [875. Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/) (Medium)
- [ ] [153. Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) (Medium)
- [ ] [33. Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) (Medium)
- [ ] [621. Task Scheduler](https://leetcode.com/problems/task-scheduler/) (Medium)

Cumulative: **42 problems**.

---

## Reading — *Atomic Habits*, Part 5: The 4th Law (Make It Satisfying)

- [ ] **Chapter 15** — The Cardinal Rule of Behavior Change
- [ ] **Chapter 16** — How to Stick with Good Habits Every Day
- [ ] **Chapter 17** — How an Accountability Partner Can Change Everything

### Reflection prompts

1. **Habit tracker** (Chapter 16): set up a visible tracker for one habit this sprint (DSA, reading, gym — your choice). Use a calendar with X's, a Notion db, an app, whatever. Bring screenshots of two weeks of evidence to the review.
2. **Accountability** (Chapter 17): pick one habit and tell *someone* (mentor counts) that you'll do it. What changed in your follow-through?
3. **Mid-program retro**: looking at the last 10 weeks — *what's the one habit you've built that you didn't have before?* What's the one you're still struggling to lock in?

---

## Mentor review checklist (end of Week 10)

### Capstone code
- [ ] All endpoints from the design doc work — verify by running through the Postman collection live
- [ ] `docker compose up` from a fresh clone works in under 60 seconds
- [ ] `mvn test` runs all tests in under 90 seconds and they all pass
- [ ] At least one integration test runs Postgres via Testcontainers (verify by reading the test file)
- [ ] Search endpoint with `Specification` works and is reflected in tests
- [ ] Logs include `requestId` in MDC — verify by curling a request and grepping the log

### Code quality
- [ ] No copy-paste services — common patterns extracted (e.g., `BaseService` if useful)
- [ ] DTOs and entities are clearly separated
- [ ] Exception handling is consistent across all endpoints
- [ ] PR descriptions explain *why*, not just *what*

### Concepts
- [ ] Can explain `@Transactional` propagation in 1 minute
- [ ] Can identify a Testcontainers test vs a slice test from code
- [ ] Can explain what a `Specification` is and when to use it instead of query methods

### DSA
- [ ] 10/10 (cumulative 42)
- [ ] Can implement binary search from scratch without bugs (the off-by-one trap)
- [ ] Can explain when to use a heap vs sorting the array
- [ ] Can solve "Kth Largest" three ways (sort, heap, quickselect — at least describe quickselect)

### Reading
- [ ] All 3 chapters read
- [ ] Habit tracker shows 2 weeks of data
- [ ] Mid-program retro shared

---

## "Done when"

1. The capstone is **feature-complete locally** — every requirement from the design doc works
2. The mentor can `git pull && docker compose up` and have it working in under 2 minutes
3. DSA cumulative = 42
4. Habit tracker shows evidence

→ Next: [Milestone 6 — Deploy + CI/CD + final presentation](milestone-6.md)

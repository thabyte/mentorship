# Milestone 2 — Java intermediate + first Spring Boot app

**Weeks 3–4** · Sprint focus: **fill the remaining Java gaps (concurrency basics, generics, testing) and ship a first "Hello, REST" Spring Boot app.**

By the end of these two weeks, the mentee can run a Spring Boot app locally, hit a REST endpoint from Postman, and write a JUnit test that passes.

---

## Learning objectives

- [ ] Write generic methods and classes
- [ ] Understand and use `Optional` correctly (no `.get()` without `isPresent()`)
- [ ] Use `ExecutorService` to run tasks concurrently
- [ ] Understand what dependency injection is and why it matters
- [ ] Build and run a Spring Boot app with one REST endpoint
- [ ] Write unit tests with JUnit 5 + Mockito basics
- [ ] Use Postman / Bruno to test an API

---

## Topics, in order

### Week 3 — Java intermediate

1. **Generics** (1 day)
   - Generic classes, methods, and interfaces
   - Bounded type parameters (`<T extends Comparable<T>>`)
   - Wildcards: `?`, `? extends`, `? super`
   - Type erasure — the gotcha

2. **`Optional` deep dive** (½ day)
   - Why `null` is the "billion-dollar mistake"
   - `Optional.of`, `Optional.empty`, `Optional.ofNullable`
   - `.map`, `.flatMap`, `.orElse`, `.orElseThrow`
   - Anti-patterns: never `Optional` as a field or parameter

3. **Concurrency basics** (2 days)
   - Threads and `Runnable`
   - `ExecutorService` — fixed pool, cached pool
   - `Future` and `CompletableFuture` — the modern way
   - Race conditions, simple synchronization (`synchronized`, `Atomic*`)
   - When *not* to write your own concurrent code

4. **Unit testing** (1 day)
   - JUnit 5 lifecycle: `@BeforeEach`, `@Test`, `@AfterEach`
   - Assertions: `assertEquals`, `assertThrows`, `assertAll`
   - Parameterized tests
   - Mockito basics: `mock()`, `when().thenReturn()`, `verify()`

### Week 4 — Hello, Spring Boot

5. **Why Spring Boot?** (½ day, conceptual)
   - The problem Spring solves: dependency injection, configuration, conventions
   - What "auto-configuration" actually means
   - Spring vs Spring Boot — Boot is the "batteries included" version

6. **First Spring Boot app** (1 day)
   - `start.spring.io` — generate a project with Web + DevTools
   - Project structure (`src/main/java`, `application.yml`)
   - `@SpringBootApplication` and what it does
   - Running with `mvn spring-boot:run`

7. **REST controllers** (1 day)
   - `@RestController`, `@GetMapping`, `@PostMapping`
   - Path variables (`@PathVariable`) and query params (`@RequestParam`)
   - Request body (`@RequestBody`), response body (default JSON)
   - HTTP status codes (`ResponseEntity`)
   - Postman or Bruno: collections, sending requests, saving responses

8. **Dependency injection** (1 day)
   - `@Component`, `@Service`, `@Repository`, `@Controller` — what's different?
   - Constructor injection (the only way you should do it) vs field injection (don't)
   - `@Autowired` — and why it's optional with constructor injection
   - `@Configuration` and `@Bean` for advanced wiring

9. **Spring Boot testing** (½ day)
   - `@SpringBootTest` — full context
   - `@WebMvcTest` — controller-only slice
   - `MockMvc` for testing endpoints without a real HTTP server

---

## Resources

| Topic | Resource |
|---|---|
| Generics | [Java Generics Tutorial — Baeldung](https://www.baeldung.com/java-generics) |
| Concurrency | "Java Concurrency in Practice" by Brian Goetz — Chapters 1–4 (skim, don't drown) |
| JUnit 5 | [JUnit 5 User Guide](https://junit.org/junit5/docs/current/user-guide/) — focus on writing tests sections |
| Mockito | [Mockito tutorial — Baeldung](https://www.baeldung.com/mockito-series) (first 3 articles) |
| Spring Boot intro | [Spring Boot Reference Guide](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/) — sections 1–3 |
| Spring Boot video | "Spring Boot Tutorial for Beginners" — Amigoscode (YouTube), first 90 minutes |
| Postman | [Postman Learning Center](https://learning.postman.com/docs/getting-started/introduction/) — first 4 tutorials |

---

## Hands-on tasks

### Task 1 — Concurrent file processor

Write a CLI program that takes a directory and counts the lines of every `.txt` file inside it, then prints a total. Use `ExecutorService` with a fixed thread pool to process files in parallel. Compare timing vs the sequential version.

*Tests:* concurrency, file I/O, measurement.

### Task 2 — Generic in-memory cache

Build a class `Cache<K, V>` with `put(key, value, ttlSeconds)`, `get(key)`, and `evict()`. Items expire after their TTL. Use generics properly. Write JUnit tests.

*Tests:* generics, time-based logic, testing.

### Task 3 — "Hello, REST" Spring Boot app

A Spring Boot app with **four** endpoints:

```
GET    /api/v1/quotes              → list all quotes
GET    /api/v1/quotes/{id}         → get one quote
POST   /api/v1/quotes              → create a quote
DELETE /api/v1/quotes/{id}         → delete a quote
```

Storage: an in-memory `ConcurrentHashMap<UUID, Quote>` for now (no database yet — that's next sprint).

Requirements:
- Constructor injection for the service into the controller
- Return proper HTTP codes (200, 201, 404, 204)
- Use a `record` for the `Quote` DTO
- Use the global exception handler pattern (`@RestControllerAdvice`) to convert "not found" into a 404

Tests:
- At least 4 `@WebMvcTest` tests covering each endpoint
- At least 1 service-layer unit test with Mockito

Repo: a new repo `quotes-api` — this gets thrown away later; the real project starts in Milestone 4.

---

## DSA — 8 problems

Focus: **two pointers, sliding window, hashing.**

- [ ] [167. Two Sum II — Input Array Is Sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) (Medium)
- [ ] [15. 3Sum](https://leetcode.com/problems/3sum/) (Medium)
- [ ] [11. Container With Most Water](https://leetcode.com/problems/container-with-most-water/) (Medium)
- [ ] [3. Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) (Medium)
- [ ] [424. Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/) (Medium)
- [ ] [128. Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) (Medium)
- [ ] [36. Valid Sudoku](https://leetcode.com/problems/valid-sudoku/) (Medium)
- [ ] [567. Permutation in String](https://leetcode.com/problems/permutation-in-string/) (Medium)

Cumulative: **16 problems**.

---

## Reading — *Atomic Habits*, Part 2: The 1st Law (Make It Obvious)

- [ ] **Chapter 4** — The Man Who Didn't Look Right
- [ ] **Chapter 5** — The Best Way to Start a New Habit
- [ ] **Chapter 6** — Motivation Is Overrated; Environment Often Matters More
- [ ] **Chapter 7** — The Secret to Self-Control

### Reflection prompts

1. **Habits Scorecard** (Chapter 4 exercise): list your daily routines from waking up until you start work. Mark each `+`, `=`, or `−` for how it serves your engineering identity. Share the list.
2. **Implementation intention** (Chapter 5): write *one* in the form *"I will [behavior] at [time] in [location]"* for your DSA habit. E.g., "I will solve one LeetCode problem at 7am at my desk, before opening Slack."
3. **Environment design** (Chapter 6): what is **one cue** in your environment you can add (or remove) this week to make a desired behavior easier? Do it, and report back at the review.

---

## Mentor review checklist (end of Week 4)

### Concepts
- [ ] Can explain the difference between `?`, `? extends T`, `? super T`
- [ ] Can write a simple `ExecutorService` example live and explain when *not* to do your own concurrency
- [ ] Can write a JUnit 5 test with `@BeforeEach` and assertion live
- [ ] Can explain what `@Autowired` does and why constructor injection is preferred

### Hands-on tasks
- [ ] Concurrent file processor measurably faster than sequential version (run timing)
- [ ] Generic cache has tests covering TTL expiration
- [ ] Quotes API: all 4 endpoints return correct status codes (test by curling them on the call)
- [ ] Quotes API: `@WebMvcTest` tests pass — verify by running `mvn test` live
- [ ] All code uses **constructor injection**, not field injection

### Workflow
- [ ] PR descriptions are clear (what + how to test)
- [ ] At least one PR has been revised based on mentor feedback before merge

### DSA
- [ ] 8/8 problems checked off (cumulative 16)
- [ ] Can explain the sliding-window pattern live, including when to expand vs contract the window
- [ ] Can explain why hashing turns an O(n²) into an O(n) for "Two Sum"

### Reading
- [ ] All 4 chapters read
- [ ] Habits Scorecard completed and shared
- [ ] Implementation intention written down + visibly executed at least 5 of the 14 days

---

## "Done when"

1. Mentor signs off the checklist
2. The Quotes API is running on `localhost:8080` and we curl it live during the review
3. DSA cumulative count = 16, all pushed
4. Reflections shared and discussed

→ Next: [Milestone 3 — Spring Boot core (REST + JPA + database)](milestone-3.md)

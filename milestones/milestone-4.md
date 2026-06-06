# Milestone 4 — Spring Security + capstone project kickoff

**Weeks 7–8** · Sprint focus: **add real authentication to a Spring Boot app, then kick off the capstone project that will be polished and deployed by Week 12.**

By the end of these two weeks, the mentee can implement JWT-based authentication, understand the Spring Security filter chain at a high level, and has a capstone project with a design doc and the first vertical slice working.

---

## Learning objectives

- [ ] Explain the Spring Security filter chain in plain English
- [ ] Implement JWT issuance and validation
- [ ] Protect endpoints by role
- [ ] Hash passwords correctly (BCrypt — never plaintext)
- [ ] Use `@OneToMany`, `@ManyToOne`, `@ManyToMany` correctly
- [ ] Avoid the N+1 problem with `@EntityGraph` or fetch joins
- [ ] Write a project design document before coding

---

## Topics, in order

### Week 7 — Spring Security & JPA relationships

1. **Spring Security filter chain** (1 day, conceptual + light code)
   - What is a filter? Why a chain?
   - The default chain that Spring Boot Security adds
   - `SecurityFilterChain` bean — the modern way to configure
   - Order of filters: where authentication happens, where authorization happens

2. **Password hashing** (½ day)
   - Why never plaintext, why not MD5, why not SHA-256 alone
   - BCrypt — `BCryptPasswordEncoder`
   - `PasswordEncoder` as a `@Bean`

3. **JWT-based authentication** (2 days)
   - JWT structure: header, payload, signature
   - `/auth/register`, `/auth/login` endpoints
   - Generating a token: `io.jsonwebtoken` library (jjwt)
   - Validating a token: a custom `OncePerRequestFilter`
   - Slotting the filter into the chain (`addFilterBefore`)
   - Refresh tokens — concept only (don't implement yet)

4. **Authorization** (½ day)
   - Roles (`ROLE_USER`, `ROLE_ADMIN`)
   - Method security with `@PreAuthorize` and SpEL
   - Securing endpoints in `SecurityFilterChain` config

5. **JPA relationships** (1 day)
   - `@ManyToOne` and `@OneToMany(mappedBy = ...)` — the owning side
   - `@ManyToMany` with a join table
   - Cascade types — when to use `ALL`, when to use `PERSIST`
   - Fetch types — `LAZY` (default for collections) vs `EAGER`
   - The N+1 problem and how to detect it (turn on SQL logging)
   - Solving it: `@EntityGraph` or `JOIN FETCH` in JPQL

### Week 8 — Capstone kickoff

6. **Read the project brief** ([../project/project-brief.md](../project/project-brief.md))
7. **Pick one of the three project options** — discuss with mentor in the weekly 1:1
8. **Write a design doc** (see template below)
9. **Build the first vertical slice** — *one* endpoint working end-to-end, with auth, with a test

---

## Resources

| Topic | Resource |
|---|---|
| Spring Security overview | [Spring Security architecture](https://docs.spring.io/spring-security/reference/servlet/architecture.html) |
| Spring Security with JWT | "Spring Security JWT Authentication Tutorial" — Bouali Ali (YouTube, full course) |
| JWT in depth | [jwt.io](https://jwt.io) (the debugger) + the introduction below it |
| JPA relationships | [JPA Hibernate Relationships — Vlad Mihalcea blog](https://vladmihalcea.com/) (search "best way to map") |
| N+1 problem | [N+1 in JPA — Baeldung](https://www.baeldung.com/spring-data-jpa-n-plus-1) |

---

## Hands-on task — secure the Bookmark API

Take the Bookmark API from Milestone 3 and add real auth:

- [ ] Add a `users` table via a new Flyway migration
- [ ] Add `/auth/register` (creates a user, hashes the password) and `/auth/login` (returns a JWT)
- [ ] Replace the `userId` path variable in bookmark endpoints with the authenticated user (read from the JWT)
- [ ] A user can only see/modify their own bookmarks (return 403 otherwise)
- [ ] Add a `ROLE_ADMIN` that can see all users' bookmarks via a new `/api/v1/admin/bookmarks` endpoint
- [ ] Update tests to authenticate before hitting protected endpoints

---

## Capstone project kickoff

### Pick your project

Read [`../project/project-brief.md`](../project/project-brief.md) — three options. Pick one in the Week 7 1:1.

### Design doc

Before any code, write `DESIGN.md` in the project repo. Sections:

1. **Problem statement** — one paragraph: what does this solve, for whom?
2. **Functional requirements** — bulleted list of *must-haves*
3. **Non-functional requirements** — performance, security, deployment target
4. **Domain model** — list of entities and their relationships (a small diagram is fine — Excalidraw works)
5. **API surface** — table of endpoints: method, path, request, response, auth required
6. **DB schema** — table definitions (just text in markdown is fine)
7. **Tech choices** — Java/Spring Boot/Postgres/Flyway + any extra libraries, with one sentence of justification each
8. **What's out of scope** — equally important; lists the things you're *not* building, to prevent scope creep

The design doc gets a PR before any code. **Mentor reviews and approves it.** No code until approval.

### Vertical slice

After design approval, build **one** complete endpoint:

- Schema (Flyway migration)
- Entity + DTO + mapper
- Repository
- Service
- Controller
- Validation
- One integration test
- Pushed to a feature branch with a PR

This is a "walking skeleton" — proves the plumbing works end-to-end. The rest of the project replicates the pattern.

---

## DSA — 8 problems

Focus: **trees and recursion.**

- [ ] [226. Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/) (Easy)
- [ ] [104. Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) (Easy)
- [ ] [100. Same Tree](https://leetcode.com/problems/same-tree/) (Easy)
- [ ] [110. Balanced Binary Tree](https://leetcode.com/problems/balanced-binary-tree/) (Easy)
- [ ] [543. Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/) (Easy)
- [ ] [102. Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) (Medium)
- [ ] [98. Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) (Medium)
- [ ] [199. Binary Tree Right Side View](https://leetcode.com/problems/binary-tree-right-side-view/) (Medium)

Cumulative: **32 problems**.

---

## Reading — *Atomic Habits*, Part 4: The 3rd Law (Make It Easy)

- [ ] **Chapter 11** — Walk Slowly, but Never Backward
- [ ] **Chapter 12** — The Law of Least Effort
- [ ] **Chapter 13** — How to Stop Procrastinating by Using the Two-Minute Rule
- [ ] **Chapter 14** — How to Make Good Habits Inevitable and Bad Habits Impossible

### Reflection prompts

1. **The Two-Minute Rule** (Chapter 13): pick *one* habit from this sprint and shrink the on-ramp to under 2 minutes. E.g., "Open IntelliJ and write one assertion" instead of "write 5 tests today." Try it for the full sprint, report back.
2. **Friction reduction** (Chapter 12): list 3 small frictions in your dev environment (slow IDE startup, no shortcuts memorized, no Postman collection saved, etc.). Pick one, eliminate it.
3. **Commitment device** (Chapter 14): name one — e.g., committing the DSA repo public on GitHub so the green-square graph is visible to others. Implement one.

---

## Mentor review checklist (end of Week 8)

### Secured Bookmark API
- [ ] `/auth/register` and `/auth/login` work end-to-end
- [ ] JWT is signed and verifiable; expired tokens are rejected
- [ ] Passwords are BCrypt-hashed in the DB (verify with `psql`)
- [ ] User A cannot see/modify User B's bookmarks (verify by trying it on the call)
- [ ] Admin endpoint works for ADMIN role, returns 403 for USER
- [ ] No N+1 queries on the bookmarks list (verify by turning on SQL logging)

### Capstone
- [ ] Design doc PR opened, reviewed, approved
- [ ] Vertical slice merged to `main`
- [ ] CI runs on PR (next sprint will set up CI properly — for now even just `mvn test` locally is fine)

### Concepts (live)
- [ ] Can sketch the Spring Security filter chain on paper/whiteboard
- [ ] Can explain why we use BCrypt and not SHA-256
- [ ] Can identify an N+1 query by reading SQL logs

### DSA
- [ ] 8/8 (cumulative 32)
- [ ] Can solve "Maximum Depth of Binary Tree" recursively and iteratively
- [ ] Can explain BFS vs DFS in 30 seconds and know which to use for level-order

### Reading
- [ ] All 4 chapters read
- [ ] Two-Minute Rule habit identified, tracked for 14 days
- [ ] One friction eliminated; one commitment device implemented

---

## "Done when"

1. Secured Bookmark API runs live during the review and we attempt to bypass auth (and fail)
2. Capstone design doc is approved and vertical slice is merged
3. DSA cumulative = 32
4. Reflections shared, with evidence of trying the two-minute rule

→ Next: [Milestone 5 — Project build + tests + Docker](milestone-5.md)

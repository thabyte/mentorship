# Capstone project brief

The capstone is a Spring Boot REST API, hosted on a public URL by Week 12. Three options below — pick one with the mentor in Milestone 4.

Each option is sized to be **achievable** in 4–5 active build weeks (Milestones 4, 5, and 6), while still being substantial enough to demonstrate real engineering. Pick the one whose **domain** interests you most — you'll work on this for ~30 hours and finishing things you care about is easier.

---

## Option A — Library Management System API

**Domain:** a small public library tracks books, members, loans, and reservations.

**Why pick this:** clean domain, lots of natural relationships to model, business rules that aren't toy (due dates, late fees, hold queues). Mid-difficulty.

**Core entities**

- `Book` — title, author(s), ISBN, total copies, available copies
- `Member` — name, email, joined date, status (ACTIVE / SUSPENDED)
- `Loan` — book, member, borrowed at, due at, returned at, status
- `Reservation` — book, member, queued at, fulfilled at, status

**Core endpoints (sketch — refine in the design doc)**

```
# Auth
POST   /auth/register
POST   /auth/login

# Books (public)
GET    /api/v1/books                  list with search, paging
GET    /api/v1/books/{id}
POST   /api/v1/books                  ADMIN only
PATCH  /api/v1/books/{id}             ADMIN only

# Loans (member or admin)
GET    /api/v1/members/me/loans
POST   /api/v1/loans                  borrow a book
POST   /api/v1/loans/{id}/return      return a book

# Reservations
POST   /api/v1/reservations           reserve when no copies available
GET    /api/v1/members/me/reservations
```

**Business rules worth implementing**

- A member can have at most 5 active loans
- Loans are 14 days by default; returning late computes a late fee
- If no copies are available, a reservation joins a FIFO queue; when a copy is returned, the head of the queue is auto-notified (just a status flag for now)
- A suspended member cannot borrow

**Stretch goals**

- Late-fee report endpoint (admin)
- Email notification on reservation fulfilment (use a no-op service or Sendgrid)
- Search across title/author with `Specification`

---

## Option B — Personal Finance Tracker API

**Domain:** track expenses, incomes, budgets, monthly summaries.

**Why pick this:** very testable domain (lots of date and math edge cases), familiar to everyone, good for showing you can think about reports and aggregations.

**Core entities**

- `User` — name, email, currency preference
- `Account` — name, type (CHECKING / SAVINGS / CREDIT), balance
- `Category` — name, type (INCOME / EXPENSE), user
- `Transaction` — account, category, amount, date, note
- `Budget` — category, month, limit amount

**Core endpoints**

```
POST   /auth/register
POST   /auth/login

GET    /api/v1/accounts
POST   /api/v1/accounts
PATCH  /api/v1/accounts/{id}

GET    /api/v1/transactions?from=&to=&category=
POST   /api/v1/transactions
PATCH  /api/v1/transactions/{id}
DELETE /api/v1/transactions/{id}

GET    /api/v1/budgets?month=2026-04
POST   /api/v1/budgets

# Reports
GET    /api/v1/reports/monthly?month=2026-04   summary: total income, expense, savings, by category
GET    /api/v1/reports/yearly?year=2026
```

**Business rules**

- Account balance is computed (or maintained) by transactions — pick one and document it
- Budgets compare actual spend against limit, returning `OVER`, `WARNING` (>80%), or `OK`
- Transactions are scoped per-user — cannot see another user's data

**Stretch goals**

- CSV import endpoint (parse a list of transactions and bulk-create)
- Recurring transaction support (e.g., "rent on the 1st of every month")
- Multi-currency with a stub exchange-rate provider

---

## Option C — Job Board API

**Domain:** companies post jobs, candidates browse and apply.

**Why pick this:** the domain you actually engage with as a job-seeker — building it gives you intuition about what makes good listings. Multi-role auth (company vs candidate) is a great learning piece.

**Core entities**

- `User` — base; can be CANDIDATE or COMPANY role
- `Company` — name, website, description, owner (User)
- `Job` — company, title, description, level (JUNIOR / MID / SENIOR), location, posted at, closes at, status
- `Application` — candidate, job, cover letter, status (APPLIED / IN_REVIEW / REJECTED / OFFERED), submitted at

**Core endpoints**

```
POST   /auth/register?role=CANDIDATE|COMPANY
POST   /auth/login

# Public
GET    /api/v1/jobs?level=&location=&search=
GET    /api/v1/jobs/{id}

# Company
POST   /api/v1/companies/me/jobs
PATCH  /api/v1/companies/me/jobs/{id}
GET    /api/v1/companies/me/jobs/{id}/applications

# Candidate
POST   /api/v1/jobs/{id}/applications
GET    /api/v1/candidates/me/applications
PATCH  /api/v1/candidates/me/applications/{id}      withdraw

# Company moves an application through its pipeline
PATCH  /api/v1/companies/me/jobs/{jobId}/applications/{applicationId}/status
```

**Business rules**

- A candidate can apply to a job at most once
- A company cannot see applications to jobs it doesn't own (test this!)
- An expired job (`closes_at` in the past) accepts no new applications

**Stretch goals**

- Saved searches for candidates (cron job sends matching new jobs daily — use Spring `@Scheduled`)
- "Match score" — naive scoring of an application's cover letter against job description (just keyword overlap)
- File upload for CV / resume (store in S3 or a local volume)

---

## Required for whichever option you pick

These apply to all three. The design doc must show how you're meeting them.

- [ ] **REST conventions** — proper HTTP verbs and status codes
- [ ] **JWT auth** — with refresh handled gracefully (return 401, client should re-login)
- [ ] **Role-based authorization** — at least 2 roles
- [ ] **PostgreSQL** with **Flyway migrations**
- [ ] **DTOs separate from entities**
- [ ] **Validation on inputs** with Bean Validation
- [ ] **Centralized error handling** with a consistent JSON shape
- [ ] **Three-layer architecture** (controller → service → repository)
- [ ] **Tests** — unit (services with Mockito), slice (controllers with `@WebMvcTest`), integration (one happy path per endpoint with Testcontainers)
- [ ] **Dockerized** — `docker compose up` brings up app + DB
- [ ] **Deployed** — public URL by Milestone 6
- [ ] **CI/CD** — GitHub Actions runs tests on PR, deploys on merge to main
- [ ] **README** — recruiter-ready, with live demo link

---

## Anti-patterns to avoid

- Returning entities directly from controllers (use DTOs)
- Field injection (`@Autowired` on a field) — use constructor injection
- `spring.jpa.hibernate.ddl-auto=update` in any non-dev profile (use Flyway)
- `System.out.println` for "logging" — use SLF4J
- Catching `Exception` and swallowing it
- Logging passwords, tokens, or full request bodies
- Committing `.env` files or `application-prod.yml` with real secrets

---

## What the mentor will look for at the final review

Not feature count — **engineering judgment**. Specifically:

1. **Can you defend your choices?** Why this schema? Why this isolation level? Why this error shape?
2. **Did you handle the edge cases?** What happens if a member is suspended mid-loan? What if a budget is created twice for the same month?
3. **Is it observable?** Can you find a failure from logs alone? Health checks?
4. **Is it presentable?** Could a hiring manager land on the live URL and the README and form a positive judgment in 90 seconds?

Pick the option whose domain interests you. Then make it real.

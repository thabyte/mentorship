# Milestone 6 — Deploy, CI/CD, final presentation

**Weeks 11–12** · Sprint focus: **ship the project to the public internet, automate the deploy with CI/CD, polish documentation, present.**

By the end of these two weeks, the mentee has a **live URL** that recruiters can click. The project, the DSA portfolio, the journal of reflections — all of it is presentable.

---

## Learning objectives

- [ ] Deploy a Spring Boot app + PostgreSQL to a cloud host
- [ ] Configure environment variables securely
- [ ] Set up GitHub Actions for test-on-PR + deploy-on-merge
- [ ] Read and act on basic observability (logs, health checks, simple metrics)
- [ ] Write a public-quality README
- [ ] Give a 10-minute walkthrough of one's own work

---

## Topics, in order

### Week 11 — Deploy + CI/CD

1. **Pick a host** (½ day, with the mentor)
   - **Render** (free tier, Postgres add-on, easiest) — recommended for first deploy
   - **Railway** (similar to Render)
   - **Fly.io** (more control, harder)
   - **AWS EC2** (most realistic, hardest) — try if time permits as a stretch

2. **Deploy the database** (½ day)
   - Provision Postgres on the host (free tier is fine)
   - Get the connection string
   - Run migrations on first deploy (Flyway handles this automatically on app start)

3. **Deploy the app** (1 day)
   - Connect the GitHub repo to the host
   - Configure environment variables (don't commit them):
     - `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`
     - `JWT_SECRET` (must be a long, random string)
     - `SPRING_PROFILES_ACTIVE=prod`
   - Build command (Render): `mvn clean package -DskipTests`
   - Start command: `java -jar target/<your-app>.jar`
   - Watch the first deploy log carefully — fix issues as they appear

4. **Verify live** (½ day)
   - Run through the Postman collection against the live URL
   - Register a user, log in, exercise the protected endpoints
   - Update the README with the live URL

5. **GitHub Actions CI** (1 day)
   - Workflow file: `.github/workflows/ci.yml`
   - Triggers: PR + push to main
   - Steps: checkout → setup-java 21 → cache Maven → `mvn -B verify`
   - Add the status badge to the README

6. **GitHub Actions CD** (½ day)
   - Render and Railway both expose a "Deploy Hook" URL
   - Add a `deploy` job that runs only on push to main, after `verify` passes
   - The job POSTs to the deploy hook URL (stored as a GitHub secret)

### Week 12 — Polish + presentation

7. **Observability basics** (½ day)
   - Actuator endpoints: `/actuator/health`, `/actuator/info`
   - Reading the host's logs UI
   - One simple metric: response time on a key endpoint (Spring Boot Actuator gives this for free)

8. **README polish** (1 day)
   - Hero badge with build status
   - One-line description, link to live demo, screenshot or short GIF
   - "What I learned" section — three or four bullets
   - Setup, run, test, deploy sections
   - Postman collection link or curl examples
   - License (MIT is the safe default)

9. **The 10-minute walkthrough** (½ day prep, 1 day delivery)
   - Practice giving a 10-minute walkthrough of the project to the mentor
   - Cover: problem → demo → architecture → one interesting decision → what's next
   - The mentor records the call so the mentee can rewatch it

10. **Final retrospective**
    - What worked? What didn't? What would I do differently next time?
    - Three months of evidence on display

---

## Resources

| Topic | Resource |
|---|---|
| Render Spring Boot | [Render docs — Java/Spring Boot](https://render.com/docs/deploy-spring-boot) |
| GitHub Actions for Maven | [GitHub Actions: Java + Maven](https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-java-with-maven) |
| Actuator | [Spring Boot Actuator endpoints](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#actuator.endpoints) |
| Writing READMEs | [makeareadme.com](https://www.makeareadme.com/) + look at any popular open-source project for inspiration |

---

## Final capstone tasks

- [ ] App is live at a public URL with HTTPS
- [ ] Database is live, migrations applied
- [ ] All API endpoints work against the live URL
- [ ] GitHub Actions runs tests on every PR — green badge in README
- [ ] Push to main auto-deploys to the host
- [ ] README is recruiter-ready — link to live demo, screenshot, setup instructions, "what I learned"
- [ ] Postman collection committed in the repo or shared as a public link
- [ ] Health check endpoint reachable on the live URL

---

## DSA — 8 problems

Focus: **graphs and dynamic programming basics** — stretch material.

- [ ] [200. Number of Islands](https://leetcode.com/problems/number-of-islands/) (Medium) — *must know*
- [ ] [133. Clone Graph](https://leetcode.com/problems/clone-graph/) (Medium)
- [ ] [695. Max Area of Island](https://leetcode.com/problems/max-area-of-island/) (Medium)
- [ ] [994. Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) (Medium)
- [ ] [207. Course Schedule](https://leetcode.com/problems/course-schedule/) (Medium)
- [ ] [70. Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) (Easy)
- [ ] [198. House Robber](https://leetcode.com/problems/house-robber/) (Medium)
- [ ] [322. Coin Change](https://leetcode.com/problems/coin-change/) (Medium) — *must know*

Cumulative: **50 problems** 🎯

---

## Reading — *Atomic Habits*, Part 6: Advanced Tactics

- [ ] **Chapter 18** — The Truth About Talent (When Genes Matter and When They Don't)
- [ ] **Chapter 19** — The Goldilocks Rule: How to Stay Motivated in Life and Work
- [ ] **Chapter 20** — The Downside of Creating Good Habits

### Reflection prompts (final ones)

1. **Goldilocks Rule** (Chapter 19): what is *one* deliberately-hard-but-not-impossible challenge you can set for yourself in the next 4 weeks after this program ends? (Hint: a LeetCode hard, a new framework, a side project.) Pick it. Tell the mentor.
2. **The downside of habits** (Chapter 20): what's *one* engineering habit you've built that could become a *cage* if you don't keep questioning it? (E.g., "I only know Spring Boot.")
3. **Three-month retrospective**: write a 1-page summary of the program. Cover:
   - What you knew on Day 1 vs what you know today
   - The three skills you're proudest of
   - The biggest mistake you made and what you learned from it
   - The next 3-month plan you're setting for yourself

The retrospective is **submitted to the mentor by the end of Week 12** and serves as the program "exit document."

---

## Mentor review checklist (end of Week 12) — the FINAL review

This is a 90-minute call. Treat it as a mock job interview / portfolio review.

### Live demo
- [ ] Mentee opens the live URL on screen, walks through the app end-to-end
- [ ] Mentee shows the API working via Postman / curl
- [ ] Mentee shows the health endpoint, logs on the host, and the GitHub Actions runs

### Code walkthrough (15 minutes)
- [ ] Mentee gives the 10-minute walkthrough
- [ ] Mentor asks 3 deep questions (e.g., "why this choice?", "how would this break under load?", "what would you do differently?")

### Concepts (oral)
- [ ] Walk through the Spring Security filter chain unaided
- [ ] Explain `@Transactional` propagation and self-invocation
- [ ] Identify an N+1 query from SQL logs
- [ ] Explain at least 3 algorithmic patterns and give an example problem for each

### Artefacts
- [ ] 50 DSA problems pushed to the `dsa-solutions` repo, organized by pattern
- [ ] Project repo has: code, tests, CI, README, Postman, live URL, screenshots
- [ ] Three-month retrospective document submitted

### Habits & reading
- [ ] All 20 chapters of *Atomic Habits* read
- [ ] Habit tracker shows 12 weeks of evidence (allow gaps, but the trend is real)
- [ ] Can name three habits that exist now that didn't on Day 1

---

## "Done when" — the entire program

This is the end. The program is complete when:

1. **The project is live** at a public URL that opens in a browser without errors
2. **CI/CD is green** on the latest commit to `main`
3. **50 DSA problems** are solved and pushed
4. **Atomic Habits** is finished, reflected on, retrospective written
5. **The mentor signs off** the final checklist

---

## What comes after

The work doesn't stop. Suggested next steps for the mentee:

- **Apply to junior roles** — the project, the green DSA graph, and the retrospective are the application package
- **Start one new side project** — different domain, slightly harder (maybe a real-time feature: WebSockets, or an integration with a third-party API)
- **Read one more book** — *Designing Data-Intensive Applications* is the canonical next book, but it's long. *Effective Java (3rd ed.)* by Joshua Bloch is a faster win
- **Continue 1 DSA problem a day** — the habit, now compound, is your interview readiness

Congratulations on finishing. Now do it again, bigger.

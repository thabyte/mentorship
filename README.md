# 3-Month Java + Spring Boot Mentorship

A structured 12-week program for a new graduate engineer. By the end of three months you will have:

- ✅ A **Spring Boot REST API deployed live** to the internet, with auth, database, tests, and CI/CD
- ✅ **50 LeetCode problems solved** across the core data-structure & algorithm patterns
- ✅ Finished **Atomic Habits** and built a personal habit system around it
- ✅ Real-world workflow: Git, code review, testing, deployments, documentation

## Roles

- **Mentee:** [name] — recent graduate, learning Java
- **Mentor:** Titus Muthomi

## Cadence

| When | What |
|---|---|
| Daily | 2–5 minute async standup (yesterday / today / blockers) on WhatsApp or Slack |
| Weekly | 30-minute 1:1 video call — questions, code walkthrough, course corrections |
| Every 2 weeks | **Milestone review** (1 hour) — deeper review against the milestone checklist |

## How this repo is used

- Each `milestones/milestone-N.md` is a 2-week plan with learning objectives, hands-on tasks, DSA problems, reading, and a mentor-review checklist at the bottom.
- The mentee works through it as a checklist. Boxes get ticked as items complete (commit + push).
- At the bi-weekly review the mentor walks through the checklist and signs off.
- All code goes in a **separate repo** the mentee owns. This repo is just the playbook.

## Repo layout

```
mentorship/
├── README.md                          this file
├── milestones/
│   ├── milestone-1.md                 Weeks 1–2  · Java foundations
│   ├── milestone-2.md                 Weeks 3–4  · Java intermediate + Spring intro
│   ├── milestone-3.md                 Weeks 5–6  · Spring Boot core (REST + JPA)
│   ├── milestone-4.md                 Weeks 7–8  · Spring Security + project kickoff
│   ├── milestone-5.md                 Weeks 9–10 · Project build + tests + Docker
│   └── milestone-6.md                 Weeks 11–12 · Deploy + CI/CD + presentation
├── dsa/
│   └── problem-list.md                50 LeetCode problems mapped to each sprint
├── reading/
│   └── atomic-habits.md               Chapter schedule + reflection prompts
└── project/
    └── project-brief.md               The capstone project (3 options to choose from)
```

## Program-level goals

By Week 12 the mentee should be able to:

1. **Build a REST API from scratch** — design endpoints, model entities, implement service + repository layers, write tests, document it.
2. **Reason about correctness** — handle errors, validate input, manage transactions, think about concurrency.
3. **Ship to production** — Dockerize, deploy to a cloud host, set up CI/CD, monitor basics.
4. **Recognize ~10 algorithmic patterns** and apply them to LeetCode mediums in <40 minutes.
5. **Communicate technically** — write a clear PR description, README, and walk through their own code on a call.

## Working agreements

- **Commit small, commit often** — daily push to a feature branch. Open PRs into `main`.
- **Every PR includes:** what it does, how to test it, screenshots/curl examples where relevant.
- **Mentor reviews PRs** — usually within 24 hours. Mentee addresses feedback before merging.
- **Ask for help after 30 minutes of being stuck** — not immediately, not after 3 days. 30 minutes is the rule.
- **DSA daily** — at least one problem a day, even if small. Consistency over volume.

## Tools

| Tool | Purpose |
|---|---|
| IntelliJ IDEA (Community Edition) | IDE |
| Java 21 (LTS) | JDK |
| Maven | build tool |
| Git + GitHub | version control + hosting |
| PostgreSQL (later: Docker container) | database |
| Postman or Bruno | API testing |
| LeetCode | DSA practice |
| Render / Railway | deployment (free tier) |

## A note on pace

This plan is calibrated for a recent graduate with no prior Spring Boot exposure. **It's better to slow down and master a topic than rush to check a box.** If a milestone takes 3 weeks instead of 2, slide the rest of the calendar. The goals are the destination, not the deadline.

Each milestone has a "Done when" section — if those criteria aren't met, don't move on.

---

Start with **[`milestones/milestone-1.md`](milestones/milestone-1.md)**.

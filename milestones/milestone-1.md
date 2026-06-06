# Milestone 1 — Java foundations

**Weeks 1–2** · Sprint focus: **get fluent in modern Java, set up the developer environment, and form a daily DSA habit.**

By the end of these two weeks, the mentee should be able to write a small Java program from scratch (without copying), explain it line-by-line, and have a working Git workflow.

---

## Learning objectives

By the end of this sprint, the mentee can:

- [ ] Set up a Java 21 + IntelliJ + Maven environment from scratch
- [ ] Explain the four OOP pillars (encapsulation, inheritance, polymorphism, abstraction) with a code example
- [ ] Use the Collections framework — `List`, `Set`, `Map` — and pick the right one for a problem
- [ ] Handle exceptions (`try`/`catch`/`finally`, custom exceptions)
- [ ] Use Java's Streams API and lambdas for filter/map/collect operations
- [ ] Read and write files with `java.nio.file`
- [ ] Use Git: branch, commit, push, pull, resolve a simple conflict, open a PR

---

## Topics, in order

### Week 1 — Core Java

1. **Setup** (½ day)
   - Install JDK 21 (Temurin or Oracle), IntelliJ IDEA Community, Maven
   - Configure JAVA_HOME, verify with `java --version`
   - Create a first Maven project from IntelliJ — `mvn` archetype `quickstart`

2. **Syntax basics** (1 day)
   - Primitives vs reference types, autoboxing
   - Control flow: `if`/`else`, `switch`, `for`, `while`
   - Methods: parameters, return types, overloading

3. **OOP fundamentals** (2 days)
   - Classes, fields, constructors
   - Encapsulation: `private` + getters/setters (and when not to use them)
   - Inheritance and `super`
   - Interfaces vs abstract classes
   - Polymorphism (method overriding)
   - `equals()`, `hashCode()`, `toString()` — the contract

4. **Collections framework** (1 day)
   - `ArrayList` vs `LinkedList`
   - `HashMap` vs `TreeMap` vs `LinkedHashMap`
   - `HashSet` vs `TreeSet`
   - When to use each, big-O of common operations

### Week 2 — Modern Java & tooling

5. **Exception handling** (½ day)
   - Checked vs unchecked
   - `try-with-resources`
   - Writing a custom exception class

6. **Functional Java** (1 day)
   - Lambdas and method references
   - Functional interfaces — `Function`, `Predicate`, `Consumer`, `Supplier`
   - Streams API: `filter`, `map`, `collect`, `reduce`, `groupingBy`
   - `Optional` — when and how to use (and `.orElse()`)

7. **Modern Java features** (½ day)
   - `var` (Java 10+)
   - Records (Java 14+)
   - Switch expressions (Java 14+)
   - Text blocks (Java 15+)

8. **Git fundamentals** (1 day spread across the week)
   - Configure name and email
   - `clone`, `add`, `commit`, `push`, `pull`
   - Branching: `checkout -b feature/x`, merging
   - Resolving a simple merge conflict
   - Writing meaningful commit messages

9. **Build tools** (½ day)
   - Anatomy of `pom.xml`
   - Adding a dependency
   - `mvn clean install`, `mvn test`

---

## Resources

| Topic | Resource |
|---|---|
| Java fundamentals | [Java Tutorial — Baeldung](https://www.baeldung.com/get-started-with-java-series) |
| OOP in Java | "Head First Java, 3rd Edition" (book) — Chapters 1–8 |
| Streams & lambdas | [Stream API tutorial — Baeldung](https://www.baeldung.com/java-8-streams) |
| Modern Java | [Marco Codes — Java 21 New Features](https://www.youtube.com/@MarcoCodes) (YouTube) |
| Git | [Pro Git book](https://git-scm.com/book/en/v2) — Chapters 1, 2, 3 |
| IntelliJ | [JetBrains official IntelliJ tutorial](https://www.jetbrains.com/help/idea/discover-intellij-idea.html) |

---

## Hands-on tasks

Pick a topic per day, build a tiny CLI program around it. Each task lives in its **own GitHub repo** (called `java-warmup` is fine; one repo, one directory per task is also fine).

1. **Greeter CLI** — reads a name from stdin, greets in three different languages picked by an enum. *Tests:* OOP, enums, basic I/O.
2. **Word counter** — given a path to a text file, prints the top 10 most-frequent words. *Tests:* file I/O, `Map`, Streams.
3. **Bank account simulator** — classes `Account`, `SavingsAccount`, `CheckingAccount` (inheritance). Methods: `deposit`, `withdraw`, `transfer`. Throw a `InsufficientFundsException` on overdraft. *Tests:* OOP, inheritance, custom exceptions.
4. **CSV summarizer** — reads a CSV of `name,score,department`, prints average score per department. *Tests:* file I/O, Streams `groupingBy`.
5. **Library system (mini)** — `Book` and `Library` classes. Add, remove, search by title or author. In-memory only. *Tests:* Collections, encapsulation, search algorithms.

Each task: commit at least 3 times during development, push to GitHub, open a PR into `main`, ask the mentor to review.

---

## DSA — 8 problems

Focus: **arrays and strings**. These build pattern recognition for everything else.

- [ ] [217. Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) (Easy)
- [ ] [242. Valid Anagram](https://leetcode.com/problems/valid-anagram/) (Easy)
- [ ] [1. Two Sum](https://leetcode.com/problems/two-sum/) (Easy)
- [ ] [49. Group Anagrams](https://leetcode.com/problems/group-anagrams/) (Medium)
- [ ] [347. Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) (Medium)
- [ ] [238. Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) (Medium)
- [ ] [125. Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) (Easy)
- [ ] [121. Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) (Easy)

**Approach:** Try each problem for 30 minutes. If stuck, watch the NeetCode video, then **re-implement from scratch from memory.** Don't copy the solution — typing it yourself is what builds the muscle.

Push solutions to a `dsa-solutions` repo organized by pattern (`arrays/`, `strings/`, etc.).

---

## Reading — *Atomic Habits*, Part 1: The Fundamentals

- [ ] **Chapter 1** — The Surprising Power of Atomic Habits
- [ ] **Chapter 2** — How Your Habits Shape Your Identity
- [ ] **Chapter 3** — How to Build Better Habits in 4 Simple Steps

### Reflection prompts (write a short paragraph each, share at the milestone review)

1. What is **one identity** you want to build toward over the next 3 months? (e.g. "I am the kind of engineer who tests their code.") How does this program serve that identity?
2. What is **one tiny habit** (≤2 minutes) you can stack on top of an existing routine to support your DSA practice? Be specific about *when* and *where*.
3. Chapter 1 talks about 1% improvements compounding. **What does 1% better at coding look like for you today?**

---

## Mentor review checklist (end of Week 2)

Run through these together on the 1-hour review call.

### Setup & workflow
- [ ] Java + IntelliJ + Maven working
- [ ] GitHub profile cleaned: real name, avatar, short bio
- [ ] At least 1 PR opened, reviewed, and merged
- [ ] Commit messages are descriptive (not just "fix")

### Hands-on tasks
- [ ] All 5 mini-programs run from `main` without exceptions
- [ ] Bank account simulator throws and catches `InsufficientFundsException` correctly
- [ ] CSV summarizer uses Streams (not a manual for-loop)
- [ ] Word counter handles capitalization & punctuation sensibly

### Concepts
- [ ] Can explain `equals()`/`hashCode()` contract — without notes
- [ ] Can explain when to use `ArrayList` vs `LinkedList` vs `HashMap`
- [ ] Can demo a Stream `.filter().map().collect()` operation live
- [ ] Can resolve a merge conflict in IntelliJ on a contrived example

### DSA
- [ ] 8/8 problems checked off, solutions in `dsa-solutions` repo
- [ ] Can explain the **time and space complexity** of 3 of them without notes
- [ ] For at least 1 problem, can talk through *why* their solution works, not just *what* it does

### Reading
- [ ] All 3 chapters read
- [ ] Wrote the 3 reflection prompts
- [ ] Has identified 1 tiny daily habit to start tracking

---

## "Done when"

This milestone is complete when **all four** are true:

1. Mentor has signed off the checklist above
2. The 5 hands-on tasks are pushed and reviewed
3. The 8 DSA problems are solved, pushed, and time/space complexity is internalized
4. The 3 reflections are written down

If any of those aren't met, this milestone continues. Don't move to Milestone 2 until they are.

→ Next: [Milestone 2 — Java intermediate + Spring Boot intro](milestone-2.md)

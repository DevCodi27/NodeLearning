# Node.js & TypeScript Enterprise Training Roadmap

Welcome to your personalized, production-grade Node.js & TypeScript Training Program!
This curriculum is designed around a 5+ Year Senior Node.js & TypeScript Lead Trainer architecture with specialized subagents and dynamically evolving topic skills.

---

## 👥 The Training Team (Subagent Roster)

| Agent Name | Role | Responsibilities |
| :--- | :--- | :--- |
| **`node-trainer`** | **Lead Trainer & Coordinator** | Manages the syllabus, orchestrates child agents, enforces the 7-step learning cycle, and handles git workflow. |
| **`node-teacher`** | **Teaching Specialist** | Delivers deep-dive lessons, live code demos, enterprise design patterns, and initializes topic skills. |
| **`node-tester`** | **Evaluation & Gate Examiner** | Runs quizzes, syllabus interview checks, coding tasks, Jest/Vitest test evaluation, and Gate 1/2 grading. |
| **`node-reviewer`** | **Principal Code Reviewer** | Conducts PR-style code audits on your code, checking TypeScript strictness, Clean Architecture, test coverage, and performance. |
| **`node-clarifier`** | **V8 & Event Loop Clarifier** | Resolves doubts, breaks down V8 & Libuv internals (Event Loop phases, nextTick, Streams backpressure, GC), and updates skills. |

---

## 🔄 The 7-Step Training Cycle (Per Topic)

```mermaid
flowchart LR
    A["1. Topic Skill Check/Create"] --> B["2. Teach & Live Demo\n(node-teacher)"]
    B --> C["3. Auto-Update Skill\n(Dynamic Learnings)"]
    C --> D["4. Test & Interview Prep\n(node-tester)"]
    D --> E["5. Code Review\n(node-reviewer)"]
    E --> F["6. Doubts & Deep Dive\n(node-clarifier)"]
    F --> G["7. Git Commit & Branching\n(Ready for PR)"]
```

---

## 📅 Curriculum & Progress Tracker

### Week 1: Node.js Core, TypeScript & V8 Runtime (Capstone: Task & Project Management CLI)

- [ ] **Day 1: Modern JavaScript/TypeScript Foundations & Type System**
  - Topics: Strict TypeScript types, interfaces vs type aliases, generics, union/intersection types, type narrowing, CommonJS vs ESM.
  - Deliverables: TypeScript CLI processing task records with strict types, LeetCode (*Two Sum*).
  - Interview Prep: Interface vs Type alias, `any` vs `unknown` vs `never`, CJS vs ESM module resolution.
  - Skill: `.agents/skills/node-fundamentals/SKILL.md`

- [ ] **Day 2: Node.js Architecture & The Event Loop**
  - Topics: Single thread, Libuv event loop, Call Stack, Event Loop phases (Timers, Poll, Check, Close), Microtasks (`process.nextTick`, Promises).
  - Deliverables: Event loop benchmark experiment demonstrating execution order, LeetCode (*Valid Parentheses*).
  - Interview Prep: Event loop phases, `process.nextTick` vs `setImmediate`, unhandled promise rejections.
  - Skill: `.agents/skills/node-event-loop-internals/SKILL.md`

- [ ] **Day 3: Asynchronous Programming, Buffers & Streams**
  - Topics: `EventEmitter`, binary data with `Buffer`, Streams (`Readable`, `Writable`, `Transform`), `stream.pipeline`, backpressure handling.
  - Deliverables: Streaming log parser or large file processor with backpressure management, LeetCode (*Merge Two Sorted Lists*).
  - Interview Prep: What is backpressure?; Memory efficiency of streams vs `fs.readFile`; Buffer pooling.

- [ ] **Day 4: Unit Testing & Tooling with Jest / Vitest**
  - Topics: Testing philosophy, Arrange-Act-Assert (AAA), mock functions (`jest.fn`), spyOn, mocking async modules, test coverage, ts-node / tsx tooling.
  - Deliverables: Solution with >= 5 passing Jest unit tests covering edge cases and error states, LeetCode (*Maximum Subarray*).
  - Interview Prep: Unit vs Integration tests, mocking vs stubbing, testing async rejections cleanly.

- [ ] **Day 5: Node.js Checkpoint & Mini-Build (Gate 1)**
  - Topics: End-to-end CLI Task Manager, async file persistence, boundary testing, regression bug injection and fix.
  - Deliverables: Working Task Management CLI with automated tests, passing >= 70% rubric.
  - LeetCode: *Binary Search* (Easy).

---

### Week 2: Enterprise REST API with Express / Fastify & TypeScript (Gate 2)

- [ ] **Day 6: Express / Fastify & RESTful API Foundations**
  - Topics: HTTP request/response cycle, routing, middleware pipeline, status codes, request validation with Zod, OpenAPI/Swagger.
  - Deliverables: CRUD REST API for Tasks and Projects with Zod validation.
  - Interview Prep: Middleware lifecycle, 201 vs 200, idempotency of PUT vs POST vs PATCH.

- [ ] **Day 7: Dependency Injection, Configuration & Error Handling**
  - Topics: Inversion of control, service layer DI, centralized error handling middleware, custom `AppError` hierarchy, structured logging (Pino/Winston).
  - Deliverables: Centralized error handling middleware with standardized RFC 7807 Problem Details.
  - Interview Prep: Why use DI in Node.js?; Centralized vs scattered try-catch; Pino vs console.log.

- [ ] **Day 8: Clean Layered Architecture**
  - Topics: Separation of concerns (Controller -> Service -> Repository), DTOs, domain models, business logic isolation, transaction safety.
  - Deliverables: Refactored layered architecture with isolated unit and integration tests.
  - Interview Prep: Clean Architecture benefits, repository pattern, testing controllers with mocks.

- [ ] **Day 9: Data Persistence with Prisma / PostgreSQL**
  - Topics: Relational data modeling, Prisma schema, migrations, relations (1-1, 1-many, many-many), connection pooling, pagination, N+1 query avoidance.
  - Deliverables: PostgreSQL integration via Prisma, seeded database, relational filtering and pagination.
  - Interview Prep: ORM vs Query Builder vs raw SQL, N+1 problem in Prisma, database connection pool tuning.

- [ ] **Day 10: Authentication, Security & Gate 2 Checkpoint**
  - Topics: JWT authentication, password hashing with bcrypt, role-based authorization (RBAC), Helmet security headers, rate limiting, Docker containerization.
  - Deliverables: Production-ready secured Task Management API with full test suite, Dockerfile, and Gate 2 walkthrough.
  - Passing Score: >= 70% threshold on architecture + tests + code walkthrough.

---

## 🛠️ How to Trigger Your Agents

You can interact with me anytime! Here are example commands you can say:
- **"Teach me Day 1"** ➡️ Activates the trainer & teacher agent.
- **"Test my knowledge on Day 1"** ➡️ Activates the tester agent for interview questions & coding challenges.
- **"Review my code"** ➡️ Activates the reviewer agent to audit your files against enterprise standards.
- **"I have a doubt on [concept]"** ➡️ Activates the clarifier agent for runtime / V8 deep dives.
- **"Commit topic"** ➡️ Activates the trainer to verify tests and commit your code cleanly.

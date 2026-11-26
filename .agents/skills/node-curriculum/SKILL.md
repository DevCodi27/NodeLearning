---
name: node-curriculum
description: >-
  Complete 2-Week Node.js and TypeScript Web API training syllabus roadmap with daily modules, learning outcomes,
  interview questions, LeetCode challenges, gate criteria, and Capstone requirements.
---

# 2-Week Node.js and TypeScript Web API Training Curriculum

## Program Overview
- **Domain**: Task & Project Management System (Enterprise CLI to REST API)
- **Pacing**: 4–5 hours per training day (5 days Week 1, 5 days Week 2)
- **Checkpoints**: Gate 1 (Day 5) & Gate 2 (Day 10) — 70% knowledge check + working code + test suite

---

## Week 1: Node.js Core, TypeScript & V8 Runtime

### Day 1: Modern JavaScript/TypeScript & Type System
- **Core Topics**: Primitive vs Reference types; Strict TypeScript compiler settings; Interfaces vs Type Aliases; Generics, Union, Intersection types; Type narrowing & Type guards; CommonJS (`require`/`module.exports`) vs ES Modules (`import`/`export`); Error handling with custom Error classes.
- **Hands-on Task**: TypeScript CLI processing task records with strong typing, input parsing, and structured error handling.
- **LeetCode**: *Two Sum* (Easy).
- **Interview Prep**: Interface vs Type alias; `any` vs `unknown` vs `never`; CommonJS vs ESM differences in loading behavior.

### Day 2: Node.js Architecture & The Event Loop
- **Core Topics**: Single-threaded JavaScript execution; V8 engine & Libuv; Call Stack, Heap, and Event Loop; Phases of the Event Loop (Timers, Pending Callbacks, Idle/Prepare, Poll, Check, Close); Microtasks (`process.nextTick`, Promise microtask queue) vs Macrotasks (`setTimeout`, `setImmediate`); Worker threads vs Child processes.
- **Hands-on Task**: Benchmark suite visualizing the microtask/macrotask execution order and measuring event loop lag under compute-heavy vs I/O tasks.
- **LeetCode**: *Valid Parentheses* (Easy).
- **Interview Prep**: Phases of the Event Loop; `process.nextTick` vs `setImmediate`; How does Node.js handle concurrency if it is single-threaded?

### Day 3: Asynchronous Programming, Buffers & Streams
- **Core Topics**: `EventEmitter` pattern and memory leak prevention (`removeListener`, `setMaxListeners`); Buffers & binary data manipulation; Node.js Streams (`Readable`, `Writable`, `Duplex`, `Transform`); Stream pipelining (`stream.promises.pipeline`); Backpressure mechanisms and highWaterMark tuning.
- **Hands-on Task**: Build a high-performance streaming log parser that processes large files line-by-line using Transform streams with backpressure control.
- **LeetCode**: *Merge Two Sorted Lists* (Easy).
- **Interview Prep**: What is backpressure and how is it signaled?; Memory advantage of Streams over `fs.readFile`; Why are Buffer instances allocated outside V8 heap?

### Day 4: Unit Testing & Tooling with Jest / Vitest
- **Core Topics**: Testing philosophy, AAA pattern (Arrange-Act-Assert); Jest/Vitest runners; Mocking (`jest.fn()`, `jest.spyOn()`, `jest.mock()`); Mocking external APIs and the file system; Asynchronous test patterns (`resolves`/`rejects`); Code coverage thresholds and deterministic tests.
- **Hands-on Task**: Multi-module project with unit tests achieving >= 80% branch coverage across all edge cases and async failures.
- **LeetCode**: *Maximum Subarray* (Medium).
- **Interview Prep**: Unit vs Integration testing; Spying vs Mocking; How to test code that uses `setTimeout` or timers deterministically.

### Day 5: Node.js Checkpoint & Mini-Build (Gate 1)
- **Goal**: Validate language mastery, asynchronous design, stream processing, and test suite.
- **Tasks**: Structured Task Management CLI application with async JSON file persistence, unit tests covering edge cases and invalid states, fix an injected bug with a regression test.
- **LeetCode**: *Binary Search* (Easy).
- **Gate 1 Evaluation**: 70% threshold on knowledge check + passing automated tests + code walkthrough without notes.

---

## Week 2: Enterprise REST API with Express / Fastify & TypeScript

### Day 6: REST API Basics with Express / Fastify
- **Core Topics**: HTTP request/response lifecycle; Express/Fastify application structure; Route parameters, query strings, and body parsing; Status codes (200, 201, 204, 400, 401, 403, 404, 500); Schema validation using Zod; OpenAPI / Swagger documentation with `tsoa` or `swagger-ui-express`.
- **Hands-on Task**: Runnable REST API with CRUD endpoints for Tasks and Projects with Zod validation.
- **Interview Prep**: What happens during the HTTP lifecycle in Express?; PUT vs PATCH idempotency; Why validate at the perimeter?

### Day 7: Dependency Injection, Middleware & Centralized Error Handling
- **Core Topics**: Inversion of Control (IoC) and DI in TypeScript (constructor injection, `tsyringe` or lightweight container); Middleware chain & ordering (`next()`); Centralized error handler returning RFC 7807 Problem Details; Structured logging with Pino.
- **Hands-on Task**: Implement custom timing & correlation ID middleware, centralized error boundary, and environment configuration using Zod.
- **Interview Prep**: Why does middleware registration order matter?; How does Express detect an error-handling middleware?; Advantages of structured JSON logging.

### Day 8: Clean Layered Architecture
- **Core Topics**: Separation of Concerns: Controllers, Services, Repositories, Domain Entities; Business logic isolation; DTOs vs Domain Models; Repository pattern with mockable data layers; Transaction management across repository calls.
- **Hands-on Task**: Refactor the Task API into clean layers with dependency injection and isolated unit tests for the service layer.
- **Interview Prep**: Why decouple controllers from business logic?; What are the trade-offs of the Repository pattern in Node.js?

### Day 9: Data Persistence with Prisma / PostgreSQL
- **Core Topics**: Relational database modeling with Prisma; Migrations (`prisma migrate dev`); Querying, filtering, and relations (1-1, 1-many, many-many); Eager vs lazy loading; Avoiding the N+1 query problem; Pagination (Cursor-based vs Offset-based).
- **Hands-on Task**: Connect API to PostgreSQL using Prisma, write migrations, seed data, and implement cursor-based pagination.
- **Interview Prep**: Prisma vs TypeORM vs Raw SQL; How to detect and fix N+1 queries; Offset vs Cursor pagination performance.

### Day 10: Security, Authentication & Production Deployment (Gate 2)
- **Core Topics**: Authentication vs Authorization; JWT token issuance and verification; Password hashing with bcrypt/argon2; Role-based access control (RBAC) middleware; Helmet security headers, CORS, rate limiting; Multi-stage Docker containerization.
- **Hands-on Task**: Secure all endpoints with JWT and roles, test 401 and 403 status codes, package with Docker.
- **Gate 2 Evaluation**: Database-backed, layered, tested, and secured REST API walkthrough.

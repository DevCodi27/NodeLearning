---
name: node-skill-manager
description: >-
  Rules and procedures for dynamically creating, structuring, and updating Node.js and TypeScript topic skills.
  Used by node-trainer, node-teacher, node-tester, node-reviewer, and node-clarifier to ensure
  knowledge is permanently captured and referenced during learning cycles.
---

# Node.js Training Skill Management System

This skill defines how knowledge skills are created, formatted, and dynamically updated during the training cycle.

## Skill Storage Convention
- All topic skills are stored in: `.agents/skills/<topic-slug>/SKILL.md`
- Example topics:
  - `node-fundamentals` (Day 1: JS/TS types, strict mode, CJS vs ESM, error handling)
  - `node-event-loop-internals` (Day 2: Libuv, Event Loop phases, nextTick, microtasks)
  - `node-streams-buffers` (Day 3: Buffers, streams, backpressure, pipeline)
  - `node-testing-jest` (Day 4: Jest/Vitest, AAA, mocking, spies, async testing)
  - `node-gate1-checkpoint` (Day 5: Gate 1 CLI project, regression testing)
  - `node-rest-apis` (Day 6: HTTP verbs, Express/Fastify, Zod validation, OpenAPI)
  - `node-di-middleware` (Day 7: Middleware pipeline, DI, Pino logging, error boundaries)
  - `node-clean-architecture` (Day 8: Clean architecture, controller-service-repo, DTOs)
  - `node-prisma-postgres` (Day 9: Prisma ORM, migrations, N+1 queries, indexing)
  - `node-security-jwt` (Day 10: JWT, RBAC, bcrypt, Helmet, Docker, Gate 2)

## Standard Topic Skill Format
Every topic skill must follow this structure:

```markdown
---
name: <topic-slug>
description: <Concise 1-2 sentence description of the topic>
---

# <Topic Title>

## 1. Core Concepts & Enterprise Patterns
- Core theory and definition
- Modern Node.js 20+ and TypeScript 5+ syntax and patterns
- Idiomatic code samples (Task & Project Management domain)

## 2. Common Pitfalls & Anti-Patterns
- What to avoid in production (e.g. blocking event loop, unhandled rejections)
- Naive vs Enterprise comparison

## 3. Interview Questions & Evaluation Criteria
- Must-know interview questions with model answers
- Edge cases and evaluation rubric

## 4. Trainee Doubts & Clarifications (Dynamically Updated)
- Questions asked by the trainee and their comprehensive answers
- V8 engine / Libuv runtime internal details

## 5. Code Review Findings & Best Practices (Dynamically Updated)
- Specific feedback and improvements identified during code reviews
```

## Dynamic Update Protocol
1. **Teaching Phase**: When introducing a new topic, create the skill if it doesn't exist. Add new syntax patterns or tips discovered during the lesson.
2. **Clarification Phase**: Whenever the trainee asks a question or has a misconception, append the question and clarified explanation to Section 4.
3. **Review Phase**: Whenever a code review discovers an anti-pattern or refactoring opportunity, log it in Section 5 so the trainee can review it later.
4. **Testing Phase**: Add tricky edge cases or interview follow-ups to Section 3.

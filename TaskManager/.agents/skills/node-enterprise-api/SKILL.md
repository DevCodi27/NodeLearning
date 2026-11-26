---
name: node-enterprise-api
description: >-
  Enterprise REST API architecture in Node.js/TypeScript: Layered Architecture (Controller-Service-Repository),
  Zod validation, Centralized Error Handling, Prisma ORM, and JWT Authentication.
---

# Enterprise REST API Architecture with Node.js & TypeScript

## 1. Clean Layered Architecture

Enterprise Node.js applications enforce strict Separation of Concerns:

```mermaid
flowchart TD
    Client["HTTP Client / Browser"] --> Router["Express / Fastify Router"]
    Router --> Middleware["Auth & Validation Middleware (Zod)"]
    Middleware --> Controller["Controller Layer\n(Extract HTTP request, return HTTP response)"]
    Controller --> Service["Service Layer\n(Business Logic, Domain Validation, Transactions)"]
    Service --> Repository["Repository Layer\n(Data Access: Prisma / SQL)"]
    Repository --> Database[(PostgreSQL Database)]
```

### 1. Controllers
- Pure HTTP adapters. Extract parameters (`params`, `query`, `body`), call the service layer, and return HTTP status codes.
- **Rule**: No business logic or database queries inside controllers.

### 2. Services
- Contain business rules, domain calculations, workflows, and transaction boundaries.
- Never accept `req` or `res` objects directly; deal only with typed DTOs and domain models.

### 3. Repositories
- Abstract data persistence. Interface-driven for easy unit testing with in-memory or mock repositories.

```typescript
// Repository Interface Contract
export interface ITaskRepository {
  findById(id: string): Promise<Task | null>;
  create(task: Task): Promise<Task>;
  update(id: string, updates: Partial<Task>): Promise<Task>;
  delete(id: string): Promise<boolean>;
}
```

### 4. DTO Validation with Zod
```typescript
import { z } from 'zod';

export const CreateTaskSchema = z.object({
  title: z.string().min(3).max(100),
  description: z.string().max(1000).optional(),
  priority: z.enum(['LOW', 'MEDIUM', 'HIGH', 'CRITICAL']),
});

export type CreateTaskDTO = z.infer<typeof CreateTaskSchema>;
```

---

## 2. Common Pitfalls & Anti-Patterns

- ❌ **Direct Database Access in Controllers**: Writing `prisma.task.findMany()` in router handlers creates tightly coupled code that cannot be unit-tested without a live database.
- ❌ **Scattered Try-Catch Blocks**: Wrapping every route in repetitive `try { ... } catch (err) { res.status(500).json(...) }` leads to inconsistent error formats. Use an async route wrapper and centralized error handling middleware.
- ❌ **N+1 Database Queries**: Loading tasks and looping through them with `await prisma.user.findUnique()` triggers N+1 queries. Always use relation queries (`include: { assignee: true }`).

---

## 3. Interview Questions & Evaluation Criteria

1. **Why is Centralized Error Handling preferred over local try-catch blocks in Express?**
   - *Model Answer*: Centralized error handling ensures all unhandled errors are converted into uniform, sanitized JSON responses (e.g., Problem Details RFC 7807), prevents stack trace leaks to clients in production, and standardizes logging with correlation IDs.
2. **What is the N+1 problem in ORMs like Prisma, and how do you prevent it?**
   - *Model Answer*: The N+1 problem occurs when fetching a list of N parent records, and then executing 1 additional query per parent to fetch child records (totalling N+1 database roundtrips). It is solved by using eager loading joins or batching queries (`include` in Prisma).
3. **What is the difference between Authentication and Authorization?**
   - *Model Answer*: Authentication verifies *who* the caller is (e.g., validating JWT signatures and claims). Authorization determines *what* permissions or resources the authenticated user is allowed to access (e.g., RBAC role checks).

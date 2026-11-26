---
name: node-fundamentals
description: >-
  Day 1 Core Topic Skill: TypeScript type system, strict compiler settings, interfaces vs type aliases,
  generics, union/intersection types, CommonJS vs ESM, and structured error handling.
---

# Day 1: Modern JavaScript/TypeScript & Type System

## 1. Core Concepts & Enterprise Patterns

### Static Type Safety with TypeScript
- **Strict Mode**: Always enable `"strict": true` in `tsconfig.json`. This turns on `noImplicitAny`, `strictNullChecks`, `strictFunctionTypes`, and `strictBindCallApply`.
- **Interfaces vs Type Aliases**:
  - `interface`: Best for declaring object shapes, contracts for classes (`implements`), and can be declaration-merged.
  - `type`: Best for union types, primitives, tuples, mapped types, and complex conditional types.
- **Generics**: Reusable components that enforce type safety across varying data types without resorting to `any`.
- **Type Narrowing & Discriminated Unions**:
  - Use literal tags (e.g., `type: 'TASK_CREATED' | 'TASK_UPDATED'`) with `switch` statements for exhaustive compile-time checking using `never`.

```typescript
// Enterprise Discriminated Union Pattern
export interface BaseTask {
  id: string;
  title: string;
}

export interface BugTask extends BaseTask {
  kind: 'BUG';
  severity: 'CRITICAL' | 'MAJOR' | 'MINOR';
}

export interface FeatureTask extends BaseTask {
  kind: 'FEATURE';
  storyPoints: number;
}

export type ProjectTask = BugTask | FeatureTask;

export function getTaskEffort(task: ProjectTask): string {
  switch (task.kind) {
    case 'BUG':
      return `Severity: ${task.severity}`;
    case 'FEATURE':
      return `Story Points: ${task.storyPoints}`;
    default: {
      const _exhaustiveCheck: never = task;
      return _exhaustiveCheck;
    }
  }
}
```

### Module Systems: CommonJS vs ES Modules
- **CommonJS (CJS)**:
  - `const fs = require('fs');` and `module.exports = { ... };`
  - Synchronous module loading, evaluated at runtime.
- **ES Modules (ESM)**:
  - `import fs from 'node:fs';` and `export default ...`
  - Static resolution at compile-time, asynchronous loading, enables tree-shaking.
  - *Enterprise recommendation*: Use Node.js modern ESM (`"type": "module"` in `package.json` with `"moduleResolution": "NodeNext"`).

### Structured Error Handling
- Never throw plain strings (`throw "Error"`). Always subclass `Error`.
- Include standard metadata: HTTP status codes, error codes, and operational flags.

```typescript
export class ApplicationError extends Error {
  constructor(
    message: string,
    public readonly statusCode: number = 500,
    public readonly code: string = 'INTERNAL_ERROR',
    public readonly isOperational: boolean = true
  ) {
    super(message);
    Object.setPrototypeOf(this, new.target.prototype);
    Error.captureStackTrace(this, this.constructor);
  }
}

export class NotFoundError extends ApplicationError {
  constructor(resource: string, id: string) {
    super(`${resource} with ID '${id}' not found.`, 404, 'NOT_FOUND');
  }
}
```

---

## 2. Common Pitfalls & Anti-Patterns

- ❌ **Using `any` Instead of `unknown`**: `any` disables all type checking. Always prefer `unknown` and narrow types using type guards (`typeof`, `instanceof`).
- ❌ **Ignoring Unhandled Promise Rejections**: Unhandled rejections terminate the process in modern Node.js. Always attach `.catch()` or use `try-catch` with `async/await`.
- ❌ **Synchronous File System Calls**: Using `fs.readFileSync` inside request handlers freezes the entire event loop, preventing all concurrent users from processing requests.
- ❌ **Floating Promises**: Forgetting `await` before an asynchronous function causes silent failures and out-of-order execution.

---

## 3. Interview Questions & Evaluation Criteria

1. **What is the difference between `any`, `unknown`, and `never` in TypeScript?**
   - *Model Answer*: `any` completely disables the type checker. `unknown` is the type-safe counterpart where the variable can hold any value, but cannot be operated upon until narrowed. `never` represents values that can never occur (e.g., unreachable switch branches or functions that always throw).
2. **Why does ES Modules (ESM) support tree-shaking while CommonJS (CJS) generally does not?**
   - *Model Answer*: ESM has a static import/export structure that the bundler/compiler can analyze before runtime, identifying unused exports. CJS uses dynamic, runtime `require()` calls that can be conditional, making static dependency analysis unreliable.
3. **How does structured error handling with custom error classes improve enterprise API maintenance?**
   - *Model Answer*: It centralizes error classifications (e.g., operational vs programming errors), attaches HTTP status codes and error codes at the point of failure, and allows centralized error middleware to translate exceptions into uniform API responses without leaking internal stack traces.

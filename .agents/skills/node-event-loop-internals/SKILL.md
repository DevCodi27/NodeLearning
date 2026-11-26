---
name: node-event-loop-internals
description: >-
  Deep dive into Node.js runtime mechanics: V8 call stack, Libuv, Event Loop 6 phases,
  microtask queues (process.nextTick vs Promise), thread pool, and worker threads.
---

# Node.js Architecture & Event Loop Internals

## 1. Core Concepts & Architecture

### The Single-Threaded Runtime & Libuv
- Node.js runs JavaScript on a single main thread (V8 engine).
- Non-blocking I/O (network, filesystem, crypto) is delegated to **Libuv**, a multi-platform C library that handles the event loop and thread pool.
- **Libuv Thread Pool**: Used for synchronous/blocking tasks that cannot be handled via kernel async APIs (e.g., `fs.*`, `crypto.pbkdf2`, `dns.lookup`). Default pool size is 4, configurable via `UV_THREADPOOL_SIZE=8`.

### Event Loop Phases (In Execution Order)

```mermaid
flowchart TD
    A["Timers Phase\n(setTimeout, setInterval)"] --> B["Pending Callbacks\n(I/O callbacks deferred)"]
    B --> C["Idle / Prepare\n(Libuv internal use)"]
    C --> D["Poll Phase\n(Retrieve I/O events, execute callbacks)"]
    D --> E["Check Phase\n(setImmediate callbacks)"]
    E --> F["Close Callbacks\n(e.g., socket.on('close'))"]
    F --> A
```

1. **Timers**: Executes callbacks scheduled by `setTimeout()` and `setInterval()` whose threshold has expired.
2. **Pending Callbacks**: Executes I/O callbacks deferred to the next loop iteration (e.g., some system errors).
3. **Idle, Prepare**: Used internally by Libuv.
4. **Poll**: Retrieves new I/O events. If timers are ready, loop circles back; otherwise, it blocks and waits for connections.
5. **Check**: Executes callbacks scheduled by `setImmediate()`.
6. **Close Callbacks**: Executes close events (e.g., `socket.on('close', ...)`).

### Microtask Queues: `process.nextTick` vs Promises
- Microtasks are **NOT** part of the Libuv Event Loop phases.
- They are processed **immediately after the currently executing operation completes**, before the event loop advances to the next phase or even the next callback in the same phase!
- **Priority**:
  1. `process.nextTick()` queue (highest priority microtask).
  2. Promise microtask queue (`Promise.resolve().then(...)`, `queueMicrotask()`).

---

## 2. Common Pitfalls & Anti-Patterns

- ❌ **Starving the Event Loop with `process.nextTick` recursion**: Recursively calling `process.nextTick` keeps adding to the microtask queue, causing Libuv to never reach the Poll phase, starving all I/O!
- ❌ **Heavy CPU Computation on Main Thread**: Performing heavy JSON parsing (100MB+), regex backtracking, or crypto operations on the main thread locks the event loop, freezing all concurrent requests.
- ❌ **Confusing `setImmediate` with `process.nextTick`**: `nextTick` runs before any I/O or phase transitions; `setImmediate` runs in the Check phase after the Poll phase.

---

## 3. Interview Questions & Evaluation Criteria

1. **What is the difference between `process.nextTick()` and `setImmediate()`?**
   - *Model Answer*: `process.nextTick()` fires immediately after the current operation finishes on the call stack, before the event loop advances to any other phase. `setImmediate()` schedules a callback in the Check phase of the event loop, running after the Poll phase.
2. **How does Node.js achieve high concurrency despite having only a single main thread?**
   - *Model Answer*: Node.js uses an event-driven, non-blocking I/O model backed by Libuv and OS kernel notifications (epoll on Linux, kqueue on macOS, IOCP on Windows). While the JS execution thread is single-threaded, I/O operations occur asynchronously in the kernel or Libuv thread pool without blocking the JS thread.
3. **How does starvation occur in Node.js and how can it be avoided?**
   - *Model Answer*: Starvation occurs when synchronous CPU tasks or infinite microtask queues (`process.nextTick`) prevent the event loop from reaching the Poll or Timers phase. It can be avoided by offloading heavy CPU work to Worker Threads, breaking loops with `setImmediate()`, and using streaming APIs.

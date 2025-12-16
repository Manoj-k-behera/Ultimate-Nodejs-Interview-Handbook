# Ultimate-Nodejs-Interview-Handbook

A comprehensive guide and curated list of essential interview questions for Node.js developers, covering core concepts, APIs, internals, and best practices.

---

## 🟢 Beginner Level

### 1. **What is Node.js?**

Node.js is a JavaScript runtime built on Chrome's V8 engine that allows running JavaScript on the server-side. It uses an event-driven, non-blocking I/O model.

---

### 2. **What is the event loop in Node.js?**

The event loop is a mechanism that allows Node.js to perform non-blocking I/O operations by delegating work to the system or worker threads and executing callbacks asynchronously on a single main thread.

---

### 3. **How does Node.js handle concurrency?**

Node.js uses a single-threaded event loop for JavaScript execution and relies on **libuv** for handling asynchronous I/O using a thread pool, enabling high concurrency without creating many threads.

---

### 4. **What is the difference between `process.nextTick()` and `setImmediate()`?**

* `process.nextTick()` schedules a callback to run immediately after the current operation, before the event loop continues.
* `setImmediate()` schedules a callback to run in the **check phase** of the next event loop iteration.

---

### 5. **When would you use streams in Node.js?**

Streams are used to process large data (files, network streams) efficiently by reading or writing data in chunks instead of loading everything into memory.

---

### 6. **What is middleware in Express?**

Middleware are functions that have access to request and response objects and can modify them, terminate the request-response cycle, or pass control to the next middleware. They are commonly used for logging, authentication, and validation.

---

### 7. **How do you manage environment-specific configuration in Node.js?**

Configuration is usually managed using environment variables (`process.env`), `.env` files with libraries like `dotenv`, or environment-specific config files.

---

### 8. **What are Promises and async/await?**

Promises represent the eventual completion or failure of an asynchronous operation. `async/await` is syntactic sugar over Promises that allows writing asynchronous code in a more readable, synchronous style.

---

## 🟡 Intermediate Level

### 9. **How can you prevent blocking the event loop?**

Avoid long-running synchronous operations, use asynchronous APIs, offload CPU-intensive tasks to worker threads, and delegate heavy processing to external services when possible.

---

### 10. **What is a memory leak in Node.js and how do you debug it?**

A memory leak occurs when objects are unintentionally retained and not garbage-collected. Debugging tools include `--inspect`, Chrome DevTools heap snapshots, `clinic`, and `heapdump`.

---

### 11. **What are the phases of the Event Loop?**

The Node.js event loop runs in multiple phases, each handling a specific category of callbacks:

1. **Timers** – Executes callbacks from `setTimeout()` and `setInterval()`
2. **Pending Callbacks** – Executes deferred I/O callbacks
3. **Idle / Prepare** – Internal Node.js operations
4. **Poll** – Retrieves new I/O events and executes I/O callbacks
5. **Check** – Executes `setImmediate()` callbacks
6. **Close Callbacks** – Handles cleanup callbacks like socket close events

**Microtasks** (`process.nextTick()`, Promises) are executed between each phase.

```text
┌──────────── Timers ────────────┐
│  setTimeout / setInterval      │
└───────────────┬────────────────┘
                ↓
┌──────── Pending Callbacks ─────┐
│  Deferred I/O callbacks        │
└───────────────┬────────────────┘
                ↓
┌──────── Idle / Prepare ────────┐
│   Internal operations          │
└───────────────┬────────────────┘
                ↓
┌──────────── Poll ──────────────┐
│  I/O callbacks & waiting       │
└───────────────┬────────────────┘
                ↓
┌──────────── Check ─────────────┐
│     setImmediate()             │
└───────────────┬────────────────┘
                ↓
┌──────── Close Callbacks ───────┐
│     socket.on('close')         │
└───────────────────────────────┘
```

---

## 🔴 Advanced Level

### 12. **How does libuv work internally?**

libuv is a C library that provides the event loop, thread pool, and asynchronous I/O abstraction used by Node.js. It handles OS-level async operations and communicates results back to the JavaScript thread.

---

### 13. **What are Worker Threads and when should you use them?**

Worker Threads allow running JavaScript in parallel threads and are used for CPU-intensive tasks that would otherwise block the event loop.

---

### 14. **How does Node.js differ from traditional multi-threaded servers?**

Node.js uses a single-threaded event loop with non-blocking I/O, while traditional servers use one thread per request. Node.js scales better for I/O-bound workloads, while multi-threaded servers handle CPU-bound workloads more naturally.

---

### 15. **How do you monitor and profile Node.js applications in production?**

Use tools like PM2, New Relic, Datadog, OpenTelemetry, `clinic`, and built-in Node.js performance hooks to monitor memory usage, CPU, event loop lag, and throughput.

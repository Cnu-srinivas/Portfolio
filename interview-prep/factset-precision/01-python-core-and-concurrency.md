# 01 - Python Core and Concurrency (Mandatory Topic)

Role: Python AI/ML Engineer - GenAI & LLM Systems (via Precision Technologies, end client FactSet)
Running example domain: prices for 5,000 tickers, 10-K / 10-Q filings, earnings-call transcripts, calling an LLM API for thousands of documents.
Anchor problem used throughout Part B: **"Summarize 10,000 earnings-call transcripts with an LLM API, at most 20 requests in flight, under a 500 requests-per-minute limit, without losing work when the pod is restarted."**

How to use this file:
- Every topic follows the same six steps: **1. Definition** (a crisp sentence to say word for word) -> **2. Drill-down** (key terms defined, how it works inside step by step, variants, comparison tables, when to use / not, advantages and limitations) -> **3. Theoretical example** (a worked trace in words, numbers, timelines or ASCII diagrams, plus an everyday analogy) -> **4. Code** (short, after the theory) -> **5. Common traps and misconceptions** -> **6. Q&A** (banks at the end of each Part).
- Read the Definition and the Theoretical example first. If you can explain the trace out loud without looking, you understand the WHY.
- The [Glossary](#glossary) right below the table of contents gives a one-line definition of every important term in this file.
- Q&A numbering runs through the whole file (Q1 ... Q110). Each bank is grouped Basic / Intermediate / Advanced / Scenario.
- Answers are written the way you should **say** them: direct first sentence, then why, then a short example.
- `[your example]` = drop in a real story from your own work. Never invent numbers about your own work.
- "verify" = a fact that changes between Python versions or library releases. Check before quoting it as exact.
- Python versions: examples target **3.12+**. Notes call out 3.11 (TaskGroup, `asyncio.timeout`, ExceptionGroup), 3.12 (PEP 695 generics, `itertools.batched`), 3.13 (free-threaded build, `Queue.shutdown`, `TypeIs`) and 3.14 (free-threading officially supported, deferred annotations, `concurrent.interpreters`).

---

## Table of Contents

- [Glossary](#glossary)
- [Part A - Core Python](#part-a---core-python)
  - [A1. Data model: names, objects, mutability, `is` vs `==`, copies](#a1-data-model-names-objects-mutability-is-vs--copies)
  - [A2. Built-in data structures and Big-O](#a2-built-in-data-structures-and-big-o)
  - [A3. Dict and set internals](#a3-dict-and-set-internals)
  - [A4. Comprehensions, iterators, generators, `yield from`](#a4-comprehensions-iterators-generators-yield-from)
  - [A5. Functions: args/kwargs, scope, closures, two classic traps](#a5-functions-argskwargs-scope-closures-two-classic-traps)
  - [A6. Decorators](#a6-decorators)
  - [A7. Context managers](#a7-context-managers)
  - [A8. OOP: dunder methods, MRO, dataclasses, slots, ABCs, Protocols](#a8-oop-dunder-methods-mro-dataclasses-slots-abcs-protocols)
  - [A9. Typing](#a9-typing)
  - [A10. Exceptions](#a10-exceptions)
  - [A11. Modules, packaging, environments](#a11-modules-packaging-environments)
  - [A12. Memory management](#a12-memory-management)
  - [Part A Q&A (Q1-Q50)](#part-a-qa-q1-q50)
- [Part B - Concurrency and Performance](#part-b---concurrency-and-performance)
  - [B1. The GIL and free-threaded Python](#b1-the-gil-and-free-threaded-python)
  - [B2. I/O-bound vs CPU-bound: the decision table](#b2-io-bound-vs-cpu-bound-the-decision-table)
  - [B3. Threads and ThreadPoolExecutor](#b3-threads-and-threadpoolexecutor)
  - [B4. Processes and ProcessPoolExecutor](#b4-processes-and-processpoolexecutor)
  - [B5. asyncio fundamentals](#b5-asyncio-fundamentals)
  - [B6. gather vs TaskGroup vs as_completed vs wait](#b6-gather-vs-taskgroup-vs-as_completed-vs-wait)
  - [B7. The blocking-call trap, `to_thread`, `run_in_executor`](#b7-the-blocking-call-trap-to_thread-run_in_executor)
  - [B8. Queues, producer-consumer, backpressure](#b8-queues-producer-consumer-backpressure)
  - [B9. Bounded concurrency: 10,000 docs, max 20 in flight](#b9-bounded-concurrency-10000-docs-max-20-in-flight)
  - [B10. Timeouts and cancellation](#b10-timeouts-and-cancellation)
  - [B11. Retries: exponential backoff + jitter, tenacity](#b11-retries-exponential-backoff--jitter-tenacity)
  - [B12. Rate limiting: token bucket](#b12-rate-limiting-token-bucket)
  - [B13. Circuit breaker](#b13-circuit-breaker)
  - [B14. Graceful shutdown](#b14-graceful-shutdown)
  - [B15. Locks, race conditions, deadlocks](#b15-locks-race-conditions-deadlocks)
  - [B16. Async-safe HTTP and DB clients, pooling, uvloop](#b16-async-safe-http-and-db-clients-pooling-uvloop)
  - [B17. Profiling](#b17-profiling)
  - [B18. Speeding up CPU work](#b18-speeding-up-cpu-work)
  - [B19. Memory optimization](#b19-memory-optimization)
  - [Part B Q&A (Q51-Q110)](#part-b-qa-q51-q110)
- [Part C - Live Coding Round](#part-c---live-coding-round) - C1 LRU cache, C2 rate limiter, C3 async crawler, C4 retry decorator, C5 flatten JSON, C6 top-K words, C7 merge intervals, C8 chunk/batch, C9 thread-safe counter, C10 async producer-consumer, C11 log aggregation, C12 moving average, C13 longest unique substring, C14 buy/sell stock, C15 balanced brackets, C16 RAG chunker, C17 deadline with partial results, C18 TTL cache, C19 paginated API generator
- [Cheat Sheet (1 page)](#cheat-sheet-1-page)
- [Top 15 Questions Most Likely to Be Asked](#top-15-questions-most-likely-to-be-asked)

---

## Glossary

One line per term. Section references point to where it is explained in depth.

### Core Python (Part A)

| Term | One-line definition |
|---|---|
| Object | A value in memory with an identity, a type and a value; everything in Python is one (A1). |
| Name / binding | A label in a namespace that refers to an object; assignment binds names, it never copies data (A1). |
| Identity (`id`, `is`) | What makes an object unique for its lifetime; `is` compares identity, `==` compares value (A1). |
| Mutable / immutable | Whether an object's value can change in place (list, dict, set) or not (int, str, tuple) (A1). |
| Hashable | Has a hash that never changes and supports equality; required for dict keys and set members (A1, A3). |
| Shallow / deep copy | New outer container sharing inner objects / recursively copied inner objects (A1). |
| Big-O | How an operation's cost grows with input size n, ignoring constants (A2). |
| Amortized O(1) | Occasional expensive steps averaged over many operations give constant cost per operation (A2). |
| Dynamic array | The structure behind `list`: contiguous pointers with spare capacity, grown by reallocation (A2). |
| Deque | Double-ended queue with O(1) appends and pops at both ends (A2). |
| Binary heap | Array-backed tree where each parent <= its children; `heapq` gives O(log n) push/pop (A2). |
| Timsort | Python's stable, run-detecting merge sort; O(n log n), near O(n) on nearly sorted data (A2). |
| Hash table | Array of slots indexed by a hash of the key, giving O(1) average lookups (A3). |
| Collision | Two keys mapping to the same slot (A3). |
| Open addressing | Collision strategy that probes other slots in the same array; used by dict and set (A3). |
| Load factor | Share of slots in use; CPython resizes dicts around 2/3 full (A3). |
| Hash randomization | Per-process salt on str/bytes hashes to prevent hash-flooding attacks (A3). |
| Iterable / iterator | Something that can give an iterator / an object that yields items via `__next__` until `StopIteration` (A4). |
| Generator | A function with `yield` that returns a lazily evaluated, pausable iterator (A4). |
| Generator expression | `(expr for x in xs)` - a lazy, anonymous generator (A4). |
| `yield from` | Delegates to a sub-generator, forwarding values, `send`, `throw` and its return value (A4). |
| Lazy evaluation | Computing values only when requested (A4). |
| LEGB | Name lookup order: Local, Enclosing, Global, Built-in (A5). |
| Closure | Inner function that keeps references to variables of its enclosing scope (A5). |
| Cell / free variable | Container for a variable shared between outer and inner functions / a name used but not defined locally (A5). |
| Late binding | Closures read variables when called, not when created (A5). |
| Mutable default argument | Default values are evaluated once at `def` time, so a default list is shared across calls (A5). |
| Positional-only / keyword-only | Parameters before `/` / after `*` in a signature (A5). |
| Decorator | Callable that takes a function and returns a replacement; `@d` means `f = d(f)` (A6). |
| Decorator factory | A function taking arguments that returns a decorator (`@retry(times=3)`) (A6). |
| `functools.wraps` | Copies the wrapped function's name, docstring and metadata onto the wrapper (A6). |
| `lru_cache` | Memoizing decorator with bounded least-recently-used eviction (A6). |
| Context manager | Object with `__enter__`/`__exit__` guaranteeing setup and teardown around a `with` block (A7). |
| `ExitStack` | Manages a dynamic number of context managers, unwinding them in reverse (A7). |
| Dunder method | Special `__name__` method that hooks a class into Python syntax (A8). |
| MRO / C3 linearization | The order classes are searched for attributes / the algorithm that computes it (A8). |
| `super()` | Delegates to the next class in the instance's MRO (A8). |
| Mixin | Small class adding one capability via multiple inheritance (A8). |
| Dataclass | Decorator generating `__init__`, `__repr__`, `__eq__` (and optionally more) from fields (A8). |
| `__slots__` | Fixed attribute layout without a per-instance `__dict__`, saving memory (A8). |
| ABC | Abstract base class; nominal interface enforced at instantiation (A8). |
| Protocol | Structural interface: any class with the right methods matches (A8, A9). |
| Descriptor | Object with `__get__`/`__set__` controlling attribute access; `property` is one (A8). |
| Composition | Building behaviour by holding objects ("has-a") instead of inheriting ("is-a") (A8). |
| Type hint | Optional annotation of expected types, checked statically, not enforced at runtime (A9). |
| Generic / type variable | Code parameterized over a type / the placeholder (`T`) (A9). |
| Variance | Whether `C[Sub]` can stand in for `C[Base]`: invariant, covariant, contravariant (A9). |
| `TypedDict` | Type for dicts with a fixed set of string keys (A9). |
| `Literal` | Type allowing only listed constant values (A9). |
| `Annotated` | A type plus metadata that tools such as FastAPI and Pydantic interpret (A9). |
| `ParamSpec` | Type variable capturing a callable's full parameter list, for typing decorators (A9). |
| Type narrowing | The checker refining a union type after a check like `is None` or `isinstance` (A9). |
| Pydantic | Library that validates and coerces data at runtime from type hints (A8, A9). |
| Exception / unwinding | Error object / exiting frames until a handler matches (A10). |
| Exception chaining | `raise B from A` (`__cause__`) or implicit `__context__` (A10). |
| `ExceptionGroup` / `except*` | Several exceptions raised together / handler for a matching subgroup (3.11+) (A10). |
| EAFP vs LBYL | Try and catch failure vs check before acting (A10). |
| Module / package | A `.py` file executed once and cached in `sys.modules` / a directory of modules (A11). |
| `sys.path` | Directories searched for imports (A11). |
| Circular import | Two modules importing each other during initialization, seeing each other half-built (A11). |
| Virtual environment | Isolated interpreter environment with its own site-packages (A11). |
| `pyproject.toml` | Standard file for project metadata, dependencies and tool settings (A11). |
| Lock file | Exact pinned versions (and hashes) of all dependencies, for reproducible installs (A11). |
| uv / Poetry | Fast Rust-based project and package manager / established Python dependency manager (A11). |
| Wheel / sdist | Prebuilt package archive / source archive (A11). |
| Reference counting | Freeing an object as soon as no references point to it (A12). |
| Cyclic garbage collector | Periodic collector that frees unreachable reference cycles (A12). |
| Generational GC | Scanning young objects more often because most die young (A12). |
| Weak reference | Reference that does not keep its target alive (A12). |
| pymalloc / fragmentation | CPython's small-object allocator / free memory scattered so it cannot return to the OS (A12). |
| Immortal object | Object with a fixed, never-changing refcount (3.12+, PEP 683) (A12). |

### Concurrency (Part B)

| Term | One-line definition |
|---|---|
| Concurrency | Making progress on many tasks over the same period by interleaving them (B1). |
| Parallelism | Executing many tasks at the same instant on multiple cores (B1). |
| Thread | Execution path inside a process that shares its memory (B1, B3). |
| Process | Running program with its own memory space and interpreter (B1, B4). |
| GIL | CPython lock letting only one thread execute Python bytecode at a time per interpreter (B1). |
| Switch interval | How long a thread may hold the GIL before being asked to yield (default 5 ms) (B1). |
| Free-threaded build | CPython built without the GIL (PEP 703): experimental 3.13t, supported-optional 3.14t (B1). |
| Subinterpreter | Isolated interpreter in the same process; with its own GIL it can run in parallel (B1). |
| I/O-bound / CPU-bound | Time dominated by waiting / by computing (B2). |
| Latency / throughput | Time per operation / operations per unit time (B2). |
| Little's law | In-flight items = arrival rate x time in system (B2, B9). |
| Amdahl's law | Max speedup = 1 / (serial fraction + parallel fraction / N) (B2). |
| Thread pool / executor | Reusable set of workers that run submitted callables (B3). |
| Future | Placeholder for a result or exception that will be available later (B3, B5). |
| Pickling | Serializing objects to bytes to cross process boundaries (B4). |
| fork / spawn / forkserver | Process start methods: copy the parent / fresh interpreter / fork from a clean server (B4). |
| Copy-on-write | Pages shared after fork until written to (B4). |
| Event loop | asyncio's scheduler: runs ready callbacks, waits for I/O and timers (B5). |
| Coroutine | Function defined with `async def`; a pausable computation that runs when awaited (B5). |
| Task | Wrapper that schedules a coroutine to run concurrently on the loop (B5). |
| Awaitable | Anything usable with `await`: coroutine, Task, Future (B5). |
| Cooperative multitasking | Tasks switch only where they voluntarily yield (`await`) (B5). |
| Structured concurrency | Child tasks are scoped to a block and cannot outlive it (B6). |
| `gather` | Runs awaitables concurrently, returns results in input order (B6). |
| `TaskGroup` | Structured-concurrency scope that cancels siblings on failure and raises `ExceptionGroup` (B6). |
| `as_completed` | Yields results in completion order (B6). |
| Blocking call | Call that holds the thread without yielding to the event loop (B7). |
| `to_thread` / `run_in_executor` | Run a blocking function in a thread / any executor and await the result (B7). |
| Event-loop lag | Delay between when a callback should run and when it does (B7). |
| Queue | FIFO buffer decoupling producers from consumers (B8). |
| Backpressure | A slow downstream stage forcing upstream stages to slow down (B8). |
| Sentinel (poison pill) | Special item telling a consumer to stop (B8). |
| Dead-letter queue | Holding area for items that failed repeatedly (B8). |
| Idempotent | Doing it twice has the same effect as once (B8, B11). |
| Semaphore | Counter of N permits limiting how many operations run at once (B9). |
| Bounded concurrency | Capping operations in flight (B9). |
| Rate limit | Capping operations per unit of time, e.g. RPM or tokens per minute (B9, B12). |

### Resilience and operations (Part B)

| Term | One-line definition |
|---|---|
| Timeout | Upper bound on how long to wait for an operation (B10). |
| Deadline | Absolute point in time by which the whole operation must finish (B10). |
| Cancellation | Asking a task to stop; asyncio raises `CancelledError` at its current `await` (B10). |
| `asyncio.shield` | Protects an inner awaitable from cancellation of the outer waiter (B10). |
| Retry | Re-attempting a failed operation that is likely to succeed later (B11). |
| Exponential backoff | Waiting base x 2^attempt between retries (B11). |
| Jitter | Randomizing the wait to avoid synchronized retry storms (B11). |
| Thundering herd | Many clients retrying or waking at the same moment, overloading a service (B11). |
| Retry budget | Cap on the share of traffic that may be retries (B11). |
| Token bucket | Rate limiter: tokens refill at rate r up to capacity b; each request spends tokens (B12). |
| Leaky bucket / sliding window | Alternative limiters: constant drain rate / count events in the last N seconds (B12). |
| Circuit breaker | Stops calling a failing dependency for a cool-down, then probes (closed / open / half-open) (B13). |
| Graceful shutdown | Stop taking work, finish or checkpoint in-flight work, release resources, then exit (B14). |
| SIGTERM / SIGKILL | Polite termination signal / unblockable kill sent after the grace period (B14). |
| Lifespan | FastAPI hook for startup and shutdown logic around the app's life (B14). |
| Race condition | Result depends on unpredictable timing of concurrent operations (B15). |
| Critical section | Code that must not run concurrently with itself (B15). |
| Lock / RLock | Mutual exclusion / re-entrant lock the same thread can acquire repeatedly (B15). |
| Deadlock | Two or more tasks each waiting for a resource the other holds, forever (B15). |
| Connection pool | Reusable set of open connections shared by requests (B16). |
| Keep-alive | Reusing a TCP/TLS connection for several requests (B16). |
| uvloop | Drop-in asyncio event loop built on libuv, usually faster (B16). |

### Performance (Part B)

| Term | One-line definition |
|---|---|
| Profiler | Tool measuring where time or memory goes (B17). |
| Deterministic vs sampling profiler | Records every call (cProfile) vs snapshots stacks periodically (py-spy) (B17). |
| Flame graph | Visualization of stack samples where width = time spent (B17). |
| tracemalloc / memray | Standard-library allocation tracker / Bloomberg's native-aware memory profiler (B17). |
| Vectorization | Replacing Python loops with whole-array operations executed in C (B18). |
| JIT | Just-in-time compilation to machine code at runtime (numba; CPython 3.13+ experimental JIT) (B18). |
| Cython / PyO3 | Python-like language compiled to C / Rust bindings for writing Python extensions (B18). |
| Chunking | Processing data in fixed-size pieces to bound memory (B19). |
| Memory-mapped file | File mapped into memory so the OS pages it in on demand (B19). |

---

# Part A - Core Python

## A1. Data model: names, objects, mutability, `is` vs `==`, copies

### 1. Definition

**Say it like this:** "In Python every value is an **object** that has an identity, a type and a value. A **variable is a name bound to an object**, not a box that holds the value, so assignment copies a reference, never the data. **Mutability** is whether an object's value can change after creation while its identity stays the same."

### 2. Drill-down

In Python, **everything is an object**, and a variable is just a **name tag tied to an object**. Assignment never copies data; it ties another tag to the same object.

**Analogy: luggage tags.** `a = [1, 2, 3]` puts the tag "a" on a suitcase. `b = a` puts a second tag "b" on the *same* suitcase. If you open the suitcase through "b" and add a shirt, "a" sees the shirt too, because there is only one suitcase.

- **Mutable** objects can change in place: `list`, `dict`, `set`, `bytearray`, most user classes.
- **Immutable** objects cannot: `int`, `float`, `str`, `tuple`, `frozenset`, `bytes`, `None`. "Changing" them creates a new object.
- **`==`** asks "same value?" (calls `__eq__`). **`is`** asks "same object?" (compares identity, `id()`).
- Function arguments are passed by **object reference** ("call by sharing"): the function gets a new name tag for the caller's object. Mutating it is visible to the caller; rebinding the name is not.
- **Shallow copy** = new outer container, same inner objects. **Deep copy** = recursively copies everything.


#### Key terms (one line each)

| Term | Definition |
|---|---|
| Object | A piece of memory with an **identity** (`id()`), a **type** (`type()`), and a **value**. |
| Identity | A number unique to the object for its lifetime (in CPython, its memory address). |
| Name / binding | An entry in a namespace (a dict-like table) mapping a string name to an object. |
| Reference | A pointer from a name, attribute, or container slot to an object. |
| Aliasing | Two or more names referring to the same object. |
| Mutable / immutable | Can / cannot change value in place without changing identity. |
| Hashable | Has a hash that never changes during its lifetime and supports `==`; required for dict keys and set members. |
| Shallow copy | New outer container whose slots point to the **same** inner objects. |
| Deep copy | New outer container **and** recursively new copies of every inner object. |

#### How assignment and copying work internally (step by step)

`b = a`:
1. Evaluate the right-hand side -> a reference to the object `a` names.
2. Bind the name `b` in the current namespace to that reference.
3. Increment the object's reference count. **No data is copied.**

`copy.copy(x)`: build a new object of the same type and fill it with the *same references* (for a list: `list(x)`; for objects: via `__copy__` or `__reduce_ex__`).

`copy.deepcopy(x)`: walk the object graph recursively; keep a `memo` dict of `id -> copy` so shared sub-objects are copied once and **cycles do not recurse forever**; classes can customize with `__deepcopy__`.

#### Comparisons

| | New outer object? | New inner objects? | Cost | Use when |
|---|---|---|---|---|
| Assignment `b = a` | No | No | O(1) | You want another name for the same thing |
| Shallow copy `a.copy()`, `list(a)`, `a[:]`, `dict(a)` | Yes | No | O(n) top level | You will add/remove top-level items only |
| Deep copy `copy.deepcopy(a)` | Yes | Yes | O(whole graph), slow | You will mutate nested structures independently |

| | `==` (equality) | `is` (identity) |
|---|---|---|
| Asks | Same value? | Same object? |
| Implemented by | `__eq__` (customizable) | Comparing `id()` (not customizable) |
| Use for | Numbers, strings, data | `None`, `True`/`False`, sentinels |

#### When to prefer immutability - advantages and limitations

- **Advantages of immutable objects:** safe to share between functions and threads, hashable (usable as cache keys), no defensive copying, easier reasoning.
- **Limitations:** every "change" allocates a new object (building a big string with `+=` is slow); you need builders (`list` then `"".join`).
- **Rule of thumb:** model records as tuples / frozen dataclasses; mutate only local working containers.

### 3. Theoretical example

**Worked example: tracing names and objects in memory.**

```
Step 1: a = [1, 2, 3]
        a ──► list@0x10 ──► [ •, •, • ] ─► int 1, int 2, int 3

Step 2: b = a                      (no copy: a second tag on the same list)
        a ──┐
            ├──► list@0x10
        b ──┘

Step 3: c = a.copy()               (shallow: NEW list, SAME element objects)
        c ──► list@0x20 ──► [ •, •, • ] ─► the same int 1, 2, 3

Step 4: b.append(4)                (mutation through b)
        list@0x10 is now [1, 2, 3, 4]  -> a sees 4, c does not

Step 5: x = 5; y = x; x += 1       (immutable: += REBINDS x to a new int)
        x ──► int 6        y ──► int 5      (y is unaffected)
```

Now the nested case that bites people:

```
prices  ──► dict@A { "AAPL": ──► list@L [189.5, 190.1] }
shallow ──► dict@B { "AAPL": ──► list@L }          same list@L!
deep    ──► dict@C { "AAPL": ──► list@M [189.5, 190.1] }   independent copy

shallow["AAPL"].append(191.0)  -> list@L changes -> prices sees it, deep does not
shallow["MSFT"] = [410.2]      -> only dict@B gets a new key (top level is independent)
```

**Analogy:** luggage tags (see Drill-down). A shallow copy is a new trolley carrying the *same* suitcases; a deep copy is a new trolley with *duplicated* suitcases and duplicated contents.

### 4. Code

```python
import copy

a = [1, 2, 3]
b = a                    # same object, two names
b.append(4)
print(a, a is b)         # [1, 2, 3, 4] True

prices = {"AAPL": [189.5, 190.1], "MSFT": [410.2]}
shallow = copy.copy(prices)        # or dict(prices) / prices.copy()
deep = copy.deepcopy(prices)
shallow["AAPL"].append(191.0)      # mutates the SHARED inner list
print(prices["AAPL"])              # [189.5, 190.1, 191.0]
print(deep["AAPL"])                # [189.5, 190.1]

def add_ticker(watchlist: list[str]) -> None:
    watchlist.append("NVDA")       # mutation: caller sees it
    watchlist = ["X"]              # rebinding: caller does NOT see it

wl = ["AAPL"]
add_ticker(wl)
print(wl)                          # ['AAPL', 'NVDA']

x = None
print(x is None)                   # correct way to test for None

grid = [[0] * 3] * 3               # TRAP: three references to ONE inner list
grid[0][0] = 9
print(grid)                        # [[9, 0, 0], [9, 0, 0], [9, 0, 0]]
grid = [[0] * 3 for _ in range(3)] # fix: build a new inner list each time
```

### 5. Common traps and misconceptions

- Using `is` to compare numbers or strings. `256 is 256` happens to be `True` because CPython caches small ints (-5 to 256) and interns some strings, but that is an implementation detail. Use `==` for values; use `is` only for singletons (`None`, `True`, `False`, sentinels).
- `[[0]*3]*3` and `[{}]*n` share the inner object.
- A tuple is immutable, but a tuple containing a list can still "change": `t = ([1],); t[0].append(2)` works. And such a tuple is not hashable.
- `copy.copy` on a dict of lists is not enough if you are going to mutate the inner lists.
- `+=` on a list mutates in place (`list.__iadd__`), but on a tuple or str it creates a new object. So `a += [1]` inside a function changes the caller's list.

---

## A2. Built-in data structures and Big-O

### 1. Definition

**Say it like this:** "**Big-O notation** describes how the cost of an operation grows as the input size *n* grows, ignoring constant factors. In Python, a `list` is a dynamic array - O(1) by index, O(n) to search or insert at the front; `dict` and `set` are hash tables - O(1) on average by key; `deque` gives O(1) at both ends, and `heapq` gives O(log n) access to the smallest item."

### 2. Drill-down

Picking the right container is usually the cheapest performance win in Python. Interviewers want to hear you reason "this is a membership test inside a loop, so a list makes it O(n*m); a set makes it O(n+m)".

**Analogy:** a `list` is a row of numbered lockers (fast by number, slow to search by content). A `dict`/`set` is a coat check with tickets (hand over the ticket, get the coat immediately). A `deque` is a queue at a counter with doors at both ends. A `heap` is a hospital triage list: you always know who is most urgent, but the rest are only roughly ordered.

| Structure | Operation | Average cost | Notes |
|---|---|---|---|
| `list` | index `a[i]`, `len`, `append`, `pop()` | O(1) (append amortized) | dynamic array, over-allocates |
| `list` | `insert(0, x)`, `pop(0)`, `x in a`, `remove(x)`, `index(x)` | O(n) | shifting / linear scan |
| `list` | slice `a[i:j]` | O(j-i) | copies |
| `list` | `sort()` / `sorted()` | O(n log n) | Timsort (stable; O(n) on already-sorted data) |
| `dict` | get / set / delete / `in` | O(1) avg, O(n) worst | hash table, insertion-ordered (3.7+) |
| `set` | add / remove / `in` | O(1) avg | hash table, unordered |
| `set` | `s | t` / `s & t` / `s - t` | O(len(s)+len(t)) / O(min(len(s),len(t))) / O(len(s)) | |
| `collections.deque` | append / appendleft / pop / popleft | O(1) | `d[i]` in the middle is O(n) |
| `heapq` | push / pop | O(log n) | min-heap on a list |
| `heapq` | `heapify` | O(n) | |
| `heapq` | `nlargest(k, it)` | O(n log k) | top-K |
| `bisect` | `bisect_left` | O(log n) | `insort` is O(n) because of the list shift |
| `str` | `s1 + s2` in a loop | O(n^2) worst | use `"".join(parts)` |

Helpers worth naming: `collections.Counter` (counting, `most_common`), `defaultdict` (grouping), `OrderedDict` (`move_to_end`, `popitem(last=False)` - useful for LRU), `namedtuple`, `ChainMap`, `array`, and `itertools`.


#### Key terms

| Term | Definition |
|---|---|
| O(1), O(log n), O(n), O(n log n), O(n^2) | Constant, logarithmic, linear, linearithmic, quadratic growth. |
| Average vs worst case | Typical cost vs cost under the most unlucky input (e.g. many hash collisions). |
| Amortized O(1) | Some individual operations are expensive, but the average over a long sequence is constant (list `append`). |
| Dynamic array | Contiguous block of pointers that over-allocates spare capacity and grows by reallocating and copying. |
| Hash table | Array of slots indexed by a hash of the key (see A3). |
| Deque | Double-ended queue; in CPython a doubly linked list of fixed-size blocks, so both ends are O(1). |
| Binary heap | Complete binary tree stored in an array where every parent <= its children; the root is the minimum. |
| Stable sort | Equal elements keep their original relative order (Timsort is stable), so you can sort by secondary key first, then primary. |

#### How the main structures work internally

- **list**: array of pointers `ob_item[0..allocated)`. `append` writes into spare capacity; when full, CPython allocates a larger block (growth factor about 1.125 plus a constant - verify the exact formula) and copies pointers. `insert(0, x)` must shift every pointer right by one -> O(n).
- **deque**: blocks of 64 pointers linked both ways; adding at either end only touches the end block.
- **heapq**: for index `i`, children are at `2i+1` and `2i+2`, parent at `(i-1)//2`. Push = append then "sift up"; pop = move last to root then "sift down". Each sift is at most the tree height, log2(n).
- **Timsort**: finds already-sorted "runs" in the data, extends short runs with insertion sort, then merges runs; this is why nearly-sorted price series sort in close to O(n).

#### Which structure for which need

| Need | Use | Avoid |
|---|---|---|
| Ordered collection, index access, append | `list` | `list.insert(0)` / `pop(0)` in loops |
| Membership test, dedupe | `set` / `frozenset` | `x in list` inside loops |
| Key -> value lookup, grouping | `dict`, `defaultdict` | Linear search over list of tuples |
| FIFO queue, sliding window | `deque(maxlen=k)` | `list.pop(0)` |
| Top-K, priority scheduling, "next earliest deadline" | `heapq` | Full sort for small k |
| Counting | `Counter` | Manual dict `if k in d` |
| Sorted data + binary search | `bisect` on a sorted list | Re-sorting after every insert |

**Advantages / limitations:** built-ins are implemented in C, so they beat hand-written Python structures by a wide margin; but they store **pointers to boxed objects**, so 1 million floats in a list cost far more memory than a NumPy `float64` array (8 bytes each, contiguous). For numeric bulk data, use NumPy/pandas/polars (B18, B19).

### 3. Theoretical example

**Worked example 1: why `append` is amortized O(1).** Assume (simplified) capacity doubles when full: 1 -> 2 -> 4 -> 8 -> 16.

```
append #  : 1  2  3  4  5  6  7  8  9 ... 16
copy cost : 0  1  2  0  4  0  0  0  8 ...  0     (copy only when the array is full)
total copies after 16 appends = 1 + 2 + 4 + 8 = 15  < 2 * 16
```
Copies sum to less than 2n, so the **average** cost per append is a constant. Real CPython grows more gently than 2x, but the same argument holds.

**Worked example 2: list vs set membership for a FactSet screen.** Universe = 5,000 tickers, watchlist = 714 tickers.
- `t in watchlist_list` for each universe ticker -> up to 5,000 x 714 = **3.57 million comparisons**.
- Build `set(watchlist)` once (714 hashes) + 5,000 O(1) lookups = **about 5,700 operations**. Hundreds of times fewer.

**Worked example 3: a heap by hand.** `heappush` 5, 3, 8, 1 into an empty heap:

```
push 5 -> [5]
push 3 -> [5, 3]       3 < parent 5 -> swap         -> [3, 5]
push 8 -> [3, 5, 8]    8 > parent 3 -> stay
push 1 -> [3, 5, 8, 1] 1 < parent 5 (idx 1) -> swap -> [3, 1, 8, 5]
                       1 < parent 3 (idx 0) -> swap -> [1, 3, 8, 5]
heappop -> returns 1; move last (5) to root -> [5, 3, 8]
                       smaller child 3 < 5 -> swap  -> [3, 5, 8]
```
Each push/pop touched at most log2(4) = 2 levels. For "top 10 movers out of 5,000", `nlargest` keeps a heap of only 10 items: 5,000 x log2(10) ~= 17,000 steps vs ~61,000 for a full sort (5,000 x log2(5,000)).

### 4. Code

```python
import heapq
from collections import Counter, defaultdict, deque

universe = [f"T{i:04d}" for i in range(5000)]
watchlist = universe[::7]

# O(n*m): list membership inside a loop
slow = [t for t in universe if t in watchlist]
# O(n+m): convert once to a set
wl = set(watchlist)
fast = [t for t in universe if t in wl]
assert slow == fast

# Group filings by ticker
filings = [("AAPL", "10-K"), ("AAPL", "10-Q"), ("MSFT", "10-K")]
by_ticker: defaultdict[str, list[str]] = defaultdict(list)
for ticker, form in filings:
    by_ticker[ticker].append(form)

# Top 3 most mentioned tickers
mentions = Counter(["AAPL", "MSFT", "AAPL", "NVDA", "AAPL", "MSFT"])
print(mentions.most_common(3))       # [('AAPL', 3), ('MSFT', 2), ('NVDA', 1)]

# Top 3 movers by absolute return without sorting everything: O(n log k)
moves = {"AAPL": 0.012, "MSFT": -0.034, "NVDA": 0.051, "IBM": 0.002}
print(heapq.nlargest(3, moves, key=lambda t: abs(moves[t])))

# Last 5 prices (fixed-size window)
window = deque(maxlen=5)
for p in [10, 11, 12, 13, 14, 15]:
    window.append(p)
print(list(window))                  # [11, 12, 13, 14, 15]
```

### 5. Common traps and misconceptions

- `list.pop(0)` as a queue: O(n) each time. Use `deque.popleft()`.
- `x in some_list` inside a loop. Convert to a `set` once.
- Building strings with `+=` in a loop (CPython sometimes optimizes it in place, but do not rely on it). Use `join` or `io.StringIO`.
- Sorting the whole list to get the top 10 of a million: use `heapq.nlargest` (O(n log k)).
- `sorted(d)` sorts keys, not items. `sorted(d.items(), key=lambda kv: kv[1])` sorts by value.

---

## A3. Dict and set internals

### 1. Definition

**Say it like this:** "A Python **dict is a hash table** that maps hashable keys to values. It hashes the key to pick a slot, resolves collisions by **open addressing**, keeps entries in **insertion order**, and resizes when about two-thirds full, which gives O(1) average lookup, insert and delete. A **set** is the same structure storing keys only, without order."

### 2. Drill-down

A dict is a **hash table**. Python computes `hash(key)`, uses it to pick a slot, and stores the key and value there. Lookups are O(1) on average because you jump straight to the slot instead of searching.

**Analogy: a coat check.** The hash is the ticket number. You do not walk the whole rack; you go straight to hook 47. If two coats get the same hook (a **collision**), the attendant follows a fixed rule to the next hook to try (**open addressing with probing**).

How CPython's dict is built (3.6+ "compact dict"):
1. A small sparse **indices** array (the hooks) holding positions into...
2. A dense **entries** array of `(hash, key, value)` in **insertion order**. This is why dicts keep insertion order (a language guarantee since 3.7) and are memory-efficient.
3. Collisions are resolved by **open addressing** with a perturbation-based probe sequence (not linked lists like Java's HashMap).
4. When the table gets about **2/3 full** it **resizes** (allocates a bigger table and reinserts). That is why `append`-like inserts are "amortized" O(1).
5. Lookup: hash -> slot -> compare stored hash -> then `is` -> then `==`. So `__hash__` and `__eq__` must agree: **if `a == b` then `hash(a) == hash(b)`**.
6. `str`/`bytes` hashes are **randomized per process** (`PYTHONHASHSEED`) to prevent hash-flooding attacks. Never persist `hash("AAPL")` and expect it to match tomorrow; use `hashlib` for stable hashes.
7. Instances of the same class share key storage (key-sharing dicts, PEP 412), which is part of why many small objects are cheaper than you expect.

Sets are the same idea with keys only, but **sets are not ordered**.


#### Key terms

| Term | Definition |
|---|---|
| Hash function | Maps a key to a fixed-size integer; equal keys must give equal hashes. |
| Slot / bucket | A position in the table where an entry can live. |
| Collision | Two different keys mapping to the same slot. |
| Open addressing | On collision, try other slots in the **same array** following a probe sequence (Python). |
| Separate chaining | Each slot holds a linked list/tree of entries (Java `HashMap`). |
| Probe sequence | The deterministic order of alternative slots to try. CPython mixes in higher hash bits via a `perturb` value so keys spread out. |
| Load factor | Fraction of slots used. CPython keeps it at or below about 2/3. |
| Resize / rehash | Allocate a bigger table and reinsert every entry. |
| Dummy (tombstone) | Marker left in an index slot after a delete so probe chains through it still work. |
| Hash randomization | Per-process random salt for `str`/`bytes` hashes to block hash-flooding DoS attacks. |

#### Lookup algorithm, step by step (`d[key]`)

1. Compute `h = hash(key)` (cached on `str` objects after the first time).
2. `i = h & (table_size - 1)` (table size is a power of two).
3. Look at `indices[i]`:
   - empty -> key not present -> `KeyError`;
   - points to entry `k` -> compare `entries[k].hash == h`, then `entries[k].key is key`, then `==`; match -> return value;
   - otherwise compute the next slot from the probe sequence and repeat.
4. Insert does the same walk, then appends `(hash, key, value)` to the dense entries array and stores its position in `indices`.
5. If used entries exceed the usable fraction (2/3), grow the table and reinsert.

#### Comparisons

| | Python `dict` | Java `HashMap` | `set` | `OrderedDict` | `defaultdict` |
|---|---|---|---|---|---|
| Collision strategy | Open addressing | Chaining (lists -> red-black trees) | Open addressing | dict subclass | dict subclass |
| Ordered? | Insertion order (guaranteed 3.7+) | No | No | Yes, plus `move_to_end`, order-sensitive `==` | Insertion |
| Extra feature | Compact layout | - | Set algebra | Reordering (LRU) | Auto-creates missing values |

**Advantages:** O(1) average for the most common operations, ordered iteration for free, memory-efficient compact layout. **Limitations:** worst case O(n) with pathological collisions; keys must be hashable and must not change their hash; memory overhead per entry is much larger than a NumPy array; iteration order of sets is arbitrary.

### 3. Theoretical example

**Worked example: inserting three tickers into an 8-slot table** (hash values made up to keep it small).

```
hash("AAPL") = ...0101  -> slot 0b101 = 5
hash("MSFT") = ...0010  -> slot 2
hash("NVDA") = ...1101  -> slot 5  (COLLISION with AAPL) -> probe -> say slot 0

indices (sparse, 8 slots):  [ 2 | - | 1 | - | - | 0 | - | - ]
                              ^slot0     ^slot2        ^slot5
entries (dense, insertion order):
  0: (h_AAPL, "AAPL", 189.5)
  1: (h_MSFT, "MSFT", 410.2)
  2: (h_NVDA, "NVDA", 121.0)
```

Lookup `d["NVDA"]`: slot 5 -> entry 0 -> stored hash differs -> next probe slot 0 -> entry 2 -> hash matches, key equal -> return 121.0.

Why iteration is in insertion order: iteration walks the **entries** array 0, 1, 2 - it never looks at the sparse indices.

When does it resize? Usable entries for 8 slots = 2/3 of 8 = 5. The 6th insert triggers growth to a bigger table and every key is re-slotted using the larger mask.

Why a mutated key gets lost: if `Ticker.__hash__` used a mutable `exchange` field and you change it after insertion, the next lookup computes a different hash -> different slot -> the original entry is never visited.

**Analogy:** coat check (see Drill-down). The dense entries array is the logbook written in arrival order; the sparse index is the rack of hooks.

### 4. Code

```python
class Ticker:
    def __init__(self, symbol: str, exchange: str):
        self.symbol, self.exchange = symbol, exchange
    def __eq__(self, other):
        return isinstance(other, Ticker) and (self.symbol, self.exchange) == (other.symbol, other.exchange)
    def __hash__(self):
        return hash((self.symbol, self.exchange))   # same fields as __eq__

cache = {Ticker("AAPL", "NASDAQ"): 189.5}
print(cache[Ticker("AAPL", "NASDAQ")])              # 189.5, a different but equal object

# Unhashable keys
try:
    {["AAPL"]: 1}
except TypeError as e:
    print(e)       # unhashable type: 'list'  (3.14 wording: cannot use 'list' as a dict key ...)

# Stable hash for dedup across processes / days
import hashlib
doc_id = hashlib.sha256(b"AAPL|10-K|2025").hexdigest()[:16]
```

### 5. Common traps and misconceptions

- Mutating an object after using it as a dict key (if its hash depends on mutable fields). The entry becomes unreachable.
- Defining `__eq__` without `__hash__`: Python sets `__hash__ = None`, so instances become unhashable.
- Modifying a dict while iterating over it: `RuntimeError: dictionary changed size during iteration`. Iterate over `list(d)` or build a new dict.
- Relying on set order (it is arbitrary and can differ between runs for strings).
- Floats as keys: `0.1 + 0.2 != 0.3`, so a computed price may miss the key. Use `Decimal`, rounded ints (cents), or tolerances.

---

## A4. Comprehensions, iterators, generators, `yield from`

### 1. Definition

**Say it like this:** "An **iterable** is any object that can return an iterator. An **iterator** is an object that produces values one at a time through `__next__` and raises `StopIteration` when exhausted. A **generator** is a function containing `yield`; calling it returns an iterator whose execution **pauses at each `yield` and resumes on the next request**, keeping its local state, so values are computed lazily. **`yield from`** delegates iteration to a sub-generator."

### 2. Drill-down

- **Comprehension**: a compact way to build a list/dict/set from a loop. `[f(x) for x in xs if cond]`. Builds the whole result in memory.
- **Iterable**: anything you can loop over (`__iter__`). **Iterator**: the object that actually produces items one at a time (`__next__`, raises `StopIteration` at the end). Iterators are **one-shot**.
- **Generator**: a function with `yield`. Calling it does not run it; it returns a generator object that runs up to the next `yield` each time you ask for a value. State (local variables, position) is kept between calls.
- **Generator expression**: `(f(x) for x in xs)` - lazy comprehension.
- **`yield from sub`**: delegate to a sub-generator; it forwards values, `send()`, `throw()`, and captures the sub-generator's `return` value.

**Analogy: a buffet vs. a waiter.** A list comprehension cooks every dish and lays it all out at once (needs a big table = memory). A generator is a waiter who brings the next dish only when you ask (constant memory, and you can stop early).

Why it matters at FactSet: a 10-K can be hundreds of pages, a transcript corpus can be millions of lines. Generators let you stream -> filter -> chunk -> embed without ever holding the whole corpus in memory.


#### Key terms

| Term | Definition |
|---|---|
| Iterator protocol | `iter(x)` calls `x.__iter__()`; `next(it)` calls `it.__next__()`; `StopIteration` ends the loop. |
| Lazy evaluation | Computing a value only when it is requested. |
| Generator function | A `def` containing `yield`; calling it returns a generator object without running the body. |
| Generator object | An iterator that wraps a suspended **frame** (local variables + instruction pointer). |
| Generator expression | `(expr for x in it if cond)` - an anonymous lazy generator. |
| `send(v)` / `throw(e)` / `close()` | Resume with a value / raise an exception at the `yield` / raise `GeneratorExit` at the `yield`. |
| `yield from sub` | Run `sub` to completion, passing values and `send/throw` through, and evaluate to its `return` value. |
| Comprehension | Eager construction of a list/set/dict from an iterable. |

#### How a `for` loop works internally

```
for x in obj:            is roughly        it = iter(obj)
    body(x)                                while True:
                                               try:  x = next(it)
                                               except StopIteration: break
                                               body(x)
```

Generator lifecycle (see `inspect.getgeneratorstate`): **CREATED** (called, not started) -> **RUNNING** (inside `next`) -> **SUSPENDED** (paused at a `yield`) -> ... -> **CLOSED** (returned, raised, or `close()`d). A generator's frame lives on the heap, which is why it can be paused and resumed - the same mechanism that `async def` coroutines are built on.

#### Comparisons

| | List comprehension | Generator expression | Generator function | Class with `__iter__/__next__` |
|---|---|---|---|---|
| Evaluation | Eager | Lazy | Lazy | Lazy |
| Memory | O(n) | O(1) | O(1) + your state | O(1) + your state |
| Re-iterable? | Yes | No (one-shot) | No (call again for a new one) | Depends on design |
| `len()`, indexing | Yes | No | No | If you implement it |
| Best for | Small/medium results you reuse | One pass into `sum`, `max`, `join` | Multi-step streaming logic, pipelines | Complex stateful iteration, reusable iterables |

**When to use generators:** large files, paginated APIs (yield each page), streaming LLM tokens, ETL pipelines, infinite sequences. **When not:** you need random access, `len`, multiple passes, or the data is small (a list is simpler and often faster). **Advantages:** constant memory, early exit, composable pipelines. **Limitations:** one-shot, harder to debug, exceptions surface lazily, slightly slower per item than a list comprehension for small data.

### 3. Theoretical example

**Worked example: tracing a lazy 10-K pipeline item by item.**
Pipeline: `chunks = chunk_words(risk_factor_section(read_lines(path)), size=4)`. File lines:
`1:"ITEM 1. BUSINESS"`, `2:"ITEM 1A. RISK FACTORS"`, `3:"Supply chain risk in Asia"`, `4:"ITEM 1B. UNRESOLVED"`.

```
next(chunks)
 └─ chunk_words needs a line ─► next(section)
     └─ section needs a line ─► next(read_lines)
         read_lines reads line 1 ─► yields "ITEM 1. BUSINESS"
     section: not inside, skip ─► next(read_lines)
         read_lines reads line 2 ─► yields "ITEM 1A. RISK FACTORS"
     section: sets inside=True ─► yields line 2
 chunk_words: buffer = [ITEM, 1A., RISK, FACTORS] (4 words = size)
 ─► yields "ITEM 1A. RISK FACTORS"            <- first chunk delivered

next(chunks) again
 └─ section ─► read_lines line 3 ─► section yields it (inside)
 chunk_words: buffer = [Supply, chain, risk, in, Asia] ─► yields "Supply chain risk in"
 ...
```

Key observations: (1) at any moment only **one line plus a small buffer** is in memory, whether the 10-K is 1 MB or 1 GB; (2) nothing happens until the consumer asks; (3) if the consumer stops after the first chunk, lines 3-4 are never read.

**Generator state trace:**
```
g = averager()     # CREATED - body has not run
next(g)            # RUNNING -> reaches `x = yield avg` -> SUSPENDED, yields None
g.send(10)         # resumes: x = 10, total=10, n=1, avg=10.0 -> loops -> yields 10.0
g.send(20)         # x = 20, avg = 15.0 -> yields 15.0
g.close()          # GeneratorExit raised at the yield -> CLOSED
```

**Analogy:** buffet vs waiter (see Drill-down) - or a Netflix stream vs downloading the whole film first.

### 4. Code

```python
from collections.abc import Iterable, Iterator
from itertools import islice

def read_lines(path: str) -> Iterator[str]:
    with open(path, encoding="utf-8") as f:
        for line in f:                       # file objects are lazy iterators
            yield line.rstrip("\n")

def risk_factor_section(lines: Iterable[str]) -> Iterator[str]:
    """Yield only lines between 'Item 1A' and 'Item 1B' of a 10-K."""
    inside = False
    for line in lines:
        head = line.strip().upper()
        if head.startswith("ITEM 1A"):
            inside = True
        elif head.startswith("ITEM 1B"):
            inside = False
        if inside:
            yield line

def chunk_words(lines: Iterable[str], size: int = 200) -> Iterator[str]:
    buf: list[str] = []
    for line in lines:
        buf.extend(line.split())
        while len(buf) >= size:
            yield " ".join(buf[:size])
            buf = buf[size:]
    if buf:
        yield " ".join(buf)

# Pipeline is lazy: nothing is read until we pull from it
# chunks = chunk_words(risk_factor_section(read_lines("aapl_10k.txt")))
# first_three = list(islice(chunks, 3))

def flatten(items):
    for x in items:
        if isinstance(x, (list, tuple)):
            yield from flatten(x)            # delegate recursion
        else:
            yield x

print(list(flatten([1, [2, [3, 4]], (5,)])))  # [1, 2, 3, 4, 5]

def averager():
    """Coroutine-style generator: send values in, get running average out."""
    total, n, avg = 0.0, 0, None
    while True:
        x = yield avg
        total += x; n += 1; avg = total / n

g = averager(); next(g)                        # prime it
print(g.send(10), g.send(20))                  # 10.0 15.0

squares = {t: len(t) for t in ["AAPL", "GOOGL"]}   # dict comprehension
gen = (x * x for x in range(10**9))                 # no memory blow-up
print(next(gen), next(gen))                          # 0 1
```

### 5. Common traps and misconceptions

- **Iterators are exhausted after one pass.** `g = (x for x in xs); sum(g); sum(g)` - second sum is 0. Materialize with `list()` if you need two passes.
- **Generator body runs lazily**, so exceptions (e.g. file not found) appear on first `next()`, not when you call the function.
- **A `with open(...)` inside a generator** stays open until the generator is exhausted or closed. If a consumer stops early, call `gen.close()` or use `contextlib.closing`.
- **Comprehension variables do not leak** in Python 3 (they have their own scope); 3.12 inlined comprehensions (PEP 709) for speed but kept that behaviour.
- Nested comprehension order reads like nested for-loops: `[x for row in grid for x in row]`.
- Do not use a list comprehension just for side effects (`[print(x) for x in xs]`). Use a loop.

---

## A5. Functions: args/kwargs, scope, closures, two classic traps

### 1. Definition

**Say it like this:** "Functions in Python are **first-class objects**. Parameters can be positional, keyword, variadic (`*args` collects extra positionals into a tuple, `**kwargs` extra keywords into a dict), **positional-only** (before `/`) or **keyword-only** (after `*`). Names are resolved by the **LEGB rule**. A **closure** is a function that keeps references to variables of the enclosing scope in which it was defined, even after that scope has returned."

### 2. Drill-down

- `*args` collects extra positional arguments into a **tuple**; `**kwargs` collects extra keyword arguments into a **dict**. At a call site, `*` and `**` do the reverse (unpack).
- `/` in a signature marks **positional-only** params (before it); `*` marks **keyword-only** params (after it). Keyword-only args are great for flags: `fetch(ticker, *, timeout=5)`.
- **Scope rule LEGB**: Local -> Enclosing function -> Global (module) -> Built-in. `global` / `nonlocal` let you rebind an outer name.
- A **closure** is an inner function that remembers variables from the enclosing function after that function has returned.

**Analogy: a closure is a backpack.** When the inner function leaves home, it packs references to the variables it needs from the outer function. It carries *references* to the variables, not snapshots of values - which is exactly the late-binding trap below.


#### Key terms

| Term | Definition |
|---|---|
| Parameter vs argument | Parameter = name in the definition; argument = value passed at the call. |
| First-class function | Functions can be stored, passed, and returned like any object. |
| Namespace | A mapping from names to objects (module globals, a function's locals, builtins). |
| Scope | The region of code where a name is visible. |
| LEGB | Lookup order: **L**ocal, **E**nclosing function, **G**lobal (module), **B**uilt-in. |
| Free variable | A name used in a function but defined in an enclosing function. |
| Cell object | The container CPython creates for a variable shared between an outer and inner function; the closure holds the cell, not the value. |
| `nonlocal` / `global` | Declare that assignment should rebind the enclosing / module-level name instead of creating a local. |
| Default argument | Value evaluated **once, when `def` executes**, stored in `func.__defaults__`. |
| Late binding | Free variables are looked up when the inner function **runs**, not when it is created. |

#### Parameter kinds

| Kind | Syntax | Passed as | Example use |
|---|---|---|---|
| Positional-only | `def f(a, /)` | Position only | Builtins-style APIs; freedom to rename params later |
| Positional-or-keyword | `def f(a)` | Either | Default |
| Variadic positional | `def f(*args)` | Extra positionals -> tuple | Wrappers, `max(*values)` |
| Keyword-only | `def f(*, timeout)` | Keyword only | Flags and options; prevents `fetch("AAPL", 5, True)` mystery calls |
| Variadic keyword | `def f(**kwargs)` | Extra keywords -> dict | Pass-through options |

How compile-time scoping works: the compiler decides per function whether a name is local **by looking for any assignment to it in the function body**. That is why `x += 1` without `global x` raises `UnboundLocalError` even if a global `x` exists - the name is local for the whole function.

#### Closure vs alternatives

| | Closure | Class with `__call__` | `functools.partial` |
|---|---|---|---|
| Holds state | Yes (cells) | Yes (attributes) | Fixed args only |
| Readability for complex state | Low | High | n/a |
| Introspectable / picklable | Hard / no | Yes / yes (if top-level) | Yes / yes if func picklable |
| Good for | Small factories, decorators | Stateful handlers, many methods | Pre-filling arguments, callbacks |

**Advantages of closures:** lightweight encapsulation, the basis of decorators and callbacks. **Limitations:** late binding surprises, cannot be pickled (so cannot be sent to a `ProcessPoolExecutor`), hidden state is harder to test.

### 3. Theoretical example

**Worked example 1: the late-binding trap, traced.**

```
handlers = [lambda: i for i in range(3)]

iteration 1: i = 0  -> lambda#1 created, holds a reference to the CELL "i"
iteration 2: i = 1  -> lambda#2 created, same cell "i"
iteration 3: i = 2  -> lambda#3 created, same cell "i"
loop ends: cell "i" contains 2

handlers[0]()  -> look up cell "i" now -> 2
handlers[1]()  -> 2
handlers[2]()  -> 2
```

Fix with `lambda i=i: i`: the default is evaluated **at creation**, so `__defaults__` is `(0,)`, `(1,)`, `(2,)` respectively - each lambda owns its value.

**Worked example 2: the mutable default, traced.**

```
def add_ticker_bad(t, bucket=[]):     # `def` runs once at import:
                                        #   list@0x30 = []  stored in add_ticker_bad.__defaults__
add_ticker_bad("AAPL")                  # bucket -> list@0x30 -> ["AAPL"]
add_ticker_bad("MSFT")                  # bucket -> list@0x30 again -> ["AAPL", "MSFT"]
add_ticker_bad.__defaults__             # (['AAPL', 'MSFT'],)  <- the evidence
```

In a FastAPI service this means one user's tickers leak into another user's response.

**Worked example 3: argument binding.** `fetch("AAPL", "close", "volume", source="backup", adjusted=True)` against `def fetch(ticker, /, *fields, source="primary", **opts)`:
1. `"AAPL"` -> `ticker` (positional-only slot).
2. Remaining positionals `"close", "volume"` -> `fields` tuple.
3. `source="backup"` matches a named keyword-only parameter.
4. `adjusted=True` matches nothing -> goes into `opts` dict.

**Analogy:** the closure backpack (see Drill-down) holds a *walkie-talkie to the variable*, not a photo of its value.

### 4. Code

```python
def fetch(ticker: str, /, *fields: str, source: str = "primary", **opts) -> dict:
    return {"ticker": ticker, "fields": fields, "source": source, "opts": opts}

print(fetch("AAPL", "close", "volume", source="backup", adjusted=True))
# {'ticker': 'AAPL', 'fields': ('close', 'volume'), 'source': 'backup', 'opts': {'adjusted': True}}

params = {"source": "backup", "adjusted": False}
fetch("MSFT", *["open"], **params)              # unpacking at the call site

# Closure with state
def make_counter():
    count = 0
    def inc() -> int:
        nonlocal count                           # without this: UnboundLocalError
        count += 1
        return count
    return inc

c = make_counter(); c(); print(c())              # 2

# TRAP 1: mutable default argument (evaluated ONCE, at def time)
def add_ticker_bad(t, bucket=[]):
    bucket.append(t); return bucket
add_ticker_bad("AAPL"); print(add_ticker_bad("MSFT"))   # ['AAPL', 'MSFT'] - shared!

def add_ticker(t, bucket: list[str] | None = None) -> list[str]:
    if bucket is None:
        bucket = []
    bucket.append(t); return bucket

# TRAP 2: late-binding closures (variable looked up when CALLED, not when defined)
handlers = [lambda: i for i in range(3)]
print([h() for h in handlers])                   # [2, 2, 2]
handlers = [lambda i=i: i for i in range(3)]     # fix 1: default arg binds now
print([h() for h in handlers])                   # [0, 1, 2]
from functools import partial
handlers = [partial(lambda i: i, i) for i in range(3)]   # fix 2: partial
```

### 5. Common traps and misconceptions

- Mutable defaults (`[]`, `{}`, `set()`, also `datetime.now()` as a default - evaluated once at import).
- Late binding in loops creating callbacks, lambdas, or tasks (`loop.call_later(1, lambda: process(t))` in a loop processes the last `t` every time).
- Assigning to a global inside a function without `global` makes it local for the *whole* function -> `UnboundLocalError` on an earlier read.
- `**kwargs` swallowing typos silently (`timout=5`). Prefer explicit keyword-only params in public APIs.

---

## A6. Decorators

### 1. Definition

**Say it like this:** "A **decorator** is a callable that takes a function or class and returns a replacement - usually a **wrapper** that adds behaviour before or after the original call. The `@decorator` syntax is shorthand for `f = decorator(f)`, applied **once, at definition time**. A decorator that takes arguments is a **decorator factory**: a function that returns the decorator."

### 2. Drill-down

A decorator is a function that takes a function and returns a new function that usually wraps the original with extra behaviour (timing, logging, retry, caching, auth). `@deco` above `def f` is just `f = deco(f)`.

**Analogy: gift wrapping.** The gift (your function) is unchanged; the wrapping adds a layer that runs before and after you open it. A decorator *with arguments* is a wrapping-paper factory: `@retry(times=3)` first builds the wrapper, then wraps the function. That is why it has three levels of functions.

Always use **`functools.wraps`**, which copies `__name__`, `__qualname__`, `__doc__`, `__module__`, `__dict__` and sets `__wrapped__`. Without it, logs, FastAPI dependency inspection, pytest, and tracing all see the name `wrapper`.


#### Key terms

| Term | Definition |
|---|---|
| Higher-order function | A function that takes or returns functions. Decorators are higher-order functions. |
| Wrapper | The inner function that replaces the original and calls it. |
| Decorator factory | `@retry(times=3)`: `retry(3)` runs first and returns the real decorator. |
| `functools.wraps` | Copies `__name__`, `__qualname__`, `__doc__`, `__module__`, `__dict__` and sets `__wrapped__` on the wrapper. |
| Definition time vs call time | Decorator body runs once at import; the wrapper body runs on every call. |
| Class decorator | Takes a class, returns a (modified) class - `@dataclass` is one. |
| Stateful decorator | Keeps data across calls (counter, cache) - via closure variables or a class with `__call__`. |

#### Types and built-ins to name

- **Without args** (`@timed`), **with args** (`@retry(times=3)`), **class-based** (`CountCalls`), **class decorators** (`@dataclass`, `@total_ordering`), **method decorators** (`@property`, `@classmethod`, `@staticmethod`, `@cached_property`, `@abstractmethod`).
- From `functools`: `wraps`, `lru_cache`, `cache`, `cached_property`, `singledispatch` (overloading by argument type), `total_ordering`.
- From frameworks: FastAPI `@app.get`, pytest `@pytest.fixture`, tenacity `@retry`, `@contextmanager`.

#### Comparisons

| | Decorator | Context manager | Middleware (FastAPI) | Inheritance / override |
|---|---|---|---|---|
| Scope | One function (every call) | One block of code | Every HTTP request | A class hierarchy |
| Typical use | Retry, cache, timing, auth on an endpoint | Resource lifetime, transaction | Request IDs, CORS, global logging | Changing behaviour of a type |
| Visible at call site? | No (at definition) | Yes (`with`) | No | No |

**When to use:** cross-cutting concerns repeated on many functions (retry, metrics, tracing, caching, validation). **When not:** one-off logic (just write it inline), or behaviour that callers must see and control (a context manager or explicit call is clearer). **Advantages:** DRY, separation of concerns, declarative. **Limitations:** hides control flow, can break signatures/introspection without `wraps`, stacking order matters, sync wrappers break async functions.

### 3. Theoretical example

**Worked example 1: what Python does with stacked decorators.**

```python
@a
@b
def f(): ...
```

```
DEFINITION TIME (once, at import)          CALL TIME (every f())
1. create function object f                 wrapper_a: "before a"
2. tmp = b(f)      -> wrapper_b                 wrapper_b: "before b"
3. f   = a(tmp)    -> wrapper_a                     original f runs
   name "f" now refers to wrapper_a             wrapper_b: "after b"
                                            wrapper_a: "after a"
```
An onion: `b` is the inner layer (applied first), `a` the outer layer (runs first). So `@app.get(...)` must be the **outermost** decorator, because FastAPI must register the fully wrapped function.

**Worked example 2: the three layers of a decorator factory.**

```
@retry(times=3)                 layer 1: retry(times=3)     -> returns `decorator` (remembers times=3)
def call_llm(doc): ...          layer 2: decorator(call_llm) -> returns `wrapper`  (remembers fn)
                                layer 3: wrapper(doc)        -> runs on every call, loops up to 3 times
```

**Worked example 3: why a sync wrapper breaks an async function.** `wrapper` calls `fn(*args)` -> for an `async def`, that returns a **coroutine object** instantly (no I/O yet). The `try/except` around it sees no error, the timer measures ~0 ms, and the real exception is raised later when the caller awaits - outside the retry loop. An `async def awrapper` that does `await fn(...)` fixes it.

**Analogy:** gift wrapping (see Drill-down) - and stacked decorators are nested boxes; the outermost box is opened first.

### 4. Code

```python
import asyncio
import functools
import inspect
import time
from collections.abc import Callable
from typing import ParamSpec, TypeVar

P = ParamSpec("P")
R = TypeVar("R")

def timed(fn: Callable[P, R]) -> Callable[P, R]:
    """Simple decorator (no args). Works for sync functions."""
    @functools.wraps(fn)
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
        t0 = time.perf_counter()
        try:
            return fn(*args, **kwargs)
        finally:
            print(f"{fn.__name__} took {time.perf_counter() - t0:.4f}s")
    return wrapper

def log_calls(level: str = "INFO"):
    """Decorator WITH args = a factory that returns a decorator. Handles sync and async."""
    def decorator(fn):
        if inspect.iscoroutinefunction(fn):
            @functools.wraps(fn)
            async def awrapper(*args, **kwargs):
                print(f"[{level}] -> {fn.__name__}{args}")
                return await fn(*args, **kwargs)
            return awrapper

        @functools.wraps(fn)
        def wrapper(*args, **kwargs):
            print(f"[{level}] -> {fn.__name__}{args}")
            return fn(*args, **kwargs)
        return wrapper
    return decorator

@timed
def parse_filing(text: str) -> int:
    return len(text.split())

@log_calls(level="DEBUG")
async def get_price(ticker: str) -> float:
    await asyncio.sleep(0.01)
    return 189.5

parse_filing("Item 1A. Risk Factors ...")
print(asyncio.run(get_price("AAPL")))
print(parse_filing.__name__, parse_filing.__wrapped__)   # parse_filing <function ...>

# Built-in caching decorators
@functools.lru_cache(maxsize=1024)       # bounded; @functools.cache is unbounded
def sector_for(ticker: str) -> str:
    return {"AAPL": "Tech"}.get(ticker, "Unknown")
print(sector_for("AAPL"), sector_for.cache_info())

# Class-based decorator (holds state)
class CountCalls:
    def __init__(self, fn):
        functools.update_wrapper(self, fn)
        self.fn, self.calls = fn, 0
    def __call__(self, *a, **kw):
        self.calls += 1
        return self.fn(*a, **kw)
```

Stacking order: `@a` over `@b` over `def f` means `f = a(b(f))`. `b` wraps first; `a` runs first at call time.

### 5. Common traps and misconceptions

- Forgetting `@functools.wraps`.
- Applying a sync wrapper to an `async def` function: the wrapper returns the coroutine without awaiting it, so timing/retry logic measures nothing and exceptions escape the retry. Detect with `inspect.iscoroutinefunction` and write an async wrapper.
- `lru_cache` on a method caches `self` too (keeps instances alive, shared across instances). Use `functools.cached_property` for per-instance values, or a module-level cache keyed by an ID.
- `lru_cache` arguments must be hashable (no lists/dicts).
- `lru_cache` on an `async def` caches the coroutine object, which can only be awaited once. Use an async-aware cache (e.g. `async-lru`, or cache the result yourself).
- Decorators run at import time. Heavy work in the outer layer slows imports.

---

## A7. Context managers

### 1. Definition

**Say it like this:** "A **context manager** is an object that defines a runtime context for a `with` statement through `__enter__` and `__exit__` (or `__aenter__` / `__aexit__` for `async with`). It guarantees that setup runs before the block and **teardown runs after it, whether the block finishes normally or raises**. If `__exit__` returns a truthy value, the exception is suppressed."

### 2. Drill-down

A context manager guarantees **setup and teardown** around a block: `with resource as r: ...`. `__enter__` runs on entry; `__exit__(exc_type, exc, tb)` always runs on exit, even if an exception happened. If `__exit__` returns `True`, the exception is suppressed.

**Analogy: a hotel key card.** Checking in (`__enter__`) gives you the room; checking out (`__exit__`) happens no matter how your stay went, and housekeeping cleans the room either way.

Use it for files, DB connections and transactions, locks, HTTP clients, temporary env changes, timers, tracing spans. Async versions use `async with` and `__aenter__` / `__aexit__`.


#### Key terms

| Term | Definition |
|---|---|
| `with` statement | Syntax that calls `__enter__`, runs the block, then always calls `__exit__`. |
| `__enter__` return value | What gets bound to the `as` target (often `self`, sometimes a different resource). |
| `__exit__(exc_type, exc, tb)` | Receives exception info (or three `None`s); truthy return = suppress the exception. |
| `@contextmanager` | Turns a generator into a context manager: code before `yield` = enter, after = exit. |
| `@asynccontextmanager` | Same for `async with`. |
| `ExitStack` / `AsyncExitStack` | Manages a dynamic number of context managers; unwinds them in reverse order. |
| `suppress`, `nullcontext`, `closing`, `chdir` (3.11) | Small ready-made context managers in `contextlib`. |
| Reentrant / reusable | Can be entered again while already active (`RLock`) / entered again after exit. Most are neither. |

#### What `with` does internally (PEP 343 desugaring)

```
mgr = EXPR
value = type(mgr).__enter__(mgr)
try:
    TARGET = value
    BODY
except BaseException as e:
    if not type(mgr).__exit__(mgr, type(e), e, e.__traceback__):
        raise                       # not suppressed -> propagate
else:
    type(mgr).__exit__(mgr, None, None, None)
```

For a `@contextmanager` generator: `__enter__` runs the generator to its `yield`; `__exit__` either resumes it normally (no exception) or **throws the exception into it at the `yield`** - which is why the `yield` must be inside `try/finally` for cleanup to happen.

#### Comparisons

| | `with` + context manager | `try/finally` | Decorator | `__del__` |
|---|---|---|---|---|
| Cleanup guaranteed | Yes | Yes | Yes (whole function) | No (timing undefined) |
| Reusable | Yes | No (copy-paste) | Yes | n/a |
| Granularity | Any block | Any block | Whole function | Object lifetime |
| Best for | Resources: files, connections, locks, transactions, spans | One-off cleanup | Function-wide setup | Avoid |

**Advantages:** no forgotten cleanup, exception-safe, intent is visible in code. **Limitations:** one more abstraction; generator-based ones are single-use; suppression can hide bugs.

### 3. Theoretical example

**Worked example: tracing `db_transaction` in both outcomes.**

```
Case 1 - body succeeds              Case 2 - body raises ValueError
--------------------------------    ---------------------------------------------
__enter__: run generator to yield   __enter__: run generator to yield
  print "BEGIN on prices_db"          print "BEGIN on prices_db"
  yield "prices_db" -> bound to `as`  yield "prices_db"
BODY runs, no error                 BODY raises ValueError
__exit__(None, None, None)          __exit__(ValueError, err, tb)
  resume generator after yield        gen.throw(err) at the yield
  `else:` branch -> "COMMIT"          `except Exception:` -> "ROLLBACK", re-raise
  `finally:` -> "release connection"  `finally:` -> "release connection"
  generator ends -> exit returns       exception propagates out of the with-block
```

Notice in Case 2 that the connection is still released - that is the whole point.

**Nested managers unwind in reverse (LIFO):**
```
with lock:                 1. enter lock            6. exit lock     (last)
    with client:           2. enter client          5. exit client
        with span:         3. enter span            4. exit span     (first)
            body()
```
`ExitStack` follows the same last-in, first-out rule, so a span always closes before the client it used, and the lock is released last.

**Analogy:** hotel key card (see Drill-down) - checkout happens even if you leave in an ambulance.

### 4. Code

```python
import asyncio
import time
from contextlib import ExitStack, asynccontextmanager, contextmanager, suppress

class Timer:
    def __enter__(self):
        self.t0 = time.perf_counter()
        return self
    def __exit__(self, exc_type, exc, tb):
        self.elapsed = time.perf_counter() - self.t0
        return False                       # do not swallow exceptions

with Timer() as t:
    sum(range(1_000_000))
print(f"{t.elapsed:.4f}s")

@contextmanager
def db_transaction(conn_name: str):
    print(f"BEGIN on {conn_name}")
    try:
        yield conn_name                    # body of the with-block runs here
    except Exception:
        print("ROLLBACK"); raise
    else:
        print("COMMIT")
    finally:
        print("release connection")

with db_transaction("prices_db"):
    pass                                   # BEGIN, COMMIT, release

@asynccontextmanager
async def llm_client():
    client = {"open": True}                # stand-in for httpx.AsyncClient()
    try:
        yield client
    finally:
        client["open"] = False             # await client.aclose() in real code

async def main():
    async with llm_client() as c:
        print(c)
asyncio.run(main())

with suppress(FileNotFoundError):          # explicit "ignore this one error"
    open("missing.txt")

# Open a dynamic number of resources safely
paths: list[str] = []
with ExitStack() as stack:
    files = [stack.enter_context(open(p)) for p in paths]
```

### 5. Common traps and misconceptions

- In a `@contextmanager` generator, forgetting `try/finally` around `yield`: an exception in the body is thrown in at the `yield`, so cleanup code after `yield` is skipped.
- Returning a truthy value from `__exit__` by accident swallows every exception.
- Using `with` on an async resource (needs `async with`).
- Creating a new HTTP client per request instead of one long-lived client in an app-level context (FastAPI lifespan). See B16.

---

## A8. OOP: dunder methods, MRO, dataclasses, slots, ABCs, Protocols

### 1. Definition

**Say it like this:** "Python's object model is class-based: a **class** is itself an object that creates instances and defines their behaviour through methods, and **special (dunder) methods** let instances hook into syntax such as `len()`, `==`, `for` and `with`. Attribute lookup follows the **method resolution order (MRO)**, computed with **C3 linearization**, and `super()` delegates to the next class in that order."

Sub-definitions he should be able to say word for word:
- **Dataclass:** "a class decorator that generates `__init__`, `__repr__` and `__eq__` (optionally ordering, hashing and slots) from annotated fields."
- **`__slots__`:** "a class attribute declaring a fixed set of instance attributes, so instances store them in a compact array instead of a per-instance `__dict__`."
- **ABC:** "an abstract base class that cannot be instantiated until subclasses implement its abstract methods - nominal typing."
- **Protocol:** "a type describing required methods and attributes; any class that has them matches, without inheriting - structural typing."

### 2. Drill-down

- **Dunder (magic) methods** let your objects plug into Python syntax: `__repr__`/`__str__` (printing), `__eq__`/`__lt__`/`__hash__` (comparison, dict keys), `__len__`/`__getitem__`/`__iter__`/`__contains__` (container behaviour), `__call__` (callable objects), `__enter__`/`__exit__` (with), `__add__` (operators).
- **MRO (method resolution order)**: the order Python searches classes for a method in multiple inheritance. CPython uses **C3 linearization**; see it with `Cls.__mro__`. `super()` means "next class in the MRO", not "my parent", which is what makes cooperative multiple inheritance (mixins) work.
- **`@dataclass`**: generates `__init__`, `__repr__`, `__eq__` (and optionally ordering, hashing, `__slots__`) from type-annotated fields.
- **`__slots__`**: declares fixed attributes, removes the per-instance `__dict__`. Less memory, slightly faster attribute access, no dynamic attributes.
- **ABC (abstract base class)**: nominal typing. "You must inherit from me and implement these methods, or you cannot be instantiated."
- **Protocol**: structural typing ("duck typing for the type checker"). "Anything with these methods counts", no inheritance needed.
- `@property` (computed attribute), `@classmethod` (alternative constructors like `from_json`), `@staticmethod` (plain function namespaced in the class).

**Analogy: ABC vs Protocol.** An ABC is a job that requires a specific university degree (you must have the certificate = inherit). A Protocol is a job that only requires passing a skills test (if you can do it, you are in).


#### Key terms

| Term | Definition |
|---|---|
| Instance vs class attribute | Stored in the object's `__dict__` vs on the class, shared by all instances. |
| Bound method | A function looked up through an instance, with `self` pre-filled. |
| Dunder method | `__name__`-style hook the interpreter calls for built-in operations. |
| MRO | The linear order of classes searched for an attribute: `Cls.__mro__`. |
| C3 linearization | Algorithm guaranteeing children before parents and preserving the listed base order. |
| Mixin | A small class providing one capability, meant to be combined via multiple inheritance. |
| Composition | Building behaviour by holding other objects ("has-a") instead of inheriting ("is-a"). |
| Descriptor | Object with `__get__/__set__` on a class that controls attribute access (`property` is one). |
| Nominal vs structural typing | Compatibility by declared inheritance vs by having the right shape. |

#### Attribute lookup, step by step (`obj.x`)

1. Search `type(obj).__mro__` for `x`; if found and it is a **data descriptor** (defines `__set__`, e.g. `property`), call its `__get__`.
2. Else look in `obj.__dict__` (or the slot).
3. Else if found in step 1 as a non-data descriptor (a function -> bound method) or plain class attribute, return that.
4. Else call `__getattr__` if defined, else raise `AttributeError`.

#### Comparison: ways to define a data-holding class

| | Plain class | `namedtuple` / `NamedTuple` | `@dataclass` | Pydantic `BaseModel` | `attrs` |
|---|---|---|---|---|---|
| Boilerplate | High | Very low | Low | Low | Low |
| Mutable | Yes | No | Configurable | Yes (configurable) | Configurable |
| Runtime validation | Manual | No | No | **Yes** (and coercion, JSON schema) | Optional validators |
| Speed / memory | Baseline | Small (tuple) | Good (`slots=True` better) | Slower to construct (validation) | Good |
| Use for | Behaviour-heavy objects | Lightweight immutable records | Internal value objects | API/LLM/config boundaries | Libraries wanting more control |

#### Comparison: ABC vs Protocol vs plain duck typing

| | ABC | Protocol | Duck typing |
|---|---|---|---|
| Must inherit? | Yes | No | No |
| Checked when? | At instantiation (missing methods -> `TypeError`) | By the static type checker (or shallow `isinstance` with `@runtime_checkable`) | Only when the method is called |
| Good for | Frameworks with shared base behaviour | Pluggable dependencies (LLM client, embedder, vector store) | Small scripts |

**Inheritance vs composition:** inheritance is "is-a" and couples you to the parent's internals; composition is "has-a" and lets you swap parts (an `Summarizer` that *has* an `LLMClient` you can fake in tests). Prefer composition; use inheritance for genuine type hierarchies and mixins.

**Advantages / limitations of `__slots__`:** less memory and faster attribute access for millions of objects; but no dynamic attributes, no `__dict__`, careful with multiple inheritance, and `__weakref__` must be added explicitly.

### 3. Theoretical example

**Worked example 1: computing the MRO by hand (C3) for `class Service(LoggingMixin, MetricsMixin)`.**

```
L[Base]         = [Base, object]
L[LoggingMixin] = [LoggingMixin, Base, object]
L[MetricsMixin] = [MetricsMixin, Base, object]

L[Service] = [Service] + merge( [LoggingMixin, Base, object],
                                [MetricsMixin, Base, object],
                                [LoggingMixin, MetricsMixin] )      <- the bases list

merge rule: take the first head that does NOT appear in the tail of any other list.
 1. head LoggingMixin - not in any tail -> take it
 2. head Base - appears in the TAIL of [MetricsMixin, Base, object] -> skip for now
    next head MetricsMixin - ok -> take it
 3. Base - now ok -> take it
 4. object -> take it
Result: Service -> LoggingMixin -> MetricsMixin -> Base -> object
```

Then `Service().setup()` runs: `LoggingMixin.setup` prints "Logging", calls `super().setup()` = **next in the MRO of the instance**, which is `MetricsMixin` (not `Base`!), which prints "Metrics" and calls `super()` -> `Base`. That is cooperative multiple inheritance.

**Worked example 2: why `__eq__` kills hashing.** You define `Quote.__eq__` comparing `ticker, price`. Python sets `__hash__ = None`, because the inherited `object.__hash__` is identity-based: two equal quotes would hash differently and break the dict rule "equal keys -> equal hashes". `@dataclass(frozen=True)` regenerates a matching `__hash__` from the same fields.

**Worked example 3: why slots save memory.** Without slots each `Tick(ticker, price, ts)` instance carries a pointer to its own attribute dictionary; with slots the three values sit at fixed offsets inside the instance, like columns in a struct. For 10 million ticks the difference is hundreds of MB (measure with `tracemalloc`; numbers vary by version - verify).

**Analogy:** ABC = degree certificate required; Protocol = pass the skills test (see Drill-down).

### 4. Code

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass, field
from typing import Protocol, runtime_checkable

@dataclass(frozen=True, slots=True)        # immutable, hashable, no __dict__ (slots=: 3.10+)
class Quote:
    ticker: str
    price: float
    currency: str = "USD"

@dataclass(order=True)
class Filing:
    sort_key: tuple = field(init=False, repr=False)
    ticker: str
    form: str
    year: int
    sections: list[str] = field(default_factory=list)   # never `= []`

    def __post_init__(self):
        if self.form not in {"10-K", "10-Q", "8-K"}:
            raise ValueError(f"unknown form {self.form}")
        self.sort_key = (self.year, self.ticker)

q = Quote("AAPL", 189.5)
print(q, {q: "cached"}[Quote("AAPL", 189.5)])   # frozen+eq => hashable
print(sorted([Filing("MSFT", "10-K", 2025), Filing("AAPL", "10-K", 2024)])[0].ticker)  # AAPL

class Portfolio:
    def __init__(self, positions: dict[str, int]):
        self._positions = dict(positions)
    def __len__(self): return len(self._positions)
    def __getitem__(self, t): return self._positions[t]
    def __contains__(self, t): return t in self._positions
    def __iter__(self): return iter(self._positions)
    def __repr__(self): return f"Portfolio({self._positions!r})"

p = Portfolio({"AAPL": 10, "MSFT": 5})
print(len(p), "AAPL" in p, list(p))

# ABC: nominal
class DocumentParser(ABC):
    @abstractmethod
    def parse(self, raw: bytes) -> str: ...

class TenKParser(DocumentParser):
    def parse(self, raw: bytes) -> str:
        return raw.decode("utf-8", errors="replace")

# Protocol: structural
@runtime_checkable
class Embedder(Protocol):
    def embed(self, texts: list[str]) -> list[list[float]]: ...

class FakeEmbedder:                          # no inheritance
    def embed(self, texts): return [[float(len(t))] for t in texts]

def index_docs(e: Embedder, docs: list[str]): return e.embed(docs)
print(isinstance(FakeEmbedder(), Embedder))  # True (checks method names only)

# MRO and cooperative super()
class Base:
    def setup(self): print("Base")
class LoggingMixin(Base):
    def setup(self): print("Logging"); super().setup()
class MetricsMixin(Base):
    def setup(self): print("Metrics"); super().setup()
class Service(LoggingMixin, MetricsMixin):
    pass
Service().setup()                            # Logging, Metrics, Base
print([c.__name__ for c in Service.__mro__]) # Service, LoggingMixin, MetricsMixin, Base, object
```

Dataclass vs Pydantic: dataclasses do **no runtime validation**; Pydantic (v2, Rust core) validates and coerces at runtime, so use Pydantic at the boundaries (API requests, LLM JSON output, config) and dataclasses for internal value objects.

### 5. Common traps and misconceptions

- Defining `__eq__` and losing hashability (see A3). `@dataclass(eq=True)` without `frozen=True` also sets `__hash__ = None`.
- `field(default_factory=list)` vs `= []` (dataclasses raise `ValueError` for a mutable default list, dict, or set - which is the trap protecting you).
- `__slots__` and multiple inheritance with slotted bases conflicts; also no `__weakref__` unless you add it (3.11+ dataclass has `weakref_slot=True`).
- `runtime_checkable` Protocol `isinstance` checks only that the attributes exist, not their signatures.
- `__repr__` should be unambiguous (for developers); `__str__` is for users. If you only write one, write `__repr__`.
- Deep inheritance hierarchies. Prefer composition and Protocols.

---

## A9. Typing

### 1. Definition

**Say it like this:** "**Type hints** (PEP 484) are optional annotations that declare the expected types of variables, parameters and return values. The interpreter **does not enforce them at runtime**; static checkers such as mypy and pyright verify them before the code runs, and libraries like Pydantic and FastAPI read them at runtime to validate data and generate schemas. Python's typing is **gradual**: typed and untyped code can mix."

### 2. Drill-down

Type hints are **documentation the computer can check**. Python does **not** enforce them at runtime; a static checker (mypy, pyright) does, and libraries like Pydantic and FastAPI *read* them at runtime to validate data and build schemas.

**Analogy: labels on storage boxes.** The label "FRAGILE - glasses" does not stop anyone from putting a hammer in the box. A checker (mypy) is the warehouse inspector who reads labels and contents before shipping. Pydantic is the inspector who actually opens every incoming box.

The vocabulary interviewers expect:
- Built-in generics: `list[str]`, `dict[str, float]`, `tuple[int, ...]`, `X | None` (3.10+).
- **Generics** with the new syntax (PEP 695, 3.12+): `def first[T](xs: list[T]) -> T`, `class Cache[K, V]: ...`, `type Price = float`. Older code uses `TypeVar("T")`. 3.13 added type-parameter defaults (PEP 696).
- **`TypedDict`**: a dict with a known set of keys (great for JSON payloads, LLM tool arguments). `Required`/`NotRequired` (3.11), `ReadOnly` (3.13).
- **`Literal["10-K", "10-Q"]`**: only these exact values.
- **`Annotated[T, metadata]`**: attach extra info without changing the type. FastAPI/Pydantic use it: `Annotated[int, Field(gt=0)]`, `Annotated[Session, Depends(get_db)]`.
- **`Protocol`** (structural), **`Callable[[int], str]`**, **`ParamSpec`** (typing decorators that keep the signature), **`@overload`**, **`Final`**, **`Self`** (3.11), **`@override`** (3.12), **`TypeIs`** (3.13, better than `TypeGuard` for narrowing), `@warnings.deprecated` (3.13).
- 3.14: annotations are evaluated lazily by default (PEP 649/749, `annotationlib`), so forward references mostly no longer need quotes or `from __future__ import annotations` (verify behaviour for your tooling).


#### Key terms

| Term | Definition |
|---|---|
| Annotation | The `: T` / `-> T` syntax; stored in `__annotations__`. |
| Static type checker | Tool (mypy, pyright) that analyzes code without running it. |
| Gradual typing | Unannotated or `Any` parts are not checked; you can add types incrementally. |
| `Any` vs `object` | `Any` disables checking; `object` accepts anything but allows only operations valid on every object. |
| Generic | A class or function parameterized by a type variable (`list[T]`). |
| Type variable | Placeholder type (`T`) bound consistently within one call / instance. |
| Variance | How `Box[Sub]` relates to `Box[Base]`: invariant (unrelated), covariant (`Sub` box is a `Base` box - safe for read-only), contravariant (reverse - for consumers like callables' parameters). |
| Type narrowing | The checker refines a union after an `isinstance`, `is None` or `TypeIs` check. |
| `TypedDict` | Type for dicts with fixed string keys and per-key value types. |
| `Literal` | Type allowing only specific constant values. |
| `Annotated[T, x]` | Type `T` plus metadata `x` that tools may interpret. |
| `Protocol` | Structural interface (A8). |
| `ParamSpec` | Captures a callable's whole parameter list - for typing decorators. |
| `@overload` | Multiple signatures for one function (return type depends on argument types). |

#### Comparisons

| | Static checking (mypy/pyright) | Runtime validation (Pydantic) |
|---|---|---|
| When | Before running (CI, editor) | Every time data enters the system |
| Catches | Programming mistakes in *your* code | Bad data from *outside* (requests, LLM JSON, files) |
| Cost | Zero at runtime | CPU per validation |
| Use | Everywhere | Boundaries |

| | `TypedDict` | `NamedTuple` | `@dataclass` | Pydantic model |
|---|---|---|---|---|
| Runtime type | plain `dict` | tuple | class | class |
| Validation | No | No | No | Yes |
| JSON-friendly | Already a dict | Needs conversion | `asdict` | `model_dump_json`, JSON Schema |
| Good for | Typing existing JSON/kwargs, LLM tool args | Small immutable records | Internal objects | External input/output, LLM structured output |

**When to type heavily:** shared libraries, service boundaries, data models, anything with many contributors. **When to be light:** notebooks and throwaway scripts. **Advantages:** catches bugs early, documents intent, powers IDE autocomplete and FastAPI/Pydantic. **Limitations:** no runtime guarantee, can get verbose for highly dynamic code, `Any` leaks hide problems.

### 3. Theoretical example

**Worked example 1: type narrowing, line by line.**

```python
def mid_price(bid: float | None, ask: float | None) -> float:
    if bid is None or ask is None:      # checker: inside this branch, one of them is None
        raise ValueError("missing quote")
    return (bid + ask) / 2              # checker: both narrowed to float here -> OK
```
Without the check, mypy reports `Unsupported operand types for + ("float" and "None")` before the code ever runs.

**Worked example 2: why `list` is invariant.** Suppose the checker allowed passing `list[bool]` where `list[int]` is expected:
```
flags: list[bool] = [True, False]
def add_count(xs: list[int]) -> None: xs.append(5)    # legal for list[int]
add_count(flags)                                       # if allowed...
flags is now [True, False, 5]  -> no longer a list[bool]  -> type lie
```
A function taking `Sequence[int]` cannot append, so `Sequence` is safely **covariant** and accepts `list[bool]`.

**Worked example 3: how FastAPI uses `Annotated` at runtime.**
```
startup:  FastAPI inspects `def search(limit: Annotated[int, Query(gt=0, le=100)] = 10)`
          -> builds a Pydantic validator: int, > 0, <= 100, default 10
          -> adds it to the OpenAPI schema
request:  GET /search?limit=abc -> validator fails -> automatic 422 with error details
          GET /search?limit=20  -> coerced to int 20 -> your function runs
```

**Analogy:** box labels and inspectors (see Drill-down).

### 4. Code

```python
from typing import Annotated, Literal, NotRequired, TypedDict
from pydantic import BaseModel, Field          # pip install pydantic

FormType = Literal["10-K", "10-Q", "8-K"]

class FilingMeta(TypedDict):
    ticker: str
    form: FormType
    fiscal_year: int
    url: NotRequired[str]

def first[T](xs: list[T]) -> T:                # PEP 695 (3.12+)
    return xs[0]

class LRU[K, V]:                               # generic class, 3.12+ syntax
    def __init__(self) -> None:
        self.data: dict[K, V] = {}

type TickerPrices = dict[str, list[float]]     # type alias statement (3.12+)

class SummaryRequest(BaseModel):
    ticker: Annotated[str, Field(min_length=1, max_length=10)]
    form: FormType
    max_words: Annotated[int, Field(gt=0, le=500)] = 150

meta: FilingMeta = {"ticker": "AAPL", "form": "10-K", "fiscal_year": 2025}
print(first(["AAPL", "MSFT"]))
print(SummaryRequest(ticker="AAPL", form="10-K"))
try:
    SummaryRequest(ticker="AAPL", form="20-F")     # runtime validation by Pydantic
except Exception as e:
    print(type(e).__name__)                         # ValidationError
```

### 5. Common traps and misconceptions

- Thinking hints are enforced: `def f(x: int)` happily accepts `"abc"` at runtime.
- `Optional[X]` means "X or None", not "optional argument". A parameter is optional only if it has a default.
- Mutable `TypedDict` vs Pydantic: `TypedDict` does no validation; use it for typing, Pydantic for validating untrusted input (including LLM JSON).
- `list[int]` is invariant: a `list[bool]` is not accepted where `list[int]` is expected by checkers. Use `Sequence[int]` for read-only params.
- `Any` silently turns checking off; prefer `object` when you mean "anything, but I will check".

---

## A10. Exceptions

### 1. Definition

**Say it like this:** "An **exception** is an object representing an error or exceptional condition. **Raising** it stops normal execution and **unwinds the call stack** frame by frame until a matching `except` clause handles it; if none does, the program terminates with a traceback. `finally` blocks run during unwinding. Since 3.11, an **`ExceptionGroup`** carries several exceptions at once and `except*` handles subsets of it."

### 2. Drill-down

Exceptions are Python's way to signal "this cannot continue normally". Structure: `try` (risky code) -> `except` (handle specific errors) -> `else` (runs only if no exception) -> `finally` (always runs).

**Analogy: a fire alarm system.** Each floor (`except` block) handles only the alarms it is trained for; others go up to the next floor. `finally` is the sprinkler maintenance that happens whether or not there was a fire.

Hierarchy that matters:
- `BaseException` -> `SystemExit`, `KeyboardInterrupt`, `GeneratorExit`, **`asyncio.CancelledError` (since 3.8)**, and `Exception`.
- `except Exception` therefore does **not** catch Ctrl-C, `sys.exit()` or task cancellation. That is deliberate.
- **Chaining**: `raise NewError(...) from err` sets `__cause__` (explicit); raising inside an `except` sets `__context__` (implicit). `from None` hides the context.
- **3.11: `ExceptionGroup` and `except*`**: several exceptions raised together (from `TaskGroup`, concurrent work). `except* ValueError` handles the `ValueError` subset; the rest keeps propagating. You cannot mix `except` and `except*` in the same `try`.
- **3.11: `err.add_note("...")`** adds context (e.g. which ticker) to an exception without wrapping it.
- Design a small **custom hierarchy**: `class DataProviderError(Exception)`, `class RateLimited(DataProviderError)`, `class NotFound(DataProviderError)` so callers can choose granularity and retry logic can say "retry only `RateLimited`/`Timeout`".


#### Key terms

| Term | Definition |
|---|---|
| Raise | Create and throw an exception (`raise ValueError("...")`). |
| Propagation / unwinding | Exiting frames one by one looking for a handler, running `finally` blocks on the way. |
| Handler | An `except` clause whose type matches (`isinstance`) the raised exception. |
| Traceback | Record of the frames the exception passed through (`__traceback__`). |
| Explicit chaining | `raise B from A` sets `B.__cause__ = A` ("direct cause"). |
| Implicit chaining | Raising inside `except` sets `__context__` ("during handling ... another exception occurred"). |
| `ExceptionGroup` | An exception containing a list of exceptions; nested groups allowed. |
| `except*` | Matches and handles the matching **subgroup**; unmatched parts keep propagating. |
| Notes | `err.add_note(text)` appends context shown in the traceback (3.11). |
| EAFP vs LBYL | "Easier to Ask Forgiveness than Permission" (try it, catch failure) vs "Look Before You Leap" (check first). |

#### Comparisons

| | EAFP (`try: d[k]`) | LBYL (`if k in d:`) |
|---|---|---|
| Pythonic? | Yes, the default idiom | Fine for cheap checks |
| Race-safe? | Yes (no gap between check and use) | No - file can vanish between `exists()` and `open()` |
| Cost | Cheap when the error is rare, expensive when frequent | Constant check cost |

| | `raise X` | `raise X from err` | `raise X from None` | bare `raise` |
|---|---|---|---|---|
| Effect | New exception; context attached implicitly | Explicit cause shown | Hides the original | Re-raises the current exception unchanged |

| | `except E` | `except* E` |
|---|---|---|
| Matches | One exception | Subgroup of an `ExceptionGroup` |
| Multiple clauses run? | Only the first match | **Every** matching clause runs on its part |
| Typical source | Normal code | `TaskGroup`, concurrent batches |

**Exceptions vs return codes:** exceptions cannot be silently ignored the way an unchecked return code can, and they separate the happy path from error handling; the cost is less visible control flow. Python has **no checked exceptions** (unlike Java), so document what you raise.

**Advantages:** clear error paths, rich context, automatic cleanup with `finally`/`with`. **Limitations:** overly broad handlers hide bugs; exceptions in background tasks/threads are lost unless you collect them.

### 3. Theoretical example

**Worked example 1: stack unwinding, frame by frame.** Call chain `main() -> load("ZZZZ") -> get_price("ZZZZ")`.

```
get_price: raise TickerNotFound("ZZZZ")
  - get_price has no try -> frame exits                         (unwind 1 frame)
load: inside `try:` -> check handlers top to bottom
  - except TickerNotFound -> MATCH -> log warning, `return None` is scheduled
  - finally: runs "done ZZZZ" (it runs even though we are returning)
  - load returns None
main: continues normally, prints None
```
If instead `get_price` raised `ConnectionError`, `load` matches the second handler and raises `DataProviderError(...) from err`; the traceback shows the `ConnectionError`, then *"The above exception was the direct cause of the following exception"*, then the `DataProviderError` - both stories preserved.

**Worked example 2: `except*` splitting a group.**
```
raised: ExceptionGroup("batch failures", [TickerNotFound, ValueError, TimeoutError])

except* TickerNotFound  -> receives group [TickerNotFound]      -> handled
except* ValueError      -> receives group [ValueError]          -> handled
(no clause for TimeoutError) -> ExceptionGroup([TimeoutError]) re-raised to the caller
```

**Worked example 3: why `except Exception` does not stop Ctrl-C.**
```
BaseException
 ├── KeyboardInterrupt      <- Ctrl-C
 ├── SystemExit             <- sys.exit()
 ├── asyncio.CancelledError <- task.cancel(), timeouts (since 3.8)
 └── Exception              <- everything you normally handle
      ├── ValueError, KeyError, OSError (ConnectionError, TimeoutError), ...
      └── ExceptionGroup
```
`except Exception` covers only the right-hand subtree, so shutdown signals pass through.

**Analogy:** fire alarm floors (see Drill-down).

### 4. Code

```python
import logging
logging.basicConfig(level=logging.INFO)
log = logging.getLogger("prices")

class DataProviderError(Exception): ...
class RateLimited(DataProviderError):
    def __init__(self, retry_after: float):
        super().__init__(f"rate limited, retry after {retry_after}s")
        self.retry_after = retry_after
class TickerNotFound(DataProviderError): ...

def get_price(ticker: str) -> float:
    if ticker == "ZZZZ":
        raise TickerNotFound(ticker)
    return 189.5

def load(ticker: str) -> float | None:
    try:
        price = get_price(ticker)
    except TickerNotFound:
        log.warning("unknown ticker %s", ticker)
        return None
    except (ConnectionError, TimeoutError) as err:
        raise DataProviderError(f"provider down for {ticker}") from err
    else:
        return price                         # only if no exception
    finally:
        log.debug("done %s", ticker)          # always

print(load("AAPL"), load("ZZZZ"))

# ExceptionGroup + except* (3.11+)
def run_batch():
    errors = []
    for t in ["AAPL", "ZZZZ", "BAD"]:
        try:
            if t == "BAD":
                raise ValueError("malformed ticker")
            get_price(t)
        except Exception as e:
            e.add_note(f"ticker={t}")
            errors.append(e)
    if errors:
        raise ExceptionGroup("batch failures", errors)

try:
    run_batch()
except* TickerNotFound as eg:
    print("not found:", [str(e) for e in eg.exceptions])
except* ValueError as eg:
    print("bad input:", [e.__notes__ for e in eg.exceptions])
```

### 5. Common traps and misconceptions

- Bare `except:` or `except BaseException:` - swallows Ctrl-C and cancellation, makes the service impossible to stop.
- `except Exception: pass` - silent data loss. At minimum `log.exception(...)` (logs the traceback).
- Catching too broadly around too much code. Keep `try` blocks small.
- Losing the original traceback: use `raise ... from err` or plain `raise` to re-raise.
- Using exceptions for normal control flow in hot loops (they are not free) - but "EAFP" (`try: d[k] except KeyError`) is idiomatic when the miss is rare.
- `return` inside `finally` swallows the exception (3.14 emits a `SyntaxWarning` for this, PEP 765 - verify).

---

## A11. Modules, packaging, environments

### 1. Definition

**Say it like this:** "A **module** is a Python file whose code is executed once on first import, creating a namespace that is cached in `sys.modules`; a **package** is a directory of modules. A **virtual environment** is an isolated Python environment with its own installed packages. **`pyproject.toml`** declares a project's metadata and dependencies, and a **lock file** records the exact resolved version of every direct and transitive dependency so installs are reproducible."

### 2. Drill-down

- A **module** is a `.py` file; a **package** is a directory of modules (with `__init__.py` for a regular package). `import x` runs the module **once** and caches it in `sys.modules`; later imports reuse it.
- Python finds modules via `sys.path` (script dir, `PYTHONPATH`, site-packages of the active environment).
- `if __name__ == "__main__":` runs code only when executed as a script, not when imported. It is **mandatory** for multiprocessing with `spawn` (B4).
- **Virtual environment**: an isolated folder with its own interpreter link and site-packages, so project A's `pandas 2.2` does not fight project B's `pandas 1.5`. `python -m venv .venv`.
- **`pyproject.toml`** (PEP 621) is the standard place for project metadata, dependencies and tool config (ruff, mypy, pytest).
- **Lock files** pin the full resolved dependency tree (transitive versions + hashes) for reproducible builds: `uv.lock`, `poetry.lock`, or `pip-tools`' `requirements.txt`.
- **uv** (Astral, Rust): very fast installer/resolver, manages Python versions too, `uv init`, `uv add httpx`, `uv sync`, `uv run pytest`, `uv lock`, `uvx ruff`. Becoming the default choice in 2025-26.
- **Poetry**: mature dependency + packaging tool, `poetry add`, `poetry install`, `poetry.lock`.
- Distributions: **wheel** (`.whl`, prebuilt, fast install) vs **sdist** (source). Use a **src layout** (`src/mypkg/`) to avoid accidentally importing the working copy instead of the installed package.

**Analogy: a venv is a separate kitchen per restaurant.** Each restaurant (project) stocks its own ingredients (packages) at the versions its recipes need. The lock file is the exact shopping receipt so the next cook buys identical items.


#### Key terms

| Term | Definition |
|---|---|
| Import system | Machinery that finds, loads and caches modules (`importlib`). |
| `sys.path` | Ordered list of directories searched for top-level modules. |
| `sys.modules` | Cache of already-imported modules (name -> module object). |
| Finder / loader | Finder locates a module spec; loader creates and executes the module. |
| Regular vs namespace package | With `__init__.py` vs without (can be split across directories). |
| Absolute vs relative import | `from factset.prices import x` vs `from .prices import x` (inside a package). |
| `__main__` | Name of the module run as the program (`python -m pkg` or a script). |
| site-packages | Directory where an environment's third-party packages live. |
| Wheel / sdist | Prebuilt installable archive / source archive that must be built. |
| Build backend | Tool that builds the wheel (hatchling, setuptools, poetry-core, uv_build). |
| Dependency resolution | Choosing one version of every package that satisfies all constraints. |
| Lock file | Fully resolved, pinned (often hashed) dependency set. |
| Editable install | `pip install -e .` / `uv` default: imports your working source directly. |

#### What `import prices` does, step by step

1. Look in `sys.modules`; if present, bind the cached module and stop (this is why a module's top-level code runs once).
2. Ask each finder on `sys.meta_path` to find `prices` along `sys.path`.
3. Create an empty module object and **insert it into `sys.modules` before executing it**.
4. Execute the module's code top to bottom inside that namespace.
5. Bind the name `prices` in the importer's namespace.

Step 3 explains circular imports: the second module sees a half-executed first module.

#### Comparison of tooling

| | pip + venv + requirements.txt | pip-tools | Poetry | uv | conda |
|---|---|---|---|---|---|
| Lock file | Manual `pip freeze` | `requirements.txt` compiled from `.in` | `poetry.lock` | `uv.lock` (cross-platform) | `environment.yml` / conda-lock |
| Speed | Slow-ish | Slow-ish | Medium | Very fast (Rust) | Slow |
| Manages Python versions | No | No | No (uses existing) | Yes | Yes |
| Non-Python deps (CUDA, MKL) | No | No | No | No | **Yes** |
| Typical choice | Simple scripts | Legacy teams | Established teams | New projects (2025-26 default) | Data science with native libs |

**When to use what:** uv for new services and CI speed; Poetry if the team already standardized on it; conda when you need non-Python binaries. **Advantages of lock files:** reproducible builds, auditable supply chain (hashes). **Limitations:** must be updated deliberately (Renovate/Dependabot), platform-specific wheels can complicate cross-OS locks.

### 3. Theoretical example

**Worked example 1: a circular import, traced.**

```
main.py:  import a
a.py:     from b import helper     # line 1
          CONFIG = {...}            # line 2
b.py:     from a import CONFIG     # line 1

1. main imports a -> sys.modules["a"] = <empty module a> -> start executing a.py
2. a.py line 1 -> import b -> sys.modules["b"] = <empty b> -> execute b.py
3. b.py line 1 -> "a" IS in sys.modules (half-built) -> look for CONFIG -> not defined yet
4. ImportError: cannot import name 'CONFIG' from partially initialized module 'a'
```
Fixes: move `CONFIG` to `config.py` imported by both; or import inside the function in `b` that needs it (runs later, when `a` is complete).

**Worked example 2: why lock files matter.**
```
pyproject: fastapi, httpx>=0.27
Monday   : resolver picks httpx 0.27.x -> tests pass -> uv.lock records exact version + hash
Thursday : a new httpx release changes a default
   without lock: Docker build silently picks the new version -> prod behaves differently
   with lock   : `uv sync --frozen` installs Monday's exact version -> identical build
               : upgrade happens in a PR (`uv lock --upgrade-package httpx`) with CI
```

**Analogy:** separate kitchens and an exact shopping receipt (see Drill-down).

### 4. Code

```bash
# uv workflow
uv init factset-summarizer && cd factset-summarizer
uv python pin 3.12
uv add fastapi "httpx>=0.27" pydantic tenacity
uv add --dev pytest ruff mypy
uv run pytest -q
uv lock && uv sync --frozen        # CI / Docker: install exactly the lock

# classic
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

```toml
# pyproject.toml (excerpt)
[project]
name = "factset-summarizer"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = ["fastapi", "httpx>=0.27", "pydantic>=2", "tenacity"]

[tool.ruff]
line-length = 100
```

### 5. Common traps and misconceptions

- **Circular imports** (`a` imports `b`, `b` imports `a` at module top) -> `ImportError: cannot import name ... (most likely due to a circular import)`. Fix by moving shared code to a third module, importing inside the function, or using `TYPE_CHECKING` for type-only imports.
- Naming your file `json.py`, `asyncio.py` or `random.py` shadows the standard library.
- Installing into the system Python / using `sudo pip`.
- No lock file in Docker -> "works on my machine" when a transitive dependency releases a breaking version.
- Heavy work at import time (loading a model, connecting to a DB) slows startup and breaks tests. Do it in an explicit init or FastAPI lifespan.

---

## A12. Memory management

### 1. Definition

**Say it like this:** "CPython manages memory automatically with **reference counting** - each object tracks how many references point to it and is freed the moment that count reaches zero - plus a **cyclic garbage collector** that periodically finds groups of objects that reference each other but are unreachable from the program, and frees them. **Weak references** let you refer to an object without keeping it alive."

### 2. Drill-down

CPython frees memory mainly by **reference counting**: every object counts how many references point to it; when the count hits zero, it is freed immediately. A **cyclic garbage collector** (module `gc`) runs periodically to clean up groups of objects that reference each other (cycles) and so never reach zero.

**Analogy: a library book with a borrower list.** Each name that refers to the object is a borrower. When the last borrower returns it, the book goes back on the shelf (freed). But if two books are only "borrowed" by each other (a cycle), a librarian (the GC) has to sweep occasionally and notice nobody outside is using them.

Key facts:
- `del x` removes a **name**, not the object. The object dies only when its refcount reaches zero.
- The cyclic GC is **generational** (young objects checked more often). 3.14 made it **incremental** to reduce pause times (verify details). You rarely need `gc.collect()`; `gc.freeze()` before forking workers helps copy-on-write.
- **`weakref`**: a reference that does not keep the object alive. `weakref.WeakValueDictionary` makes caches that do not leak; `weakref.finalize` is a safer alternative to `__del__`.
- **pymalloc** manages small objects in arenas; freed memory is often reused by Python but **not returned to the OS**, so RSS may stay high after a big job (fragmentation). Long-running workers that spike memory are often recycled (`max_tasks_per_child`, gunicorn `max_requests`).
- `sys.getsizeof` is **shallow** (container only, not contents). Use `tracemalloc`, `memray`, or `pympler.asizeof` for real sizes.
- 3.12 introduced **immortal objects** (PEP 683: `None`, small ints, etc. have a fixed refcount), which matters for free-threading and copy-on-write after fork.


#### Key terms

| Term | Definition |
|---|---|
| Reference count | Number of references to an object (`sys.getrefcount`, which reports one extra for its own argument). |
| Reachability | An object is reachable if there is a path to it from roots (globals, stack frames). |
| Reference cycle | Objects referencing each other (`a.peer = b; b.peer = a`), so counts never reach zero on their own. |
| Generational GC | Objects grouped by age; young objects are scanned more often because most objects die young. |
| GC threshold | Allocation counts that trigger a collection (`gc.get_threshold()`). |
| Weak reference | A reference that does not increase the refcount (`weakref.ref`, `WeakValueDictionary`). |
| Finalizer | Code run when an object dies (`__del__`, `weakref.finalize`). |
| pymalloc | CPython's allocator for small objects (<= 512 bytes) using arenas -> pools -> blocks. |
| Fragmentation | Free memory scattered in partially used arenas, so it cannot be returned to the OS. |
| RSS | Resident set size - physical memory the OS attributes to the process. |
| Immortal object | Object whose refcount is fixed and never freed (3.12+, PEP 683). |
| Leak (in Python) | Usually *unintended retention* - objects still reachable that you no longer need. |

#### How the cyclic GC finds garbage (simplified)

1. For every container object in the generation being collected, copy its refcount into a scratch field `gc_refs`.
2. For each of those objects, visit everything it references and **subtract 1** from the target's `gc_refs`. This removes references that come from *inside* the group.
3. Any object with `gc_refs > 0` is referenced from **outside** the group -> reachable. Everything reachable from those is also marked reachable.
4. What remains is unreachable cycles -> run finalizers, clear references, free.
5. Survivors move to an older generation (3.14's incremental collector changes the scheduling details - verify).

#### Comparisons

| | Reference counting (CPython) | Tracing GC (Java, Go, JS) |
|---|---|---|
| When memory is freed | Immediately at count 0 (predictable) | Later, when the collector runs |
| Cycles | Needs the extra cycle collector | Handled natively |
| Overhead | Every reference change updates a counter | Periodic pauses / background work |
| Effect on threads | Counter updates are why the GIL exists (free-threading uses biased refcounting) | n/a |

| | Strong reference | Weak reference |
|---|---|---|
| Keeps object alive | Yes | No |
| Access | Direct | `ref()` returns the object or `None` |
| Use | Normal code | Caches, observer lists, parent back-pointers |

**Advantages of CPython's model:** deterministic cleanup (files close when the last reference goes), low pause times. **Limitations:** per-object overhead, cycles need GC, freed memory often stays in the process (high RSS), and memory "leaks" in Python are almost always references you forgot about.

### 3. Theoretical example

**Worked example: refcounts through a cycle.**

```
a = Node("a")          a.rc = 1   (name a)
b = Node("b")          b.rc = 1   (name b)
a.peer = b             b.rc = 2   (name b + a.peer)
b.peer = a             a.rc = 2   (name a + b.peer)
del a                  a.rc = 1   (only b.peer)   - object a still alive
del b                  b.rc = 1   (only a.peer)   - object b still alive
                       both unreachable, both rc = 1 -> refcounting alone LEAKS them
```

Cycle collector run:
```
copy:      gc_refs(a) = 1, gc_refs(b) = 1
subtract:  a references b -> gc_refs(b) = 0 ; b references a -> gc_refs(a) = 0
result:    nobody has gc_refs > 0 -> no outside references -> both unreachable -> freed
```

**Worked example: why RSS stays high.** A batch job builds 2 GB of small dicts while parsing filings, then deletes them. The objects are freed back to pymalloc's pools, but an arena (256 KiB in recent versions - verify) can only be returned to the OS when **every** block in it is free. A few long-lived objects scattered across arenas pin them, so RSS stays near the peak. That is why long-running workers are recycled after N tasks.

**Analogy:** library borrower lists and the occasional librarian sweep (see Drill-down).

### 4. Code

```python
import gc
import sys
import weakref

data = [1, 2, 3]
alias = data
print(sys.getrefcount(data))          # >= 3 (data, alias, the call argument)
del alias                             # removes a name only

class Node:
    def __init__(self, name): self.name, self.peer = name, None

a, b = Node("a"), Node("b")
a.peer, b.peer = b, a                 # reference cycle
del a, b                              # refcounts never reach 0...
print(gc.collect() >= 2)              # ...the cyclic GC frees them

class Embedding:                      # something big you want to cache but not pin
    def __init__(self, doc_id): self.doc_id = doc_id

cache: weakref.WeakValueDictionary[str, Embedding] = weakref.WeakValueDictionary()
e = Embedding("AAPL-10K-2025")
cache[e.doc_id] = e
print("AAPL-10K-2025" in cache)        # True
del e
print("AAPL-10K-2025" in cache)        # False - entry vanished with the object

print(sys.getsizeof([0] * 1000), sys.getsizeof([[0] * 1000]))  # shallow sizes
```

### 5. Common traps and misconceptions

- "Memory leak" that is really an unbounded cache, a growing global list, or `lru_cache(maxsize=None)` on high-cardinality keys.
- Holding a reference in a closure, a logger's `extra`, a traceback (`sys.exc_info()` stored in a variable keeps the whole frame alive), or an asyncio task set you never prune.
- `__del__` methods: unpredictable timing, exceptions in them are ignored, and they complicate cycles. Prefer context managers or `weakref.finalize`.
- Assuming `del big_df` returns memory to the OS. Process-level recycling is the reliable fix.

---

## Part A Q&A (Q1-Q50)

### Basic

**Q1. What is the difference between `is` and `==`?**
`==` compares values, `is` compares identity - whether both names point to the same object. `==` calls `__eq__`, which classes can customize; `is` just compares `id()`. I use `is` only for singletons like `None` or a sentinel object. `a = [1]; b = [1]` gives `a == b` True but `a is b` False.

**Q2. Mutable vs immutable - give examples and why it matters.**
Mutable objects can change in place (list, dict, set); immutable ones cannot (int, str, tuple, frozenset). It matters for three things: only immutable (hashable) objects can be dict keys or set members, mutable objects shared between names or threads can change under you, and mutable default arguments persist between calls.

**Q3. Is Python pass-by-value or pass-by-reference?**
Neither exactly - it is pass-by-object-reference, also called call-by-sharing. The function receives a new name bound to the same object. If it mutates the object (`lst.append`), the caller sees it; if it rebinds the name (`lst = []`), the caller does not.

**Q4. Shallow copy vs deep copy?**
A shallow copy creates a new outer container but shares the inner objects; a deep copy recursively copies everything. `copy.copy(d)` on `{"AAPL": [1, 2]}` gives a new dict whose list is the same list, so appending to it shows up in both. `copy.deepcopy` gives independent lists, but is slower and copies everything, so I only use it when I really mutate nested data.

**Q5. List vs tuple?**
A list is a mutable sequence; a tuple is immutable, hashable if its contents are, slightly smaller and faster to create. I use tuples for fixed records like `(ticker, date)` that I want as dict keys, and lists for collections that grow.

**Q6. What is the time complexity of `x in list`, `x in set`, and `x in dict`?**
O(n) for a list because it scans; O(1) average for set and dict because they are hash tables. That is why I convert a watchlist to a set before filtering a 5,000-ticker universe - it turns an O(n*m) loop into O(n+m).

**Q7. Why does `list.pop(0)` hurt, and what do you use instead?**
`pop(0)` shifts every remaining element, so it is O(n). For a FIFO queue I use `collections.deque`, where `popleft` and `append` are both O(1).

**Q8. What is a list comprehension vs a generator expression?**
A list comprehension builds the whole list in memory immediately; a generator expression produces items lazily, one at a time. `sum(len(l) for l in lines)` processes a huge file with constant memory, while `[...]` would hold every element.

**Q9. What does `*args` and `**kwargs` do?**
`*args` collects extra positional arguments into a tuple, `**kwargs` collects extra keyword arguments into a dict. At a call site they do the reverse - unpack a sequence or a dict into arguments. I use them mostly in decorators and wrappers that must pass through any signature.

**Q10. Explain the mutable default argument trap.**
Default values are evaluated once, when the function is defined, so a default list is shared across all calls. `def add(t, bucket=[])` keeps growing. The fix is `bucket=None` and `if bucket is None: bucket = []` inside.

**Q11. What is a decorator?**
A decorator is a function that takes a function and returns a wrapped version with extra behaviour, and `@deco` is just syntax for `f = deco(f)`. I use them for timing, logging, retries, auth checks and caching, always with `functools.wraps` so the wrapped function keeps its name and docstring.

**Q12. What is a context manager?**
An object that guarantees setup and cleanup around a block via `__enter__` and `__exit__`, used with `with`. Cleanup runs even if the block raises, which is why files, DB transactions, locks and HTTP clients use it. I write simple ones with `@contextlib.contextmanager` and `try/finally` around the `yield`.

**Q13. What is a generator?**
A function containing `yield` that returns an iterator; each `next()` runs it to the next `yield` and pauses, keeping its local state. It is ideal for streaming large data like a 10-K line by line or paginating an API.

**Q14. `@staticmethod` vs `@classmethod`?**
A classmethod receives the class (`cls`) and is used for alternative constructors like `Filing.from_edgar_json(...)` that also work correctly for subclasses; a staticmethod receives nothing and is just a function grouped in the class namespace.

### Intermediate

**Q15. How does a Python dict work internally?**
It is a hash table with open addressing. CPython stores a compact, insertion-ordered entries array of `(hash, key, value)` plus a sparse index table; it hashes the key to find a slot, probes on collision, and resizes when about two-thirds full. That gives O(1) average lookups and guaranteed insertion order since 3.7. The contract is that equal keys must have equal hashes.

**Q16. Why must dict keys be hashable, and what happens if you define `__eq__` without `__hash__`?**
The dict finds a key's slot by its hash, so the hash must be stable for the key's lifetime and consistent with equality. If you define `__eq__` without `__hash__`, Python sets `__hash__` to `None` and instances become unhashable - a deliberate safeguard. A frozen dataclass gives you both correctly.

**Q17. Iterator vs iterable?**
An iterable can produce an iterator (has `__iter__`), like a list; an iterator produces values with `__next__` and is consumed once. A list can be looped many times; a generator or file object only once, which is a common bug when you `sum()` a generator and then try to loop it again.

**Q18. What does `yield from` do?**
It delegates to a sub-generator: it yields all its values, forwards `send()` and `throw()` into it, and evaluates to the sub-generator's return value. I use it for recursive generators, like flattening nested JSON from a filings API.

**Q19. Explain closures and late binding.**
A closure is an inner function that keeps references to variables from its enclosing scope. Those variables are looked up when the function runs, not when it is created - late binding - so `[lambda: i for i in range(3)]` all return 2. I fix it with a default argument `lambda i=i: i` or `functools.partial`.

**Q20. How do you write a decorator that takes arguments?**
You add one more layer: an outer function takes the arguments and returns the actual decorator, which takes the function and returns the wrapper. So `@retry(times=3)` calls `retry(3)` first. I also check `inspect.iscoroutinefunction` and return an async wrapper for `async def` functions.

**Q21. Why `functools.wraps`?**
Without it the wrapper replaces the original's `__name__`, `__doc__`, `__qualname__` and signature, so logs, tracing, pytest output and frameworks like FastAPI that inspect signatures see `wrapper`. `wraps` copies the metadata and sets `__wrapped__` so `inspect.signature` follows it to the original.

**Q22. What is the MRO and how does `super()` work?**
The MRO is the order Python searches classes for an attribute, computed with C3 linearization so each class appears before its parents and the order is consistent. `super()` returns the next class in the instance's MRO, not necessarily the direct parent, which is what lets mixins cooperate as long as every class calls `super()`.

**Q23. What does `@dataclass` generate, and which options do you use?**
It generates `__init__`, `__repr__` and `__eq__` from annotated fields. Options I use: `frozen=True` for immutable, hashable value objects; `slots=True` to save memory; `order=True` for sorting; `kw_only=True` for clarity; `field(default_factory=list)` for mutable defaults; and `__post_init__` for validation or derived fields.

**Q24. What are `__slots__` and when do you use them?**
`__slots__` declares a fixed set of attributes, so instances have no `__dict__`. That saves memory per instance and speeds attribute access, and prevents typo-attributes. I use it when I create millions of small objects, like tick records; for bulk numeric data a NumPy array or DataFrame is still better.

**Q25. ABC vs Protocol?**
An ABC is nominal - a class must inherit from it and implement the abstract methods or it cannot be instantiated. A Protocol is structural - any class with the right methods satisfies it, no inheritance. I use Protocols for pluggable dependencies like an `Embedder` or `LLMClient`, so I can swap a fake in tests without touching the real class.

**Q26. `TypedDict` vs dataclass vs Pydantic model?**
`TypedDict` types a plain dict for the checker only; a dataclass is a real class with no validation; Pydantic validates and coerces at runtime. I use Pydantic at boundaries - API requests, config, and validating LLM JSON output - and dataclasses or TypedDict internally where data is already trusted.

**Q27. What are `Literal` and `Annotated` for?**
`Literal["10-K", "10-Q"]` restricts a value to exact constants so the checker and Pydantic reject anything else. `Annotated[int, Field(gt=0)]` attaches metadata without changing the type; FastAPI uses it for `Depends`, `Query` and validation constraints.

**Q28. `else` and `finally` in try blocks?**
`else` runs only if the `try` did not raise, which keeps the `try` block small and avoids accidentally catching errors from follow-up code. `finally` always runs - for cleanup like releasing a connection.

**Q29. What does `raise ... from err` do?**
It chains exceptions explicitly by setting `__cause__`, so the traceback shows "the above exception was the direct cause of...". I wrap low-level errors like `httpx.ConnectError` into a domain error like `DataProviderError` without losing the root cause.

**Q30. What is `if __name__ == "__main__"` for?**
It runs code only when the file is executed directly, not when imported. It keeps modules importable for tests, and it is required with multiprocessing's spawn start method, because each child re-imports the main module and would otherwise recursively spawn processes.

**Q31. How do you manage dependencies and environments?**
One virtual environment per project, dependencies declared in `pyproject.toml`, and a lock file for reproducibility. These days I prefer uv - it is very fast, manages Python versions, and `uv sync --frozen` in Docker installs exactly the locked set. Poetry is a fine alternative in teams that already use it.

**Q32. What is a circular import and how do you fix it?**
Two modules import each other at module load, so one sees the other half-initialized and you get `ImportError` or `AttributeError`. I fix it by moving shared pieces into a third module, importing inside the function that needs it, or using `if TYPE_CHECKING:` for imports only needed for type hints.

### Advanced

**Q33. How does Python manage memory?**
Primarily with reference counting - objects are freed as soon as their count drops to zero - plus a cyclic garbage collector that finds reference cycles. Small objects come from pymalloc arenas, which Python reuses but does not always return to the OS, so a process's RSS can stay high after a spike.

**Q34. When would you use `weakref`?**
When I want to reference an object without keeping it alive - caches, observer registries, parent pointers in trees. A `WeakValueDictionary` cache of parsed filings lets entries disappear when nothing else uses them, so the cache cannot cause a leak.

**Q35. What are generics and the PEP 695 syntax?**
Generics let a function or class be typed over a type parameter, like `def first[T](xs: list[T]) -> T` - the checker knows the return type matches the element type. PEP 695 in 3.12 added that bracket syntax and the `type` alias statement, replacing manual `TypeVar` declarations.

**Q36. How do you type a decorator so it preserves the signature?**
With `ParamSpec` and `TypeVar`: `def deco(fn: Callable[P, R]) -> Callable[P, R]` with the wrapper taking `*args: P.args, **kwargs: P.kwargs`. Then mypy still checks call arguments of the decorated function.

**Q37. What are ExceptionGroups and `except*`?**
Since 3.11 an `ExceptionGroup` bundles several unrelated exceptions, which is what `asyncio.TaskGroup` raises when multiple tasks fail. `except* TimeoutError as eg:` handles only the matching sub-exceptions, and the rest keep propagating. You cannot mix `except` and `except*` in one `try`.

**Q38. Why does `except Exception` not catch `CancelledError` or `KeyboardInterrupt`?**
Because they inherit from `BaseException`, not `Exception`, on purpose - they are control-flow signals, not errors. If generic error handlers caught them, a service could never be stopped and asyncio timeouts and TaskGroups would break. If I catch `CancelledError` for cleanup, I re-raise it.

**Q39. What does `sys.getsizeof` miss?**
It is shallow - it reports only the container's own size, not the objects inside. A list of 1,000 strings reports only the pointer array. For real numbers I use `tracemalloc` snapshots, `memray`, or `pympler.asizeof`.

**Q40. How do `__getattr__` and `__getattribute__` differ?**
`__getattribute__` runs on every attribute access; `__getattr__` runs only when normal lookup fails. I use `__getattr__` for lazy proxies or deprecation shims, and almost never override `__getattribute__` because it is easy to recurse infinitely and slows everything.

**Q41. What is a descriptor?**
An object defining `__get__`, `__set__` or `__delete__` that controls attribute access when it lives on a class. `property`, `classmethod`, `staticmethod`, methods themselves, and Pydantic/SQLAlchemy fields are built on descriptors. Example: a `PositiveFloat` descriptor that validates prices on assignment.

**Q42. What changed for comprehensions in 3.12 and what is PEP 709?**
PEP 709 inlined list, dict and set comprehensions instead of creating a hidden function per comprehension, making them faster. Semantics are kept - the loop variable still does not leak - though tracebacks and `locals()` inside them look slightly different.

**Q43. How would you make a class usable in `with`, `for`, `len()`, and `in`?**
Implement `__enter__/__exit__` for `with`, `__iter__` for `for`, `__len__` for `len`, and `__contains__` for `in` (or Python falls back to iterating). A `Portfolio` class that does all four reads naturally: `if "AAPL" in portfolio`, `for t in portfolio`.

### Scenario

**Q44. A colleague's function returns results from previous requests mixed into the current one. What do you check first?**
A mutable default argument or module-level mutable state. Something like `def collect(rows, out=[])` or a global list that is appended per request. In a FastAPI service that also means data can leak between users, so I fix it with `None` defaults or request-scoped objects and add a test that calls it twice.

**Q45. Callbacks registered in a loop all process the last ticker. Why?**
Late-binding closures: each lambda looks up `t` when it runs, by which time the loop has finished. I bind the value at creation with `lambda t=t: process(t)` or `functools.partial(process, t)`.

**Q46. Your service's memory grows steadily over days. How do you investigate?**
First confirm it is real growth, not allocator high-water mark, by watching RSS under steady load. Then take `tracemalloc` snapshots an hour apart and compare top allocations by line, or run `memray` on a replica. The usual culprits are unbounded caches (`lru_cache(maxsize=None)` on unique keys), lists of task references never pruned, holding tracebacks, or a C extension leak. Short-term mitigation: recycle workers (`max_requests` in gunicorn). `[your example]`

**Q47. You need to dedupe 50 million document IDs from a stream. A set blows memory. Options?**
Store compact fingerprints instead of full strings (e.g. 8-byte `hashlib.blake2b` digests as ints), shard by hash prefix to disk, use a database or Redis set, or a Bloom filter if a small false-positive rate is acceptable. If the data is sorted by ID, dedupe in one pass comparing with the previous item.

**Q48. You're reviewing code with `except Exception: pass` around an LLM call. What do you say?**
It silently drops failures, so documents disappear from the output with no trace. I would catch specific exceptions, log with `log.exception` including the document ID, count failures in metrics, retry only transient errors, and send permanent failures to a dead-letter list for reprocessing.

**Q49. Two developers get different dependency versions and a bug appears only in prod. How do you fix the process?**
Commit a lock file (`uv.lock` or `poetry.lock`), install with `uv sync --frozen` in CI and Docker, pin the Python version, and build the image once and promote the same artifact through environments. Add Dependabot or Renovate so upgrades happen deliberately in PRs with tests.

**Q50. A model object used as a dict key "disappears" from the cache. Why?**
Its hash changed because the hash depends on a field that was mutated after insertion, so the dict looks in the wrong slot. Keys must be immutable in the fields that feed `__hash__` - I would make it a frozen dataclass or key the cache on an immutable ID like `(ticker, fiscal_year, form)`.

---

# Part B - Concurrency and Performance

## B1. The GIL and free-threaded Python

### 1. Definition

**Say it like this:** "The **Global Interpreter Lock (GIL)** is a mutex in CPython that allows **only one thread to execute Python bytecode at a time** in a process. It keeps reference counting and C extensions simple and safe, but it prevents pure-Python CPU-bound threads from running in parallel on multiple cores. Threads still help I/O-bound work because the GIL is released while waiting. **Free-threaded Python** (PEP 703) is a separate CPython build without the GIL - experimental in 3.13, officially supported but optional in 3.14."

Two definitions to say first, because every GIL question depends on them:
- **Concurrency:** "dealing with many tasks at once by interleaving them - progress on several tasks over the same period."
- **Parallelism:** "doing many tasks at literally the same instant on multiple CPU cores."

### 2. Drill-down

The **GIL (Global Interpreter Lock)** is a lock inside CPython that allows **only one thread at a time to execute Python bytecode** in a process. It exists because CPython's memory management (reference counts) is not thread-safe without it, and a single lock is simple and fast for single-threaded code.

**Analogy: one microphone in a meeting room.** Many people (threads) can be in the room, but only the one holding the microphone can speak (run Python code). When someone is waiting for a phone call to come back (I/O), they put the mic down so others can talk. That is why threads help when people mostly wait, and do not help when everyone just wants to talk (CPU work).

What actually happens:
- A thread **releases the GIL** during blocking I/O (socket reads, file reads, `time.sleep`) and inside many C extensions that release it explicitly (NumPy on large arrays, `hashlib`, `zlib`, many DB drivers).
- A CPU-bound thread is asked to drop the GIL every **switch interval** (`sys.getswitchinterval()`, default 5 ms) so others get a turn.
- Result: threads give real speedup for **I/O-bound** work, little or none (even slowdown) for **pure-Python CPU-bound** work.
- **The GIL does not make your code thread-safe.** `counter += 1` is several bytecodes (load, add, store); a thread switch in between loses updates. You still need locks.

**Free-threaded Python (PEP 703, "no-GIL"):**
- **3.13 (Oct 2024)**: an *experimental* separate build, `python3.13t`, with the GIL disabled. Single-threaded code ran noticeably slower in this build (the specializing interpreter was partly disabled), and C extensions must be rebuilt and declare support, otherwise the GIL is re-enabled at import.
- **3.14 (Oct 2025)**: free-threading moved to **officially supported but optional** (PEP 779, "phase II"). Still a separate build (`python3.14t`), not the default; single-thread overhead much smaller than 3.13 (verify exact percentage). Major libraries (NumPy, etc.) ship free-threaded wheels, but ecosystem coverage is still growing (verify per library).
- Check at runtime: `sys._is_gil_enabled()` (3.13+). Force with `PYTHON_GIL=0` / `-X gil=0`.
- 3.14 also added `concurrent.interpreters` (PEP 734) and `InterpreterPoolExecutor`: multiple isolated interpreters in one process, each with its own GIL - another route to CPU parallelism (verify maturity).
- **Interview line:** "For production today I still treat the default CPython as having a GIL: threads or asyncio for I/O, processes or native code for CPU. Free-threading is promising and I'd benchmark it for CPU-heavy pure-Python workloads, after confirming every C extension we use supports it."


#### Key terms

| Term | Definition |
|---|---|
| Thread | An independent execution path inside a process, sharing its memory. |
| Process | A running program with its own memory space; separate processes have separate GILs. |
| Mutex / lock | A primitive that only one thread can hold at a time. |
| Bytecode | The low-level instructions CPython's interpreter loop executes (`dis.dis(f)` shows them). |
| Switch interval | How long a thread may hold the GIL before being asked to release it when others wait (default 5 ms). |
| Releasing the GIL | C code wrapping a blocking or long computation in `Py_BEGIN_ALLOW_THREADS ... Py_END_ALLOW_THREADS`. |
| Eval breaker | A flag the interpreter loop checks between instructions (GIL drop requests, signals, pending calls). |
| Free-threaded build | CPython compiled with `--disable-gil` (`python3.13t`, `python3.14t`). |
| Biased reference counting | Free-threading technique: the owning thread updates refcounts cheaply, other threads use atomic operations. |
| Subinterpreter | A separate interpreter inside the same process; with a per-interpreter GIL (3.12 C-API, 3.14 `concurrent.interpreters`) they run in parallel. |

#### How the GIL hand-off works, step by step

1. Thread T1 holds the GIL and executes bytecode.
2. T2 wants to run; it waits on the GIL with a timeout equal to the switch interval.
3. When the timeout expires, T2 sets a "drop request" (eval breaker).
4. T1 notices between bytecodes, releases the GIL, and waits until someone else has taken it (prevents T1 from instantly re-grabbing it).
5. The OS schedules T2, which acquires the GIL and runs.
6. **Shortcut for I/O:** when T1 calls `socket.recv`, the C code releases the GIL *before* the system call and re-acquires it after - so T2 runs during the entire wait without any timeout.

What free-threading changes internally: per-object locking for built-in containers, biased refcounting, immortal objects, a thread-safe allocator (mimalloc), and "stop-the-world" pauses for GC. Your code's **logical** races (read-modify-write) are unaffected - you still need locks.

#### Comparisons

| | Concurrency | Parallelism |
|---|---|---|
| Meaning | Interleaving many tasks | Simultaneous execution |
| Needs multiple cores? | No | Yes |
| Python tools | asyncio, threads | multiprocessing, native code releasing the GIL, free-threaded build, subinterpreters |

| | Default CPython (GIL) | Free-threaded build (3.13t/3.14t) | multiprocessing | Subinterpreters (3.14) |
|---|---|---|---|---|
| CPU parallelism for Python code | No | Yes | Yes | Yes |
| Shared memory between workers | Yes | Yes | No (pickling / shared_memory) | Very limited (isolated) |
| Single-thread speed | Best | Somewhat slower (verify per version) | Best per process | Best per interpreter |
| C extension compatibility | All | Must be rebuilt / declare support | All | Must support multi-phase init |
| Production maturity (late 2026) | Standard | Supported, optional, ecosystem catching up | Standard | New |

**Advantages of the GIL:** simple, fast single-threaded execution, easy C extensions, many data structures implicitly safe from memory corruption. **Limitations:** no multi-core speedup for pure-Python threads; can add latency when a CPU-heavy thread competes with an I/O thread (the "convoy effect").

### 3. Theoretical example

**Worked example 1: timelines with and without waiting.**

```
CPU-bound, 2 threads, with GIL (each needs 10 ms of CPU):
time (ms)  0     5     10    15    20
T1         █████       █████              █ = holds GIL and computes
T2               █████       █████
total wall time ≈ 20 ms  (same as running them one after another)

I/O-bound, 2 threads (each: 1 ms CPU, then 100 ms waiting for an LLM API):
time (ms)  0  1  2 ............................ 101 102
T1         █  .  .  .  waiting (GIL released) .  █
T2            █  .  .  .  waiting ..............    █
total wall time ≈ 102 ms instead of ≈ 202 ms  -> waits overlap
```

**Worked example 2: why the GIL does not prevent races.** `counter += 1` compiles to roughly `LOAD counter; LOAD 1; BINARY_OP +; STORE counter`.

```
counter = 0
T1: LOAD counter  -> 0
        --- switch interval expires, GIL moves to T2 ---
T2: LOAD counter  -> 0
T2: ADD           -> 1
T2: STORE counter =  1
        --- GIL back to T1 ---
T1: ADD           -> 1     (based on the stale 0)
T1: STORE counter =  1     -> one increment LOST
```

**Worked example 3: Amdahl's-style thinking for free-threading.** If a pure-Python job takes 100 s on one core and 90% is parallelizable, the ideal 8-thread speedup is 1 / (0.10 + 0.90/8) ≈ 4.7x - before subtracting the free-threaded build's single-thread overhead. Hence "benchmark it on our workload".

**Analogy:** one microphone in a meeting room (see Drill-down).

### 4. Code

```python
import sys
import threading
import time

def cpu_task(n: int = 3_000_000) -> int:
    s = 0
    for i in range(n):
        s += i * i
    return s

def io_task() -> None:
    time.sleep(0.5)                          # releases the GIL

def run(target, n_threads: int) -> float:
    t0 = time.perf_counter()
    ts = [threading.Thread(target=target) for _ in range(n_threads)]
    for t in ts: t.start()
    for t in ts: t.join()
    return time.perf_counter() - t0

print(f"GIL enabled: {getattr(sys, '_is_gil_enabled', lambda: True)()}")
print(f"4 I/O threads : {run(io_task, 4):.2f}s  (~0.5s: they overlap)")
print(f"1 CPU thread  : {run(cpu_task, 1):.2f}s")
print(f"4 CPU threads : {run(cpu_task, 4):.2f}s  (~4x one thread with the GIL)")
```

### 5. Common traps and misconceptions

- "Python can't do concurrency." It can - the GIL limits *parallel CPU execution of Python bytecode*, not concurrency.
- "The GIL means I don't need locks." Wrong; compound operations race.
- Assuming NumPy-heavy code is GIL-bound. Large vectorized operations release the GIL, so threads can parallelize them.
- Quoting free-threaded performance numbers from memory. Say "I'd benchmark on our workload".

---

## B2. I/O-bound vs CPU-bound: the decision table

### 1. Definition

**Say it like this:** "A task is **I/O-bound** when its running time is dominated by **waiting** for external operations - network, disk, databases, APIs - and **CPU-bound** when it is dominated by **computation**. The distinction decides the tool: I/O-bound work speeds up with **concurrency** (overlap the waits: asyncio or threads), CPU-bound work needs **parallelism** (more cores: processes or native code) or a faster algorithm."

### 2. Drill-down

**I/O-bound** = most time is spent **waiting** (HTTP calls to an LLM API, DB queries, S3 downloads, reading price feeds). **CPU-bound** = most time is spent **computing** (parsing thousands of HTML filings, tokenizing, regex over transcripts, feature engineering, numeric loops).

**Analogy:** I/O-bound is a restaurant where the waiter waits on the kitchen - one good waiter can juggle 50 tables (asyncio). CPU-bound is a kitchen where every dish needs chopping - you need more cooks (processes / cores).

| Workload | Best tool | Why |
|---|---|---|
| Many network calls (LLM API for 10k docs, prices for 5k tickers), async libraries available | **asyncio** + httpx/aiohttp | Thousands of concurrent waits in one thread, cheap |
| Network/disk calls with only **sync** libraries (boto3, requests, some DB drivers) | **ThreadPoolExecutor** | GIL released during I/O; no rewrite needed |
| A few blocking calls inside async code | `asyncio.to_thread` | Keeps the loop responsive |
| Pure-Python CPU work (parsing, regex, loops) | **ProcessPoolExecutor** / multiprocessing | Separate interpreters = separate GILs = real cores |
| Numeric work | **NumPy/pandas/polars vectorization** first | C/Rust loops, often 10-100x before you parallelize |
| Hot numeric loop that won't vectorize | **numba**, Cython, Rust (PyO3) | Compiled code |
| Huge scale / many machines | Ray, Dask, Spark, AWS Batch, SQS workers | Beyond one box |
| Mixed: download (I/O) then parse (CPU) | asyncio for I/O + `run_in_executor(process_pool, parse)` | Each part on the right engine |

How to tell which you have: run it and watch CPU. If one core sits near 100% it is CPU-bound; if CPU is low and wall time is high it is I/O-bound. Confirm with `py-spy top` (B17).

#### Key terms

| Term | Definition |
|---|---|
| Latency | Time for one operation to complete (e.g. 2 s per LLM call). |
| Throughput | Operations completed per unit time (e.g. 8 calls/s). |
| Wall-clock vs CPU time | Real elapsed time vs time the CPU actually spent on your code. Big gap = I/O-bound. |
| Utilization | Fraction of time a resource (core, connection) is busy. |
| Little's law | `L = λ × W`: items in the system = arrival rate × time each spends there. Gives the concurrency you need. |
| Amdahl's law | Speedup with N workers = 1 / (s + (1 - s)/N), where s is the serial fraction. |

#### Comparison: threads vs processes vs asyncio

| | Threads | Processes | asyncio |
|---|---|---|---|
| Unit | OS thread | OS process | Coroutine / Task |
| Scheduling | Pre-emptive (OS + GIL) | Pre-emptive (OS) | Cooperative (at `await`) |
| Memory per unit | ~MBs of stack reserved (mostly virtual) | Full interpreter (tens of MB+) | ~KBs |
| Practical count | Tens to hundreds | ~number of cores | Thousands to tens of thousands |
| Shared state | Shared memory (needs locks) | Isolated (pickling) | Shared, single thread (fewer races) |
| CPU parallelism (GIL build) | No | Yes | No |
| Library requirement | Any (sync) | Picklable functions/data | Async-native libraries |
| Failure isolation | A crash kills the process | A worker can crash alone | One blocking call stalls all |
| Best for | Sync I/O libraries | CPU-heavy Python | High-concurrency network I/O |

### 3. Theoretical example

**Worked example 1 (the anchor problem): sizing 10,000 LLM summaries.** Assume each call takes about 2 s (illustrative).

```
Sequential:                 10,000 × 2 s            = 20,000 s ≈ 5.6 hours
20 in flight (concurrency): 10,000 / 20 × 2 s       =  1,000 s ≈ 16.7 minutes
Throughput at 20 in flight: 20 / 2 s = 10 req/s     =    600 requests per minute
Provider limit 500 RPM:     10,000 / 500            =     20 minutes minimum
```
The **rate limit**, not concurrency, is the bottleneck. Little's law tells you the concurrency that just saturates the limit: L = λ × W = (500/60 req/s) × 2 s ≈ **17 in flight**. Going above 17 only produces 429 errors.

**Worked example 2: CPU-bound parsing with Amdahl's law.** Parsing 5,000 HTML filings at 0.4 s CPU each = 2,000 s on one core. Suppose 5% is serial (listing S3, merging results).
```
8 processes: speedup = 1 / (0.05 + 0.95/8) = 1 / 0.16875 ≈ 5.9x -> ≈ 340 s, not 250 s
```
Plus pickling overhead - which is why you send S3 keys to workers, not file contents.

**Worked example 3: telling them apart from measurements.** A job runs 60 s wall time and `time` reports 3 s user CPU -> 95% waiting -> I/O-bound -> asyncio/threads. Another runs 60 s wall and 58 s CPU on one core -> CPU-bound -> processes/vectorization.

**Analogy:** waiters vs cooks (see Drill-down).

### 4. Code

Measuring is the code here. Compare wall-clock time with CPU time before choosing a tool:

```bash
/usr/bin/time -p python summarize_batch.py     # real = wall clock, user+sys = CPU
py-spy top --pid <PID>                          # live: is time in socket waits or in your functions?
```

```python
import time
t_wall, t_cpu = time.perf_counter(), time.process_time()
# ... run the job ...
wall, cpu = time.perf_counter() - t_wall, time.process_time() - t_cpu
print(f"wall={wall:.1f}s cpu={cpu:.1f}s -> {'I/O-bound' if cpu < 0.3 * wall else 'CPU-bound'}")
```

### 5. Common traps and misconceptions

- "Add threads to make it faster" without checking which kind of bound the job is.
- Treating a mixed workload as one kind: download (I/O) + parse (CPU) needs both engines.
- Ignoring the external limit: the fastest client still cannot beat the provider's RPM/TPM.
- Forgetting that NumPy/pandas operations release the GIL for large arrays, so "CPU-bound" numeric code can benefit from threads.
- Optimizing before measuring - always profile (B17).

---

## B3. Threads and ThreadPoolExecutor

### 1. Definition

**Say it like this:** "A **thread** is an independent flow of execution within a process that shares the process's memory with other threads. A **thread pool** - `concurrent.futures.ThreadPoolExecutor` - keeps a fixed set of reusable worker threads that run submitted callables, and returns a **Future** for each one: an object representing a result that will be available later, or the exception that occurred."

### 2. Drill-down

A **thread** is a separate line of execution inside the same process, sharing memory. Cheap to start, shares all objects (good for speed, dangerous for correctness). **`concurrent.futures.ThreadPoolExecutor`** gives you a pool of reusable threads and a clean API returning **Futures** (a box that will contain a result or an exception later).

**Analogy: a call centre.** Instead of hiring a new person for every call (a new thread per task), you keep 32 operators (a pool) and a queue of calls. Each operator takes the next call when free.

API to know:
- `pool.submit(fn, *args)` -> `Future`; `fut.result(timeout=...)` re-raises the worker's exception.
- `pool.map(fn, iterable)` -> results **in input order**; raises the first exception when you reach it.
- `as_completed(futures)` -> yields futures **as they finish** (good for progress bars, early handling).
- `wait(futures, return_when=FIRST_EXCEPTION)`.
- Default `max_workers = min(32, cpu_count + 4)`. For I/O-bound work you can go higher, but stay below the downstream service's limit and the HTTP connection pool size.


#### Key terms

| Term | Definition |
|---|---|
| Executor | Object that runs callables asynchronously (`ThreadPoolExecutor`, `ProcessPoolExecutor`). |
| Future | Placeholder for a result; states PENDING -> RUNNING -> FINISHED (or CANCELLED). `result()` blocks and re-raises the task's exception. |
| Work queue | Internal queue of submitted work items the workers pull from. |
| Daemon thread | Thread that does not keep the process alive at exit. |
| `join()` | Wait for a thread to finish. |
| Thread-safe | Correct when used by multiple threads simultaneously. |
| Thread-local storage | `threading.local()` - per-thread values (e.g. one client per thread). |

#### How ThreadPoolExecutor works internally

1. `submit(fn, *args)` creates a `Future` and a work item `(future, fn, args)`.
2. The work item goes onto an internal unbounded queue.
3. If fewer than `max_workers` threads exist and none is idle, a new worker thread is started (threads are created lazily).
4. A worker takes the item, marks the future RUNNING, calls `fn(*args)`.
5. It stores the return value with `future.set_result` - or the exception with `set_exception` - and wakes anyone waiting.
6. `as_completed` / `wait` register waiters on many futures and wake on each completion.
7. Leaving the `with` block calls `shutdown(wait=True)`: no new work, wait for queued items to finish. `shutdown(cancel_futures=True)` (3.9+) drops queued items.

#### Comparisons

| | `threading.Thread` | `ThreadPoolExecutor` | `asyncio.to_thread` |
|---|---|---|---|
| Reuses threads | No | Yes | Yes (loop's default executor) |
| Returns results/exceptions | Manual | Futures | Awaitable |
| Used from | Sync code | Sync code | Async code |
| Best for | Long-lived background workers | Batch of blocking calls | One-off blocking call in async code |

| | `submit` + `as_completed` | `map` |
|---|---|---|
| Result order | Completion order | Input order |
| Error handling | Per future | First error raised when its turn comes; later results lost unless you handle |
| Laziness | All submitted upfront | Submits all upfront too (3.14 adds `buffersize` to bound it - verify) |

**When to use:** many blocking I/O calls with sync libraries (boto3, vendor SDKs, requests), simple parallel downloads from S3. **When not:** CPU-bound pure Python (GIL), or tens of thousands of concurrent connections (asyncio is lighter). **Advantages:** no code rewrite, works with any library. **Limitations:** shared-state races, thread overhead caps practical concurrency, no cancellation of a running thread (you cannot kill a thread - only ask it to stop).

### 3. Theoretical example

**Worked example: 500 tickers, 30 ms average per call, 32 workers.**

```
Sequential: 500 × 30 ms = 15 s

Pool of 32 workers - think in "waves":
wave 1: tickers   1-32  start at t=0      finish ≈ 30 ms
wave 2: tickers  33-64  start ≈ 30 ms     finish ≈ 60 ms
...
waves needed = ceil(500 / 32) = 16  -> 16 × 30 ms ≈ 0.48 s
```
In reality, workers pick up the next item as soon as they finish, so variable latencies smooth out rather than moving in strict waves.

**A Future's life, traced for one ticker:**
```
submit(fetch_price, "T0007") -> Future#7 PENDING (in queue)
worker-3 picks it            -> RUNNING
fetch_price raises ConnectionError
worker-3: set_exception(err) -> FINISHED (holds the exception)
main: as_completed yields Future#7
main: fut.result()           -> re-raises ConnectionError -> caught -> errors["T0007"]
```
If main never called `result()`, the error would vanish silently.

**Analogy:** call centre with 32 operators (see Drill-down).

### 4. Code

```python
import random
import time
from concurrent.futures import ThreadPoolExecutor, as_completed

def fetch_price(ticker: str) -> float:
    """Stand-in for a blocking HTTP call (requests / boto3 / vendor SDK)."""
    time.sleep(random.uniform(0.01, 0.05))
    if ticker.endswith("7"):
        raise ConnectionError(f"upstream failed for {ticker}")
    return round(random.uniform(10, 500), 2)

tickers = [f"T{i:04d}" for i in range(500)]
prices: dict[str, float] = {}
errors: dict[str, Exception] = {}

t0 = time.perf_counter()
with ThreadPoolExecutor(max_workers=32, thread_name_prefix="prices") as pool:
    future_to_ticker = {pool.submit(fetch_price, t): t for t in tickers}
    for fut in as_completed(future_to_ticker):
        t = future_to_ticker[fut]
        try:
            prices[t] = fut.result()
        except Exception as e:                  # one failure must not kill the batch
            errors[t] = e
print(f"{len(prices)} ok, {len(errors)} failed in {time.perf_counter() - t0:.2f}s")
# ~500 * 0.03s / 32 threads = ~0.5s instead of ~15s sequential
```

### 5. Common traps and misconceptions

- Not calling `.result()` - exceptions in a submitted task are stored in the Future and **silently lost** if you never look.
- Shared mutable state without a lock (appending to a list is atomic in CPython thanks to the GIL, but read-modify-write sequences are not - and under free-threading assume nothing).
- Using `requests` without a `timeout`: one hung socket blocks a worker forever. `requests` has **no default timeout**.
- Huge `max_workers` overwhelms the upstream API (429s) or exhausts the connection pool (`requests.Session` default pool size is 10 per host).
- Thread-local clients: some SDK clients are not thread-safe (check docs; `boto3` clients are thread-safe, `boto3` *sessions* and resources are not).
- Using threads for CPU-bound parsing and wondering why it is not faster.

---

## B4. Processes and ProcessPoolExecutor

### 1. Definition

**Say it like this:** "**Multiprocessing** runs work in separate operating-system processes, each with its own Python interpreter, memory space and GIL, so CPU-bound Python code runs **in parallel on multiple cores**. Because processes do not share memory, arguments and results are **serialized with pickle** and sent through pipes or queues. `ProcessPoolExecutor` is the high-level pool API with the same Future interface as the thread pool."

### 2. Drill-down

**Multiprocessing** runs work in **separate OS processes**, each with its own interpreter and its own GIL, so pure-Python CPU work runs truly in parallel on multiple cores. The cost: processes do not share memory by default, so **arguments and results are pickled** and sent between processes.

**Analogy: separate kitchens.** Threads are cooks sharing one kitchen and one knife (the GIL). Processes are separate kitchens, each with its own knife - real parallel chopping - but ingredients have to be packed into boxes and driven over (pickling), so you want big batches, not one onion per trip.

Key details:
- **Start methods**: `fork` (copy the parent process; fast, but unsafe if the parent has threads/locks - can deadlock), `spawn` (start a fresh interpreter and re-import the main module; safe, slower), `forkserver` (fork from a clean helper process). **macOS and Windows default to `spawn`**. Linux defaulted to `fork` up to 3.13; **3.14 changed the Linux default to `forkserver`** (verify). 3.12+ warns (`DeprecationWarning`) when you `fork` a process that has threads.
- With `spawn`/`forkserver` you **must** guard the entry point with `if __name__ == "__main__":`.
- Only **picklable** things cross the boundary: top-level functions yes; lambdas, nested functions, open sockets, DB connections, locks - no.
- Use `chunksize` in `pool.map` for many small tasks (fewer round-trips).
- Use `initializer=` to load something expensive **once per worker** (a tokenizer, a spaCy model, a regex table).
- `max_tasks_per_child` (3.11+) recycles workers to contain memory leaks.
- Big read-only arrays: `multiprocessing.shared_memory` or memory-mapped files instead of pickling.


#### Key terms

| Term | Definition |
|---|---|
| IPC | Inter-process communication: pipes, queues, sockets, shared memory. |
| Pickling | Serializing a Python object to bytes (`pickle`) so it can cross a process boundary. |
| Start method | How a child process is created: `fork`, `spawn`, `forkserver`. |
| `fork` | Child is a copy of the parent's memory (copy-on-write); fast, but copies locks and thread state in whatever condition they were. |
| `spawn` | Child is a fresh interpreter that imports the main module and receives the pickled function and arguments. |
| `forkserver` | A clean server process is started early; children are forked from it, not from the (possibly threaded) parent. |
| Copy-on-write (COW) | Pages are shared after fork until someone writes to them. |
| Initializer | Function run once in each worker at startup. |
| `chunksize` | How many items `map` sends to a worker per round-trip. |
| Shared memory | `multiprocessing.shared_memory` - a raw buffer multiple processes map (e.g. a NumPy array) without copying. |

#### How ProcessPoolExecutor works internally

1. `submit` creates a Future and puts a work item in an internal dict and **call queue**.
2. A management thread in the parent moves items to the call queue; the item (function reference + args) is **pickled**.
3. A worker process unpickles it - functions are pickled **by reference** (module + name), so the worker must be able to import them; this is why lambdas and nested functions fail.
4. The worker runs it, **pickles the result** (or the exception) onto the result queue.
5. The management thread unpickles and sets the Future's result.
6. If a worker dies abruptly (OOM-kill, segfault), the pool becomes **broken** (`BrokenProcessPool`) and pending futures fail.

#### Comparisons

| | `fork` | `spawn` | `forkserver` |
|---|---|---|---|
| Startup speed | Fastest | Slowest (fresh interpreter + imports) | Medium |
| Inherits parent memory | Yes (COW) | No | From the clean server only |
| Safe with threads in parent | **No** (deadlock risk) | Yes | Yes |
| Needs `__main__` guard | No (but good practice) | **Yes** | **Yes** |
| Default | Linux up to 3.13 | macOS (3.8+), Windows | Linux from 3.14 (verify) |

| | Threads | Processes |
|---|---|---|
| Memory | Shared | Separate |
| CPU parallelism (GIL build) | No | Yes |
| Communication cost | ~0 | Pickling + IPC |
| Start cost | Low | High |
| Crash isolation | None | Worker can die alone |

**When to use:** CPU-bound pure-Python work in large chunks - parsing thousands of filings, regex over transcripts, tokenizing, feature computation that will not vectorize. **When not:** tiny tasks (overhead dominates), work that needs large shared mutable state, I/O-bound work (use asyncio/threads). **Advantages:** real multi-core parallelism, crash isolation, sidesteps the GIL. **Limitations:** pickling cost and restrictions, memory duplication, slower startup, harder debugging.

### 3. Theoretical example

**Worked example 1: is the overhead worth it?** (Illustrative numbers - measure on your machine.)

```
Task: count keywords in one transcript
  compute time per task           : 2 ms
  pickling + IPC per task (~1 MB) : 1-3 ms
  -> overhead is as large as the work: little or no speedup, maybe slower

Fix A: chunksize=50 -> one round-trip carries 50 tasks -> IPC overhead amortized 50x
Fix B: send the S3 key (100 bytes) instead of the 1 MB text -> worker downloads/reads itself
Fix C: initializer loads the compiled regex / tokenizer ONCE per worker, not per task
```

**Worked example 2: the missing `__main__` guard under `spawn`.**
```
parent runs script.py -> creates ProcessPoolExecutor -> spawns worker
worker starts a fresh interpreter -> imports script.py as "__mp_main__"
   without guard: module top-level creates ANOTHER pool -> spawns more workers -> ...
   with guard   : `if __name__ == "__main__":` is False in the worker -> only defs load
```

**Worked example 3: fork + copy-on-write and refcounts.** The parent loads a 2 GB lookup table, then forks 8 workers. Right after fork, all 8 share the same physical pages (memory ≈ 2 GB, not 18 GB). But merely *reading* Python objects updates their refcounts, which writes to the page -> the OS copies it -> memory creeps toward 2 GB per worker. Mitigations: `gc.freeze()` before forking, store bulk data in NumPy arrays (one object, not millions) or `shared_memory`, or memory-map a file.

**Analogy:** separate kitchens connected by delivery vans (see Drill-down).

### 4. Code

```python
import re
import time
from concurrent.futures import ProcessPoolExecutor

_PATTERN = None   # per-worker global, set by the initializer

def init_worker() -> None:
    global _PATTERN
    _PATTERN = re.compile(r"\b(revenue|gross margin|guidance|headwind)s?\b", re.I)

def count_keywords(transcript: str) -> dict[str, int]:
    """CPU-bound: regex over a long transcript."""
    counts: dict[str, int] = {}
    for m in _PATTERN.finditer(transcript):
        k = m.group(1).lower()
        counts[k] = counts.get(k, 0) + 1
    return counts

def make_corpus(n: int) -> list[str]:
    base = "Our revenue grew while gross margin faced headwinds; guidance raised. " * 2000
    return [base] * n

if __name__ == "__main__":          # REQUIRED for spawn/forkserver
    docs = make_corpus(64)

    t0 = time.perf_counter()
    init_worker()
    serial = [count_keywords(d) for d in docs]
    t_serial = time.perf_counter() - t0

    t0 = time.perf_counter()
    with ProcessPoolExecutor(max_workers=4, initializer=init_worker) as pool:
        parallel = list(pool.map(count_keywords, docs, chunksize=8))
    t_par = time.perf_counter() - t0

    assert serial == parallel
    print(f"serial {t_serial:.2f}s, 4 processes {t_par:.2f}s")
```

### 5. Common traps and misconceptions

- Missing `__main__` guard -> `RuntimeError` about bootstrapping, or infinite process spawning on macOS/Windows.
- Passing a lambda or a local function -> `PicklingError` / `AttributeError: Can't pickle local object`.
- Sending huge objects per task: pickling cost exceeds the compute saved. Send paths/IDs, let workers read data themselves.
- Forking after creating threads, an event loop, a DB pool, or a CUDA context -> deadlocks or corrupted state. Create resources inside the worker (initializer).
- Expecting globals modified in a worker to appear in the parent. They do not; return results.
- Running a `ProcessPoolExecutor` inside a FastAPI worker that is itself one of N gunicorn workers: N x cores processes. Size pools deliberately or offload CPU work to a separate job service.

---

## B5. asyncio fundamentals

### 1. Definition

**Say it like this:** "**asyncio** is Python's standard-library framework for **single-threaded concurrency** built on an **event loop** and **coroutines**. A coroutine runs until it `await`s an operation that is not ready, then **suspends** and gives control back to the event loop, which runs other ready coroutines and resumes the suspended one when its result arrives. It is **cooperative multitasking**: tasks switch only at `await` points."

### 2. Drill-down

**asyncio** runs many tasks **concurrently on one thread** using an **event loop**. A coroutine (`async def`) runs until it hits `await` on something that is not ready (a network response), then **voluntarily pauses** and gives control back to the loop, which runs another coroutine that *is* ready. This is **cooperative multitasking**.

**Analogy: one chef, many pots.** The chef (event loop thread) puts pasta on to boil (sends an HTTP request) and, instead of staring at it, starts chopping vegetables for another dish (another coroutine). When the timer rings (socket readable), the chef comes back to the pasta. One chef can run 50 dishes - as long as no single task makes the chef stand still (a blocking call).

Vocabulary:
- **Coroutine function**: `async def f()`. Calling it returns a **coroutine object**; nothing runs until it is awaited or scheduled.
- **`await x`**: pause here until `x` (a coroutine, Task or Future) finishes.
- **Task**: a coroutine scheduled on the loop to run concurrently: `asyncio.create_task(coro)` or `tg.create_task(coro)`.
- **Event loop**: the scheduler. `asyncio.run(main())` creates it, runs `main`, cancels leftovers, closes it. One loop per thread.
- Concurrency happens **only at `await` points**. Between awaits your code runs uninterrupted - so asyncio has fewer races than threads, but not zero (check-then-act across an `await` still races).
- Useful 3.11+: `asyncio.TaskGroup`, `asyncio.timeout()`, `asyncio.Runner`; 3.12: `asyncio.eager_task_factory` (tasks start running synchronously until first suspension - speedup when results are often cached).


#### Key terms

| Term | Definition |
|---|---|
| Event loop | The scheduler: runs ready callbacks, waits on sockets/timers via the OS selector, then schedules what became ready. One per thread. |
| Coroutine function | A function defined with `async def`. |
| Coroutine object | What calling it returns; a paused computation that runs only when awaited or wrapped in a Task. |
| Awaitable | Anything usable with `await`: coroutines, Tasks, Futures (objects with `__await__`). |
| Future | Low-level placeholder for a result that will be set later (by a callback, a socket event). |
| Task | A Future subclass that drives a coroutine: it steps the coroutine and reschedules it when the Future it waits on completes. |
| Suspension point | An `await` on something not yet done; the only place a switch can happen. |
| Selector | OS facility for "tell me which sockets are ready" (epoll on Linux, kqueue on macOS). |
| Cooperative vs pre-emptive | Tasks yield voluntarily vs the OS interrupts them at any instruction. |
| Structured concurrency | Child tasks are scoped to a block and cannot outlive it (TaskGroup). |

#### How one turn of the event loop works

1. **Run ready callbacks** in FIFO order. "Stepping a Task" is one such callback: `coro.send(None)` runs the coroutine until it hits an `await` on an unfinished Future.
2. The Task attaches a **done-callback** to that Future ("when you finish, schedule my next step") and returns control to the loop.
3. Compute how long the loop may sleep: zero if callbacks are ready, else until the **earliest timer** (from `asyncio.sleep`, timeouts).
4. Call `selector.select(timeout)` - the thread sleeps in the OS until a socket is ready or the timeout passes.
5. For each ready socket, the protocol/transport code sets results on the relevant Futures -> their done-callbacks (Task steps) are scheduled.
6. Move expired timers' callbacks to the ready queue. Repeat.

#### Comparisons

| | asyncio (cooperative) | Threads (pre-emptive) |
|---|---|---|
| Who decides when to switch | Your code, at `await` | OS / GIL, at any bytecode |
| Race windows | Only across `await`s | Anywhere |
| Cost per concurrent unit | Very small | Larger (stack, OS scheduling) |
| A blocking call... | Freezes **everything** | Freezes only that thread |
| Library support | Needs async libraries | Any library |

| | Coroutine | Task | Future |
|---|---|---|---|
| Created by | Calling `async def` | `create_task`, `tg.create_task` | Loop internals / `loop.create_future()` |
| Runs on its own? | No - only when awaited | Yes, scheduled immediately | Has no code; it is a result slot |
| Cancel? | n/a | `task.cancel()` | `fut.cancel()` |

**When to use asyncio:** thousands of concurrent network operations - LLM API fan-out, crawling, websockets, FastAPI services, streaming responses. **When not:** CPU-heavy work, or codebases built entirely on sync libraries (threads are simpler). **Advantages:** huge concurrency with low memory, explicit switch points, structured cancellation and timeouts. **Limitations:** "function colouring" (async spreads up the call stack), one blocking call stalls all tasks, needs async-native libraries, harder debugging.

### 3. Theoretical example

**Worked example: tick-by-tick trace of three coroutines.**

```python
async def job(name, delay):
    print(f"{name} start"); await asyncio.sleep(delay); print(f"{name} done")
async def main():
    await asyncio.gather(job("A", 0.3), job("B", 0.1), job("C", 0.2))
```

```
t = 0.00  loop turn 1 - ready queue: [step A, step B, step C]
          step A: prints "A start", awaits sleep(0.3) -> timer@0.30 registered, A suspends
          step B: prints "B start", timer@0.10, B suspends
          step C: prints "C start", timer@0.20, C suspends
          ready queue empty -> earliest timer 0.10 -> selector.select(timeout=0.10)  (thread sleeps)
t = 0.10  loop turn 2 - timer B fires -> step B: prints "B done", B returns -> B's result stored
          next timer 0.20 -> sleep 0.10
t = 0.20  loop turn 3 - step C: "C done"
t = 0.30  loop turn 4 - step A: "A done" -> all three finished -> gather's Future completes
          -> step main: gets ["A", "B", "C" results] in INPUT order
total ≈ 0.30 s   (sequential awaits would take 0.6 s)
```

Output order: `A start, B start, C start, B done, C done, A done` - starts in schedule order, finishes in time order.

**Same trace if B wrongly calls `time.sleep(0.1)`:**
```
t = 0.00  step A: timer@0.30 ; step B: time.sleep(0.1) -> THE WHOLE THREAD STOPS 0.1 s
t = 0.10  B finishes; only now does step C run and register timer@0.30 (0.10 + 0.20)
t = 0.30  A and C both done -> total 0.30 here, but during 0.00-0.10 nothing else could run:
          in a web server, every request and health check froze for 100 ms.
```

**Analogy:** one chef, many pots (see Drill-down).

### 4. Code

```python
import asyncio
import random
import time

async def fetch_price(ticker: str) -> tuple[str, float]:
    await asyncio.sleep(random.uniform(0.05, 0.2))   # stands in for `await client.get(...)`
    return ticker, round(random.uniform(10, 500), 2)

async def sequential(tickers):
    return [await fetch_price(t) for t in tickers]       # one at a time

async def concurrent(tickers):
    return await asyncio.gather(*(fetch_price(t) for t in tickers))

async def main():
    tickers = [f"T{i:04d}" for i in range(50)]
    t0 = time.perf_counter(); await sequential(tickers)
    print(f"sequential: {time.perf_counter() - t0:.2f}s")    # ~6s
    t0 = time.perf_counter(); res = await concurrent(tickers)
    print(f"concurrent: {time.perf_counter() - t0:.2f}s, {len(res)} prices")  # ~0.2s

asyncio.run(main())
```

### 5. Common traps and misconceptions

- **Calling a coroutine without `await`**: `fetch_price("AAPL")` does nothing and warns `RuntimeWarning: coroutine ... was never awaited`.
- **`await` in a loop = sequential.** `for t in tickers: await fetch(t)` is no faster than sync code. Create tasks / gather.
- **Fire-and-forget tasks get garbage-collected**: the loop keeps only weak references to tasks. Keep a strong reference (`background_tasks.add(task); task.add_done_callback(background_tasks.discard)`) or, better, use a TaskGroup.
- **Blocking calls** inside `async def` (`time.sleep`, `requests.get`, heavy parsing) freeze every other task - see B7.
- `asyncio.run()` inside an already-running loop (Jupyter, FastAPI handler) -> `RuntimeError: asyncio.run() cannot be called from a running event loop`. Just `await`.
- asyncio primitives (`asyncio.Lock`, `Queue`) are **not thread-safe**. From another thread use `asyncio.run_coroutine_threadsafe(coro, loop)` or `loop.call_soon_threadsafe`.

---

## B6. gather vs TaskGroup vs as_completed vs wait

### 1. Definition

**Say it like this:**
- "**`asyncio.gather`** runs awaitables concurrently and returns their results **in input order**; by default the first exception propagates to the caller **but the other tasks keep running**; with `return_exceptions=True` exceptions are returned as results."
- "**`asyncio.TaskGroup`** (3.11+) is a **structured-concurrency** context manager: it waits for all child tasks, and if any child fails it **cancels the rest** and raises an **`ExceptionGroup`**."
- "**`asyncio.as_completed`** yields awaitables **in completion order**."
- "**`asyncio.wait`** returns `(done, pending)` sets according to `return_when` - `FIRST_COMPLETED`, `FIRST_EXCEPTION` or `ALL_COMPLETED` - and does not cancel anything."

### 2. Drill-down

Four ways to run many awaitables and collect results. The difference is **ordering** and **what happens when one fails**.

**Analogy: sending 10 analysts to fetch reports.**
- `gather` = "Bring me all 10 reports in the order I listed them." If one analyst trips, you hear about it immediately, but **the other nine keep walking** (they are not recalled).
- `TaskGroup` = "We work as a team. If anyone fails, **everyone stops** and comes back, and I get a list of everything that went wrong." (structured concurrency)
- `as_completed` = "Hand me each report the moment it is ready, whatever the order."
- `wait` = "Wake me when the first one is done / when all are done / when the first one fails, and tell me which are done and which are pending."

| | Result order | On one failure | Typical use |
|---|---|---|---|
| `asyncio.gather(*aws)` | input order | first exception raised to the awaiter; **others keep running**, not cancelled | simple fan-out where you want ordered results |
| `gather(..., return_exceptions=True)` | input order | exceptions returned as values; nothing raised | best-effort batch ("summarize what you can") |
| `asyncio.TaskGroup()` (3.11+) | you hold the tasks | **cancels all siblings**, raises `ExceptionGroup` | all-or-nothing work; no leaked tasks |
| `asyncio.as_completed(aws, timeout=)` | completion order | the failing one raises when you await it | progress, streaming results, early exit; 3.13+ also usable with `async for` and yields the original tasks (verify) |
| `asyncio.wait(tasks, return_when=...)` | sets (done, pending) | you inspect | first-wins (hedged requests), custom control; does **not** cancel pending |


#### Key terms

| Term | Definition |
|---|---|
| Fan-out / fan-in | Start many concurrent operations / collect their results. |
| Structured concurrency | Every task has an owner scope; when the scope exits, all its tasks are finished or cancelled - no orphans. |
| Leaked (orphan) task | A task still running after the code that started it has moved on or failed. |
| Hedged request | Send the same request to several replicas and take the first answer. |
| "Task exception was never retrieved" | Warning logged when a failed task is garbage-collected without anyone reading its exception. |

#### How they behave internally

- **gather:** wraps each awaitable in a Task, creates an outer Future, and adds a done-callback to every child. Without `return_exceptions`, the **first** child exception is set on the outer Future immediately; remaining children are **not touched**. If the outer gather is cancelled, it cancels all children.
- **TaskGroup:** `create_task` registers children. On the first child failure (other than cancellation) it records the error, **cancels every other child and the body of the `async with` block** (at its next `await`), waits for all of them to finish, then raises a `BaseExceptionGroup` of all collected errors. On normal exit `__aexit__` waits for all children.
- **as_completed:** puts a done-callback on each input that pushes it into an internal queue; each iteration waits for the next item from that queue.
- **wait:** registers callbacks and returns when the `return_when` condition is met; pending tasks keep running.

**When to use which:** TaskGroup by default for new code (no leaks, clear failure semantics); `gather(return_exceptions=True)` for best-effort batches when you need ordered results; `as_completed` to stream progress or stop early; `wait(FIRST_COMPLETED)` for races, hedging, or "process whichever finishes first, then top up". **Advantages of TaskGroup:** no orphans, all errors reported. **Limitation:** all-or-nothing unless you catch per item.

### 3. Theoretical example

**Worked example: one failure, four behaviours.** Tasks: A (succeeds at 1.0 s), B (raises `ValueError` at 0.2 s), C (succeeds at 2.0 s).

```
time      0.0        0.2              1.0          2.0
A         ───────────────────────────► ok
B         ─────────► ValueError
C         ──────────────────────────────────────────► ok

gather (default):
  0.2 s  awaiting code receives ValueError
         A and C KEEP RUNNING (still calling the LLM, still billed); their results are discarded
  2.0 s  C finishes in the background, nobody listens

gather(return_exceptions=True):
  2.0 s  returns [resultA, ValueError(...), resultC]   (input order, waits for all)

TaskGroup:
  0.2 s  B fails -> TaskGroup cancels A and C (CancelledError raised at their current await)
  ~0.2 s A and C finish cancelling -> ExceptionGroup([ValueError]) raised from `async with`

as_completed:
  0.2 s  first item awaited -> raises ValueError (handle it, continue the loop)
  1.0 s  next -> resultA
  2.0 s  next -> resultC
```

Cost lens for an LLM batch: with plain `gather`, a bug in document 3 still lets 9,999 other paid calls run while your code has already given up - wasted money and quota. With TaskGroup, a bug stops the batch fast; with per-item `try/except` inside the TaskGroup, you get best-effort **and** no orphans.

**Analogy:** sending 10 analysts out for reports (see Drill-down).

### 4. Code

```python
import asyncio
import random

async def summarize(doc_id: int) -> str:
    await asyncio.sleep(random.uniform(0.01, 0.1))
    if doc_id == 3:
        raise ValueError(f"doc {doc_id}: model returned invalid JSON")
    return f"summary-{doc_id}"

async def demo():
    ids = range(6)

    # 1. gather with return_exceptions: best-effort batch, ordered
    results = await asyncio.gather(*(summarize(i) for i in ids), return_exceptions=True)
    ok = [r for r in results if not isinstance(r, Exception)]
    failed = [(i, r) for i, r in zip(ids, results) if isinstance(r, Exception)]
    print(len(ok), "ok;", failed)

    # 2. TaskGroup: all-or-nothing, siblings cancelled on failure
    try:
        async with asyncio.TaskGroup() as tg:
            tasks = [tg.create_task(summarize(i)) for i in ids]
        print([t.result() for t in tasks])       # only reached if all succeeded
    except* ValueError as eg:
        print("TaskGroup failed:", [str(e) for e in eg.exceptions])

    # 3. as_completed: handle each as soon as it is done
    for fut in asyncio.as_completed([summarize(i) for i in ids if i != 3]):
        print("done:", await fut)

    # 4. wait FIRST_COMPLETED: hedged request - take the fastest replica
    replicas = [asyncio.create_task(summarize(10 + r)) for r in range(3)]
    done, pending = await asyncio.wait(replicas, return_when=asyncio.FIRST_COMPLETED)
    for p in pending:
        p.cancel()                                # wait() does not cancel for you
    print("fastest:", done.pop().result())

asyncio.run(demo())
```

Pattern for "best effort, but structured": inside a TaskGroup, wrap each child in its own `try/except` that records the error and returns `None`, so one bad document does not cancel the batch but you still get no leaked tasks.

### 5. Common traps and misconceptions

- Thinking `gather` cancels the other tasks when one fails. It does not (unless `gather` itself is cancelled). Leaked tasks keep calling the LLM API and spending money.
- Using a TaskGroup for a best-effort batch: one malformed transcript cancels 9,999 others. Catch per item inside.
- `except ValueError` around a TaskGroup never matches - it raises an `ExceptionGroup`. Use `except*`.
- `asyncio.wait` with bare coroutines: since 3.11 it requires Tasks/Futures (passing coroutines raises `TypeError`).
- Gathering 100,000 coroutines at once: no concurrency limit, memory for all of them, and a thundering herd on the API. Bound it (B9).

---

## B7. The blocking-call trap, `to_thread`, `run_in_executor`

### 1. Definition

**Say it like this:** "A **blocking call** is one that holds the calling thread until it completes without yielding to the event loop - `time.sleep`, `requests.get`, a sync database driver, or heavy CPU work. Inside a coroutine it **stalls every task on that loop**. `asyncio.to_thread` runs a blocking function in a worker thread and returns an awaitable; `loop.run_in_executor` does the same with any executor, including a **process pool** for CPU-bound work."

### 2. Drill-down

The event loop is **one thread**. If any coroutine calls something that blocks without `await` - `time.sleep(1)`, `requests.get(...)`, a sync DB driver, `boto3`, a 2-second PDF parse - **the whole loop stops**: every other request, heartbeat and timeout freezes.

**Analogy:** the one chef from B5 decides to stand and watch a single pot for ten minutes. Every other dish burns.

Fixes:
- Use an **async library**: `httpx.AsyncClient`/`aiohttp` instead of `requests`, `asyncpg`/SQLAlchemy async instead of `psycopg2`, `aioboto3`/`aiobotocore` instead of `boto3`, `redis.asyncio` instead of `redis`.
- For blocking **I/O** you cannot replace: `await asyncio.to_thread(fn, *args)` (3.9+), which runs it in the loop's default thread pool.
- For **CPU-bound** work: `await loop.run_in_executor(process_pool, fn, *args)` with a `ProcessPoolExecutor` (to_thread will not help pure-Python CPU work because of the GIL).
- Detect it: `asyncio.run(main(), debug=True)` or `PYTHONASYNCIODEBUG=1` logs callbacks slower than `loop.slow_callback_duration` (default 0.1 s). `py-spy dump` on a stuck process shows the blocking frame.
- **FastAPI note:** a `def` (sync) endpoint is run in a thread pool (anyio, ~40 threads by default - verify); an `async def` endpoint runs **on the loop**. A blocking call inside an `async def` endpoint is the single most common FastAPI performance bug.


#### Key terms

| Term | Definition |
|---|---|
| Blocking I/O | The call waits inside the OS until data arrives; the thread can do nothing else. |
| Non-blocking I/O | The call returns immediately ("not ready yet"); readiness is reported later by the selector. asyncio is built on this. |
| Event-loop lag | Delay between when a callback should run and when it actually runs; grows when something blocks. |
| Default executor | The loop's `ThreadPoolExecutor` used by `to_thread` / `run_in_executor(None, ...)`. |
| Slow callback | In debug mode, a callback/step exceeding `slow_callback_duration` (0.1 s) is logged. |
| Context variables | `contextvars` (e.g. request IDs); `to_thread` copies them into the worker thread. |

#### How `to_thread` works internally

1. Copy the current `contextvars` context.
2. Call `loop.run_in_executor(None, ctx.run, fn, *args)` -> submits to the default thread pool -> returns a `concurrent.futures.Future`.
3. Wrap it in an asyncio Future (`asyncio.wrap_future`).
4. When the thread finishes, it uses `loop.call_soon_threadsafe` to set the result on the asyncio Future.
5. The awaiting coroutine resumes on the loop thread.

#### Comparisons

| Option | Runs where | Helps I/O? | Helps CPU? | When |
|---|---|---|---|---|
| Async-native library (httpx, asyncpg, aioboto3) | On the loop | **Best** | No | Always the first choice |
| `asyncio.to_thread(fn)` | Default thread pool | Yes | Only if `fn` releases the GIL (NumPy, hashing) | Occasional sync call with no async alternative |
| `run_in_executor(thread_pool, fn)` | Your sized thread pool | Yes | Same as above | Many sync calls; isolate them from the default pool |
| `run_in_executor(process_pool, fn)` | Another process | n/a | **Yes** | Parsing, tokenizing, regex-heavy pure Python |
| A separate worker service (SQS + workers) | Other machines | Yes | Yes | Heavy or long jobs; keep the API responsive |

**Advantages:** keeps the loop responsive without rewriting everything. **Limitations:** thread pools are finite (calls queue), threads cannot be force-cancelled (cancelling the awaiting task does not stop the thread), process pools add pickling overhead.

### 3. Theoretical example

**Worked example: 100 concurrent requests, each doing a 50 ms database query.**

```
Sync driver inside `async def` (blocking the loop):
  req1 query  ██████ 50 ms
  req2 query        ██████            each waits for the previous one
  ...
  req100 query                                   ██████
  -> last request finishes after 100 × 50 ms = 5.0 s; p99 latency ≈ 5 s

Async driver (await conn.fetch(...)):
  req1..req100 send queries at ~t=0, all wait concurrently
  -> all finish around 50 ms + DB processing; p99 ≈ tens of ms (bounded by pool size)

to_thread with a 40-thread pool:
  first 40 run concurrently, next 40 wait for a free thread, ...
  -> ceil(100/40) = 3 rounds × 50 ms ≈ 150 ms worst case
```

**Event-loop lag picture:**
```
expected heartbeat every 100 ms:  |    |    |    |    |
actual with a 500 ms block:       |                        |  |  |    <- 4 beats missed
```
In Kubernetes this is how a health check times out and a healthy pod gets restarted.

**Analogy:** the chef staring at one pot (see Drill-down).

### 4. Code

```python
import asyncio
import time
from concurrent.futures import ProcessPoolExecutor

def blocking_vendor_sdk_call(ticker: str) -> float:
    time.sleep(0.5)                      # e.g. a sync SDK with no async version
    return 189.5

def parse_10k(text: str) -> int:         # CPU-bound pure Python
    return sum(len(w) for w in text.split())

async def heartbeat():
    for _ in range(5):
        print("  heartbeat", round(time.perf_counter(), 2))
        await asyncio.sleep(0.1)

async def bad():
    blocking_vendor_sdk_call("AAPL")     # freezes heartbeat for 0.5s

async def good(pool: ProcessPoolExecutor):
    loop = asyncio.get_running_loop()
    price = await asyncio.to_thread(blocking_vendor_sdk_call, "AAPL")
    words = await loop.run_in_executor(pool, parse_10k, "Item 7. MD&A " * 100_000)
    return price, words

async def main():
    print("bad:");  await asyncio.gather(heartbeat(), bad())
    with ProcessPoolExecutor(max_workers=2) as pool:
        print("good:"); print(await asyncio.gather(heartbeat(), good(pool)))

if __name__ == "__main__":
    asyncio.run(main())
```

### 5. Common traps and misconceptions

- `time.sleep` instead of `await asyncio.sleep` in async code.
- Calling a "sync wrapper" of an async SDK from async code (some SDKs run their own loop - deadlock or `RuntimeError`).
- Pushing everything into `to_thread` - the default executor is bounded, so you just queue up there. Size it or use a dedicated executor.
- Using `to_thread` for CPU work and expecting parallelism (GIL). Exception: NumPy/large C calls that release the GIL do benefit.
- Heavy JSON serialization of large responses (`json.dumps` of 50 MB) is CPU work on the loop too. Consider `orjson`, streaming, or an executor.

---

## B8. Queues, producer-consumer, backpressure

### 1. Definition

**Say it like this:** "A **queue** is a first-in, first-out buffer that decouples **producers**, which create work, from **consumers**, which process it. A **bounded queue** has a maximum size; when it is full, producers must wait, which propagates **backpressure** upstream - slowing the producer to the consumer's pace and capping memory use."

- **Backpressure (definition):** "a feedback mechanism by which a slow downstream stage signals or forces upstream stages to slow down, instead of letting work pile up without limit."

### 2. Drill-down

A **queue** decouples producers (things that create work) from consumers (things that do work). A **bounded** queue (`maxsize=N`) adds **backpressure**: when consumers fall behind, the producer blocks on `put()` instead of piling unlimited work into memory.

**Analogy: a conveyor belt with limited length.** The person loading boxes (producer) has to pause when the belt is full, so the packers (consumers) are never buried. An unbounded queue is a belt that extends forever - until the factory floor (RAM) runs out.

Three queues, three worlds:

| Queue | For | Blocking style | Notes |
|---|---|---|---|
| `queue.Queue` | threads | blocking `put/get(timeout=)` | thread-safe; `task_done()` + `join()`; `shutdown()` (3.13+) |
| `asyncio.Queue` | coroutines in one loop | `await put/get` | **not thread-safe**; `task_done()` + `join()`; `shutdown()` (3.13+) raises `QueueShutDown` |
| `multiprocessing.Queue` | processes | blocking | items are pickled; a feeder thread flushes data - drain it before `join()`ing the producer process or you can deadlock |
| SQS / Redis streams / Kafka | services | n/a | durable; survives restarts; use for real pipelines across pods |

Shutdown signalling options: a **sentinel** (`None`) per consumer, `queue.join()` + cancel the consumers, or 3.13's `Queue.shutdown()`.


#### Key terms

| Term | Definition |
|---|---|
| Producer / consumer | Code that puts items on / takes items off the queue. |
| FIFO / LIFO / priority queue | First-in-first-out / last-in-first-out / smallest-priority-first (`PriorityQueue`). |
| Bounded vs unbounded | Has `maxsize` vs grows without limit. |
| Sentinel (poison pill) | Special item (e.g. `None`) telling a consumer to stop. |
| `task_done()` / `join()` | Consumer marks an item finished / waiter blocks until every put item is marked done. |
| Fan-out / fan-in | One producer feeding many consumers / many producers feeding one consumer. |
| Dead-letter queue (DLQ) | Where items that failed too many times are parked for inspection. |
| At-least-once delivery | Durable queues (SQS) may deliver a message more than once - consumers must be idempotent. |
| Idempotent | Processing the same item twice has the same effect as once (e.g. upsert by `doc_id`). |
| Visibility timeout (SQS) | After a consumer receives a message it is hidden for N seconds; if not deleted in time, it reappears. |

#### How `asyncio.Queue` works internally

- Items live in a `deque`. Two waiter lists hold Futures: **getters** (consumers waiting on an empty queue) and **putters** (producers waiting on a full queue).
- `await q.get()` on an empty queue creates a Future, appends it to getters, and awaits it. `put` adds an item and wakes the first getter.
- `await q.put(x)` on a full queue parks in putters until a `get` frees space - **this wait is the backpressure**.
- An unfinished-task counter supports `task_done()` / `join()`.

#### Backpressure strategies compared

| Strategy | What happens when consumers are slow | Good for |
|---|---|---|
| Block (bounded queue) | Producer waits | Batch pipelines where every item matters |
| Reject (HTTP 429/503) | Caller is told to retry later | Public APIs, protecting a service |
| Drop / load-shed | Excess items discarded (newest or oldest) | Real-time ticks where only the latest price matters |
| Sample / coalesce | Keep one per key or per interval | Metrics, quote updates |
| Spill to durable storage | Overflow goes to SQS/Kafka/disk | Large, must-not-lose workloads |

**When to use a queue:** stages with different speeds (download fast, LLM slow), many workers sharing work, smoothing bursts. **When not:** a simple bounded fan-out where a semaphore is enough. **Advantages:** decoupling, natural backpressure, easy scaling of consumers. **Limitations:** in-memory queues vanish on crash; ordering and exactly-once semantics are hard across services.

### 3. Theoretical example

**Worked example: rate mismatch with and without a bound.** (Illustrative numbers.)

```
producer (download transcripts)  : 50 docs/s
consumers (20 workers × 1 doc/s) : 20 docs/s
average transcript in memory     : 200 KB

UNBOUNDED queue:
  backlog grows 50 - 20 = 30 docs/s
  memory grows 30 × 200 KB = 6 MB/s
  after 10 minutes: 18,000 docs ≈ 3.6 GB queued -> container OOM-killed, all progress lost

BOUNDED queue (maxsize = 50):
  t ≈ 1.7 s queue reaches 50 (30 docs/s × 1.7 s) -> `await put` starts waiting
  producer now runs at exactly 20 docs/s (one put per get)
  memory capped at 50 × 200 KB = 10 MB
  time an item waits in the queue (Little's law): 50 / 20 per s = 2.5 s
```

**Shutdown trace with `join()` + cancel:**
```
producer puts the last item -> returns
main: await q.join()  -> waits until unfinished counter == 0 (every item task_done'd)
main: cancel workers  -> each is parked in `await q.get()` -> CancelledError -> exits
main: gather(workers, return_exceptions=True) -> all finished cleanly
```

**Analogy:** a conveyor belt of fixed length (see Drill-down).

### 4. Code - async producer-consumer pipeline (download -> parse -> summarize)

```python
import asyncio
import random

async def download(doc_id: int) -> str:
    await asyncio.sleep(random.uniform(0.01, 0.03))
    return f"transcript {doc_id} " * 50

async def summarize(text: str) -> str:
    await asyncio.sleep(random.uniform(0.05, 0.1))     # LLM call: the slow stage
    return text[:20]

async def producer(ids, raw_q: asyncio.Queue):
    for doc_id in ids:
        await raw_q.put((doc_id, await download(doc_id)))   # blocks when raw_q is full

async def summarizer(raw_q: asyncio.Queue, results: dict[int, str]):
    while True:
        doc_id, text = await raw_q.get()
        try:
            results[doc_id] = await summarize(text)
        except Exception as e:
            results[doc_id] = f"ERROR: {e}"
        finally:
            raw_q.task_done()

async def main():
    raw_q: asyncio.Queue = asyncio.Queue(maxsize=50)    # backpressure
    results: dict[int, str] = {}
    workers = [asyncio.create_task(summarizer(raw_q, results)) for _ in range(20)]
    await producer(range(500), raw_q)
    await raw_q.join()                                   # wait until every item is processed
    for w in workers:
        w.cancel()                                       # consumers loop forever; stop them
    await asyncio.gather(*workers, return_exceptions=True)
    print(len(results), "summaries")

asyncio.run(main())
```

### 5. Common traps and misconceptions

- **Unbounded queue** + fast producer + slow LLM = memory grows until OOM-kill.
- Forgetting `task_done()` (put it in `finally`) -> `join()` hangs forever.
- A consumer that dies on an exception silently reduces throughput; wrap the body in try/except and log.
- Mixing worlds: `queue.Queue.get()` inside async code blocks the loop; `asyncio.Queue` from another thread is unsafe.
- In-memory queues lose everything on a crash or deploy. For work that must survive restarts use SQS (visibility timeout, DLQ) and idempotent consumers.

---

## B9. Bounded concurrency: 10,000 docs, max 20 in flight

### 1. Definition

**Say it like this:** "**Bounded concurrency** limits how many operations run at the same time. It is usually implemented with a **semaphore** - a counter of N permits that a task acquires before the operation and releases after it - or with a fixed pool of N workers pulling from a queue. It protects downstream services, connection pools and memory. It is different from **rate limiting**, which caps operations **per unit of time**."

### 2. Drill-down

**Bounded concurrency** means "never more than N operations at the same time". You need it because LLM providers enforce concurrency and rate limits, your HTTP pool has a size, and your memory is finite. Two standard patterns:

1. **Semaphore**: create all tasks, but each must acquire one of N permits before doing the call.
2. **Worker pool**: start exactly N workers that pull from a queue. Better for very large or streaming inputs because you do not create 10,000 (or 10 million) task objects up front.

**Analogy: a semaphore is a car park with 20 spaces and a barrier.** Cars (tasks) queue at the barrier; one leaves, the next enters.

Important distinction to say out loud: **concurrency limit** (max in flight, e.g. 20) is not the same as a **rate limit** (max per time window, e.g. 500 RPM or 200k tokens/min). With 2-second calls, 20 in flight is about 600 RPM, which would *exceed* a 500 RPM limit, so you often need both a semaphore and a token bucket (B12).


#### Key terms

| Term | Definition |
|---|---|
| Semaphore | Counter with `acquire` (decrement, wait if zero) and `release` (increment, wake a waiter). |
| Permit | One unit of the semaphore's capacity = one operation allowed in flight. |
| `BoundedSemaphore` | Raises if released more times than acquired (catches bugs). |
| Mutex | A semaphore with N = 1 (plus ownership semantics in a `Lock`). |
| Worker pool | N long-lived consumers; concurrency = N by construction. |
| Concurrency limit | Max operations in flight at once (e.g. 20). |
| Rate limit | Max operations per time window (e.g. 500 per minute; also tokens per minute for LLMs). |
| Little's law | in-flight = rate × latency; links the two limits. |

#### How `asyncio.Semaphore` works internally

1. Holds an integer `_value` (permits left) and a deque of waiter Futures.
2. `acquire()`: if `_value > 0` and nobody is queued, decrement and continue immediately; else create a Future, append to waiters, await it.
3. `release()`: increment `_value` and wake the **first** waiter (FIFO fairness).
4. `async with sem:` = acquire on entry, release in `finally` on exit - so permits return even on exceptions or cancellation.

#### Comparisons

| | Semaphore | Worker pool + queue | Token bucket (B12) | HTTP client pool limit (httpx `Limits`) |
|---|---|---|---|---|
| Limits | In-flight count | In-flight count | Rate over time | Open connections |
| Memory for 10M items | Grows if you create 10M tasks | Constant (bounded queue) | n/a | n/a |
| Ordering | Roughly FIFO | Queue order | n/a | n/a |
| Best for | Up to tens of thousands of known items | Huge / streaming inputs, multi-stage pipelines | Provider RPM/TPM quotas | Socket hygiene |

**When to use:** any fan-out to a shared resource (LLM API, database, vendor price API, S3). **When not:** a single call. **Advantages:** simple, cheap, explicit. **Limitations:** per-process only (8 pods × 20 = 160 in flight), does not limit *rate*, a stuck call holds a permit forever unless you add a timeout.

### 3. Theoretical example

**Worked example 1: a semaphore with 2 permits and 4 tasks (each call takes 1 s).**

```
t=0.0  A acquire -> permits 2->1, A calls API
       B acquire -> permits 1->0, B calls API
       C acquire -> 0 permits -> C waits  (waiters: [C])
       D acquire -> waits                (waiters: [C, D])
t=1.0  A done -> release -> wakes C -> C calls API (permits stay 0)
       B done -> release -> wakes D -> D calls API
t=2.0  C done -> release -> permits 0->1
       D done -> release -> permits 1->2
total 2 s; never more than 2 calls in flight
```

**Worked example 2: does "20 in flight" respect "500 RPM"?** Average latency 2 s.
```
throughput = in-flight / latency = 20 / 2 s = 10 req/s = 600 RPM   -> EXCEEDS 500 RPM -> 429s
max concurrency for 500 RPM = (500/60) × 2 ≈ 16.7 -> 16
but latency varies (1-8 s for long transcripts), so instead of tuning N by hand:
    semaphore(20) for the connection/memory bound  +  token bucket(500/min) for the quota
```

**Worked example 3: tokens per minute.** Limit 200,000 TPM; average transcript summary call uses 6,000 input + 500 output tokens = 6,500 tokens.
```
max calls per minute by tokens = 200,000 / 6,500 ≈ 30 calls/min    <- far below 500 RPM!
```
So for long documents the **token** budget is the real constraint: acquire `estimated_tokens` from a token bucket, not 1.

**Analogy:** a car park with 20 spaces (see Drill-down).

### 4. Code - semaphore + retries + per-doc error capture + progress

```python
import asyncio
import random
import time

MAX_IN_FLIGHT = 20

class TransientLLMError(Exception): ...

async def call_llm(doc: str) -> str:
    """Stand-in for `await client.messages.create(...)` / `await httpx_client.post(...)`."""
    await asyncio.sleep(random.uniform(0.05, 0.15))
    if random.random() < 0.05:
        raise TransientLLMError("429 Too Many Requests")
    return f"summary of {doc[:12]}"

async def summarize_one(doc_id: int, doc: str, sem: asyncio.Semaphore, stats: dict) -> tuple[int, str | None]:
    async with sem:                                   # at most MAX_IN_FLIGHT inside
        stats["in_flight"] += 1
        stats["peak"] = max(stats["peak"], stats["in_flight"])
        try:
            for attempt in range(4):
                try:
                    async with asyncio.timeout(30):   # per-call timeout (3.11+)
                        return doc_id, await call_llm(doc)
                except (TransientLLMError, TimeoutError):
                    if attempt == 3:
                        return doc_id, None           # give up; record as failed
                    await asyncio.sleep(min(10, 0.1 * 2 ** attempt) * random.random())
        finally:
            stats["in_flight"] -= 1

async def main():
    docs = [f"AAPL Q{i % 4 + 1} earnings call transcript ..." for i in range(1000)]
    sem = asyncio.Semaphore(MAX_IN_FLIGHT)
    stats = {"in_flight": 0, "peak": 0}
    t0 = time.perf_counter()
    results: dict[int, str | None] = {}
    tasks = [summarize_one(i, d, sem, stats) for i, d in enumerate(docs)]
    for n, fut in enumerate(asyncio.as_completed(tasks), 1):
        doc_id, summary = await fut
        results[doc_id] = summary
        if n % 250 == 0:
            print(f"{n}/{len(docs)} done")
    failed = [i for i, s in results.items() if s is None]
    print(f"peak in flight={stats['peak']}, failed={len(failed)}, {time.perf_counter() - t0:.1f}s")

asyncio.run(main())
```

### 4. Code - worker-pool version (constant memory for any input size)

```python
import asyncio

async def worker(name: int, q: asyncio.Queue, out: list):
    while True:
        item = await q.get()
        try:
            if item is None:            # sentinel: stop
                return
            await asyncio.sleep(0.01)   # call_llm(item)
            out.append(item)
        finally:
            q.task_done()

async def run_pool(items, n_workers: int = 20):
    q: asyncio.Queue = asyncio.Queue(maxsize=n_workers * 2)
    out: list = []
    async with asyncio.TaskGroup() as tg:
        for i in range(n_workers):
            tg.create_task(worker(i, q, out))
        for item in items:               # could be a generator over S3 keys
            await q.put(item)            # backpressure
        for _ in range(n_workers):
            await q.put(None)
    return out

print(len(asyncio.run(run_pool(range(10_000)))))
```

### 5. Common traps and misconceptions

- Acquiring the semaphore **outside** the retry loop vs inside: inside means a retrying task gives up its slot while sleeping (fairer); outside keeps the slot during backoff (gentler on the provider). Choose deliberately.
- Semaphore around task *creation* instead of around the call - no limit at all.
- Concurrency of 20 per process x 8 pods = 160. Limits that must be global need a shared limiter (Redis) or a central queue.
- Forgetting the provider counts **tokens per minute** too; long transcripts hit TPM long before RPM.
- Results in memory only: checkpoint completed doc IDs (DB/S3) so a restart does not redo (and re-pay for) 9,000 calls.

---

## B10. Timeouts and cancellation

### 1. Definition

**Say it like this:** "A **timeout** is an upper bound on how long you wait for an operation before giving up; a **deadline** is the absolute time by which a whole request must finish. **Cancellation** is asking a running task to stop. In asyncio, `task.cancel()` raises **`CancelledError` inside the coroutine at its current `await`**, so the coroutine can clean up in `finally` and must re-raise. `asyncio.timeout()` (3.11+) cancels the block when time runs out and converts that cancellation into a `TimeoutError`; `asyncio.shield()` protects an inner operation from being cancelled when its waiter is."

### 2. Drill-down

#### Key terms

| Term | Definition |
|---|---|
| Timeout | Relative limit: "at most 10 s for this call". |
| Deadline | Absolute limit: "everything must finish by 12:00:05"; each step gets the time that is left. |
| Deadline propagation | Passing the remaining budget to downstream calls so inner timeouts never exceed the outer one. |
| Cancellation | A request to stop; in asyncio it is **cooperative** - delivered at the next `await`. |
| `CancelledError` | The exception used to deliver cancellation; a `BaseException` since 3.8. |
| `asyncio.timeout(s)` / `timeout_at(t)` | Async context managers enforcing a relative / absolute limit on a block (3.11+). |
| `asyncio.wait_for(aw, s)` | Older function form; since 3.12 implemented on top of `asyncio.timeout`. |
| `asyncio.shield(aw)` | Wraps `aw` so cancelling the waiter does not cancel `aw` itself. |
| `Task.cancelling()` / `uncancel()` | 3.11 counters that let structured tools (timeouts, TaskGroups) tell their own cancellations apart from external ones. |
| httpx timeout types | `connect` (open TCP/TLS), `read` (gap between received bytes), `write`, `pool` (waiting for a free pooled connection). |

#### How `asyncio.timeout` works internally

1. On entry it records the current task and schedules a loop callback at the deadline.
2. If the block finishes first, the callback is cancelled; nothing happens.
3. If the deadline arrives first, the callback calls `task.cancel()`.
4. `CancelledError` is raised at whatever `await` the block is suspended on; `finally` blocks run as it propagates.
5. In `__aexit__`, the context manager checks (via `uncancel()`) that the cancellation was **its own**, and converts it to `TimeoutError`. If someone else also cancelled the task, the `CancelledError` keeps propagating - which is why you must not swallow it.

#### Comparisons

| | `asyncio.timeout(s)` | `asyncio.wait_for(aw, s)` | `asyncio.timeout_at(t)` | Client-level timeout (httpx) |
|---|---|---|---|---|
| Form | Context manager over a block | Function over one awaitable | Context manager, absolute | Per request / per client config |
| Covers | Many awaits (retries included) | One awaitable | Many awaits | Only network phases of one request |
| Best for | Per-step and per-request budgets | Older code, one-liners | Whole-batch deadlines | Always on; first line of defence |

| | Timeout | Cancellation | Shield |
|---|---|---|---|
| Question it answers | "How long am I willing to wait?" | "Stop this now" | "Let this finish even if I stop waiting" |
| Example | LLM call > 30 s -> give up | Client disconnected, shutdown | Save an already-paid-for summary to the DB |

**Where to put timeouts:** on **every** network call (connect + read), around each retry attempt, and an **overall deadline** around the whole request so retries cannot exceed the user's patience. **Advantages:** bounded latency, no hung workers, frees resources. **Limitations:** cancellation is cooperative - a CPU loop without `await`, or a blocking call in a thread, **cannot be interrupted**; a timed-out request may still have succeeded on the server (so make writes idempotent).

### 3. Theoretical example

**Worked example 1: a 2 s timeout around a call that takes 5 s.**
```
t=0.0  enter `async with asyncio.timeout(2)` -> callback scheduled at t=2.0
       await client.post(...)  -> task suspends
t=2.0  callback fires -> task.cancel()
       CancelledError raised at the `await client.post` line
       httpx closes/returns the connection; your `finally` runs
       timeout.__aexit__ sees its own cancellation -> raises TimeoutError instead
t=2.0  caller's `except TimeoutError:` -> record "doc 42 timed out", maybe retry
```

**Worked example 2: deadline propagation for an API with a 10 s SLA.**
```
request arrives, deadline = now + 10 s
  retrieval (vector search)  : used 1.2 s   -> remaining 8.8 s
  LLM call                   : timeout = min(30 s default, remaining - 0.5 s buffer) = 8.3 s
  first attempt fails at 3 s : remaining 5.3 s -> one retry allowed with 4.8 s timeout
  if remaining < 1 s         : skip retry, return a graceful "partial answer" response
```
Without propagation, three nested 30 s timeouts with 3 retries each can hold a request for minutes.

**Worked example 3: shield.** The LLM summary for a 10-K finished (tokens are paid for), and the code is now saving it. The HTTP client disconnects, cancelling the handler.
```
without shield: CancelledError hits `await save(summary)` -> write aborted -> money wasted
with shield:    await asyncio.shield(save_task) -> the handler is cancelled,
                save_task keeps running to completion in the background
```
Keep a reference to `save_task` (and drain it at shutdown), otherwise it can be garbage-collected or cut off when the loop stops.

**Analogy:** a timeout is a kitchen timer; cancellation is the manager telling the cook "stop that dish" - the cook only hears it between steps (at an `await`), then cleans the station (finally) before leaving. Shield is "finish plating this one, it's already sold".

### 4. Code

```python
import asyncio

async def slow_llm_call(doc_id: int, seconds: float = 5) -> str:
    try:
        await asyncio.sleep(seconds)                 # stands in for await client.post(...)
        return f"summary {doc_id}"
    except asyncio.CancelledError:
        print(f"  cleanup for doc {doc_id}")          # release resources, log
        raise                                         # ALWAYS re-raise

async def save(summary: str) -> None:
    await asyncio.sleep(0.5)
    print("  saved", summary)

async def main():
    try:
        async with asyncio.timeout(1):               # 3.11+
            await slow_llm_call(1)
    except TimeoutError:                             # builtin TimeoutError (3.11+ alias)
        print("doc 1 timed out")

    try:
        await asyncio.wait_for(slow_llm_call(2), timeout=1)
    except TimeoutError:
        print("doc 2 timed out (wait_for)")

    loop = asyncio.get_running_loop()
    deadline = loop.time() + 2.0                     # whole-batch deadline
    try:
        async with asyncio.timeout_at(deadline):
            for i in range(3, 10):
                await slow_llm_call(i, seconds=0.6)
    except TimeoutError:
        print("batch deadline reached")

    save_task = asyncio.create_task(save("AAPL 10-K summary"))
    try:
        async with asyncio.timeout(0.1):
            await asyncio.shield(save_task)          # caller gives up...
    except TimeoutError:
        print("caller stopped waiting; save continues")
    await save_task                                  # ...but the save completes

asyncio.run(main())
```

```python
import httpx
client = httpx.AsyncClient(timeout=httpx.Timeout(30.0, connect=5.0, pool=10.0))  # default is 5 s for all
```

### 5. Common traps and misconceptions

- **Swallowing `CancelledError`** (`except BaseException: pass`, or `except CancelledError: return None`). It breaks `asyncio.timeout`, TaskGroups and shutdown. Clean up, then `raise`.
- Expecting `asyncio.timeout` to interrupt `time.sleep`, a CPU loop, or a `to_thread` call - it cannot; the thread keeps running.
- Only having a per-attempt timeout: 5 attempts x 30 s + backoff = minutes. Add an overall deadline.
- `requests` has **no default timeout**; httpx defaults to 5 s (often too short for LLM calls - set it explicitly).
- Treating a timeout as "the operation did not happen". The server may have processed it; use idempotency keys for writes.
- `shield` does not survive event-loop shutdown; long-running shielded work still needs draining in lifespan shutdown.

---

## B11. Retries: exponential backoff + jitter, tenacity

### 1. Definition

**Say it like this:** "A **retry** re-attempts an operation that failed for a **transient** reason and is likely to succeed later. **Exponential backoff** increases the wait between attempts geometrically - for example 0.5, 1, 2, 4 seconds, capped at a maximum - so a struggling service gets room to recover. **Jitter** randomizes each wait so thousands of clients do not retry in lock-step. You retry only **transient** errors and only **idempotent** operations, with a cap on attempts and total time."

### 2. Drill-down

#### Key terms

| Term | Definition |
|---|---|
| Transient error | Likely to succeed if tried again: timeout, connection reset, 429, 500/502/503/504. |
| Permanent error | Will fail again: 400, 401, 403, 404, 422, schema/validation errors in your request. |
| Idempotent operation | Repeating it has the same effect as doing it once (GET, upsert by key, PUT). |
| Idempotency key | Client-generated ID sent with a non-idempotent request so the server can dedupe retries. |
| Backoff strategies | Constant, linear, exponential (`base * 2**attempt`). |
| Cap | Maximum single wait (e.g. 30 s). |
| Jitter | Randomization of the wait: **full** `uniform(0, exp)`, **equal** `exp/2 + uniform(0, exp/2)`, **decorrelated** `min(cap, uniform(base, prev*3))`. |
| `Retry-After` | Server header saying how long to wait; honour it over your own formula. |
| Retry storm / thundering herd | Many clients retrying at the same instants, re-overloading the service. |
| Retry amplification | Retries at several layers multiply: 3 layers x 3 attempts = 27 calls at the bottom. |
| Retry budget | Limit retries to a fraction (e.g. 10%) of total requests to prevent storms. |

#### Which errors to retry

| Error | Retry? | Notes |
|---|---|---|
| Connect timeout, connection reset, DNS blip | Yes | Classic transient |
| Read timeout | Yes, if idempotent | The server may have done the work |
| 429 Too Many Requests | Yes | Honour `Retry-After`; also slow down globally (rate limiter) |
| 500, 502, 503, 504 | Yes | With backoff; open a circuit breaker if it persists (B13) |
| 529 / "overloaded" provider responses | Yes | Provider-specific - verify codes per LLM vendor |
| 400, 401, 403, 404, 422 | No | Fix the request, credentials or input |
| Context length exceeded | No (as-is) | Shrink the input / chunk the document |
| LLM returned invalid JSON | "Retry" by **re-prompting** with the validation error, limited attempts | Different loop from network retries |

#### Jitter strategies compared

| Strategy | Formula | Spread | Comment |
|---|---|---|---|
| No jitter | `min(cap, base*2**n)` | None - synchronized | Causes storms |
| Full jitter | `uniform(0, min(cap, base*2**n))` | Maximum | Usually best for reducing load (AWS architecture blog analysis) |
| Equal jitter | `e/2 + uniform(0, e/2)` | Half | Guarantees a minimum wait |
| Decorrelated | `min(cap, uniform(base, prev*3))` | High | Good in practice; stateful |

**Tooling:** `tenacity` (decorator or `AsyncRetrying`; `stop_after_attempt`, `stop_after_delay`, `wait_random_exponential` = full-jitter exponential, `retry_if_exception`, `before_sleep_log`, `reraise=True`). The official OpenAI and Anthropic Python SDKs already retry some errors by default (`max_retries`, default 2 - verify) - **do not stack your own retries on top without setting theirs**, or you get amplification.

**When not to retry:** permanent errors, non-idempotent writes without an idempotency key, when the overall deadline is nearly spent, when the circuit breaker is open. **Advantages:** hides brief blips, higher success rate. **Limitations:** adds latency, can amplify outages, hides real problems if not logged and metered.

### 3. Theoretical example

**Worked example 1: computing the waits.** base = 0.5 s, cap = 30 s, 6 attempts, full jitter.

```
attempt n | exponential ceiling = min(30, 0.5 * 2**n) | full-jitter wait (random sample)
    0     |  0.5 s                                    |  0.31 s
    1     |  1.0 s                                    |  0.77 s
    2     |  2.0 s                                    |  1.42 s
    3     |  4.0 s                                    |  0.58 s   <- can be short; that's fine
    4     |  8.0 s                                    |  6.10 s
  (5th failure -> give up, raise, send doc to dead-letter list)
worst-case total sleep = 0.5 + 1 + 2 + 4 + 8 = 15.5 s  (+ the attempts' own durations)
```

**Worked example 2: why jitter matters.** The LLM provider has a 3-second hiccup; 1,000 of your tasks fail at t = 0.

```
No jitter:   all 1,000 retry at t=0.5, again at t=1.5, again at t=3.5
             -> three spikes of 1,000 requests -> provider stays overloaded -> more 429s

Full jitter: retries spread uniformly over [0, 0.5], [0, 1], [0, 2] ...
             -> ~1,000 requests smeared over seconds -> recovery is smooth
```

**Worked example 3: retry amplification.** API gateway retries 3x -> your FastAPI service retries 3x -> the SDK retries 3x. One user request during an outage produces 3 x 3 x 3 = **27** LLM calls. Rule: retry at **one** layer (usually closest to the failing dependency) and propagate the deadline.

**Analogy:** calling a busy restaurant to book a table. Redial instantly and you get the busy tone forever; wait a bit longer each time, and if everyone in town waits a *slightly different* random time, the line clears.

### 4. Code

```python
import asyncio
import functools
import random

class RetryableError(Exception):
    def __init__(self, msg: str, retry_after: float | None = None):
        super().__init__(msg)
        self.retry_after = retry_after

def retry_async(*, attempts: int = 5, base: float = 0.5, cap: float = 30.0,
                retry_on: tuple[type[BaseException], ...] = (RetryableError, TimeoutError, ConnectionError)):
    """Exponential backoff with full jitter; honours retry_after; never retries cancellation."""
    def decorator(fn):
        @functools.wraps(fn)
        async def wrapper(*args, **kwargs):
            for attempt in range(attempts):
                try:
                    return await fn(*args, **kwargs)
                except retry_on as e:                        # CancelledError is not in retry_on
                    if attempt == attempts - 1:
                        raise
                    delay = random.uniform(0, min(cap, base * 2 ** attempt))
                    if (ra := getattr(e, "retry_after", None)) is not None:
                        delay = max(delay, ra)               # server knows best
                    print(f"  attempt {attempt + 1} failed ({e}); sleeping {delay:.2f}s")
                    await asyncio.sleep(delay)
        return wrapper
    return decorator

calls = {"n": 0}

@retry_async(attempts=5, base=0.1)
async def flaky_llm_call(doc: str) -> str:
    calls["n"] += 1
    if calls["n"] < 3:
        raise RetryableError("429 Too Many Requests", retry_after=0.2)
    return f"summary({doc})"

print(asyncio.run(flaky_llm_call("MSFT Q2 transcript")))
```

The same policy with **tenacity** (`pip install tenacity httpx`):

```python
import logging
import httpx
from tenacity import (before_sleep_log, retry, retry_if_exception, stop_after_attempt,
                      stop_after_delay, wait_random_exponential)

log = logging.getLogger("llm")

def is_transient(exc: BaseException) -> bool:
    if isinstance(exc, httpx.TransportError):            # includes timeouts, connection errors
        return True
    if isinstance(exc, httpx.HTTPStatusError):
        return exc.response.status_code in {429, 500, 502, 503, 504}
    return False

@retry(
    stop=stop_after_attempt(5) | stop_after_delay(60),   # attempts AND total-time cap
    wait=wait_random_exponential(multiplier=0.5, max=30),  # exponential with full jitter
    retry=retry_if_exception(is_transient),
    before_sleep=before_sleep_log(log, logging.WARNING),
    reraise=True,                                        # raise the real error, not RetryError
)
async def post_llm(client: httpx.AsyncClient, payload: dict) -> dict:
    r = await client.post("/v1/chat", json=payload)
    r.raise_for_status()
    return r.json()
```
(To honour `Retry-After` in tenacity, write a custom `wait` callable that reads `retry_state.outcome.exception()`.)

### 5. Common traps and misconceptions

- Retrying everything, including 400/401/422 - wastes quota and delays the real error.
- Retrying inside a sync decorator applied to an `async def` (A6) - nothing is actually retried.
- Catching `BaseException` in the retry loop and retrying a cancellation.
- No jitter, no cap, no total deadline.
- Retrying non-idempotent writes (e.g. "append a row") without an idempotency key -> duplicates.
- Double retries with the vendor SDK's built-in retries.
- Not logging/metering retries - a rising retry rate is your early warning of an outage.

---

## B12. Rate limiting: token bucket

### 1. Definition

**Say it like this:** "**Rate limiting** caps how many operations happen **per unit of time**. A **token bucket** holds up to *capacity* tokens and refills at a steady *rate*; each request spends one or more tokens and must wait (or is rejected) if there are not enough. It enforces the average rate while allowing short bursts up to the bucket's capacity. Client-side, I use it to stay under an LLM provider's requests-per-minute and tokens-per-minute limits."

### 2. Drill-down

#### Key terms

| Term | Definition |
|---|---|
| Rate | Allowed average throughput (e.g. 500 requests/min = 8.33/s). |
| Burst / capacity | Maximum operations allowed back-to-back after idle time (bucket size). |
| Refill | Tokens added continuously: `tokens = min(capacity, tokens + elapsed * rate)`. |
| RPM / TPM | Requests per minute / tokens per minute - the two common LLM quotas. |
| Client-side vs server-side | Throttling your own outgoing calls vs protecting your API from callers (returns 429). |
| Local vs distributed | Limit per process vs one limit shared across pods (needs Redis or a central queue). |

#### How the token bucket works, step by step

1. Store `tokens` (float) and `last_refill` timestamp (use `time.monotonic()`, never wall-clock time).
2. On `acquire(n)`: add `(now - last_refill) * rate` tokens, cap at capacity, update `last_refill`.
3. If `tokens >= n`: subtract `n`, proceed.
4. Else compute the wait `(n - tokens) / rate`, sleep that long (outside the lock), and try again.
5. `n` can be the **estimated token count** of an LLM request for a TPM limit.

#### Algorithms compared

| Algorithm | Idea | Bursts | Memory | Weakness |
|---|---|---|---|---|
| Fixed window counter | Count per calendar minute | Up to 2x at window edges | O(1) | Boundary burst |
| Sliding window log | Store a timestamp per request; count those in last 60 s | Exact | O(requests) | Memory at high volume |
| Sliding window counter | Weighted blend of current + previous window counts | Approximate | O(1) | Approximate |
| **Token bucket** | Tokens refill at rate r up to b | Allowed up to b | O(1) | Bursts must be acceptable downstream |
| Leaky bucket | Requests drain at a constant rate | Smoothed out | O(queue) | Adds queueing latency |
| GCRA | Token bucket expressed as a "theoretical arrival time" | Like token bucket | O(1) | Less intuitive |

| | Concurrency limit (semaphore) | Rate limit (token bucket) |
|---|---|---|
| Bounds | Simultaneous operations | Operations per time |
| Breaks when | Calls get slower (fewer per minute, still safe) | Calls get faster or are tiny |
| Use | Protect memory, sockets, DB pool | Respect quotas, fairness |

**Distributed limits:** with 8 pods, a per-process bucket of 500 RPM allows 4,000 RPM in total. Options: divide the limit by pod count (simple, wastes capacity), a Redis-backed limiter with an atomic Lua script (or a library like `limits`), or a single dispatcher service/queue that owns the quota. Libraries: `aiolimiter` (async leaky bucket), `limits`, `slowapi` (server-side for FastAPI/Starlette). **Advantages:** smooth, predictable load; fewer 429s. **Limitations:** needs accurate token estimates for TPM; distributed coordination adds latency; the provider's own accounting is the source of truth (read its rate-limit headers - verify header names per provider).

### 3. Theoretical example

**Worked example 1: bucket with capacity 5, rate 2 tokens/s, starting full.**

```
t=0.00  tokens 5.0  -> 5 requests arrive at once -> all pass -> tokens 0.0      (burst)
t=0.00  6th request -> needs 1, has 0 -> wait (1 - 0)/2 = 0.50 s
t=0.50  refill 0.5 s * 2 = 1.0 -> 6th passes -> tokens 0.0
t=0.50  7th request -> wait 0.50 s -> passes at t=1.00
t=1.00 - t=5.00 idle -> refill 8 tokens, capped at 5
t=5.00  tokens 5.0  -> ready for another burst of 5
long-run average = 2 req/s, exactly the configured rate
```

**Worked example 2: the fixed-window boundary problem.** Limit 100/min with fixed windows. 100 requests at 12:00:59 and 100 at 12:01:00 are both "within limit" - 200 requests in 2 seconds. A token bucket with capacity 100 and rate 100/min would allow the first 100, then only about 3 more in the next 2 seconds.

**Worked example 3: TPM-aware limiting.** Quota 200,000 TPM -> rate 3,333 tokens/s, capacity 200,000. A 6,500-token summarization request calls `acquire(6500)`. After a burst of 30 such requests (195,000 tokens), the next waits `(6,500 - 5,000)/3,333 ≈ 0.45 s`. The limiter naturally slows to ~30 calls/min for long transcripts and speeds up for short ones - which a fixed RPM setting cannot do.

**Analogy:** an arcade card topped up by 2 credits per second, holding at most 5. You can play 5 games in a row after a break, then one every half second.

### 4. Code

```python
import asyncio
import time

class AsyncTokenBucket:
    """Token bucket for asyncio. rate = tokens/second, capacity = max burst."""
    def __init__(self, rate: float, capacity: float):
        self.rate, self.capacity = rate, capacity
        self.tokens = capacity
        self.updated = time.monotonic()
        self._lock = asyncio.Lock()

    async def acquire(self, tokens: float = 1.0) -> None:
        if tokens > self.capacity:
            raise ValueError("request larger than bucket capacity")   # would wait forever
        while True:
            async with self._lock:
                now = time.monotonic()
                self.tokens = min(self.capacity, self.tokens + (now - self.updated) * self.rate)
                self.updated = now
                if self.tokens >= tokens:
                    self.tokens -= tokens
                    return
                wait = (tokens - self.tokens) / self.rate
            await asyncio.sleep(wait)                # sleep OUTSIDE the lock

async def call_llm(i: int, rpm: AsyncTokenBucket, tpm: AsyncTokenBucket, sem: asyncio.Semaphore):
    est_tokens = 1_000 + 50 * (i % 5)                 # estimate from prompt length (tiktoken etc.)
    await rpm.acquire(1)                              # requests-per-minute quota
    await tpm.acquire(est_tokens)                     # tokens-per-minute quota
    async with sem:                                   # concurrency bound
        await asyncio.sleep(0.05)                     # the API call
    return i

async def main():
    rpm = AsyncTokenBucket(rate=500 / 60, capacity=10)        # 500 RPM, burst of 10
    tpm = AsyncTokenBucket(rate=200_000 / 60, capacity=50_000)
    sem = asyncio.Semaphore(20)
    t0 = time.perf_counter()
    async with asyncio.TaskGroup() as tg:
        for i in range(30):
            tg.create_task(call_llm(i, rpm, tpm, sem))
    print(f"30 calls in {time.perf_counter() - t0:.2f}s (≈ (30-10)/8.33 ≈ 2.4 s expected)")

asyncio.run(main())
```

### 5. Common traps and misconceptions

- Using `time.time()` (wall clock can jump with NTP) instead of `time.monotonic()`.
- Sleeping while holding the lock - serializes everyone and wastes time.
- Requesting more tokens than capacity -> infinite wait (guarded above).
- Only limiting RPM when the real constraint is TPM.
- Per-process limits in a multi-pod deployment (8 x the quota).
- Rate limiting without a concurrency limit: if the API slows to 30 s per call, 500 RPM means ~250 in flight and your memory/sockets blow up. Use both.

---

## B13. Circuit breaker

### 1. Definition

**Say it like this:** "A **circuit breaker** wraps calls to a dependency and tracks failures. After failures cross a threshold it **opens** and fails fast - without calling the dependency - for a cool-down period. Then it goes **half-open** and lets a trial request through: success **closes** it again, failure re-opens it. It protects both the struggling dependency and my own service from wasting threads, sockets and latency on calls that will fail."

### 2. Drill-down

#### Key terms

| Term | Definition |
|---|---|
| Closed | Normal state: calls pass through; failures are counted. |
| Open | Calls are rejected immediately (`CircuitOpenError`) or served by a fallback. |
| Half-open | After the reset timeout, a limited number of probe calls are allowed to test recovery. |
| Failure threshold | Consecutive failures, or failure rate over a window (e.g. >50% of the last 20 calls), that opens the circuit. |
| Reset timeout | How long to stay open before probing. |
| Fallback | What to return when open: cached value, secondary provider, degraded answer. |
| Bulkhead | Isolating resources per dependency (separate pools/semaphores) so one failure cannot exhaust everything. |

#### State machine

```
            failures >= threshold
   CLOSED ───────────────────────────► OPEN ──── fail fast / fallback
     ▲                                  │
     │ probe succeeds                   │ reset_timeout elapsed
     │                                  ▼
     └─────────────────────────────── HALF-OPEN ── probe fails ──► OPEN (timer restarts)
```

#### Resilience patterns compared

| Pattern | Protects against | Mechanism | Combine with |
|---|---|---|---|
| Timeout | Hung calls | Bound waiting time | Everything |
| Retry + backoff | Brief transient blips | Try again later | Circuit breaker (stop retrying when open) |
| Circuit breaker | Sustained outages | Stop calling for a while | Fallback |
| Rate limiter | Exceeding quotas | Cap per-time throughput | Semaphore |
| Bulkhead / semaphore | One dependency starving others | Separate capacity pools | Timeouts |
| Fallback | User-visible failure | Degraded alternative | Circuit breaker |

What counts as a failure: timeouts, connection errors, 5xx, 429 bursts - **not** 4xx caused by your input (a bad request should not open the circuit for everyone). Libraries: `pybreaker`, `aiobreaker`, `purgatory` (verify maintenance status); service meshes (Envoy/Istio) offer outlier detection at the network level.

**Where it fits at FactSet:** price-feed vendor down -> serve last cached close with a staleness flag; primary LLM provider overloaded -> route to a secondary model; vector DB slow -> answer without retrieval but say so. **Advantages:** fast failure, faster recovery for the dependency, protects your own capacity. **Limitations:** tuning thresholds is workload-specific; per-process state means pods open at different times (a shared state store is possible but adds a dependency); a fallback can hide outages if not alerted on.

### 3. Theoretical example

**Worked example: threshold = 5 consecutive failures, reset timeout = 30 s, LLM provider outage at 10:00:00.**

```
10:00:00-10:00:04  calls 1-5 time out (each waits its 4 s timeout)    CLOSED, failures 1..5
10:00:04           5th failure -> state OPEN, opened_at = 10:00:04
10:00:04-10:00:34  next 2,000 calls fail in ~0 ms with CircuitOpenError -> fallback
                   (without a breaker: 2,000 x 4 s timeouts = threads/sockets tied up, p99 = 4 s+)
10:00:34           next call -> reset timeout elapsed -> HALF-OPEN -> ONE probe allowed
                   probe times out -> OPEN again, timer restarts until 10:01:04
10:01:04           probe -> 200 OK -> CLOSED, failures = 0 -> normal traffic resumes
```

The provider also benefits: during the outage it received about 3 requests instead of thousands of retries.

**Analogy:** the electrical breaker in your house. When a fault keeps drawing too much current it trips, so the wiring does not burn; after a while you flip it back on to test - if the fault is still there, it trips again.

### 4. Code

```python
import asyncio
import time

class CircuitOpenError(Exception): ...

class CircuitBreaker:
    def __init__(self, failure_threshold: int = 5, reset_timeout: float = 30.0):
        self.failure_threshold, self.reset_timeout = failure_threshold, reset_timeout
        self.state, self.failures, self.opened_at = "closed", 0, 0.0
        self._probe_in_flight = False

    async def call(self, fn, *args, **kwargs):
        probe = False
        if self.state == "open":
            if time.monotonic() - self.opened_at < self.reset_timeout:
                raise CircuitOpenError("dependency unavailable - failing fast")
            self.state = "half_open"
        if self.state == "half_open":
            if self._probe_in_flight:
                raise CircuitOpenError("probe already in flight")
            self._probe_in_flight = probe = True
        try:
            result = await fn(*args, **kwargs)
        except Exception:                          # CancelledError (BaseException) is not a failure
            self._record_failure()
            raise
        else:
            self.failures, self.state = 0, "closed"
            return result
        finally:
            if probe:
                self._probe_in_flight = False

    def _record_failure(self) -> None:
        self.failures += 1
        if self.state == "half_open" or self.failures >= self.failure_threshold:
            self.state, self.opened_at = "open", time.monotonic()

async def main():
    healthy = {"up": False}
    async def price_vendor(ticker: str) -> float:
        await asyncio.sleep(0.01)
        if not healthy["up"]:
            raise ConnectionError("vendor down")
        return 189.5

    cb = CircuitBreaker(failure_threshold=3, reset_timeout=0.2)
    cache = {"AAPL": 188.9}
    for i in range(8):
        if i == 6:
            await asyncio.sleep(0.25); healthy["up"] = True   # vendor recovers
        try:
            print(i, cb.state, await cb.call(price_vendor, "AAPL"))
        except CircuitOpenError:
            print(i, cb.state, "fallback cached", cache["AAPL"])
        except ConnectionError:
            print(i, cb.state, "call failed")

asyncio.run(main())
```

### 5. Common traps and misconceptions

- Counting client errors (400/422) or cancellations as failures.
- Retrying while the circuit is open - check the breaker before the retry loop sleeps and tries again.
- Letting every request through in half-open (it becomes a stampede on a recovering service).
- A silent fallback with no metric or alert - the outage goes unnoticed.
- One global breaker for many endpoints/models; scope it per dependency (per provider, per model, per host).

---

## B14. Graceful shutdown

### 1. Definition

**Say it like this:** "**Graceful shutdown** means stopping a service in an orderly way when it receives a termination signal: **stop accepting new work, let in-flight work finish or checkpoint it within the grace period, flush and close resources** such as HTTP clients, DB pools and queues, then exit. In containers the signal is **SIGTERM**, followed by **SIGKILL** if the process has not exited when the grace period ends."

### 2. Drill-down

#### Key terms

| Term | Definition |
|---|---|
| SIGTERM | Polite "please terminate" signal; can be handled. Sent by Kubernetes, ECS, systemd, `docker stop`. |
| SIGINT | Ctrl-C; Python raises `KeyboardInterrupt` by default. |
| SIGKILL | Cannot be caught; the kernel kills the process immediately. |
| Grace period | Time between SIGTERM and SIGKILL. Kubernetes `terminationGracePeriodSeconds` defaults to 30 s; ECS `stopTimeout` defaults to 30 s (verify for your platform). |
| preStop hook | Kubernetes command run before SIGTERM (often a short sleep so load balancers deregister the pod first). |
| Readiness probe | Tells the load balancer whether to send traffic; fail it when draining. |
| Draining | Finishing queued/in-flight work without accepting new work. |
| Checkpoint | Persisting progress (e.g. completed doc IDs) so a restart resumes instead of redoing. |
| Lifespan | ASGI startup/shutdown hook; in FastAPI, `FastAPI(lifespan=...)` (the older `on_event` is deprecated). |
| At-least-once redelivery | Unacknowledged SQS messages reappear after the visibility timeout, so another worker can finish them. |

#### Shutdown sequence, step by step (Kubernetes pod running a FastAPI app + background workers)

1. Pod is marked Terminating; it is removed from Service endpoints (asynchronously - this takes a moment).
2. preStop hook runs (for example `sleep 5`) so no new traffic arrives after SIGTERM.
3. SIGTERM delivered to PID 1. **Your process must be PID 1 or receive the signal** (use `exec` in entrypoint scripts or an init like `tini`; otherwise the shell swallows it).
4. Uvicorn stops accepting connections, waits for in-flight requests (bounded by `--timeout-graceful-shutdown` if set), then runs the lifespan shutdown code.
5. Your shutdown code: set a stop flag -> producers stop pulling new work (stop polling SQS) -> wait for queues to drain with a timeout shorter than the grace period -> cancel remaining workers -> close HTTP clients/DB pools -> flush logs/metrics/traces.
6. Process exits 0. If still alive at the end of the grace period -> SIGKILL (exit code 137) -> anything not checkpointed is lost or redelivered.

#### Comparisons

| | Graceful | Hard kill |
|---|---|---|
| In-flight requests | Completed | Dropped (client sees 502/connection reset) |
| Paid-for LLM results | Saved | Lost (pay again) |
| Messages | Acked or returned to the queue cleanly | Redelivered after the visibility timeout (duplicates) |
| Connections | Closed properly | Left for the server to time out |

| | FastAPI lifespan | Signal handler in a worker script | `atexit` |
|---|---|---|---|
| Triggered by | ASGI server start/stop | SIGTERM/SIGINT | Normal interpreter exit only |
| Async-friendly | Yes | Yes (`loop.add_signal_handler`, Unix) | No |
| Use for | Shared clients, background tasks in a web app | Queue consumers, batch jobs | Last-ditch sync cleanup |

**Advantages:** no lost or duplicated work, clean deploys, happy clients. **Limitations:** bounded by the grace period - long LLM batches must checkpoint, not "finish everything"; correctness ultimately relies on idempotent processing because crashes (not just deploys) happen.

### 3. Theoretical example

**Worked example: a summarization worker during a rolling deploy (grace period 30 s).**

```
t=0 s    Kubernetes: pod Terminating, endpoints removal starts, preStop sleep 5
t=5 s    SIGTERM -> handler sets stop_event
         poller: stops calling SQS ReceiveMessage (no new docs)
         in-flight: 18 docs being summarized (LLM calls 2-20 s each), 30 docs in the local queue
t=5-25 s workers keep processing; each finished doc -> save summary -> delete SQS message
         local queue items not started by t=25 s -> NOT deleted -> SQS makes them visible again
         after the visibility timeout -> a new pod picks them up (idempotent upsert by doc_id)
t=25 s   drain timeout (kept 5 s below the grace period) -> cancel remaining workers
         -> CancelledError in their awaits -> finally blocks release resources
t=26 s   close httpx client, DB pool, flush logs -> exit 0
t=35 s   (would have been SIGKILL - never reached)
```

What makes this safe: (1) stop taking work first, (2) drain with a deadline, (3) messages acknowledged only after the result is durably saved, (4) idempotent writes keyed by `doc_id`.

**Analogy:** closing a restaurant: lock the front door (stop new customers), let seated diners finish within closing time, tell late arrivals to come back tomorrow (redelivery), then clean the kitchen and switch off the lights (close resources).

### 4. Code

Background worker with signal handling and draining:

```python
import asyncio
import signal

async def worker(name: str, q: asyncio.Queue, stop: asyncio.Event) -> None:
    while not (stop.is_set() and q.empty()):         # after stop: finish what's queued
        try:
            item = await asyncio.wait_for(q.get(), timeout=0.5)
        except TimeoutError:
            continue
        try:
            await asyncio.sleep(0.2)                  # summarize + save + ack
            print(f"{name} finished doc {item}")
        finally:
            q.task_done()

async def main() -> None:
    stop = asyncio.Event()
    loop = asyncio.get_running_loop()
    for sig in (signal.SIGTERM, signal.SIGINT):
        loop.add_signal_handler(sig, stop.set)        # Unix only; on Windows use signal.signal
    q: asyncio.Queue[int] = asyncio.Queue(maxsize=20)
    workers = [asyncio.create_task(worker(f"w{i}", q, stop)) for i in range(4)]

    n = 0
    while not stop.is_set():                          # producer: e.g. SQS poller
        await q.put(n); n += 1
        await asyncio.sleep(0.02)
        if n == 30:
            stop.set()                                # simulate SIGTERM for the demo

    try:
        async with asyncio.timeout(25):               # stay inside the 30 s grace period
            await q.join()
    except TimeoutError:
        print("drain timeout - unfinished items will be redelivered")
    for w in workers:
        w.cancel()
    await asyncio.gather(*workers, return_exceptions=True)
    print("clean exit")

asyncio.run(main())
```

FastAPI lifespan owning shared clients and background tasks:

```python
import asyncio
from contextlib import asynccontextmanager
import httpx
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.http = httpx.AsyncClient(timeout=httpx.Timeout(30, connect=5),
                                       limits=httpx.Limits(max_connections=50))
    app.state.background: set[asyncio.Task] = set()
    yield                                             # app serves requests here
    # shutdown: uvicorn has already stopped accepting and finished in-flight requests
    pending = list(app.state.background)
    if pending:
        done, still = await asyncio.wait(pending, timeout=20)
        for t in still:
            t.cancel()
        await asyncio.gather(*still, return_exceptions=True)
    await app.state.http.aclose()

app = FastAPI(lifespan=lifespan)
```

### 5. Common traps and misconceptions

- The process never receives SIGTERM because a shell script is PID 1 (`sh -c "python app.py"`); use `exec python app.py` or `tini`.
- Draining longer than the grace period -> SIGKILL anyway. Keep a drain timeout below it.
- Acknowledging (deleting) a message before the result is saved -> data loss on crash.
- Fire-and-forget background tasks in FastAPI that are cut off at shutdown with no tracking.
- Catching `KeyboardInterrupt`/`CancelledError` and continuing - the service "refuses to die".
- Forgetting `await client.aclose()` -> "Unclosed client session" warnings and leaked sockets.

---

## B15. Locks, race conditions, deadlocks

### 1. Definition

**Say it like this:** "A **race condition** is a bug where the result depends on the unpredictable timing of concurrent operations on shared state. A **lock** (mutex) enforces **mutual exclusion**: only one thread or task at a time may run the protected **critical section**. A **deadlock** is a state where two or more tasks each hold a resource the other needs and wait forever."

### 2. Drill-down

#### Key terms

| Term | Definition |
|---|---|
| Shared mutable state | Data that more than one thread/task can read and write. |
| Critical section | Code that must not be executed by two threads/tasks at once. |
| Atomic operation | Happens entirely or not at all, with no observable intermediate state. |
| Read-modify-write | Read a value, compute, write it back (`counter += 1`) - the classic race. |
| Check-then-act | `if key not in cache: cache[key] = compute()` - the state can change between check and act. |
| Lost update | Two writers both read the old value; one write overwrites the other. |
| `Lock` / `RLock` | Mutex / re-entrant mutex the same owner may acquire repeatedly. |
| `Condition` | Lock + wait/notify for "wait until some state is true". |
| `Event` | A flag tasks can wait on (`set`, `wait`, `clear`). |
| `Semaphore` | N permits (B9). |
| Deadlock | Circular waiting on held resources. |
| Livelock | Tasks keep reacting to each other and make no progress (e.g. both back off and retry in sync). |
| Starvation | A task never gets the resource because others always win. |
| Coffman conditions | Deadlock needs all four: mutual exclusion, hold-and-wait, no pre-emption, circular wait. Break any one to prevent it. |
| Single-flight | Coalescing concurrent requests for the same key into one computation. |
| Distributed lock | Lock across processes/machines (Redis `SET key value NX PX`, Postgres advisory locks, `SELECT ... FOR UPDATE`). |

#### Primitives: threading vs asyncio

| Need | Threads (`threading`) | asyncio (`asyncio`) | Processes |
|---|---|---|---|
| Mutual exclusion | `Lock`, `RLock` | `Lock` (not re-entrant, **not thread-safe**) | `multiprocessing.Lock` |
| Limit N | `Semaphore`, `BoundedSemaphore` | `Semaphore`, `BoundedSemaphore` | `multiprocessing.Semaphore` |
| Signal | `Event`, `Condition` | `Event`, `Condition` | `multiprocessing.Event` |
| Rendezvous | `Barrier` | `Barrier` (3.11+) | `multiprocessing.Barrier` |
| Hand off data | `queue.Queue` | `asyncio.Queue` | `multiprocessing.Queue` |

#### Where races hide in each model

- **Threads:** anywhere between bytecodes. Even under the GIL, `+=`, dict check-then-set, and multi-step updates race. Under free-threading, assume even less.
- **asyncio:** only across an `await`. `self.count += 1` with no `await` in between is safe in asyncio; `value = await read(); await write(value + 1)` is not.
- **Processes / pods:** across the network - two pods processing the same SQS message, two workers updating the same DB row. Locks in memory do not help; use DB constraints, transactions, idempotent upserts, or distributed locks.

#### Deadlock prevention

| Technique | Breaks which condition |
|---|---|
| Always acquire locks in one global order (e.g. sorted by ticker) | Circular wait |
| Acquire with a timeout (`lock.acquire(timeout=1)`), back off and retry | Hold-and-wait / no pre-emption |
| Hold one lock at a time; keep critical sections tiny; never call out (network, callbacks) while holding a lock | Hold-and-wait |
| Prefer message passing (queues) over shared state | Mutual exclusion |

**Advantages of locks:** simple, correct when scoped well. **Limitations:** contention reduces parallelism, easy to deadlock, do not work across processes/machines, and a lock held across a slow `await` (an LLM call) serializes everything.

### 3. Theoretical example

**Worked example 1: an asyncio check-then-act race - the cache stampede.** 100 requests for "AAPL latest 10-K summary" arrive within 50 ms; the cache is empty.

```
req1: if "AAPL" not in cache  -> miss -> await llm_summarize()   (2 s, suspends)
req2: if "AAPL" not in cache  -> still a miss (req1 has not written yet) -> await llm_summarize()
...
req100: miss -> await llm_summarize()
result: 100 identical paid LLM calls, 100x quota, likely 429s
```
Fix - **single-flight**: the first request creates a Task and stores it under the key; the other 99 `await` the same Task. One LLM call, 100 answers.

**Worked example 2: a deadlock, traced.**

```
Thread T1 (rebalance AAPL -> MSFT)        Thread T2 (rebalance MSFT -> AAPL)
acquire lock[AAPL]   ✔                    acquire lock[MSFT]   ✔
acquire lock[MSFT]   ... waits for T2     acquire lock[AAPL]   ... waits for T1
          ▲                                           │
          └─────────── circular wait ─────────────────┘   -> both wait forever
```
Fix: both threads acquire in sorted order (`AAPL` before `MSFT`). T2 then waits for `lock[AAPL]` *before* taking `lock[MSFT]`, so no cycle can form.

**Worked example 3: lost update under threads** - see the bytecode trace in B1 (two threads both read 0, both write 1).

**Analogy:** a single-occupancy bathroom key (lock). A deadlock is two people each holding one of the two keys needed for a double door, each politely waiting for the other.

### 4. Code

```python
import asyncio
import threading
from concurrent.futures import ThreadPoolExecutor

# 1. Thread-safe counter
class Counter:
    def __init__(self) -> None:
        self._value = 0
        self._lock = threading.Lock()
    def incr(self, n: int = 1) -> None:
        with self._lock:                  # critical section kept tiny
            self._value += n
    @property
    def value(self) -> int:
        with self._lock:
            return self._value

c = Counter()
with ThreadPoolExecutor(max_workers=8) as pool:
    for _ in range(8):
        pool.submit(lambda: [c.incr() for _ in range(100_000)])
print(c.value)                            # always 800000

# 2. Lock ordering to avoid deadlock
locks = {t: threading.Lock() for t in ["AAPL", "MSFT"]}
def transfer(src: str, dst: str) -> None:
    first, second = sorted([src, dst])    # global order
    with locks[first], locks[second]:
        pass                              # move position between books

# 3. Async single-flight: coalesce concurrent identical requests
class SingleFlight:
    def __init__(self) -> None:
        self._tasks: dict[str, asyncio.Task] = {}
    async def do(self, key: str, coro_fn):
        task = self._tasks.get(key)
        if task is None:
            task = asyncio.create_task(coro_fn())
            self._tasks[key] = task
            task.add_done_callback(lambda t, k=key: self._tasks.pop(k, None))
        return await asyncio.shield(task)  # one caller's cancellation doesn't kill shared work

llm_calls = 0
async def summarize_aapl() -> str:
    global llm_calls
    llm_calls += 1
    await asyncio.sleep(0.2)
    return "AAPL 10-K summary"

async def main():
    sf = SingleFlight()
    results = await asyncio.gather(*(sf.do("AAPL", summarize_aapl) for _ in range(100)))
    print(len(results), "answers from", llm_calls, "LLM call")   # 100 answers from 1 LLM call

asyncio.run(main())
```

### 5. Common traps and misconceptions

- "The GIL makes it thread-safe" (B1) or "asyncio has no races" (it does, across awaits).
- Holding an `asyncio.Lock` across a slow network call - every other task queues behind it. Lock only the state update, or use single-flight.
- Using `threading.Lock` inside async code (blocks the loop) or `asyncio.Lock` across threads (not thread-safe).
- Re-acquiring a non-reentrant `Lock` in the same thread -> self-deadlock; use `RLock` only if the design truly needs re-entry.
- In-process locks for cross-pod problems. Use DB uniqueness constraints and idempotent upserts first; distributed locks need expiry (TTL) and fencing tokens.

---

## B16. Async-safe HTTP and DB clients, pooling, uvloop

### 1. Definition

**Say it like this:** "An **async-safe client** performs network I/O without blocking the event loop and is designed to be **shared by many concurrent tasks**. A **connection pool** keeps a bounded set of open connections that requests reuse, avoiding a new TCP and TLS handshake per call and capping load on the server. **uvloop** is a drop-in replacement for asyncio's event loop, built on libuv, that typically makes I/O-heavy asyncio code faster."

### 2. Drill-down

#### Key terms

| Term | Definition |
|---|---|
| TCP handshake | SYN / SYN-ACK / ACK - one network round trip (RTT) before data can flow. |
| TLS handshake | Negotiates encryption: about one extra RTT with TLS 1.3 (more with TLS 1.2), plus CPU for crypto. |
| Keep-alive | Keeping a connection open after a response for reuse. |
| Connection pool | Set of idle, reusable connections keyed by host; requests borrow and return them. |
| Pool limits | `max_connections` (total open), `max_keepalive_connections` (idle kept), per-host limits. |
| Pool timeout | How long a request waits for a free connection before failing. |
| HTTP/2 multiplexing | Many concurrent requests over one connection (httpx `http2=True`, needs the `h2` package). |
| Client lifecycle | Create once at startup, share, close at shutdown (lifespan). |
| Connection proxy | PgBouncer / RDS Proxy: pools DB connections across many app processes. |

#### Comparisons: HTTP clients

| | `requests` | `httpx` | `aiohttp` |
|---|---|---|---|
| Sync / async | Sync only | **Both** (`Client`, `AsyncClient`) | Async only |
| HTTP/2 | No | Yes (optional) | No (HTTP/1.1) |
| Default timeout | **None (waits forever)** | 5 s | 5 min total (`ClientTimeout`) |
| Default pool | 10 per host per `Session` adapter | 100 total, 20 keep-alive (verify) | 100 total per connector |
| Typical use | Scripts, sync code | FastAPI services, LLM SDKs (OpenAI/Anthropic SDKs use httpx) | High-throughput crawlers, servers |

#### Comparisons: database and other clients

| Need | Async choice | Sync choice (use via `to_thread` if you must) |
|---|---|---|
| Postgres | `asyncpg` (fast), `psycopg` 3 async, SQLAlchemy 2.0 `create_async_engine` | `psycopg2`, SQLAlchemy sync |
| Redis | `redis.asyncio` | `redis` |
| AWS | `aioboto3` / `aiobotocore` | `boto3` (thread-safe clients) |
| Vector DBs | Most SDKs ship async clients (e.g. Qdrant, OpenSearch) - verify per SDK | Sync clients |

#### Pool sizing rules of thumb

- Pool size >= the concurrency you intend (semaphore value), otherwise tasks wait on the pool, not the API.
- Total DB connections = pods x worker processes x pool size; it must stay below the database's `max_connections` (Postgres default 100). Use PgBouncer/RDS Proxy when many pods share one DB.
- Always set a **pool timeout** so starvation surfaces as an error, not a hang.

#### uvloop

- Replaces the pure-Python parts of the default loop with libuv (the C library behind Node.js). Usually a solid speedup for socket-heavy workloads (benchmark yours).
- Use: `uvloop.run(main())` (uvloop 0.18+) or `asyncio.run(main(), loop_factory=uvloop.new_event_loop)` (3.12+). Uvicorn picks it automatically when installed (`uvicorn[standard]`).
- Not available on Windows; does nothing for CPU-bound code or blocking calls.

**Advantages of shared pooled clients:** lower latency, fewer handshakes, bounded load, fewer TIME_WAIT sockets. **Limitations:** must manage lifecycle, pool exhaustion if a slow dependency holds connections, a client is tied to one event loop (don't share an `AsyncClient` across loops/threads).

### 3. Theoretical example

**Worked example 1: the cost of a new client per call.** RTT to the LLM API = 50 ms (illustrative).

```
new connection per request: DNS (cached ~0) + TCP 1 RTT + TLS 1.3 1 RTT = ~100 ms before the request is sent
reused connection:          0 ms setup
10,000 calls:  10,000 × 100 ms = 1,000 s ≈ 17 minutes of pure handshake time, plus CPU for TLS
               and thousands of sockets left in TIME_WAIT
```

**Worked example 2: pool math across pods.**
```
8 pods × 4 Uvicorn workers × SQLAlchemy pool_size 10 (+ max_overflow 10) = 320-640 connections
Postgres max_connections = 100  -> "too many connections" errors under load
Fixes: pool_size 3 per worker (8×4×3 = 96), or RDS Proxy/PgBouncer in front, or fewer workers
```

**Worked example 3: pool starvation.**
```
httpx limits: max_connections = 20; semaphore allows 50 concurrent calls
-> 20 calls hold connections, 30 wait inside the pool (pool timeout 10 s)
-> if the API slows to 15 s per call, waiters hit PoolTimeout - the error says "pool", not "API"
Rule: align the semaphore with the pool size, and set timeouts on both.
```

**Analogy:** a pool of taxis waiting at a rank versus phoning for a new taxi (and waiting for it to arrive) for every trip.

### 4. Code

```python
import asyncio
import httpx

LIMITS = httpx.Limits(max_connections=20, max_keepalive_connections=20)
TIMEOUT = httpx.Timeout(30.0, connect=5.0, pool=10.0)

async def fetch_quote(client: httpx.AsyncClient, ticker: str) -> dict:
    r = await client.get(f"/quotes/{ticker}")      # reuses pooled connections
    r.raise_for_status()
    return r.json()

async def main(tickers: list[str]) -> list[dict]:
    sem = asyncio.Semaphore(20)                     # aligned with the pool size
    async with httpx.AsyncClient(base_url="https://api.example.com",
                                 limits=LIMITS, timeout=TIMEOUT) as client:   # ONE client
        async def one(t: str):
            async with sem:
                return await fetch_quote(client, t)
        return await asyncio.gather(*(one(t) for t in tickers), return_exceptions=True)

# DB pool with asyncpg (pip install asyncpg)
# pool = await asyncpg.create_pool(dsn, min_size=2, max_size=10, command_timeout=10)
# async with pool.acquire() as conn:
#     rows = await conn.fetch("SELECT ticker, close FROM prices WHERE dt = $1", day)

# uvloop (pip install uvloop; not on Windows)
# import uvloop; uvloop.run(main(tickers))
```

### 5. Common traps and misconceptions

- `async with httpx.AsyncClient() as c:` **inside** the request handler - a new pool and handshake per request. Create it once in lifespan.
- Calling `requests` / `psycopg2` / `boto3` directly inside `async def`.
- Pool size smaller than concurrency without a pool timeout - looks like the API is slow.
- Sharing one `AsyncClient` across multiple event loops or threads.
- Forgetting `await client.aclose()` / `pool.close()` on shutdown.
- Expecting uvloop to speed up CPU-bound or blocking code.

---

## B17. Profiling

### 1. Definition

**Say it like this:** "**Profiling** is measuring where a program actually spends **time or memory**, so you optimize the real bottleneck instead of guessing. A **deterministic profiler** such as `cProfile` records every function call and is precise but adds overhead; a **sampling profiler** such as `py-spy` takes periodic snapshots of the call stack, has very low overhead, and can attach to a **running production process** without code changes. Memory profilers such as `tracemalloc` and `memray` show which lines allocate memory."

### 2. Drill-down

#### Key terms

| Term | Definition |
|---|---|
| Wall time vs CPU time | Elapsed time vs time on the CPU; profilers can measure either (py-spy `--idle` includes waiting). |
| Deterministic (tracing) profiler | Hooks every call/return; exact counts, slows the program (often 1.5-2x or more). |
| Sampling profiler | Reads the stack N times per second; statistical, low overhead, safe for prod. |
| `tottime` vs `cumtime` (cProfile) | Time inside the function itself vs including everything it calls. |
| Hot path | The code path that consumes most of the time. |
| Flame graph | Stacked bars of sampled call stacks; **width = share of time**, height = call depth. |
| Allocation profiling | Tracking where memory is allocated and how much is still alive. |
| Peak vs leak | Highest memory at one moment vs memory that keeps growing over time. |

#### Tools compared

| Tool | Type | Measures | Prod-safe | Best for |
|---|---|---|---|---|
| `timeit` | Micro-benchmark | Small snippets | n/a | Comparing two implementations |
| `cProfile` + `pstats` / snakeviz | Deterministic | Function-level CPU | No (overhead) | Local investigation of a script/test |
| `py-spy` (`record`, `top`, `dump`) | Sampling, external | Function-level CPU/wall, threads, native with `--native` | **Yes** (attach by PID; needs ptrace permission/root on Linux) | "Why is prod slow/stuck right now?" |
| `pyinstrument` | Sampling, in-process | Wall time call tree | Mostly | Readable call trees; async-aware |
| `line_profiler` (`kernprof -l`) | Deterministic, line-level | Per-line time of decorated functions | No | Inside one known-hot function |
| `scalene` | Sampling | CPU (Python vs native), memory, GPU | Mostly | One tool for CPU + memory |
| `tracemalloc` (stdlib) | Allocation tracing | Python allocations by line, snapshot diffs | With care (overhead) | Finding leaks, comparing snapshots |
| `memray` (Bloomberg) | Allocation tracing incl. native | Every allocation, flame graphs, live view, pytest plugin | With care | Peak memory, native (NumPy/C) allocations |
| `perf` + `python -X perf` (3.12+) | System profiler | Python frames inside Linux perf | Yes | Mixed Python/C performance work |
| OpenTelemetry tracing | Distributed tracing | Latency per span across services | Yes | "Which hop is slow: retrieval, LLM, DB?" |

#### Methodology (say this as your process)

1. **Reproduce and measure** end to end (latency percentiles, throughput, memory peak) - define "slow".
2. **Find the layer** with tracing/metrics: network wait, DB, LLM, or CPU in our code?
3. **Profile that layer**: py-spy for CPU in prod, cProfile locally, tracemalloc/memray for memory.
4. **Fix the biggest item** (algorithm, batching, caching, vectorizing, moving off the loop).
5. **Re-measure** with the same benchmark; keep a regression test or benchmark in CI.

**Advantages:** data-driven optimization, avoids wasted effort. **Limitations:** profilers perturb what they measure (deterministic ones especially); sampling misses very short functions; async code shows lots of time "idle" in the selector, which is normal - look at what is *on CPU* or which awaits are slow (tracing).

### 3. Theoretical example

**Worked example 1: reading a cProfile table** (made-up output for a filing-parsing script).

```
ncalls   tottime  cumtime  function
1        0.01     12.40    main
5000     0.20     12.30    parse_filing
5000     9.80     10.90    extract_tables      <- 9.8 s INSIDE this function itself
2.1M     1.10      1.10    str.split
5000     0.05      1.20    save_to_db
```
Reading it: `main` has huge `cumtime` but tiny `tottime` - it just calls others. `extract_tables` has the biggest `tottime` (9.8 of 12.4 s = 79%), so that is the hot spot. Speeding up `save_to_db` (1.2 s) could never save more than 10%. Next step: `line_profiler` on `extract_tables` to find the slow line (often a regex compiled inside a loop or a quadratic string build).

**Worked example 2: reading a flame graph.**
```
[──────────────────────────── main ───────────────────────────────]
[───────────── parse_filing ─────────────────────][── save_to_db ─]
[──────── extract_tables ───────────][─ split ─]
[─── re.findall (compiled each time) ───]
```
Wide bars at the top of a stack are where time goes. Here `re.findall` with a pattern compiled per call dominates -> compile once at module level.

**Worked example 3: tracemalloc snapshot diff for a leak.** Snapshot at startup, again after 10,000 requests: the top diff line is `cache.py:42 size=+310 MiB count=+10,000` -> one entry per request in a module-level dict that never evicts -> replace with a bounded `lru_cache` or TTL cache.

**Analogy:** a doctor orders an X-ray before operating; profiling is the X-ray.

### 4. Code

```python
import cProfile
import pstats
import re
import tracemalloc

def extract_tables(text: str) -> int:
    return len(re.findall(r"\$\s?\d[\d,]*", text))

def parse_all(docs: list[str]) -> int:
    return sum(extract_tables(d) for d in docs)

docs = ["Revenue $1,234 and cost $567 " * 2000] * 200

with cProfile.Profile() as prof:                  # 3.8+: usable as a context manager
    parse_all(docs)
pstats.Stats(prof).sort_stats("tottime").print_stats(5)

tracemalloc.start()
snap1 = tracemalloc.take_snapshot()
leaky_cache = {i: "x" * 1000 for i in range(10_000)}
snap2 = tracemalloc.take_snapshot()
for stat in snap2.compare_to(snap1, "lineno")[:3]:
    print(stat)                                    # shows file:line and size growth
```

```bash
# Production: attach to a running worker (no restart, low overhead)
py-spy top --pid 12345                           # live "top" of Python functions
py-spy record -o profile.svg --pid 12345 --duration 30    # flame graph
py-spy dump --pid 12345                          # current stack of every thread (find a hang)
# Memory
memray run -o out.bin summarize_batch.py && memray flamegraph out.bin
# Line-level
kernprof -l -v parse_script.py                   # functions decorated with @profile
```

### 5. Common traps and misconceptions

- Optimizing without profiling ("I think JSON parsing is slow").
- Profiling a tiny input that doesn't show the real hot path; use production-like data.
- Trusting cProfile timings for very small functions (overhead dominates).
- Reading `cumtime` as "time in this function".
- Concluding "asyncio is slow" from time shown in `select` - that is waiting, not work.
- Forgetting that `py-spy` needs ptrace permission in containers (`SYS_PTRACE` capability) - plan for it before the incident.

---

## B18. Speeding up CPU work

### 1. Definition

**Say it like this:** "Pure-Python loops are slow because each iteration runs several bytecodes on boxed objects with dynamic type checks. Speeding up CPU-bound work means **moving the hot loop out of the interpreter**: first a better algorithm or data structure, then **vectorized** array operations that run in C (NumPy, pandas, polars), then **compiled code** (numba, Cython, Rust via PyO3), and finally **parallelism** across cores or machines."

### 2. Drill-down

#### Key terms

| Term | Definition |
|---|---|
| Interpreter overhead | Per-operation cost of bytecode dispatch, reference counting and type checks. |
| Boxing | Each Python float/int is a full heap object (a float is 24 bytes), not a raw machine number. |
| Vectorization | Expressing work as whole-array operations executed by one C loop. |
| Broadcasting | NumPy rule that stretches arrays of compatible shapes, e.g. `(5000, 252) / (5000, 1)`. |
| ufunc | NumPy element-wise function implemented in C (`np.log`, `np.exp`, `+`). |
| SIMD | CPU instructions that process several numbers at once; vectorized C loops use them. |
| JIT | Just-in-time compiler: compiles at runtime to machine code (numba `@njit`; CPython 3.13+ has an experimental JIT, PEP 744). |
| AOT | Ahead-of-time compilation (Cython, Rust extensions). |
| Extension module | Compiled library importable from Python (`.so` / `.pyd`). |
| PyO3 / maturin | Rust bindings for Python / build tool for Rust-based wheels (polars, pydantic-core, tiktoken use Rust). |

#### The optimization ladder

| Step | Typical gain | Effort | Example |
|---|---|---|---|
| 1. Better algorithm / data structure | Can be orders of magnitude | Low-medium | `set` membership, heap for top-K, avoid O(n^2) joins |
| 2. Built-ins and stdlib | 2-10x | Low | `sum`, `sorted`, `Counter`, `str.join`, compiled regex |
| 3. Vectorize (NumPy / pandas / polars) | Often 10-100x (measure) | Low-medium | Returns, volatility, z-scores across 5,000 tickers |
| 4. Compile the hot loop (numba / Cython / Rust) | 10-100x+ | Medium-high | Path-dependent loops that won't vectorize |
| 5. Parallelize (processes, free-threaded build, Ray/Dask) | Up to cores x (Amdahl) | Medium | Parse thousands of filings |
| 6. Distribute / offload | Scale-out | High | AWS Batch, Spark, GPU inference service |
| Bonus: upgrade CPython | 3.11 was ~25% faster than 3.10 on average (verify per workload) | Very low | Version bump |

#### Tools compared

| | NumPy | pandas | polars | numba | Cython | Rust (PyO3) |
|---|---|---|---|---|---|---|
| What | N-d arrays + ufuncs | Labeled tables on NumPy/Arrow | Columnar DataFrames in Rust, lazy engine, multi-threaded | JIT for numeric Python + NumPy | Python superset compiled to C | Native extension in Rust |
| Best for | Numeric math | Tabular analysis, time series | Large tabular data, fast group-bys | Numeric loops that won't vectorize | Wrapping C, typed hot loops | Performance-critical libraries, safety |
| Learning cost | Low | Low | Low-medium | Low | Medium | High |
| Releases GIL | Many ops | Some ops | Yes (internal threads) | With `nogil=True` | With `nogil` blocks | When you choose |

**When not to optimize:** I/O-bound code (no CPU gain), code that is not on the hot path, or when the gain is smaller than the maintenance cost. **Advantages of vectorization:** huge speedups with readable code. **Limitations:** temporary arrays use memory; some path-dependent logic (e.g. a stateful position simulation) does not vectorize cleanly - that is where numba fits.

### 3. Theoretical example

**Worked example: annualized volatility for 5,000 tickers x 252 trading days.**

```
Data: 5,000 × 252 = 1,260,000 prices -> 5,000 × 251 = 1,255,000 daily returns

Pure Python nested loops:
  for each ticker (5,000):
    for each day (251): r = p[t] / p[t-1] - 1          -> ~1.26 M iterations
    then mean, variance, sqrt in Python                 -> another ~2.5 M iterations
  each iteration: several bytecodes + allocate a new float object
  => millions of interpreter steps and float allocations

NumPy:
  returns = prices[:, 1:] / prices[:, :-1] - 1          -> 2 C loops over contiguous float64
  vol = returns.std(axis=1, ddof=1) * sqrt(252)          -> a few more C loops
  => a handful of C loops over raw 8-byte doubles, SIMD-friendly, no per-element objects
```
Shapes: `prices` is `(5000, 252)`, `prices[:, 1:]` and `prices[:, :-1]` are `(5000, 251)` views (no copy), the result `vol` is `(5000,)`. Broadcasting example: dividing each row by its first price, `prices / prices[:, :1]` -> `(5000, 252) / (5000, 1)`.

**Why numba exists:** a drawdown or trailing-stop simulation where day t depends on the state at day t-1 cannot be expressed as one array operation. `@njit` compiles that explicit loop to machine code, keeping the readable loop and getting C-like speed.

**Analogy:** pure Python is a cashier scanning 1.26 million items one by one and writing a receipt line for each; NumPy is a conveyor scanner that processes the whole pallet in one pass.

### 4. Code

```python
import math
import time
import numpy as np

rng = np.random.default_rng(0)
prices = 100 * np.exp(np.cumsum(rng.normal(0, 0.01, size=(5000, 252)), axis=1))

def vol_python(px: list[list[float]]) -> list[float]:
    out = []
    for row in px:
        rets = [row[i] / row[i - 1] - 1 for i in range(1, len(row))]
        m = sum(rets) / len(rets)
        var = sum((r - m) ** 2 for r in rets) / (len(rets) - 1)
        out.append(math.sqrt(var) * math.sqrt(252))
    return out

def vol_numpy(px: np.ndarray) -> np.ndarray:
    rets = px[:, 1:] / px[:, :-1] - 1
    return rets.std(axis=1, ddof=1) * np.sqrt(252)

as_lists = prices.tolist()
t0 = time.perf_counter(); a = vol_python(as_lists); t_py = time.perf_counter() - t0
t0 = time.perf_counter(); b = vol_numpy(prices);    t_np = time.perf_counter() - t0
assert np.allclose(a, b)
print(f"python {t_py:.3f}s  numpy {t_np:.4f}s  speedup ~{t_py / t_np:.0f}x")
```

```python
# numba for a path-dependent loop (pip install numba)
from numba import njit
import numpy as np

@njit(cache=True)
def max_drawdown(px: np.ndarray) -> float:
    peak, mdd = px[0], 0.0
    for p in px:                     # sequential dependency: can't be one array op
        if p > peak:
            peak = p
        dd = (peak - p) / peak
        if dd > mdd:
            mdd = dd
    return mdd
```

### 5. Common traps and misconceptions

- Using `df.apply(lambda row: ...)` or `iterrows()` in pandas - that is a Python loop in disguise. Use column operations, `np.where`, `groupby().transform`.
- Converting between lists and arrays inside the hot loop (the conversion costs more than the math).
- Forgetting that numba's first call includes compile time (benchmark the second call; use `cache=True`).
- Parallelizing before vectorizing - 8 cores of slow Python is still slow.
- Float precision: `float32` halves memory but changes results in the 7th digit; fine for embeddings, risky for money (use `Decimal` or integer cents for accounting).

---

## B19. Memory optimization

### 1. Definition

**Say it like this:** "Memory optimization reduces a program's **peak and steady-state memory** by **streaming** data instead of loading it all at once, processing it in **bounded chunks**, choosing **compact representations** (typed arrays, smaller dtypes, categoricals, columnar formats), and releasing references as soon as data is no longer needed."

### 2. Drill-down

#### Key terms

| Term | Definition |
|---|---|
| Peak memory | Highest memory at any moment; decides whether the container gets OOM-killed. |
| Steady-state memory | Memory during normal running; growth here suggests a leak. |
| Materialization | Turning a lazy stream into a full in-memory collection (`list(gen)`, `.read()`, `pd.read_csv` of everything). |
| Streaming | Processing items one at a time as they arrive (generators, `httpx` `stream()`, file iteration). |
| Chunking / batching | Processing fixed-size groups (e.g. 64 chunks per embedding call) so memory is bounded and calls are efficient. |
| dtype | Element type of an array/column (float64, float32, int32, category). |
| Categorical | Stores repeated strings once plus small integer codes per row. |
| Columnar format | Stores data column by column (Parquet, Arrow) so you can read only needed columns. |
| Memory-mapped file | `mmap` / `np.memmap`: the OS pages data in on demand instead of loading it all. |
| Zero-copy | Sharing a buffer instead of copying (NumPy views, Arrow, `memoryview`). |
| OOMKilled | Container exceeded its memory limit; the kernel kills it (exit code 137). |

#### Techniques compared

| Technique | Saves | Trade-off | FactSet example |
|---|---|---|---|
| Generators / iterators | Whole-dataset copies | One pass only | Stream 10-K lines through parse -> chunk -> embed |
| Chunked reads (`pd.read_csv(chunksize=)`, polars `scan_*` lazy/streaming) | Peak memory | Aggregations must be combinable | Daily prices for 20 years |
| `itertools.batched` (3.12+) | Peak memory + fewer API calls | Pick a good batch size | Embed 64 chunks per request |
| Smaller dtypes | 2-8x for numeric columns | Precision / overflow | float32 embeddings, int32 volumes |
| Categoricals | Large for repeated strings | Slower if cardinality is huge | Ticker, exchange, sector columns |
| Column projection (Parquet) | Unread columns | Requires columnar storage | Read 3 of 200 fundamentals columns |
| `__slots__` / tuples | Per-object overhead | Less flexibility | Millions of tick records |
| NumPy arrays instead of lists of floats | ~4x vs boxed floats | Fixed dtype | Price matrices |
| mmap / `np.memmap` | Load time and RSS | OS-dependent paging | Large embedding matrix shared by workers |
| Stream HTTP responses | Large downloads | More code | Download big filings to disk in chunks |
| Release references / bounded caches | Retention leaks | Recompute cost | `lru_cache(maxsize=...)`, TTL caches |
| Worker recycling | Fragmentation creep | Restart cost | `max_tasks_per_child`, gunicorn `max_requests` |

**Advantages:** fewer OOM kills, smaller (cheaper) containers, more workers per node. **Limitations:** streaming code is more complex; smaller dtypes risk precision issues; chunking needs aggregations that can be combined (sums, counts, min/max yes; exact medians need more care).

### 3. Theoretical example

**Worked example 1: 20 years of daily closes for 5,000 tickers.**

```
rows = 5,000 tickers × ~5,040 trading days ≈ 25.2 million prices

Python list of floats:  each float object 24 bytes + 8-byte pointer in the list = 32 bytes
                        25.2 M × 32 B ≈ 806 MB
NumPy float64:          25.2 M × 8 B  ≈ 202 MB   (4x smaller, contiguous)
NumPy float32:          25.2 M × 4 B  ≈ 101 MB   (precision ~7 significant digits)

Ticker column in pandas with object dtype: 8-byte pointer per row ≈ 202 MB (+ the strings)
As category: 5,000 unique strings once + int16 codes: 25.2 M × 2 B ≈ 50 MB
```

**Worked example 2: chunked processing of a 40 GB transcript dump in a 2 GB container.**
```
naive:   text = open(path).read()              -> needs > 40 GB -> OOMKilled (exit 137)
chunked: for batch in batched(read_lines(path), 10_000):
             process(batch)                    -> memory ≈ one batch (~a few MB) + results
             write results incrementally to Parquet / DB
peak memory independent of file size; the job can also checkpoint after each batch
```

**Worked example 3: embedding in batches.** 1 million chunks, 1,024-dim float32 embeddings = 1,000,000 × 1,024 × 4 B ≈ 4.1 GB if held at once. Writing each batch of 64 vectors to the vector DB as it returns keeps memory at 64 × 4 KB ≈ 256 KB of vectors in flight (plus request buffers).

**Analogy:** drinking from a tap (streaming) instead of trying to fill a bathtub first (materializing).

### 4. Code

```python
from itertools import batched          # 3.12+
import numpy as np

def read_chunks(n: int):
    for i in range(n):
        yield f"chunk {i} of a long earnings-call transcript ..."

def fake_embed(texts: tuple[str, ...]) -> np.ndarray:
    return np.zeros((len(texts), 1024), dtype=np.float32)   # float32: half of float64

stored = 0
for batch in batched(read_chunks(10_000), 64):              # bounded memory, fewer API calls
    vectors = fake_embed(batch)
    stored += len(vectors)                                   # upsert to vector DB here
print(stored)

# pandas: read only needed columns, compact dtypes, chunked aggregation
# import pandas as pd
# totals = {}
# for chunk in pd.read_csv("prices.csv", usecols=["ticker", "volume"],
#                          dtype={"ticker": "category", "volume": "int64"}, chunksize=1_000_000):
#     for t, v in chunk.groupby("ticker", observed=True)["volume"].sum().items():
#         totals[t] = totals.get(t, 0) + v
```

### 5. Common traps and misconceptions

- `list(generator)` "just to check the length" - materializes everything.
- `f.read()` / `response.content` on huge files; use iteration / `client.stream()`.
- Accidental copies in pandas (chained operations creating intermediates); check with `df.memory_usage(deep=True)`.
- Measuring with `sys.getsizeof` (shallow) - use `tracemalloc`/`memray`.
- Expecting `del df` to shrink RSS immediately (A12) - plan for worker recycling.
- Using float32 for money.

---

## Part B Q&A (Q51-Q110)

### Basic

**Q51. What is the GIL?**
The Global Interpreter Lock is a mutex in CPython that lets only one thread execute Python bytecode at a time per interpreter. It exists because CPython's reference counting is not thread-safe without it, and it keeps single-threaded code and C extensions fast and simple. The consequence: threads give no multi-core speedup for pure-Python CPU work, but they still help I/O-bound work because the GIL is released while waiting.

**Q52. What is the difference between concurrency and parallelism?**
Concurrency is dealing with many tasks at once by interleaving them; parallelism is executing many tasks at the same instant on multiple cores. asyncio gives concurrency on one thread; multiprocessing gives parallelism. One chef juggling five pots is concurrency; five chefs each cooking one dish is parallelism.

**Q53. What does I/O-bound vs CPU-bound mean?**
I/O-bound work spends most of its time waiting on network, disk or databases; CPU-bound work spends most of its time computing. I/O-bound work speeds up with concurrency (asyncio, threads) because the waits overlap; CPU-bound work needs parallelism (processes) or faster code (vectorization, compiled extensions). Calling an LLM for 10,000 documents is I/O-bound; regex-parsing 10,000 HTML filings is CPU-bound.

**Q54. Thread vs process?**
A thread runs inside a process and shares its memory; a process has its own memory space and its own interpreter and GIL. Threads are cheap and share data easily but race on shared state and cannot run Python bytecode in parallel; processes run truly in parallel and are isolated, but data must be pickled between them and they cost more to start.

**Q55. What is asyncio?**
asyncio is the standard-library framework for single-threaded concurrency using an event loop and coroutines. A coroutine runs until it awaits something not ready, then suspends so the loop can run other ready coroutines. It is ideal for thousands of concurrent network calls - LLM APIs, price feeds, web services.

**Q56. What is an event loop?**
The event loop is asyncio's scheduler. Each turn it runs every ready callback (including stepping tasks), then asks the OS selector which sockets are ready and which timers expired, and schedules the callbacks that became ready. There is one loop per thread, and everything on it shares that single thread.

**Q57. What is the difference between a coroutine, a Task and a Future?**
A coroutine is the paused computation you get by calling an `async def` function - it does nothing until awaited. A Task wraps a coroutine and schedules it on the loop so it runs concurrently. A Future is a low-level placeholder for a result that will be set later; a Task is a subclass of Future that drives a coroutine.

**Q58. What does `await` actually do?**
It suspends the current coroutine until the awaited object completes, handing control back to the event loop in the meantime, then resumes with the result or raises its exception. `await` is the only place where an asyncio task can be switched out.

**Q59. What is a Future in `concurrent.futures`?**
An object representing the eventual result of work submitted to an executor. It moves from pending to running to finished, and `result()` blocks until it is done and returns the value or re-raises the exception the worker hit. If you never call `result()`, exceptions are silently lost.

**Q60. ThreadPoolExecutor vs ProcessPoolExecutor?**
Same API, different engines. The thread pool runs callables in threads of the same process - good for blocking I/O with sync libraries like boto3. The process pool runs them in separate processes - good for CPU-bound Python, at the cost of pickling arguments and results and needing a `__main__` guard.

**Q61. What is a race condition?**
A bug where the result depends on the timing of concurrent operations on shared state. Classic example: two threads both read a counter of 0, both write 1 - one increment is lost. In asyncio the same thing happens across an `await`, like two requests both seeing a cache miss and both calling the LLM.

**Q62. What is a lock (mutex)?**
A synchronization primitive that only one thread or task can hold at a time, used to protect a critical section so its steps happen as one unit. In Python: `threading.Lock` for threads, `asyncio.Lock` for coroutines, `multiprocessing.Lock` for processes - and they are not interchangeable.

**Q63. What is a deadlock?**
A situation where two or more tasks each hold a resource the other needs, so all wait forever. It needs four conditions together - mutual exclusion, hold-and-wait, no pre-emption, circular wait - so you prevent it by breaking one, most commonly by acquiring locks in a fixed global order or with timeouts.

**Q64. What is a semaphore?**
A counter of N permits: acquiring takes a permit or waits if none are left, releasing returns one. I use `asyncio.Semaphore(20)` to keep at most 20 LLM requests in flight. A lock is effectively a semaphore with one permit.

**Q65. What is backpressure?**
Backpressure is a feedback mechanism where a slow downstream stage forces upstream stages to slow down instead of piling up work. In Python the simplest form is a bounded queue: when it is full, the producer's `await put()` waits, so memory stays capped and the producer runs at the consumer's pace.

**Q66. What are exponential backoff and jitter?**
Exponential backoff means waiting geometrically longer between retries - 0.5, 1, 2, 4 seconds up to a cap - so a struggling service can recover. Jitter randomizes each wait so many clients do not retry at the same instant. Full jitter, `uniform(0, min(cap, base * 2**attempt))`, is my default.

### Intermediate

**Q67. Why does CPython have a GIL at all?**
Because every object has a reference count that changes constantly, and making every increment and decrement thread-safe with fine-grained locks or atomics used to cost significant single-threaded speed. One global lock made the interpreter and C extensions simple and fast. Free-threaded builds now solve it with biased reference counting and per-object locks, at some single-thread cost.

**Q68. Does the GIL make my code thread-safe?**
No. The GIL guarantees that one bytecode runs at a time, not that your multi-step operations are atomic. `counter += 1` or "check if key in dict, then set it" can be interrupted between bytecodes. You still need locks, thread-safe queues, or immutable data.

**Q69. What is the difference between `asyncio.gather` and `asyncio.TaskGroup`?**
Both run awaitables concurrently. `gather` returns results in input order and, on the first exception, raises it to the caller but leaves the other tasks running; with `return_exceptions=True` it returns exceptions as values. `TaskGroup` (3.11+) is structured concurrency: if any child fails it cancels the siblings and raises an `ExceptionGroup`, so no task outlives the block. I default to TaskGroup, and catch per item inside it when I want best-effort.

**Q70. `gather` vs `as_completed`?**
`gather` waits for everything and returns results in the order you passed them; `as_completed` hands you each result as soon as it finishes. I use `as_completed` for progress reporting, streaming results to the user, or stopping early once I have enough.

**Q71. What is `asyncio.wait` for?**
It waits on a set of tasks until a condition - first completed, first exception, or all completed - and returns `(done, pending)` sets without cancelling anything. I use it for hedged requests: send to two replicas, take the first answer, cancel the other.

**Q72. What is the blocking-call trap in asyncio?**
Calling a function that blocks the thread - `time.sleep`, `requests.get`, a sync DB driver, heavy parsing - inside an `async def`. Because the loop is one thread, every other task freezes until it returns. The fix is an async library, or `asyncio.to_thread` for blocking I/O, or a process pool via `run_in_executor` for CPU work.

**Q73. `asyncio.to_thread` vs `loop.run_in_executor`?**
`to_thread(fn, *args)` is the convenient 3.9+ form: it runs `fn` in the loop's default thread pool and copies context variables. `run_in_executor(executor, fn, *args)` lets you choose the executor - a dedicated, sized thread pool or a `ProcessPoolExecutor` for CPU-bound work. Neither can forcibly stop the function once it starts.

**Q74. What are the multiprocessing start methods?**
`fork` copies the parent process - fast, but unsafe if the parent has threads or locks. `spawn` starts a fresh interpreter and re-imports the main module - safe but slower, default on macOS and Windows. `forkserver` forks children from a clean helper process - a safe middle ground, and the Linux default from 3.14 (verify). With `spawn` and `forkserver` you need the `if __name__ == "__main__":` guard.

**Q75. What can and cannot be pickled for a process pool?**
Top-level functions and classes, and ordinary data like dicts, lists, dataclasses and NumPy arrays, can be pickled. Lambdas, nested functions, open files, sockets, DB connections, locks and generators cannot. Functions are pickled by name, so the worker must be able to import them.

**Q76. `queue.Queue` vs `asyncio.Queue` vs `multiprocessing.Queue`?**
`queue.Queue` is thread-safe with blocking `get/put` for threads. `asyncio.Queue` is for coroutines in one event loop, awaitable and not thread-safe. `multiprocessing.Queue` crosses process boundaries by pickling items. For work that must survive restarts across pods, I use a durable queue like SQS instead.

**Q77. Semaphore vs rate limiter?**
A semaphore limits how many operations are in flight at once; a rate limiter limits how many happen per unit of time. They are linked by Little's law - in-flight = rate x latency - so 20 in flight at 2 s latency is 600 per minute, which breaks a 500 RPM quota. For LLM APIs I use both: a semaphore for memory and sockets, a token bucket for RPM and TPM.

**Q78. Token bucket vs fixed window vs sliding window?**
A fixed window counts requests per calendar minute and can allow double the limit at the boundary. A sliding window log stores a timestamp per request and is exact but uses memory. A token bucket refills tokens at a steady rate up to a capacity, so it enforces the average and allows controlled bursts in O(1) memory - my default for client-side API quotas.

**Q79. What are the states of a circuit breaker?**
Closed: calls pass and failures are counted. Open: after the threshold, calls fail fast or use a fallback for a cool-down period. Half-open: after the cool-down a probe call is allowed - success closes the circuit, failure re-opens it.

**Q80. Retry vs circuit breaker - when do you use each?**
Retries handle short transient blips on a single call; a circuit breaker handles sustained outages across many calls. Retries alone during an outage multiply load and latency; the breaker stops calling and gives the dependency room to recover. I use both together: retry a few times with jitter, and do not retry while the breaker is open.

**Q81. Which errors should you retry?**
Transient ones: timeouts, connection errors, 429 (honouring `Retry-After`), and 500/502/503/504. Not permanent ones: 400, 401, 403, 404, 422, or context-length errors. And only for idempotent operations, or with an idempotency key for writes.

**Q82. Why does connection pooling matter?**
Every new HTTPS connection costs a TCP handshake plus a TLS handshake - roughly two network round trips plus crypto CPU - before the first byte of the request. A pool reuses open connections across requests, cutting latency and server load and capping how many sockets you open. So I create one `httpx.AsyncClient` per app in the lifespan and share it.

**Q83. `requests` vs `httpx` vs `aiohttp`?**
`requests` is sync-only and has no default timeout. `httpx` offers both sync and async clients with the same API, HTTP/2 support and sane timeouts - the OpenAI and Anthropic SDKs are built on it. `aiohttp` is async-only and very fast, popular for crawlers and servers. In FastAPI services I use httpx.

**Q84. In FastAPI, what is the difference between a `def` and an `async def` endpoint?**
FastAPI runs a `def` endpoint in a thread pool, so blocking calls are fine there, up to the pool size. An `async def` endpoint runs directly on the event loop, so it must only use non-blocking awaits - a single blocking call stalls all requests in that worker. Rule: `async def` with async clients, or plain `def` if you must use sync libraries.

### Advanced

**Q85. What is free-threaded Python and is it production-ready?**
It is a CPython build with the GIL disabled (PEP 703), so threads can run Python bytecode in parallel. It was experimental in 3.13 (`python3.13t`) and became officially supported but optional in 3.14 (PEP 779); it is still a separate build, not the default. Single-threaded code runs somewhat slower and C extensions must explicitly support it. I would benchmark it for CPU-heavy pure-Python work after checking that every native dependency ships free-threaded wheels (verify current status).

**Q86. Walk me through how the event loop runs a coroutine.**
`create_task` wraps the coroutine in a Task and schedules its first step. A step calls `coro.send(None)`; the coroutine runs until it awaits an unfinished Future, which bubbles up to the Task. The Task adds a done-callback to that Future and returns control to the loop. The loop waits in `select` for socket events or the next timer; when the Future gets its result, the callback schedules the next step, and the coroutine resumes after its `await`.

**Q87. How does `asyncio.timeout` work and why must you never swallow `CancelledError`?**
It schedules a callback at the deadline that cancels the current task; `CancelledError` is raised at the current `await`, and when it reaches the timeout's exit, the context manager recognizes its own cancellation and turns it into `TimeoutError`. If your code catches `CancelledError` and does not re-raise, the timeout never fires, TaskGroups cannot cancel siblings, and shutdown hangs. So: clean up in `finally`, then re-raise.

**Q88. What does `asyncio.shield` do and when would you use it?**
It protects an inner awaitable from cancellation when the outer waiter is cancelled - the waiter still gets `CancelledError`, but the inner task keeps running. I use it for work that must finish once started, like saving an LLM result that has already been paid for when the client disconnects. You must keep a reference to the inner task and drain it at shutdown.

**Q89. What is structured concurrency and why does it matter?**
Structured concurrency means concurrent tasks are tied to a scope in the code and cannot outlive it - when the block exits, every child has finished or been cancelled. In Python that is `asyncio.TaskGroup`. It prevents leaked tasks that keep burning API quota after the caller has failed, and it makes errors impossible to lose because they surface as an `ExceptionGroup`.

**Q90. How do you handle errors from a TaskGroup?**
With `except*`. A TaskGroup always raises an `ExceptionGroup`, so `except ValueError` will not match; `except* ValueError as eg:` handles the matching subset and other types keep propagating. If I want partial success, I catch exceptions inside each child coroutine and return a result object with an error field.

**Q91. What is uvloop and when does it help?**
uvloop is a drop-in replacement for the asyncio event loop, written on top of libuv, which typically makes socket-heavy asyncio code noticeably faster. It helps I/O-heavy services and is picked up automatically by Uvicorn when installed. It does nothing for CPU-bound or blocking code and is not available on Windows.

**Q92. How do you choose a concurrency level for calling an LLM API?**
Start from the limits and Little's law: in-flight = target rate x latency. At 500 RPM (about 8.3 per second) with 2 s average latency, about 17 calls in flight saturate the quota; more just produces 429s. Then I add a token bucket on TPM, because long transcripts often hit the token limit first, and tune using the provider's rate-limit headers and observed latency.

**Q93. cProfile vs py-spy?**
cProfile is a deterministic profiler built into the stdlib that records every call - precise counts, but noticeable overhead, so I use it locally. py-spy is a sampling profiler that runs outside the process and attaches by PID with very low overhead, so it is safe in production; `py-spy top` shows live hot functions and `py-spy dump` shows where a hung process is stuck.

**Q94. tracemalloc vs memray?**
tracemalloc is in the standard library and tracks Python-level allocations by line; comparing two snapshots is the quickest way to find a leak. memray, from Bloomberg, tracks every allocation including native ones from C extensions like NumPy, produces flame graphs, and has a live mode and a pytest plugin - better for peak memory and native-heavy code.

**Q95. Why is NumPy vectorization so much faster than a Python loop?**
A Python loop runs several bytecodes per element, each on a boxed float object with dynamic type checks and refcount updates. A vectorized NumPy operation runs one compiled C loop over contiguous raw doubles, often with SIMD instructions, and no per-element Python objects. That is typically 10 to 100 times faster, and large NumPy operations also release the GIL.

**Q96. numba vs Cython vs Rust extensions?**
numba JIT-compiles numeric Python functions with a decorator - lowest effort, best for loops over NumPy arrays. Cython is a typed Python superset compiled ahead of time to C - good for wrapping C libraries and typed hot loops. Rust via PyO3 and maturin gives native speed with memory safety - best for performance-critical libraries; polars, pydantic-core and tiktoken are built this way.

**Q97. `asyncio.Lock` vs `threading.Lock`?**
`asyncio.Lock` coordinates coroutines on one event loop - waiting for it awaits, so other tasks keep running - but it is not thread-safe. `threading.Lock` coordinates OS threads and blocks the whole thread while waiting, so using it inside async code would stall the loop. Neither is re-entrant; use `RLock` for threads if you really need re-entry.

**Q98. What is single-flight and when do you use it?**
Single-flight coalesces concurrent requests for the same key into one computation: the first caller starts the work, and later callers await the same in-flight task. I use it in front of expensive LLM or vendor calls to prevent a cache stampede - 100 simultaneous requests for the same filing summary become one paid call.

### Scenario

**Q99. You must summarize 10,000 earnings-call transcripts with an LLM: max 20 in flight, 500 RPM, and a pod restart must not lose work. Design it.**
I'd use an asyncio worker pool fed by a bounded queue, with a semaphore of 20, a token bucket for RPM and TPM, and one shared httpx client. Each call gets a timeout and retries with exponential backoff and full jitter on 429/5xx/timeouts, honouring `Retry-After`, behind a circuit breaker. For durability, document IDs come from SQS or a jobs table; each summary is upserted by `doc_id` and the message acknowledged only after the save, so a restart just redelivers unfinished items. On SIGTERM I stop pulling work, drain within the grace period, and exit. Metrics: throughput, 429 rate, retries, cost per document. `[your example]`

**Q100. A FastAPI endpoint's p99 latency jumps from 200 ms to 5 s under load, but CPU is low. What do you check?**
First, a blocking call inside an `async def` endpoint - a sync DB driver, `requests`, `boto3`, `time.sleep` - which serializes every request in that worker. I'd confirm with `py-spy dump` or asyncio debug mode's slow-callback warnings. Second, pool exhaustion: an HTTP or DB pool smaller than concurrency, showing up as pool timeouts. Fix: async drivers or `to_thread`, a shared client created in lifespan, and pool sizes aligned with concurrency.

**Q101. Your batch job gets a storm of 429s and then most calls fail. What do you change?**
I'd add jitter and honour `Retry-After`, because synchronized retries cause storms. Then a client-side token bucket on both RPM and TPM so we stay under quota instead of discovering it through errors, and lower concurrency using Little's law. Next, make sure retries happen at only one layer, since the SDK may already retry. Finally a circuit breaker so a sustained outage fails fast.

**Q102. A batch process gets OOMKilled halfway through 2 million filings. How do you fix it?**
Find what holds memory with memray or tracemalloc on a sample, but the usual culprits are loading everything at once, an unbounded queue in front of slow consumers, or accumulating results in a list. Fixes: stream inputs with generators, bound the queue, process in batches with `itertools.batched`, write results incrementally to Parquet or the database, checkpoint progress, and use compact dtypes. If memory creeps from fragmentation, recycle workers with `max_tasks_per_child`.

**Q103. You moved parsing to a ProcessPoolExecutor and it got slower. Why?**
Most likely the overhead exceeds the work: each task pickles a large document and the result, and the tasks are small. Also possible: worker startup with `spawn`, or a heavy model loaded per task. Fixes: send S3 keys instead of contents, use `chunksize` in `map`, load the model once per worker with `initializer`, and check that it was CPU-bound in the first place.

**Q104. A slow vendor price API is making all your endpoints slow, even ones that don't use it. What's happening?**
That vendor's calls are exhausting a shared resource - the thread pool, the HTTP connection pool, or event-loop time if something blocks. The fix is bulkheading: a separate semaphore or pool per dependency, strict timeouts on the vendor call, and a circuit breaker with a cached fallback, so one dependency's slowness can't starve the others.

**Q105. A worker process in production is stuck - no logs, no CPU. What do you do?**
Run `py-spy dump --pid <pid>` to see the stack of every thread without restarting it. Typical findings: a network call with no timeout, a deadlock between two locks, a `queue.join()` waiting on a missing `task_done()`, or a process pool waiting on a dead worker. Then fix the root cause - timeouts everywhere, lock ordering, `task_done` in `finally` - and add a watchdog or liveness probe.

**Q106. After a deploy, some documents have two summaries in the database. Why, and how do you fix it?**
At-least-once delivery: during shutdown or a crash, messages that were processed but not yet acknowledged were redelivered and processed again. The fix is idempotency - upsert by `doc_id` with a unique constraint, acknowledge only after a successful save, and give the LLM call an idempotency key where the provider supports it - plus graceful shutdown that drains before exit.

**Q107. You must fetch end-of-day prices for 5,000 tickers in under a minute, but the vendor only provides a sync SDK. Approach?**
It's I/O-bound with a sync library, so a ThreadPoolExecutor is the natural fit - or `asyncio.to_thread` with a bounded semaphore if the rest of the service is async. I'd size the pool to the vendor's concurrency limit, set timeouts, retry transient errors with jitter, and collect results with `as_completed` so failures are recorded per ticker. If the vendor offers a batch endpoint - say 100 tickers per call - that beats any concurrency trick. `[your example]`

**Q108. The database reports "too many connections" after you scale out. What happened?**
Connection count is pods x workers x pool size, and scaling pods multiplied it past Postgres' `max_connections`. Fixes: smaller per-process pools, a connection pooler like PgBouncer or RDS Proxy, fewer workers per pod, and making sure connections are returned promptly by keeping transactions short.

**Q109. Users cancel requests, but LLM costs don't go down - the calls keep running. Why?**
The work is probably detached from the request: fire-and-forget tasks, `gather` children that are not cancelled, or blocking calls in threads that cannot be cancelled. I'd run the LLM call in the request's own task or a TaskGroup so client disconnects propagate cancellation, use async clients so cancellation actually aborts the HTTP request, and only shield work that must finish, like saving a completed result.

**Q110. Two concurrent requests both refresh the same cached summary and one overwrites the other with stale data. How do you fix it?**
It's a check-then-act race across awaits. In one process, single-flight or a per-key `asyncio.Lock` around the refresh fixes it. Across pods, I'd use the database: a version column with a conditional update (optimistic concurrency) or a short-lived distributed lock with a TTL, and compare filing timestamps so an older result can never overwrite a newer one.

---

# Part C - Live Coding Round

How to run a live-coding answer (say this structure out loud):
1. **Restate** the problem and ask about edge cases (empty input, duplicates, size, concurrency, sync or async).
2. **Name the concept** ("this is a sliding window", "this needs a hash map plus a doubly linked list").
3. **Trace a tiny example by hand** before typing.
4. **Code** the clean version, with type hints and clear names.
5. **State complexity** (time and space) and **test** with 2-3 cases, including an edge case.
6. **Offer follow-ups**: thread-safety, async version, distributed version, production concerns.

| # | Problem | Core concept | Time | Space |
|---|---|---|---|---|
| C1 | LRU cache | Hash map + ordered/doubly linked list | O(1) per op | O(capacity) |
| C2 | Sliding-window rate limiter | Deque of timestamps per key | O(1) amortized | O(limit) per key |
| C3 | Async crawler, bounded concurrency | BFS + semaphore + visited set | O(V + E) fetches | O(V) |
| C4 | Retry decorator | Decorator factory + backoff | O(attempts) | O(1) |
| C5 | Flatten nested JSON | Recursion / DFS | O(total nodes) | O(depth + output) |
| C6 | Top-K frequent words | Counter + heap | O(n + m log k) | O(m) |
| C7 | Merge intervals | Sort + linear sweep | O(n log n) | O(n) |
| C8 | Chunk a list / batch an iterator | Slicing / `islice` | O(n) | O(size) |
| C9 | Thread-safe counter | Lock around read-modify-write | O(1) | O(1) |
| C10 | Async producer-consumer | Bounded queue + workers | O(n) | O(maxsize) |
| C11 | Parse a log and aggregate | Streaming + dict of lists + percentile | O(n log n) | O(n) |
| C12 | Moving average of prices | Fixed sliding window | O(n) | O(k) |
| C13 | Longest substring without repeats | Variable sliding window | O(n) | O(alphabet) |
| C14 | Best time to buy and sell | Running minimum (one pass) | O(n) | O(1) |
| C15 | Balanced brackets | Stack | O(n) | O(n) |
| C16 | Text chunker with overlap (RAG) | Sliding window with stride | O(n) | O(n) |
| C17 | Fetch with a deadline, keep partial results | `asyncio.wait` with timeout | O(n) | O(n) |
| C18 | TTL cache decorator | Dict of (value, expiry) + monotonic clock | O(1) | O(entries) |
| C19 | Paginated API generator | Generator with a cursor | O(pages) | O(page size) |

---

### C1. LRU cache

**Problem:** implement `get(key)` and `put(key, value)` with capacity N; evict the **least recently used** item. Both O(1).

**Concept:** an LRU cache needs (1) O(1) lookup -> a hash map, and (2) O(1) "move to most recent" and "remove oldest" -> a doubly linked list. Python's `OrderedDict` is exactly a dict plus a doubly linked list, with `move_to_end` and `popitem(last=False)`.

**Trace (capacity 2):**
```
put(AAPL)   order: [AAPL]
put(MSFT)   order: [AAPL, MSFT]          (right = most recent)
get(AAPL)   order: [MSFT, AAPL]          AAPL moved to the end
put(NVDA)   full -> evict left (MSFT) -> [AAPL, NVDA]
get(MSFT)   -> miss (-1)
```

```python
from collections import OrderedDict
from typing import Generic, Hashable, TypeVar

K = TypeVar("K", bound=Hashable)
V = TypeVar("V")

class LRUCache(Generic[K, V]):
    def __init__(self, capacity: int):
        if capacity <= 0:
            raise ValueError("capacity must be positive")
        self.capacity = capacity
        self._data: OrderedDict[K, V] = OrderedDict()

    def get(self, key: K, default: V | None = None) -> V | None:
        if key not in self._data:
            return default
        self._data.move_to_end(key)            # mark as most recently used
        return self._data[key]

    def put(self, key: K, value: V) -> None:
        if key in self._data:
            self._data.move_to_end(key)
        self._data[key] = value
        if len(self._data) > self.capacity:
            self._data.popitem(last=False)     # evict least recently used

cache: LRUCache[str, float] = LRUCache(2)
cache.put("AAPL", 189.5); cache.put("MSFT", 410.2)
cache.get("AAPL"); cache.put("NVDA", 121.0)
assert cache.get("MSFT") is None and cache.get("AAPL") == 189.5
print("C1 ok")
```

**Complexity:** O(1) time per operation, O(capacity) space.
**Follow-ups:** without `OrderedDict` - a dict of key -> node plus your own doubly linked list with sentinel head/tail nodes; thread-safety - wrap `get/put` in a `threading.Lock` (even `get` mutates order); for production use `functools.lru_cache`, `cachetools`, or Redis with `maxmemory-policy allkeys-lru`.

---

### C2. Sliding-window rate limiter

**Problem:** `allow(user_id)` returns True if the user made fewer than `limit` requests in the last `window` seconds.

**Concept:** a **sliding window log** keeps each request's timestamp; on each call, drop timestamps older than `now - window`, then compare the count with the limit. A `deque` makes dropping from the left O(1).

**Trace (limit 3, window 10 s) for one user:**
```
t=0  []          -> allow, log [0]
t=1  [0]         -> allow, log [0, 1]
t=2  [0,1]       -> allow, log [0, 1, 2]
t=5  [0,1,2]     -> 3 in window -> DENY
t=10.5 drop 0 (<= 0.5) -> [1, 2] -> allow, log [1, 2, 10.5]
```

```python
import time
from collections import defaultdict, deque

class SlidingWindowRateLimiter:
    def __init__(self, limit: int, window: float, clock=time.monotonic):
        self.limit, self.window, self.clock = limit, window, clock
        self._log: defaultdict[str, deque[float]] = defaultdict(deque)

    def allow(self, key: str) -> bool:
        now = self.clock()
        q = self._log[key]
        while q and q[0] <= now - self.window:   # evict expired timestamps
            q.popleft()
        if len(q) < self.limit:
            q.append(now)
            return True
        return False

fake_now = [0.0]
rl = SlidingWindowRateLimiter(limit=3, window=10, clock=lambda: fake_now[0])
results = []
for t in [0, 1, 2, 5, 10.5]:
    fake_now[0] = t
    results.append(rl.allow("analyst-42"))
assert results == [True, True, True, False, True], results
print("C2 ok")
```

**Complexity:** amortized O(1) per call (each timestamp is appended and popped once), O(limit) memory per key.
**Follow-ups:** token bucket for O(1) memory and bursts (B12); thread-safety with a lock; distributed version with a Redis sorted set (`ZADD`, `ZREMRANGEBYSCORE`, `ZCARD` in one Lua script/transaction); cleaning up idle keys.

---

### C3. Async web crawler with bounded concurrency

**Problem:** starting from a URL, crawl links breadth-first up to `max_pages`, with at most N fetches in flight, never fetching a URL twice.

**Concept:** **BFS** over a graph + a **visited set** (dedupe) + a **semaphore** (bounded concurrency) + a **worker pool** reading from a queue. Mark URLs visited **when enqueued**, not when fetched, to avoid duplicates racing in.

**Trace (N=2):** seed `/` -> workers fetch `/`, find `/a`, `/b` -> both enqueued and marked -> 2 workers fetch them concurrently -> `/a` links to `/b` (already seen, skipped) and `/c` -> ...

```python
import asyncio
from urllib.parse import urljoin

# Fake web so the example runs offline; swap in httpx.AsyncClient.get in real code.
FAKE_WEB = {
    "https://ir.example.com/":      ["/q1", "/q2", "/about"],
    "https://ir.example.com/q1":    ["/q1/transcript", "/q2"],
    "https://ir.example.com/q2":    ["/q2/transcript", "/"],
    "https://ir.example.com/about": [],
    "https://ir.example.com/q1/transcript": [],
    "https://ir.example.com/q2/transcript": ["/q1"],
}

async def fetch_links(url: str) -> list[str]:
    await asyncio.sleep(0.05)                     # network latency
    return [urljoin(url, href) for href in FAKE_WEB.get(url, [])]

async def crawl(seed: str, max_pages: int = 100, concurrency: int = 5) -> set[str]:
    seen: set[str] = {seed}
    q: asyncio.Queue[str] = asyncio.Queue()
    q.put_nowait(seed)
    fetched: set[str] = set()

    async def worker() -> None:
        while True:
            url = await q.get()
            try:
                if len(fetched) >= max_pages:
                    continue
                fetched.add(url)
                try:
                    async with asyncio.timeout(10):
                        links = await fetch_links(url)
                except Exception as e:            # one bad page must not kill the crawl
                    print("failed", url, e)
                    continue
                for link in links:
                    if link not in seen and link.startswith(seed):   # stay on the site
                        seen.add(link)            # mark when ENQUEUED
                        q.put_nowait(link)
            finally:
                q.task_done()

    workers = [asyncio.create_task(worker()) for _ in range(concurrency)]
    await q.join()
    for w in workers:
        w.cancel()
    await asyncio.gather(*workers, return_exceptions=True)
    return fetched

pages = asyncio.run(crawl("https://ir.example.com/", concurrency=2))
assert len(pages) == 6, pages
print("C3 ok", len(pages), "pages")
```

**Complexity:** each URL fetched once: O(V + E) work for V pages and E links; O(V) memory for `seen`.
**Follow-ups:** respect `robots.txt` and per-host rate limits; normalize URLs (strip fragments, trailing slashes); depth limit; retries with backoff; politeness delays; persistence of the frontier for restarts; one shared `httpx.AsyncClient`.

---

### C4. Retry decorator

**Problem:** write `@retry(attempts=3, exceptions=(ConnectionError,), base_delay=0.1)` that retries a function with exponential backoff and jitter.

**Concept:** a **decorator factory** (three layers, A6) + **exponential backoff with full jitter** (B11). Re-raise the last exception when attempts are exhausted; never retry exceptions you did not list.

**Trace (attempts=3):** call 1 fails -> sleep `uniform(0, 0.1)` -> call 2 fails -> sleep `uniform(0, 0.2)` -> call 3 succeeds -> return value. If call 3 failed -> raise that exception.

```python
import functools
import random
import time

def retry(attempts: int = 3, exceptions: tuple[type[Exception], ...] = (Exception,),
          base_delay: float = 0.1, max_delay: float = 10.0):
    if attempts < 1:
        raise ValueError("attempts must be >= 1")
    def decorator(fn):
        @functools.wraps(fn)
        def wrapper(*args, **kwargs):
            for attempt in range(1, attempts + 1):
                try:
                    return fn(*args, **kwargs)
                except exceptions:
                    if attempt == attempts:
                        raise                                    # keep original traceback
                    time.sleep(random.uniform(0, min(max_delay, base_delay * 2 ** (attempt - 1))))
        return wrapper
    return decorator

state = {"calls": 0}

@retry(attempts=3, exceptions=(ConnectionError,), base_delay=0.01)
def get_price(ticker: str) -> float:
    state["calls"] += 1
    if state["calls"] < 3:
        raise ConnectionError("reset by peer")
    return 189.5

assert get_price("AAPL") == 189.5 and state["calls"] == 3
assert get_price.__name__ == "get_price"                  # wraps preserved metadata
print("C4 ok")
```

**Complexity:** O(attempts) calls; worst-case added latency is the sum of the backoff ceilings.
**Follow-ups:** async version (B11, `inspect.iscoroutinefunction`); honour `Retry-After`; total deadline; only retry idempotent calls; log each retry; tenacity in production.

---

### C5. Flatten nested JSON

**Problem:** turn `{"company": {"ticker": "AAPL", "metrics": {"pe": 28.1}}, "tags": ["tech", "mega"]}` into `{"company.ticker": "AAPL", "company.metrics.pe": 28.1, "tags.0": "tech", "tags.1": "mega"}`.

**Concept:** **depth-first traversal** of a tree. Dicts and lists are internal nodes; anything else is a leaf. Carry the path as a prefix.

**Trace:**
```
visit(root, "")
  key "company" -> visit(dict, "company")
      key "ticker"  -> leaf -> "company.ticker" = "AAPL"
      key "metrics" -> visit(dict, "company.metrics") -> "company.metrics.pe" = 28.1
  key "tags" -> visit(list, "tags") -> "tags.0" = "tech", "tags.1" = "mega"
```

```python
from typing import Any

def flatten_json(obj: Any, sep: str = ".") -> dict[str, Any]:
    out: dict[str, Any] = {}
    stack: list[tuple[str, Any]] = [("", obj)]           # iterative: no recursion limit issues
    while stack:
        prefix, node = stack.pop()
        if isinstance(node, dict) and node:
            items = node.items()
        elif isinstance(node, list) and node:
            items = ((str(i), v) for i, v in enumerate(node))
        else:
            out[prefix] = node                            # leaf (or empty dict/list)
            continue
        for k, v in reversed(list(items)):                # reversed keeps original order
            stack.append((f"{prefix}{sep}{k}" if prefix else str(k), v))
    return out

doc = {"company": {"ticker": "AAPL", "metrics": {"pe": 28.1}}, "tags": ["tech", "mega"], "notes": {}}
flat = flatten_json(doc)
assert flat == {"company.ticker": "AAPL", "company.metrics.pe": 28.1,
                "tags.0": "tech", "tags.1": "mega", "notes": {}}, flat
print("C5 ok", list(flat))
```

**Complexity:** O(N) time over all nodes (plus key-string building, proportional to depth), O(depth + output) space.
**Follow-ups:** the recursive version (simpler, but deep JSON can hit the recursion limit, ~1000); unflatten; keys that already contain the separator; `pandas.json_normalize` for lists of records.

---

### C6. Top-K frequent words

**Problem:** return the K most frequent words in a transcript, ties broken alphabetically, ignoring case and punctuation.

**Concept:** **count with a hash map** (`Counter`), then select the top K with a **heap** - O(m log k) instead of sorting all m distinct words.

**Trace:** "Revenue grew. Revenue margin grew revenue" -> counts {revenue: 3, grew: 2, margin: 1} -> k=2 -> [("revenue", 3), ("grew", 2)].

```python
import heapq
import re
from collections import Counter

STOPWORDS = {"the", "a", "and", "of", "to", "in", "we", "our"}

def top_k_words(text: str, k: int) -> list[tuple[str, int]]:
    words = re.findall(r"[a-z']+", text.lower())
    counts = Counter(w for w in words if w not in STOPWORDS)
    # key (-count, word): highest count first, ties alphabetical; heap keeps only k items
    return heapq.nsmallest(k, counts.items(), key=lambda kv: (-kv[1], kv[0]))

text = "Revenue grew. Revenue margin grew; revenue guidance. Margin, margin!"
assert top_k_words(text, 2) == [("margin", 3), ("revenue", 3)], top_k_words(text, 2)
print("C6 ok", top_k_words(text, 3))
```

A simpler acceptable answer: `sorted(counts.items(), key=lambda kv: (-kv[1], kv[0]))[:k]` - O(m log m). Say why the heap is better when m is large and k is small.

**Complexity:** O(n) to tokenize and count + O(m log k) to select; O(m) space for m distinct words.
**Follow-ups:** streaming text that doesn't fit in memory (count chunk by chunk, merge Counters); approximate top-K at scale (Count-Min Sketch + heap); distributed (map-reduce word count).

---

### C7. Merge intervals

**Problem:** merge overlapping intervals, e.g. trading halts or market sessions `[(9, 11), (10, 12), (14, 15), (15, 16)]` -> `[(9, 12), (14, 16)]`.

**Concept:** **sort by start**, then **sweep** once: if the next interval starts before (or at) the current end, extend the end; otherwise start a new interval.

**Trace:**
```
sorted: (9,11) (10,12) (14,15) (15,16)
cur=(9,11); (10,12): 10 <= 11 -> cur=(9,12)
(14,15): 14 > 12 -> emit (9,12), cur=(14,15)
(15,16): 15 <= 15 -> cur=(14,16)    (touching counts as overlapping here)
end -> emit (14,16)
```

```python
def merge_intervals(intervals: list[tuple[int, int]]) -> list[tuple[int, int]]:
    if not intervals:
        return []
    ordered = sorted(intervals)                         # by start, then end
    merged = [ordered[0]]
    for start, end in ordered[1:]:
        last_start, last_end = merged[-1]
        if start <= last_end:                           # overlap (or touching)
            merged[-1] = (last_start, max(last_end, end))
        else:
            merged.append((start, end))
    return merged

assert merge_intervals([(10, 12), (9, 11), (14, 15), (15, 16)]) == [(9, 12), (14, 16)]
assert merge_intervals([(1, 10), (2, 3)]) == [(1, 10)]                 # contained interval
assert merge_intervals([]) == []
print("C7 ok")
```

**Complexity:** O(n log n) for the sort + O(n) sweep; O(n) output.
**Follow-ups:** insert one interval into an already-sorted list (O(n)); whether touching intervals merge (clarify!); counting maximum overlap (sweep line with +1/-1 events - "max concurrent sessions").

---

### C8. Chunk a list / batch an iterator

**Problem:** split a sequence into chunks of size n; also batch an infinite or huge iterator without loading it.

**Concept:** for a list, **slicing** by stride n. For any iterator, repeatedly take n items with `itertools.islice` until empty - lazily. Python 3.12+ ships `itertools.batched`.

**Trace:** `[1..7]`, n=3 -> slices `[0:3] [3:6] [6:9]` -> `[1,2,3] [4,5,6] [7]`.

```python
from collections.abc import Iterable, Iterator
from itertools import islice

def chunk_list(xs: list, n: int) -> list[list]:
    if n <= 0:
        raise ValueError("n must be positive")
    return [xs[i:i + n] for i in range(0, len(xs), n)]

def batch_iter(it: Iterable, n: int) -> Iterator[tuple]:
    if n <= 0:
        raise ValueError("n must be positive")
    iterator = iter(it)
    while batch := tuple(islice(iterator, n)):          # walrus: stop on empty batch
        yield batch

assert chunk_list(list(range(1, 8)), 3) == [[1, 2, 3], [4, 5, 6], [7]]
assert list(batch_iter((t for t in ["AAPL", "MSFT", "NVDA", "IBM", "ORCL"]), 2)) == \
       [("AAPL", "MSFT"), ("NVDA", "IBM"), ("ORCL",)]
assert chunk_list([], 3) == []
print("C8 ok")
```

**Complexity:** O(n) total time; `chunk_list` O(n) space, `batch_iter` O(batch size) space.
**Follow-ups:** `itertools.batched(it, n)` (3.12+, `strict=True` in 3.13 raises on a short last batch); using batches for embedding API calls (B19); overlapping chunks (C16).

---

### C9. Thread-safe counter

**Problem:** implement a counter safe to increment from many threads; prove the unsafe version can lose updates.

**Concept:** `+=` is a **read-modify-write** made of several bytecodes, so threads can interleave and lose updates (trace in B1). A `threading.Lock` makes the critical section atomic. Keep the locked region tiny.

```python
import threading
from concurrent.futures import ThreadPoolExecutor

class ThreadSafeCounter:
    def __init__(self) -> None:
        self._value = 0
        self._lock = threading.Lock()

    def increment(self, by: int = 1) -> int:
        with self._lock:
            self._value += by
            return self._value

    @property
    def value(self) -> int:
        with self._lock:
            return self._value

def hammer(counter: ThreadSafeCounter, n: int) -> None:
    for _ in range(n):
        counter.increment()

c = ThreadSafeCounter()
with ThreadPoolExecutor(max_workers=8) as pool:
    for _ in range(8):
        pool.submit(hammer, c, 50_000)
assert c.value == 400_000
print("C9 ok", c.value)
```

**Complexity:** O(1) per increment (plus lock contention).
**Follow-ups:** `itertools.count()` and `next()` happen to be atomic in CPython, but do not rely on it (especially under free-threading); per-thread counters merged at the end to avoid contention; across processes use `multiprocessing.Value` with its lock, or Redis `INCR`; in asyncio no lock is needed if there is no `await` between read and write.

---

### C10. Async producer-consumer with a bounded queue

**Problem:** one producer reads document IDs; N consumers "summarize" them; memory must stay bounded; shut down cleanly when done.

**Concept:** a **bounded `asyncio.Queue`** provides backpressure (B8); **sentinels** (one per consumer) signal the end; a TaskGroup ensures no task is leaked.

**Trace (maxsize 2, 2 consumers):**
```
producer: put 0, put 1 -> queue full -> put 2 waits
c1: get 0 -> space -> producer's put 2 completes -> ...
producer done -> puts None, None
c1 gets None -> exits; c2 gets None -> exits -> TaskGroup exits
```

```python
import asyncio
import random

async def producer(q: asyncio.Queue, doc_ids: list[int], n_consumers: int) -> None:
    for d in doc_ids:
        await q.put(d)                       # waits when the queue is full (backpressure)
    for _ in range(n_consumers):
        await q.put(None)                    # one sentinel per consumer

async def consumer(name: str, q: asyncio.Queue, results: dict[int, str]) -> None:
    while (doc_id := await q.get()) is not None:
        try:
            await asyncio.sleep(random.uniform(0.001, 0.01))    # LLM call
            results[doc_id] = f"summary-{doc_id} by {name}"
        except Exception as e:
            results[doc_id] = f"ERROR {e}"

async def run(doc_ids: list[int], n_consumers: int = 4, maxsize: int = 8) -> dict[int, str]:
    q: asyncio.Queue = asyncio.Queue(maxsize=maxsize)
    results: dict[int, str] = {}
    async with asyncio.TaskGroup() as tg:
        tg.create_task(producer(q, doc_ids, n_consumers))
        for i in range(n_consumers):
            tg.create_task(consumer(f"c{i}", q, results))
    return results

res = asyncio.run(run(list(range(100))))
assert len(res) == 100
print("C10 ok")
```

**Complexity:** O(n) total work; O(maxsize) queued items in memory.
**Follow-ups:** 3.13+ `q.shutdown()` instead of sentinels; multi-stage pipeline (download -> parse -> summarize) with a queue between each stage; durable queue (SQS) for crash safety; per-item retries and a dead-letter list.

---

### C11. Parse a log file and aggregate

**Problem:** given access-log lines like `2026-11-20T10:00:01Z GET /v1/summaries 200 182ms`, report per endpoint: request count, error rate (status >= 500), and p95 latency. The file may be large.

**Concept:** **stream** lines (generator, constant memory per line), **parse** with a compiled regex, **group** in a dict, then compute a **percentile** (nearest-rank: sort, take the value at rank ceil(0.95 * n)).

**Trace (nearest-rank p95 of 20 latencies):** sorted list, rank = ceil(0.95 x 20) = 19 -> the 19th smallest value (index 18).

```python
import io
import math
import re
from collections import defaultdict

LINE = re.compile(r"^(?P<ts>\S+) (?P<method>[A-Z]+) (?P<path>\S+) (?P<status>\d{3}) (?P<ms>\d+)ms$")

def percentile(sorted_vals: list[int], p: float) -> int:
    rank = max(1, math.ceil(p / 100 * len(sorted_vals)))     # nearest-rank method
    return sorted_vals[rank - 1]

def aggregate(lines) -> dict[str, dict]:
    latencies: defaultdict[str, list[int]] = defaultdict(list)
    errors: defaultdict[str, int] = defaultdict(int)
    bad = 0
    for line in lines:                                       # streams; works on a file object
        m = LINE.match(line.strip())
        if not m:
            bad += 1                                         # count, don't crash, on bad lines
            continue
        key = f"{m['method']} {m['path']}"
        latencies[key].append(int(m["ms"]))
        if int(m["status"]) >= 500:
            errors[key] += 1
    report = {}
    for key, vals in latencies.items():
        vals.sort()
        report[key] = {"count": len(vals),
                       "error_rate": round(errors[key] / len(vals), 3),
                       "p95_ms": percentile(vals, 95)}
    report["_malformed_lines"] = bad
    return report

log = io.StringIO("\n".join(
    [f"2026-11-20T10:00:{i:02d}Z GET /v1/summaries {500 if i % 10 == 0 else 200} {100 + i}ms" for i in range(20)]
    + ["garbage line", "2026-11-20T10:01:00Z POST /v1/search 200 40ms"]))
r = aggregate(log)
assert r["GET /v1/summaries"] == {"count": 20, "error_rate": 0.1, "p95_ms": 118}, r
assert r["_malformed_lines"] == 1
print("C11 ok", r["GET /v1/summaries"])
```

**Complexity:** O(n) to parse + O(n log n) to sort latencies; O(n) memory for stored latencies.
**Follow-ups:** constant-memory percentiles at scale (t-digest / HDR histogram, or fixed latency buckets like Prometheus); time-window grouping (per minute); multi-GB files with multiprocessing over byte ranges; `statistics.quantiles` for interpolated percentiles.

---

### C12. Moving average of prices (fixed sliding window)

**Problem:** return the k-day simple moving average for a price series.

**Concept:** a **fixed-size sliding window**: keep a running sum; each step add the new price and subtract the one leaving the window. O(n) instead of O(n*k).

**Trace (k=3):** prices 10, 11, 12, 13 -> sum after 3 = 33 -> avg 11.0 -> add 13, drop 10 -> sum 36 -> avg 12.0.

```python
from collections import deque

def moving_average(prices: list[float], k: int) -> list[float]:
    if k <= 0:
        raise ValueError("k must be positive")
    window: deque[float] = deque()
    total, out = 0.0, []
    for p in prices:
        window.append(p); total += p
        if len(window) > k:
            total -= window.popleft()
        if len(window) == k:
            out.append(total / k)
    return out

assert moving_average([10, 11, 12, 13, 14], 3) == [11.0, 12.0, 13.0]
assert moving_average([10, 11], 3) == []
print("C12 ok")
```

**Complexity:** O(n) time, O(k) space.
**Follow-ups:** floating-point drift over very long series (recompute the sum periodically, or `math.fsum`); vectorized version `np.convolve(prices, np.ones(k)/k, "valid")` or `pd.Series.rolling(k).mean()`; sliding-window **maximum** with a monotonic deque (O(n)).

---

### C13. Longest substring without repeating characters (variable sliding window)

**Problem:** length of the longest substring with all distinct characters.

**Concept:** a **variable-size sliding window** `[left, right]`: extend `right`; if the new character was seen inside the window, jump `left` past its last position. A dict stores each character's last index.

**Trace ("abcabcbb"):**
```
r=0 a  window "a"        best 1
r=1 b  "ab"              best 2
r=2 c  "abc"             best 3
r=3 a  a last at 0 -> left=1 -> "bca"   best 3
r=4 b  b last at 1 -> left=2 -> "cab"
... best stays 3
```

```python
def longest_unique_substring(s: str) -> int:
    last_seen: dict[str, int] = {}
    left = best = 0
    for right, ch in enumerate(s):
        if ch in last_seen and last_seen[ch] >= left:
            left = last_seen[ch] + 1                 # shrink past the duplicate
        last_seen[ch] = right
        best = max(best, right - left + 1)
    return best

assert longest_unique_substring("abcabcbb") == 3
assert longest_unique_substring("bbbbb") == 1
assert longest_unique_substring("pwwkew") == 3
assert longest_unique_substring("") == 0
print("C13 ok")
```

**Complexity:** O(n) time (each index enters and leaves the window once), O(min(n, alphabet)) space.
**Follow-ups:** return the substring itself; "at most k distinct characters" variant; same pattern for "longest period where the price stayed within a 2% band" (window with a condition).

---

### C14. Best time to buy and sell (single transaction)

**Problem:** given daily prices, return the maximum profit from one buy followed by one sell (0 if none).

**Concept:** one pass, tracking the **running minimum** price so far; at each day, the best sale today is `price - min_so_far`. Greedy, O(n), O(1) memory.

**Trace:** `[7, 1, 5, 3, 6, 4]` -> min 7 -> min 1 -> profit 4 -> 2 -> profit 5 (6 - 1) -> 3 -> answer 5.

```python
def max_profit(prices: list[float]) -> float:
    min_price, best = float("inf"), 0.0
    for p in prices:
        min_price = min(min_price, p)
        best = max(best, p - min_price)
    return best

assert max_profit([7, 1, 5, 3, 6, 4]) == 5
assert max_profit([7, 6, 4, 3, 1]) == 0
assert max_profit([]) == 0
print("C14 ok")
```

**Complexity:** O(n) time, O(1) space.
**Follow-ups:** return the buy and sell days; unlimited transactions (sum every positive day-to-day difference); maximum drawdown is the mirror image (running maximum, largest fall) - see B18's numba example.

---

### C15. Balanced brackets

**Problem:** check whether `()[]{}` brackets in a string are balanced - useful as a quick sanity check on LLM-generated JSON before parsing.

**Concept:** a **stack**: push opening brackets; on a closing bracket the top of the stack must be its matching opener. Ignore brackets inside string literals for JSON.

**Trace ("{[()]}")**: push `{`, push `[`, push `(`, `)` matches `(` pop, `]` matches `[` pop, `}` matches `{` pop -> empty stack -> balanced.

```python
PAIRS = {")": "(", "]": "[", "}": "{"}

def is_balanced(s: str) -> bool:
    stack: list[str] = []
    in_string = escaped = False
    for ch in s:
        if in_string:                         # skip characters inside "..." (JSON strings)
            if escaped:
                escaped = False
            elif ch == "\\":
                escaped = True
            elif ch == '"':
                in_string = False
            continue
        if ch == '"':
            in_string = True
        elif ch in "([{":
            stack.append(ch)
        elif ch in PAIRS:
            if not stack or stack.pop() != PAIRS[ch]:
                return False
    return not stack and not in_string

assert is_balanced('{"ticker": "AAPL", "risks": ["supply (Asia)", "FX"]}')
assert is_balanced('{"note": "a ] inside a string is fine"}')
assert not is_balanced('{"ticker": "AAPL", "risks": ["FX"}')
assert not is_balanced("(]")
print("C15 ok")
```

**Complexity:** O(n) time, O(n) worst-case stack.
**Follow-ups:** in production just `json.loads` / Pydantic `model_validate_json` and re-prompt on failure; use the provider's structured-output / JSON mode; this check is useful for repairing truncated streaming output (count unclosed brackets and close them).

---

### C16. Text chunker with overlap (RAG)

**Problem:** split a document into chunks of `size` words with `overlap` words shared between consecutive chunks.

**Concept:** a **sliding window with stride** = `size - overlap`. Overlap keeps sentences that straddle a boundary retrievable from either chunk.

**Trace (10 words, size 4, overlap 1 -> stride 3):** windows start at 0, 3, 6 -> words [0-3], [3-6], [6-9] -> the last window reaches the end, so stop.

```python
def chunk_words(text: str, size: int = 200, overlap: int = 40) -> list[str]:
    if size <= 0 or not 0 <= overlap < size:
        raise ValueError("need size > 0 and 0 <= overlap < size")
    words = text.split()
    if not words:
        return []
    stride = size - overlap
    chunks = []
    for start in range(0, len(words), stride):
        chunks.append(" ".join(words[start:start + size]))
        if start + size >= len(words):          # last window reached the end
            break
    return chunks

text = " ".join(f"w{i}" for i in range(10))
assert chunk_words(text, size=4, overlap=1) == ["w0 w1 w2 w3", "w3 w4 w5 w6", "w6 w7 w8 w9"]
assert chunk_words("", 4, 1) == []
assert chunk_words("a b", 4, 1) == ["a b"]
print("C16 ok")
```

**Complexity:** O(n) words; output size ~ n x size / stride.
**Follow-ups:** chunk by **tokens** with the model's tokenizer rather than words; respect structure (10-K "Item" headings, paragraphs, tables) before falling back to fixed windows; attach metadata (ticker, form, fiscal period, section) to every chunk; see file 04 for chunking strategy.

---

### C17. Fetch many tickers with a deadline, keep partial results

**Problem:** fetch quotes for 5,000 tickers; return whatever completed within 2 seconds, list the rest as timed out, and cancel the stragglers.

**Concept:** start all tasks (bounded by a semaphore), then `asyncio.wait(tasks, timeout=...)` returns `(done, pending)` at the deadline **without** cancelling; you cancel `pending` yourself and collect results and errors from `done`.

```python
import asyncio
import random

async def fetch_quote(ticker: str, sem: asyncio.Semaphore) -> tuple[str, float]:
    async with sem:
        await asyncio.sleep(random.choice([0.01, 0.02, 0.05, 3.0]))   # some are very slow
        if ticker.endswith("13"):
            raise ConnectionError("vendor error")
        return ticker, 100.0

async def fetch_with_deadline(tickers: list[str], deadline_s: float, concurrency: int = 200):
    sem = asyncio.Semaphore(concurrency)
    tasks = {asyncio.create_task(fetch_quote(t, sem)): t for t in tickers}
    done, pending = await asyncio.wait(tasks, timeout=deadline_s)
    for t in pending:
        t.cancel()
    await asyncio.gather(*pending, return_exceptions=True)          # let cancellations finish
    prices, failed = {}, {}
    for t in done:
        if t.exception() is not None:
            failed[tasks[t]] = repr(t.exception())
        else:
            ticker, px = t.result()
            prices[ticker] = px
    timed_out = sorted(tasks[t] for t in pending)
    return prices, failed, timed_out

prices, failed, timed_out = asyncio.run(
    fetch_with_deadline([f"T{i:04d}" for i in range(5000)], deadline_s=2.0))
assert len(prices) + len(failed) + len(timed_out) == 5000
print(f"C17 ok: {len(prices)} prices, {len(failed)} failed, {len(timed_out)} timed out")
```

**Complexity:** O(n) tasks; memory O(n).
**Why most tickers time out in the demo:** a quarter of calls take 3 s and each holds a semaphore permit the whole time, so the 200 permits fill with slow calls and the fast ones queue behind them. That is the argument for a **per-call timeout** (e.g. `asyncio.timeout(0.5)` inside `fetch_quote`) on top of the global deadline.
**Follow-ups:** with 5 million tickers use a worker pool instead of one task each; serve timed-out tickers from the last cached price with a staleness flag; per-call timeouts in addition to the global deadline; a TaskGroup version wraps each fetch in `try/except` so failures don't cancel siblings.

---

### C18. TTL cache decorator

**Problem:** cache a function's results for `ttl` seconds (e.g. vendor reference data that changes daily).

**Concept:** a dict of `args -> (value, expires_at)` using a **monotonic clock**; on a hit, check expiry; on a miss or expiry, call the function and store. Bound the size so the cache cannot leak memory.

```python
import functools
import time
from collections import OrderedDict

def ttl_cache(ttl: float, maxsize: int = 1024, clock=time.monotonic):
    def decorator(fn):
        store: OrderedDict = OrderedDict()
        @functools.wraps(fn)
        def wrapper(*args, **kwargs):
            key = (args, tuple(sorted(kwargs.items())))
            now = clock()
            hit = store.get(key)
            if hit is not None and hit[1] > now:
                store.move_to_end(key)
                return hit[0]
            value = fn(*args, **kwargs)
            store[key] = (value, now + ttl)
            store.move_to_end(key)
            if len(store) > maxsize:
                store.popitem(last=False)          # evict least recently used
            return value
        wrapper.cache_clear = store.clear
        return wrapper
    return decorator

fake_now = [0.0]
calls = {"n": 0}

@ttl_cache(ttl=60, clock=lambda: fake_now[0])
def sector_of(ticker: str) -> str:
    calls["n"] += 1
    return {"AAPL": "Information Technology"}.get(ticker, "Unknown")

sector_of("AAPL"); sector_of("AAPL")
assert calls["n"] == 1                 # second call served from cache
fake_now[0] = 61
sector_of("AAPL")
assert calls["n"] == 2                 # expired -> recomputed
print("C18 ok")
```

**Complexity:** O(1) average per call; O(maxsize) memory.
**Follow-ups:** thread-safety (lock, and single-flight to avoid a stampede on expiry - B15); async version (cache results, not coroutine objects); `cachetools.TTLCache`; Redis with `SETEX` for a cache shared across pods.

---

### C19. Paginated API generator

**Problem:** a filings API returns pages `{"items": [...], "next_cursor": "..."}`; expose a simple iterator over all items that fetches pages lazily.

**Concept:** a **generator** that holds the cursor as its state and yields items one by one; the caller can stop early and no further pages are fetched. `yield from` delegates each page's items.

```python
from collections.abc import Iterator

FAKE_PAGES = {
    None: {"items": ["AAPL-10K-2025", "AAPL-10Q-Q1"], "next_cursor": "c2"},
    "c2": {"items": ["AAPL-10Q-Q2", "AAPL-8K-0412"], "next_cursor": "c3"},
    "c3": {"items": ["AAPL-10Q-Q3"], "next_cursor": None},
}
pages_fetched = []

def get_page(cursor: str | None) -> dict:
    pages_fetched.append(cursor)                  # stand-in for an HTTP GET
    return FAKE_PAGES[cursor]

def iter_filings() -> Iterator[str]:
    cursor = None
    while True:
        page = get_page(cursor)
        yield from page["items"]
        cursor = page.get("next_cursor")
        if not cursor:
            return

assert list(iter_filings()) == ["AAPL-10K-2025", "AAPL-10Q-Q1", "AAPL-10Q-Q2", "AAPL-8K-0412", "AAPL-10Q-Q3"]
pages_fetched.clear()
first_two = [f for _, f in zip(range(2), iter_filings())]
assert pages_fetched == [None]                    # stopped early: only one page fetched
print("C19 ok", first_two)
```

**Complexity:** O(total items) time; O(page size) memory.
**Follow-ups:** async version with `async def` + `yield` (an async generator) consumed with `async for`; retries per page; rate limiting between pages; resuming from a saved cursor after a crash.

---

# Cheat Sheet (1 page)

**Ten definitions to say word for word**
- **Variable:** a name bound to an object; assignment copies references, never data.
- **Dict:** a hash table with open addressing, insertion-ordered, O(1) average lookup; keys must be hashable.
- **Generator:** a function with `yield` returning a lazy iterator that pauses at each `yield` and keeps its state.
- **Decorator:** a callable that takes a function and returns a wrapped replacement; `@d` == `f = d(f)`, applied at definition time.
- **Context manager:** `__enter__`/`__exit__` guaranteeing teardown around a `with` block, even on exceptions.
- **GIL:** a CPython mutex letting one thread execute bytecode at a time; released during I/O. Free-threaded build: 3.13 experimental, 3.14 supported but optional.
- **Concurrency vs parallelism:** interleaving many tasks vs running them at the same instant on several cores.
- **asyncio:** single-threaded cooperative concurrency; coroutines suspend at `await` and the event loop runs whatever is ready.
- **Backpressure:** a slow stage forcing upstream stages to slow down - a bounded queue does it.
- **Semaphore vs rate limiter:** caps operations in flight vs operations per unit of time (linked by Little's law: in-flight = rate x latency).

**Pick the tool**

| Workload | Tool |
|---|---|
| Many network calls, async libraries | asyncio + one shared `httpx.AsyncClient` + `Semaphore` |
| Network calls, sync-only SDK | `ThreadPoolExecutor` / `asyncio.to_thread` |
| Pure-Python CPU work | `ProcessPoolExecutor` (+ `__main__` guard, `chunksize`, `initializer`) |
| Numeric work | NumPy / pandas / polars vectorization -> numba / Cython / Rust |
| Must survive restarts | SQS / DB job table + idempotent upserts + ack after save |

**asyncio quick facts**
- `gather`: input order; first error raised but **others keep running**; `return_exceptions=True` for best-effort.
- `TaskGroup` (3.11): siblings cancelled on failure; raises `ExceptionGroup` -> handle with `except*`.
- `as_completed`: completion order. `wait(..., FIRST_COMPLETED)`: returns `(done, pending)`, cancels nothing.
- `asyncio.timeout(s)` (3.11) > `wait_for`; `CancelledError` is a `BaseException` - clean up in `finally`, then **re-raise**.
- `shield` protects the inner task only; keep a reference to it. Keep references to every `create_task` (weakly held by the loop).
- Blocking call in `async def` freezes the loop -> async library, `to_thread`, or a process pool.
- FastAPI: `def` endpoint -> thread pool; `async def` -> event loop (no blocking allowed).

**Resilience recipe (LLM / vendor calls)**
`timeout` on every call + overall **deadline** -> **retry** transient errors only (429, 5xx, timeouts) with **exponential backoff + full jitter** `uniform(0, min(cap, base*2**n))`, honour `Retry-After`, one retry layer only -> **token bucket** on RPM *and* TPM -> **semaphore** for in-flight -> **circuit breaker** (closed / open / half-open) with a fallback -> **bulkhead** per dependency -> **graceful shutdown** (SIGTERM -> stop intake -> drain < grace period (30 s default in Kubernetes) -> cancel -> close clients) -> **idempotent** writes.

**Big-O to remember:** list index/append O(1), insert(0)/pop(0)/`in` O(n); dict/set O(1) avg; deque both ends O(1); heap push/pop O(log n), heapify O(n), `nlargest(k)` O(n log k); sort O(n log n).

**Classic traps:** mutable default args; late-binding closures; `[[0]*3]*3`; `is` vs `==`; `__eq__` without `__hash__`; exhausted iterators; `except Exception: pass`; swallowing `CancelledError`; `requests` without timeout; new HTTP client per request; unbounded queues; `gather` leaking tasks; `fork` with threads; pickling lambdas.

**Profiling:** cProfile (local, `tottime` vs `cumtime`), py-spy `top/record/dump --pid` (prod, low overhead), line_profiler (one hot function), tracemalloc snapshot diff (leaks), memray (native + peak memory).

**Memory:** stream with generators, `itertools.batched` (3.12), chunked reads, compact dtypes (float32 / category), Parquet column projection, bounded caches, recycle workers (`max_tasks_per_child`).

**Version anchors:** 3.11 TaskGroup, `asyncio.timeout`, ExceptionGroup/`except*`, `add_note`, `Self` · 3.12 PEP 695 generics + `type` alias, `itertools.batched`, `@override`, immortal objects, `-X perf` · 3.13 free-threaded build (experimental), `Queue.shutdown()`, `TypeIs`, `ReadOnly`, experimental JIT · 3.14 free-threading supported (optional), deferred annotations, `concurrent.interpreters`, Linux default start method `forkserver` (verify).

---

# Top 15 Questions Most Likely to Be Asked

| # | Question | Where | Core of the answer (one breath) |
|---|---|---|---|
| 1 | What is the GIL, and how does it affect threads vs processes vs asyncio? | Q51, Q67, B1 | One thread runs bytecode at a time; released on I/O -> threads/asyncio for I/O, processes or native code for CPU; free-threading optional in 3.14. |
| 2 | Concurrency vs parallelism; I/O-bound vs CPU-bound - which tool when? | Q52, Q53, B2 | Interleave vs simultaneous; waits overlap with asyncio/threads, computation needs cores or vectorization. |
| 3 | How would you call an LLM for 10,000 documents with max 20 in flight? | Q99, B9 | Semaphore or worker pool, shared async client, timeouts, retries with jitter, token bucket for RPM/TPM, checkpoint + idempotent writes. |
| 4 | `gather` vs `TaskGroup` vs `as_completed`. | Q69, Q70, B6 | Ordered + no auto-cancel vs structured + cancels siblings + ExceptionGroup vs completion order. |
| 5 | What happens if you call a blocking function inside `async def`? How do you fix it? | Q72, Q100, B7 | The whole loop freezes; async library, `to_thread`, or process pool via `run_in_executor`. |
| 6 | Write a retry decorator with exponential backoff and jitter. | C4, B11 | Decorator factory, `functools.wraps`, retry only transient errors, full jitter, cap, re-raise at the end. |
| 7 | Implement an LRU cache. | C1 | Hash map + doubly linked list (`OrderedDict.move_to_end` / `popitem(last=False)`), O(1). |
| 8 | How does a dict work internally? | Q15, A3 | Hash -> slot, open addressing, compact insertion-ordered entries, resize at ~2/3, equal keys need equal hashes. |
| 9 | Explain generators and why they matter for large data. | Q13, Q17, A4 | Lazy, pausable iterators; constant memory streaming of filings/transcripts; one-shot. |
| 10 | Explain decorators and context managers (and write one). | Q11, Q12, A6, A7 | Wrapper at definition time with `wraps`; `__enter__/__exit__` guaranteed cleanup; `@contextmanager` with try/finally. |
| 11 | Mutable default arguments and late-binding closures. | Q10, Q19, A5 | Defaults evaluated once at `def`; closures read variables at call time; fix with `None` / `i=i`. |
| 12 | How do you implement rate limiting? Semaphore vs token bucket? | Q77, Q78, B12 | In-flight vs per-time; token bucket refill/capacity, O(1), bursts; distributed via Redis. |
| 13 | Race conditions, locks and deadlocks - with an example. | Q61-Q63, B15 | Read-modify-write / check-then-act; lock the critical section; lock ordering; single-flight for stampedes. |
| 14 | How do you find and fix a performance or memory problem in production? | Q46, Q93, Q102, B17 | Measure first; py-spy for CPU, tracemalloc/memray for memory; fix the biggest item; re-measure. |
| 15 | How do you shut down a worker gracefully on Kubernetes / ECS? | B14, Q106 | SIGTERM -> stop intake -> drain within grace period -> cancel -> close clients; ack after save; idempotent processing. |

Practice routine for the last two days: say each Definition in the Cheat Sheet out loud, redraw the event-loop trace (B5), the `gather` vs `TaskGroup` timeline (B6) and the token-bucket trace (B12) from memory, then code C1, C4, C3 and C17 without looking.

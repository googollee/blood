# Stackful tasks

Status: prototype on the experimental `stackful-tasks` branch; development has stopped. Steps 1
and 2 are built, step 3 is not ("Steps").

`std.tasks.StackTasks` is a stackful provider of `std.tasks.Tasks`. A task that waits on a `Channel`,
a `Mutex`, `sleep`, a join or a socket parks a small stack of its own instead of holding an OS thread.
User code does not change and functions are not coloured: sequential code runs over non-blocking IO.

```blood
provide { std.tasks.Tasks = std.tasks.StackTasks } { primes_upto(20000) }
```

## Purpose

The branch tests whether Blood can run one task per wait without one OS thread per task. Under
`PoolTasks`, a task that waits holds its thread, and the pool runs at most `carrier_limit` carriers
(254 on 1 to 16 CPUs, at most `std.rt.POOL_MAX_SLOTS`): a concurrent prime sieve with one task per
prime hangs at N=20000 with no diagnostic, and `std.tasks.sleep` blocks a thread. Readiness-based IO
already works (`skills/blood/examples/kqueue_server.blood` serves 1000 connections on one thread);
what was missing is a task model that uses it without callbacks.

A second aim is to size each task's stack from a static bound instead of a guess, with no growable
stacks. The branch allows `unsafe` code for the runtime pieces.

## Steps

| Step | Goal | State |
| --- | --- | --- |
| 1. The runtime | the sieve completes at N=20000 with threads = width; waits park; per-hop time near Go's; an echo server on a few threads; tests pass under sanitizers | built ("The runtime") |
| 2. Stack bounds | the link infers a bound per fork job and sizes its stack by it | built, opt-in ("Stack bounds") |
| 3. Bounds as a rule | an unbounded `fork` body fails the link; `@bound` on functions; the recursion rule; `on_carrier`; `become` | not built ("Known issues: Not built") |

| Piece | Design | Built |
| --- | --- | --- |
| Stack switch | assembly emitted by the compiler runtime; 48 bytes saved on the task stack | yes |
| Per-task state | two compiler-emitted functions save and restore the task-owned thread-locals | yes |
| Scheduler | one ready queue per carrier; a task stays on the carrier that started it | yes |
| Waits | `Channel`, `Mutex`, `sleep`, joins and socket waits park the task | yes |
| Blocking IO | files, DNS and ttys go to `std.rt.OffPoolTasks` | yes |
| Fairness | cooperative: a task yields at a wait or `yield_now` | yes |
| Targets | native Linux x86-64 and the VM; elsewhere forks run inline | yes |
| Stack size | inferred static bound per fork job; a job with none gets 256 KiB | opt-in (`BLOOD_STACK_BOUNDS`); without it every stack is 256 KiB |
| `@bound(N)` | on an extern op: an unsafe claim of its stack use | yes |
| Carrier calls | `std.rt.stack_on_carrier(work)` runs runtime code on the carrier stack | yes (runtime only) |
| Link rule | an unbounded `fork` body fails the link; `@bound` asserts a function's bound | no |
| `on_carrier` | `std.tasks.on_carrier { ... }` runs unbounded, non-suspending user code on the carrier stack | no |
| `become` | `become f(x)`: a guaranteed tail call with an identical signature | no |

## Status

The runtime is in `std/rt/stack.blood` (task stacks and the switch), `std/rt/stack_sched.blood`
(carriers, park and wake), `std/tasks_stack.blood` (the `Tasks` layer) and
`compiler/llvm/runtime/` (`stack_switch.blood`, `task_ctx.blood`). Stack bounds are in
`compiler/link/` ("Building with bounds"). Tests: `std/rt/stack_tests.blood`,
`std/tasks_stack_tests.blood`, `compiler/link/stack_bound_tests.blood` and
`compiler/emit/stack_graph_tests.blood`.

The seed cannot build this branch: build the compiler with the previous build of this branch
(`blood build --dev blood.drive.main -o /tmp/blood-new`). Changes to `std/` take effect without a
rebuild.

| Check | Result |
| --- | --- |
| Sieve, N=20000 | completes (`bench/stack-tasks`); see "The sieve" |
| Ring of 8, one carrier | about 590 ns per hop, release (`PoolTasks`: 7.2 µs; Go: about 153 ns) |
| Ring of 8, two carriers | about 6 µs per hop, every hop crosses threads (`PoolTasks`: 5.7 µs) |
| Resume plus suspend | 220 ns, of which 160 ns copies task state; the bare switch round trip is 14 ns |
| Echo server, 1000 connections | one task per connection on each side, 204 ms in a dev build |
| Overflow on a carrier | faults on the guard page; the report names a possible stack overflow |
| Sanitizers | the tests pass under `--asan`, `--tsan` and `BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1` |

Times are from a 2-vCPU KVM guest.

## The sieve

`bench/stack-tasks` is a concurrent prime sieve under `std.tasks.StackTasks`. A `generate` task
sends `2..20000` down a chain of `Channel`s of capacity 16. `main` reads the chain's far end: each
number that arrives is a prime, and for it `main` forks a `filter` task that drops its multiples and
extends the chain, 2262 filters in all. A fork views the channel vector, so `main` cannot grow it
while the chain runs: it makes `20000 / 2 + 1` channels up front. Its README gives the build and run
commands.

The `filter` and `generate` jobs are bounded at 2888 B and 2872 B (`BLOOD_STACK_BOUNDS=report`), so
each runs on a 16 KiB stack. Filters for large primes finish early, so about 1240 task stacks are
mapped at the peak.

| N=20000, release build | Fixed 256 KiB stacks | `BLOOD_STACK_BOUNDS=1` |
| --- | --- | --- |
| Wall time, 2 carriers | 0.61 s | 0.59 s |
| Wall time, 1 carrier | 1.76 s | 1.74 s |
| OS threads | the width (1 or 2) | the width (1 or 2) |
| Each task's mapping | 264 KiB plus a 4 KiB guard page | 24 KiB plus a 4 KiB guard page |
| Peak virtual size, 1 carrier | 370 MB | 72 MB |
| Peak RSS | 49 MB | 49 MB |

A stack's pages are touched only as deep as the task runs, so the bound shrinks the address space,
not the resident set. Each mapping also holds the two per-task state blocks and the control block
("Stack switch"). Times are the median of three runs on the 2-vCPU guest.

## The runtime

### Stack switch

```
__blood_stack_switch(from: *u64, to: u64, val: u64) -> u64  // store rsp at from, return val on `to`
__blood_stack_init(top: u64, entry: u64, arg: u64) -> u64   // sp whose first switch calls entry(arg)
__blood_stack_start                                         // that first frame's return address
```

The switch pushes the six callee-saved registers (`rbp`, `rbx`, `r12`–`r15`), stores the stack
pointer, loads the target's, pops and returns. A fresh stack's first frame holds `entry` in `r12`,
`arg` in `r13` and `0` in `rbp`, so a frame-pointer walk stops at the stack's base. When `entry`
returns, `__blood_stack_start` switches to the stack pointer in the first word at `arg` (`back_sp` in
the control block, where the side that last switched in stores its stack pointer).

The rt unit emits the switch and the start as `naked` LLVM functions with one inline `asm` body
(`compiler/llvm/runtime/stack_switch.blood`); other targets get stubs that trap. `std/rt/stack.blood`
declares them in an `extern service`, and both are rows in `RT_SIGS`. The entry is the `@c_fn`
`blood_rt_stack_entry`, which runs the job through `JobSys.run(code, env)`. aarch64 would need its
own switch (`x19`–`x29`, `lr`, the low halves of `v8`–`v15`).

Each stack mapping is, from low to high: a guard page, the stack, two per-task state blocks (the
task's and its resumer's), and the control block at the top.

### Per-task runtime state

`StackTasks` interleaves tasks on a carrier, so state that belongs to the running task moves with it:

```
__blood_task_ctx_bytes() -> u64       // size of one context block
__blood_task_ctx_init(ctx: u64)       // write a fresh thread's values into ctx
__blood_task_ctx_save(ctx: u64)       // copy the running side's task-owned state out of TLS into ctx
__blood_task_ctx_restore(ctx: u64)    // copy ctx back into TLS
```

The rt unit generates them last (`compiler/llvm/runtime/task_ctx.blood`) from the thread-locals it
defined: those marked task in `TASK_CTX_GLOBALS`, plus each run of task-owned `RtTls` words in
`TASK_CTX_RT_WORDS` (all 64 words, each task, thread or free). Task-owned state includes the
cancellation and held-mutex chains, job ids, budgets, the arena, the scope chain, trap recovery and
the deferred-drop and clone queues. Profiling counters, lockdep and monotonic counters stay with the
thread. `task_ctx_tests.blood` builds the rt unit for four targets in all three runtime modes and
fails if a thread-local is missing from the tables or a save touches a thread-owned global.

`task_stack_resume` saves the resumer's state, restores the task's, switches, and on the way back
does the reverse; `task_stack_suspend` only switches. A block is about 3.4 KB, 3 KB of it the
deferred-drop and clone queues, copied whole each way.

### Scheduling

- The first fork maps the carrier table (`RtRoot` word 240, `ROOT_STACK_SCHED`) and starts
  `width() - 1` carrier threads through `pool_thread_entry`. Each thread's scheduler block hangs off
  `RtTls` word 47 (`TLS_STACK_SCHED`).
- `width()` and `carrier_limit()` are the number of carriers, the forking thread included:
  `BLOOD_THREADS` when set, else one per CPU, at most 256. Under the VM's fibres the layer runs as
  `Tasks.Deterministic` does.
- A thread deals its forks round-robin to itself and the carriers. A fork copies the closure packet
  (at most 4 KiB) to the top of a task stack and queues it, through the carrier's inbox when it is
  another thread. The stack is sized by the job's bound ("Stack sizes at run time"), and a finished
  stack goes on the carrier's free list for its size class (up to 64 each). With no stack to be had
  (another target, a refused mapping), the job runs inline.
- On each thread, the stack that is not a task stack is the root. A task that waits or yields
  switches to its root, which resumes the next ready task. A carrier's root does nothing else.
- A join waits for the outcome box's mark; a raw join waits for the task's id to leave the live set;
  a scope exit waits for `live` to reach zero; `max_concurrency` waits for a free slot. All of them
  park on a key that a finishing task wakes on every carrier. Such a wait on a root with no task left
  in the process traps.
- `yield_now(frame)` switches to the root and returns `det_yield_rng(frame)`, as `PoolTasks` does.

### Park and wake

Every blocking wait in `std` reaches `std.rt.park_u32`, `park_u32_timeout` or `wake_{one,all}_u32`,
and `StackTasks` hooks those (`stack_sched_park`, `stack_sched_wake`):

- A park on a task stack raises its carrier's interest count for `addr`'s bucket (1024 buckets per
  carrier), looks at `addr` again, and with `addr` still holding `expected` queues the task under it
  (a timed park on a separate list) and switches to the root.
- A wake on `addr` reads each carrier's interest count for that bucket. It readies its own carrier's
  tasks at once and posts to other carriers' inboxes. The count goes up before the park looks at its
  word and the wake reads it after the word changed, so no wake is missed.
- The futex wake follows only while a thread may be asleep in the kernel: every kernel wait a hooked
  wake can reach counts itself in `RtRoot` word 288 (`ROOT_KERNEL_PARKED`) before the kernel compares
  its word, and the wake reads the count after a `SeqCst` fence.
- A word changed by a raw futex wake reaches only the kernel, so the root re-reads parked words at
  most once per 1 ms. With nothing ready, the root sleeps on its nap word until a post or the nearest
  deadline, at most 1 ms while tasks are parked.
- `Mutex` owner ids carry the task's id while a task runs. `Channel` does not spin before parking on
  a thread with tasks.
- Under the BIR VM the hooks return at once; `RT_PROCESS_BOUNDARIES`
  (`compiler/query/closed_bundle.blood`) lists them as VM-safe.

Socket waits: every POSIX socket call in `std.sys.Net` tries without waiting, then waits in slices
of `std.net_poll_slice`. On a task stack the slice adds the descriptor to the carrier's `epoll`
(one-shot) and parks until it is ready or the slice ends (`std.rt.stack_sched_fd_wait`). A root with
descriptor waits sleeps in `epoll_wait`, woken by its `eventfd`, and a busy root polls `epoll` every
61 turns. A descriptor already waited on by another task of the same carrier is re-checked every
1 ms.

Regular files, DNS and stdin/stdout cannot be made non-blocking and stay on `std.rt.OffPoolTasks`.

### Calls on the carrier stack

- `std.rt.stack_on_carrier(work)` on a task runs `work` on the carrier thread's stack, below the
  frames its root left in `task_stack_resume`, through `task_stack_call`: `__blood_stack_init` lays
  a first frame there whose argument is a call block in the control block's free words, and
  `blood_rt_stack_entry` tells the block apart by the mark one word above it, runs the call and
  returns to the task. Anywhere else it runs `work` in place.
- Only the stack changes: `work` sees the task's thread-locals. `SCHED_CURRENT` is `0` meanwhile, so
  a wait inside `work` waits as the root does, and a nested call runs in place.
- It runs in place under the VM and when a sanitizer's fibre hooks are in the image. A trap can
  unwind out of `work` only inside an `@export` frame of the task's own (a task starts outside
  any, where a trap ends the process); an unwind cleanup node then restores the task as current.
- What goes through it: the pool's handoff (`pool_block_hint`, the `enter_blocking` and
  `exit_blocking` hooks), the root's scheduler turn when a wait runs on the root, the native futex
  wait and sleeps of a thread that runs no task (`park_u32_timeout_since`; a task parks through its
  scheduler alone), lockdep's checks, and the `eventfd` write that wakes another carrier.

### Signals and sanitizers

- Every carrier installs a `sigaltstack` (`__blood_rt_thread_init`), so a signal handler never runs
  on a task stack.
- Every switch calls the ASan and TSan fibre hooks, found with `dlsym` on first use and kept at
  `RtRoot` word 248 (`ROOT_STACK_FIBER_HOOKS`); a plain build finds none. The control block keeps
  each side's ASan fake-stack handle, the resumer's stack bounds, and both TSan fibres.
- `__tsan_switch_to_fiber` must be called in the frame that switches (`task_stack_resume`,
  `task_stack_suspend`): TSan keeps a call stack per fibre, so a helper would return on the other
  fibre's stack. A finished job's resumer switches back to its own fibre and frees the task's.
- The scheduler's tables are anonymous mappings. LeakSanitizer does not scan them, so they must not
  be the only reference to a heap block.

## Stack bounds

The link infers a stack bound for every fork job, from the whole program's call graph and the frame
sizes codegen reports, and sizes each job's stack by it. A job with no bound gets the default
256 KiB. It is opt-in (`BLOOD_STACK_BOUNDS`) and runs only in `blood build`.

### Computing the bound

- **Call graph.** The link reads the BIR of every unit. Direct calls are edges. A closure call is
  resolved by following closure values (a literal, a copy, a whole-slot load or store, a call
  argument into the callee's parameter, a capture into the closure's leading parameters). The flow
  is context-insensitive: a closure parameter stands for every literal that reaches it anywhere in
  the program. A closure call no literal reaches, and a call through a function pointer, is
  indirect. SCCs come from `csr_sccs` (`compiler/bir/scc.blood`).
- **Boundaries.** The closure literals that reach the `job` parameter of
  [[std.rt.stack_sched_fork]] are the fork jobs; its inline fallback call of `job` is not an edge.
  [[std.rt.stack_on_carrier]]'s call of `work` is not an edge (it runs on the carrier's stack), and
  neither is `std.tasks.fiber_spawn`'s call of `job` (only the VM reaches it).
- **Frame sizes.** On the libLLVM path, every function carries `"warn-stack-size"="0"`, so LLVM reports
  each nonzero frame through the diagnostic the 16 MiB frame ceiling already parses
  (`stack frame size (N) exceeds limit (M)`); a function with no report has an empty frame. Sizes
  are kept beside each object as `<obj>.frames`.
- **The bound.** `B(f)` is `f`'s frame, plus 8 bytes for the return address, plus the largest `B` of
  its callees. A job has no bound when it reaches a cycle, an indirect call, or C code with no
  stated bound.

### Extern bounds

- **`@bound(N)`** on an extern op is an unsafe claim that the call uses at most `N` bytes, callees
  included. The graph counts the call as a leaf of `N` bytes plus the return address
  (`extern <symbol>` in the report).
- **`@sanitizer_hook`** marks an extern op that only a sanitizer image calls (the ASan and TSan
  fibre entry points); the graph leaves its calls out. A call through a `@c_symbol` address is not
  an edge either.

A wrong claim crashes: every task stack keeps its guard page, and LLVM stack probing
(`"probe-stack"="inline-asm"`) stops a large frame from jumping over it.

### A bounded runtime

What a fork job reaches in `std` must be bounded. The runtime keeps its cold and unbounded paths off
the task stack:

- The pool's handoff before a wait, the root's scheduler turn, a thread's native futex wait and
  sleep, lockdep's checks and the cross-carrier `eventfd` write run through `std.rt.stack_on_carrier`
  ("Calls on the carrier stack").
- The cancel-hub walks and `Mutex`'s slow lock are loops; the stack switch, `clock_gettime` and the
  sanitizer fibre hooks carry `@bound(N)` or `@sanitizer_hook`.

| Fork body (release build) | Bound |
| --- | --- |
| sieve `filter` (`Channel.recv`, `Channel.send`) | 2888 B |
| `Channel.send` / `Channel.recv` alone | 2824 B / 2544 B |
| `std.tasks.sleep` | 1560 B |
| `Vec` push and sort | 1488 B |
| `Mutex.with` | 1200 B |
| `std.json.encode` | 952 B |
| string interpolation and `std.text.join` | 800 B |
| `Set` / `Map` insert | 712 B / 608 B |
| `std.num.parse_u64` | 112 B |
| `std.path.join`, `dbg` | none: the allocator's first-use path reaches unbounded C code |
| a nested `scope` with a `fork` | none: the fork path from a task reaches unbounded C code |
| a recursive function | none: a cycle |

### Stack sizes at run time

`std.tasks` wraps a fork body in a `|| -> ()` job, whose `code` is the closure adapter
(`@qfnthunk_<hash>`) of the job's body. Under `BLOOD_STACK_BOUNDS` the link adds one object
(`blood.emit.stack_bounds_object`) defining `@__blood_stack_bounds()`: the address of
`{ count, [{ code, bytes }] }`, one row per bounded job, each `code` an `extern_weak` reference to
the job's adapter. The runtime's own definition is a weak `0`, so a build without the table, or a
job not in it, gets 256 KiB.

The first fork copies the table once, sorted by code address (a heap sort, so the fork path keeps its
bound); every fork then finds its job by binary search. [[std.rt.stack_job_bytes]] adds the closure
packet, 1 KiB for the entry frames down to the job, and 8 KiB for a signal frame (only crash signals
run on the alternate stack), then rounds up to a size class: 16, 32, 64, 128 or 256 KiB, each with
its own free list per carrier. A stack past 256 KiB is mapped to its size and unmapped when its job
ends.

The table is linked only on Linux x86-64, without a sanitizer and without LTO, where the frames the
objects report are the frames that run; otherwise the build says so and keeps 256 KiB.

### Building with bounds

```sh
BLOOD_STACK_BOUNDS=1 blood build app.main -o /tmp/app       # size stacks by their bound
BLOOD_STACK_BOUNDS=report blood build app.main -o /tmp/app  # and print every job's bound
```

Either mode builds like `BLOOD_QUERY_V2_COLD=1`: every object, std included, is compiled again and
no receipt is read. A program that is already built and unchanged is not linked again, so it needs
`BLOOD_QUERY_V2_COLD=1` as well. Any other value of `BLOOD_STACK_BOUNDS` fails the build.

The report prints how many objects carry frame sizes and, for each fork job, its bound in bytes and
the chain that sets it, or the reason it has none and the chain to the cause; each function on the
chain shows its frame. For a job with no bound it gives a floor (C calls with no `@bound` and
indirect calls counted as empty, each cycle run once through its deepest member) and lists every
cause the job reaches: each C call with no `@bound`, with one caller and the shortest chain to it,
each unresolved indirect call, and each cycle with the chain that enters it and its members. Its
last line says how many jobs the table sizes.

The code is `blood.link.stack_graph` (`compiler/link/stack_graph.blood`), `blood.link.stack_bounds`
(`compiler/link/stack_bound.blood`), `compiler.stack_bounds_table_ll`
(`compiler/llvm/runtime/stack_switch.blood`) and the lookup in `std/rt/stack_sched.blood`.

## Known issues

### Runtime

- Stacks switch only on native Linux x86-64. On every other target (wasm, Linux aarch64, macOS,
  Windows) a fork runs at once, inline on the forking stack, so a fork that waits for a later fork
  cannot finish. Nothing refuses `StackTasks` there, and no test builds it for those targets.
- A task never moves between carriers. Forks are dealt round-robin, so tasks that hand work to each
  other often sit on different carriers, and each hop costs a cross-thread wake. Neither stealing
  nor placing a fork on its parent's carrier is built.
- Scheduling is cooperative: a compute loop that never waits holds its carrier. Back-edge
  safepoints (`compiler/llvm/preempt.blood`) are not wired to `StackTasks`.
- A switch copies the whole 3.4 KB task state block each way, live or not.
- Each task maps its own 1 MiB arena block the first time it uses the arena.
- Waits that still block the carrier: a second `accept` on one listener (`net_turn_take`), FFI that
  does its own IO, Windows sockets, and the runtime's short raw locks. Regular files go to
  `std.rt.OffPoolTasks`; there is no io_uring path.
- A parked socket wait sees a cancel only when its poll slice ends (20 to 250 ms), and sees a `close`
  only through `epoll` dropping the descriptor; a `close` does not wake its waiters.
- A task must not switch inside a C callback: the trampoline's callback context
  (`@__blood_cbctx_*`) is a thread-local the rt unit cannot reach.
- How a trap caught by a recovering frame (an `@export` boundary in a library) unwinds on a task
  stack is untested.
- A task's heap and copy budgets are compared against counters the thread owns, so another task's
  allocations count against them. `@budget` limits do not reach a forked job.
- A `fork { .. }` body cannot name its `ScopeFrame`, so it cannot call `Tasks.yield_now`; the tests
  call `std.rt.stack_sched_yield`.
- The native link refuses (`bad_callback`) a fork body that calls the function it is in.
- The kernel-waiter count is one count for the process: any thread asleep in a raw park makes every
  hooked wake do the futex system call.
- `carrier_limit()` returns the number of carriers, though a parked task holds none.
- Deep `scope` nesting is slow. The sieve written as a recursion with one `scope` per stage, each
  forking that stage's filter, gives the same 2262 tasks 2262 nested scopes and takes 13.4 s of CPU
  on one carrier, against 1.7 s with one `scope`; the cost was not traced.
- Carriers run for the life of the process, waking once a second when idle.

### Stack bounds

- **Opt-in and cold.** Frames are collected only under `BLOOD_STACK_BOUNDS`, which compiles every
  object again; a normal build, `blood test` and cached or archived objects carry no frames, so
  their stacks stay 256 KiB.
- **No rule.** A job with no bound gets 256 KiB and the build does not fail; nothing refuses
  recursion under `StackTasks`, and there is no `@bound` assertion on functions or `become` (see
  "Not built" below).
- **Allocator first-use path.** A string allocation that takes the checked, aligned slow path
  (`std.path.join`, `dbg`) reaches the allocator's one-time setup (`rt_sanitize_init`, guard pages,
  profiling, `dlsym`, `mmap`), C code with no `@bound`. Such jobs get 256 KiB.
- **Forking from a task.** A fork inside a fork job reaches the spawn path's first-use setup (mapping
  the stack and carrier tables, starting carriers: `mmap`, `pthread_create`, `sysconf`), the task
  context symbols (`__blood_task_ctx_bytes`, `__blood_task_ctx_init`, `__blood_arena_foreign_exit`)
  with no `@bound`, the scope abort path (`_exit`), and the self-recursive `task_unreachable`. Such
  jobs get 256 KiB.
- **Missing frames.** A function with no reported frame (inlined, or built by the clang or direct
  x64 backend) counts as empty; the report counts how many such functions a bound includes. The
  1 KiB entry and 8 KiB signal reserves cover small gaps only.
- **Below BIR.** Calls that codegen adds below BIR (drop glue, runtime helpers) are not in the graph.
- **Sanitizers and LTO.** No bound is computed or used for a sanitizer or LTO build.
- **Other externs.** Most extern ops carry no `@bound`; `= "syscall"` externs call libc's
  `syscall()` rather than the instruction. Inline helping (`pool_wait` → `pool_help_on`) is not
  bounded.
- **Context-insensitive closures.** A closure parameter reached by many literals makes every job
  through it as deep as the deepest literal.

### Not built: the link rule, the recursion rule and `become`

Step 3 makes a bound a language rule. Its design, not built:

**The link rule.** A `fork` body under `StackTasks` must have a bound, so each task's stack is sized
exactly. The check runs at link time, in `blood build` and `blood test`: only the link sees the whole
program after each function is specialized on its provider, and only codegen knows frame sizes.
`blood check` works unit by unit and does not report it. Whether a bound exists is the language rule;
the bytes depend on the build (`--dev`, `--release`, sanitizers). Boundedness needs no frame sizes,
only the graph, so the rule can run in every build.

```
error: fork body has no stack bound
  --> app.blood:12   fork { process(tree) }
  path: process → count_nodes → count_nodes (recursive, not `become`)
```

**`@bound` on functions.** Boundedness is inferred for every function; `@bound` asserts it, and the
link reports a function marked `@bound` that has none. A function is bounded when every direct
callee is bounded, every call edge inside its SCC is a `become`, and every reachable extern and
indirect call is bounded. Suspending does not affect boundedness. The rule applies only under
`StackTasks`. Functions with evidence-bearing `needs` are specialized per provider
(`compiler/own/sig/provider_cycle.blood`), so only the `StackTasks` instances are checked, and the
report gives the path from the `provide { std.tasks.StackTasks }` site down to the `fork` and the
cycle. Under `PoolTasks` existing code keeps building.

**Extern bounds still to build.** An extern bound to `= "syscall"` lowers to the instruction and
costs 0 bytes of user stack; a return in `-4095..=-1` maps to `fails { std.os.Errno }` without
writing `errno`. `blood show` lists the `@bound(N)` claims a bound relies on. Sanitizer builds run
every `@bound(N)` extern on the carrier stack, because interceptors replace the functions. Link with
`-z now`, and pair each claim with a stack-painting test. An extern with no bound runs on the carrier
stack; `Suspends` must infer false for it.

**Context-sensitive closures.** Each closure call bound by the literal that reaches it, instead of every
literal anywhere in the program:

| Case | Bound |
| --- | --- |
| `A -> B` closure parameter | a summary `max(C0, C1 + B(f1), ...)` over closure parameters; the literal is substituted at the call site |
| closure captured by a closure | a term of the capturing closure's summary, as a parameter is; substituted where that closure is built |
| `@inline` trailing closure | spliced: direct calls |
| `fork` job | not counted in the caller; it sizes the new task's stack |
| `fn(A) -> B` pointer | unbounded: must sit inside `on_carrier` |
| generic `T.method` | a summary over trait methods; the impl is substituted at instantiation |
| service op | a direct call after specialization |

Closures cannot be stored, only passed down or captured, so each closure call traces to a literal.
The fork job is the common case of a capture: it captures the fork body and calls it through
`CallFn`. A cycle closed by substituting a literal (`walk → thunk → walk`) follows the same `become`
rule.

**The recursion rule.** A recursive call reachable from a `fork` body under `StackTasks` must be one of:

1. **A loop** (`loop (i: u64 = 0, ...) { ... continue(...) }`).
2. **A call on the carrier stack**: `let n = std.tasks.on_carrier { count_nodes(tree) }`. The body may
   be unbounded but must not suspend. Borrows from the task stack stay valid; the carrier's other
   tasks wait while it runs; the carrier stack is 8 MiB. The compiler never moves a call there by
   itself; the diagnostic suggests it:

   ```
   error: fork body has no stack bound
     --> app.blood:12   fork { process(tree) }
     path: process → count_nodes → count_nodes (recursive, not `become`)
     help: if count_nodes never waits, run it on the carrier stack:
           std.tasks.on_carrier { count_nodes(tree) }
   ```

3. **A guaranteed tail call**, `become f(x)`. A cycle is bounded only when every edge in it is a
   `become`; it then costs its largest member frame.

**`become`.** `become f(x)` ends the current frame and calls `f` in its place, lowered to LLVM `musttail`. The
callee's parameter and return types must match the current function's exactly; mutually recursive
functions with different arguments share a state struct.

```blood
@bound
pub fn is_even(n: u64) -> bool {
    if n == 0u64 { return true }
    become is_odd(n - 1u64)
}

@bound
pub fn is_odd(n: u64) -> bool {
    if n == 0u64 { return false }
    become is_even(n - 1u64)
}
```

`become` is refused while a `defer` is pending, a `scope` is open, an argument views the current
frame, or a linear value is live.

| Stage | Where | Work |
| --- | --- | --- |
| Parse | `compiler/syntax/` | the new AST variant goes **last** (variant order is the wire tag order) |
| Check | `compiler/resolve/`, `compiler/check/` | signatures match exactly |
| Ownership | `compiler/own/` | the frame is dead: no `defer`, no `scope`, no views into it, linear values moved |
| Lowering | `compiler/bir/`, `compiler/llvm/` | emit `musttail` |
| Tooling | `print/`, `lint/`, `lsp/`, `diag/` | skill drift tests, `blood-dev check-examples`, agent evals |

`std/` and `compiler/` can use the syntax only after self-hosting twice.

# Stackful tasks

Status: draft design for this experimental branch. Built so far: the stack switch and the per-task
state switch, both from step 1.

`std.tasks.StackTasks` is a stackful provider of `std.tasks.Tasks`. A task that waits on a `Channel`,
a `Mutex`, `sleep`, a join or a socket parks a small stack of its own instead of holding an OS thread.
User code does not change and functions are not coloured: sequential code runs over non-blocking IO.

```blood
provide { std.tasks.StackTasks } { primes_upto(20000) }
```

Each task stack is sized exactly from a static bound that the compiler infers. A `fork` body under
`StackTasks` must have a bound. Recursion reachable from it is a loop, a call on the carrier stack, or
a guaranteed tail call (`become`), the one new piece of syntax.

## Problem

Under `PoolTasks`, a task that waits holds its OS thread. The pool runs at most `carrier_limit`
carriers: 254 on 1 to 16 CPUs, 510 on 32, at most `std.rt.POOL_MAX_SLOTS` (4096).

Measured with Blood v0.0.22 on Linux x86-64, on a recursive concurrent prime sieve (one forked task
per prime, connected by `Channel`s):

| N | Peak threads (`BLOOD_THREADS=1`) | Result |
| --- | --- | --- |
| 100 | 16–18 | ok |
| 1000 | 95–122 | ok |
| 3000 | 255 | ok |
| 20000 | 255 | **hangs** at the carrier limit, with no diagnostic |

- 50 tasks blocked in `recv` produce 52 threads, even with `BLOOD_THREADS=1`.
- `std.tasks.sleep` blocks a thread: 50 sleeps of 200 ms take 5004 ms at width 2 and 10010 ms at width 1.
- A ring of 8 tasks takes about 2600 ns per hop; Go takes about 153 ns.
- Readiness-based IO already works: `skills/blood/examples/kqueue_server.blood` (single-thread
  epoll/kqueue) serves 1000 connections with `threads=1` in about 7.6 MB RSS. What is missing is a task
  model that uses it without callbacks.

## Design at a glance

| Piece | Design |
| --- | --- |
| Stack switch | hand-written assembly emitted by the compiler runtime; 48 bytes saved on the task stack |
| Scheduler | one ready queue per carrier; tasks stay on the carrier that started them |
| Per-task state | two compiler-emitted functions save and restore the task-owned TLS words; one arena block per task |
| Waits | a stackful backend for `std/rt/wait_line.blood`; `Channel`, `Mutex`, `sleep` and joins park |
| Socket IO | non-blocking syscall; on `WouldBlock`, register with the carrier's `Poll` and park |
| Blocking IO | files, DNS and ttys go to `std.rt.OffPoolTasks` |
| Fairness | cooperative: a task yields at a wait or `yield_now` |
| Stack size | inferred static bound per `fork` site; an unbounded `fork` body is a `blood check` error |
| Function marker | `@bound` asserts that the inferred bound exists |
| Extern bounds | inline `syscall`, an unsafe `@bound(N)` claim, or the carrier stack |
| Escape hatch | `std.tasks.on_carrier { ... }` runs unbounded, non-suspending code on the carrier stack |
| Syntax | `become f(x)`: a guaranteed tail call with an identical signature |
| Targets | native Linux x86-64 and the VM; any other target is a `blood check` error |

## Step 0: environment

```sh
.github/release/seed.sh linux-x86_64          # the seed pinned in .github/release/seed.json
blood load --stage-only .
blood build --dev blood.drive.main -o /tmp/blood-new
/tmp/blood-new test std/rt/stack_tests.blood   # compiler changes need the new binary
```

Edits to `std/` take effect directly in this checkout, so the seal on `Tasks` layers does not apply
inside std. Batches are inferred from paths, so a new file needs no registration. This branch allows unsafe
code (`std.Unsafe`, `extern service`) for the runtime pieces.

## Step 1: the runtime

Goal: the sieve above completes with N=20000, with stacks of a fixed size. Step 2 replaces the fixed
size with exact bounds.

### Components

| Piece | Where | Work |
| --- | --- | --- |
| Stack switch | `compiler/llvm/runtime/` emits it, `std/rt/` declares the extern | See "Stack switch". |
| Stack allocation | `std/rt/` | `mmap` with a guard page below each stack. Freed stacks go back to a free list per size. |
| Scheduler | `std/rt/`, modelled on `PoolTasks` | One ready queue and one `Poll` per carrier. With an empty queue, block in `Poll.wait_timers`. Every N switches, run a zero-timeout `Poll.wait` so a busy carrier still picks up IO. |
| `Tasks` ops | `std/tasks.blood` | All 12: `scope_enter`, `scope_exit`, `token`, `scope_context`, `fork`, `join`, `join_raw`, `cancel`, `is_cancelled`, `yield_now`, `width`, `carrier_limit`. |
| Wait points | `std/rt/wait_line.blood` | A stackful backend on the `WAIT_BACKEND_CONT` seam. Park puts the current task on the line and switches to the scheduler. When a round goes from `PARKED` to `READY`, `wait_notify_resume` returns a one-shot linear `ResumeToken`, and the scheduler enqueues the task exactly once. `Channel`, `Mutex` and `sleep` do not change. |
| Runtime waits | `std/rt/` | Every wait under `StackTasks` must go through the line. A direct futex wait or spin left in the runtime blocks the whole carrier, and deadlocks if the waker is a task on the same carrier. Audit them. |
| Socket IO | blocking paths of `std.sys.Net` | See "Park and wake". |
| Thread-locals | `std/rt/mem.blood` | A task never leaves its carrier, so TLS addresses stay valid across waits. Their contents do not: see "Per-task runtime state". |

### Stack switch

On x86-64 the routine pushes the six callee-saved registers (`rbp`, `rbx`, `r12`–`r15`), stores the
stack pointer, loads the target's, pops and returns. The saved state is 48 bytes on the task's own
stack. aarch64 needs its own version (`x19`–`x29`, `lr`, and the callee-saved halves of `v8`–`v15`).

```
__blood_stack_switch(from: *u64, to: u64, val: u64) -> u64  // store rsp at from, return val on `to`
__blood_stack_init(top: u64, entry: u64, arg: u64) -> u64   // sp whose first switch calls entry(arg)
__blood_stack_start                                         // that first frame's return address
```

A fresh stack's first frame holds `entry` in `r12`, `arg` in `r13` and `0` in `rbp`, so a
frame-pointer walk stops at the stack's base. `__blood_stack_start` calls `entry(arg)` with the C
ABI. When `entry` returns, it switches to the stack pointer in the first word at `arg` with
`entry`'s result. The task stack is then abandoned. Each stack's control block therefore starts
with `back_sp`: the side that last switched in stores its stack pointer there.

A round trip (two switches) measures 14 ns on x86-64.

Blood source cannot contain assembly. The rt unit emits the switch and the start as `naked` LLVM
functions whose body is one inline `asm` (`compiler/llvm/runtime/stack_switch.blood`), and
`__blood_stack_init` as plain IR. `std/rt/stack.blood` declares them in an `extern service`.
Both functions are rows in `RT_SIGS`, so the direct x64 backend binds them to the runtime. Other
targets get stubs that trap. The entry is the `@c_fn` `blood_rt_stack_entry`, listed in
`INTERNAL_EXPORT_HOOKS`, which runs the job through `JobSys.run(code, env)`.

The entry's C wrapper pushes an `@export` frame only in runtimes that recover from traps
(`RtMode.HostExport`, `RtMode.Library`); in a program, `__blood_export_enter` is empty. Where the
frame exists, it is part of the task's state below, so the chain moves with the task.

Already checked on x86-64:

- A trap on a task stack ends the process as a trap does (exit 101, `blood trap:`).
- Overflowing a task stack faults on its guard page. The crash report runs on the thread's
  `sigaltstack`, names a possible stack overflow, and lists the task's own frames.
- The pinned seed builds the tree with the switch declared. Only the scheduler calls it,
through one function. The switch never crosses threads, so it touches neither the TLS base nor `errno`.

### Per-task runtime state

Per-thread runtime state assumes that one thread runs one job at a time, or nests jobs last-in,
first-out (`pool_help_on`). `StackTasks` interleaves tasks on a carrier, so the state that belongs to
the running task must move with it. Two places hold such state:

| Where | State | Owner |
| --- | --- | --- |
| `RtTls` (`std/rt/mem.blood`) | cancellation chain (`TLS_CANCEL_WAIT`), held-mutex chain (`TLS_HELD_MUTEX`, `TLS_EXPORT_DEPTH`), interrupt-mask depth (`TLS_MASK_DEPTH`), job ids, box heads, step and contract budgets, `TLS_CONT_STATE` | task |
| `RtTls` | profiling counters (`TLS_PROF_*`), lockdep state pointer (`TLS_LOCKDEP`), `TLS_DET_SCHED`, `TLS_PREEMPT_PTR` | thread |
| compiler-emitted `thread_local` globals | arena (`__blood_arena_base`, `_wm`, `_drops`, `_attached`) | task |
| | scope chain (`__blood_active_scope`, `__blood_draining`, `__blood_ctx_restore_head`) | task |
| | trap recovery (`__blood_export_frame`, `_jmp`, `_err`, `__blood_in_trap`, `__blood_trap_code`) | task |
| | deferred drops and clone stacks (`__blood_dead_*`, `__blood_clone_*`, `__blood_cloning`, `__blood_stack_cap_head`) | task |
| | budgets (`__blood_steps_left`, `__blood_heap_deadline`, `__blood_copy_deadline`) | task |
| | monotonic counters (`__blood_heap_allocs`, `__blood_buffer_copies`), `__blood_tls_tid` | thread |

The rows above are the starting classification; the table in the compiler is the source of truth.

**Two functions own the switch of this state.** The compiler emits them next to the stack switch,
because it emits the thread-locals and knows the full list:

```
__blood_task_ctx_bytes() -> u64       // size of one context block
__blood_task_ctx_init(ctx: u64)       // write a fresh thread's values into ctx
__blood_task_ctx_save(ctx: u64)       // copy the running side's task-owned state out of TLS into ctx
__blood_task_ctx_restore(ctx: u64)    // copy ctx back into TLS
```

They copy only the state a task owns; state a thread owns is never touched. The rt unit generates
them last (`compiler/llvm/runtime/task_ctx.blood`): it reads the thread-local globals it has
defined, keeps the ones the classification marks task, adds each run of task-owned `RtTls` words,
and lays them out as one LLVM struct. Each mode defines a different set: a program has no
`@export` frames, so its block has no trap-recovery state.

Each task stack holds two blocks below its control block: the task's and its resumer's.
`task_stack_resume` saves the resumer's state, restores the task's, switches, and on the way back
saves the task's and restores the resumer's. `task_stack_suspend` only switches. A new task's block
starts from `__blood_task_ctx_init`, the values a fresh thread has.

**One classification table.** `TASK_CTX_RT_WORDS` lists all 64 `RtTls` words in offset order (by their
`std.rt.TLS_*` constants where those are public), each task, thread or free. `TASK_CTX_GLOBALS` lists
every compiler-emitted `thread_local` global. `task_ctx_tests.blood` builds the rt unit for four
targets in all three runtime modes. It fails if a defined thread-local is not in the table, if a
row names a global no unit defines, or if save and restore touch a thread-owned global. A new
`RtTls` word must take a free row, which a reviewer sees in the diff.

**Each task has its own arena block.** The per-thread arena is a 1 MiB block (`std.rt.ARENA_SLAB_BYTES`)
reclaimed by watermark, last-in, first-out. Tasks interleaving on one block would free each other's
memory, so a task maps its own block the first time it uses the arena (its context starts with an
empty base); physical pages are committed as they are touched. When the job ends, `stack_entry`
frees the block through `__blood_arena_foreign_exit`. Step 2 revisits this, because a 1 MiB block per
task works against the 1–2 KB target.

What the switch costs, measured on x86-64 (`--release`): a round trip (resume plus suspend) takes
179 ns, against 14 ns for the bare stack switch. One block is about 3.3 KB, and 3 KB of it is the
inline arrays of the deferred-drop and clone queues (64 entries each), copied whole on every
switch. Two blocks per task add up to two pages to each stack mapping.

Known gaps:

- The budgets a task owns (`__blood_heap_deadline`, `__blood_copy_deadline`) are compared against
  counters the thread owns, so another task's allocations count against a task's heap budget.
- `@__blood_cbctx_*`, the callback context of an FFI trampoline, is an `internal` thread-local in
  the trampoline's own unit. The rt unit cannot reach it, so a task must not switch inside a C
  callback.
- `TLS_FLAGS` bits 34..37 (runtime locks held across `rt_try_run`) belong to a job, but the word
  stays with the thread for its other bits.

### Park and wake

`yield_now` needs no result. A wait does, because something other than readiness can wake the task:

```
enum Wake { Ready, Timeout, Cancelled, Closed }   // std-internal
```

The public APIs stay `fails { IoError }`; a cancelled socket wait maps to `ECANCELED`.

```
recv_upto(fd, into, max):
    loop:
        match raw_recv(fd, into, max)    // non-blocking syscall
            Ok(n)              -> return n
            Err(WouldBlock)    -> match park_on_fd(fd, Readable, deadline)
                                      Ready     -> continue
                                      Timeout   -> fail TimedOut
                                      Cancelled -> fail ECANCELED
                                      Closed    -> fail BrokenPipe
            Err(e)             -> fail e
```

An fd closed while tasks wait on it may be reused by the kernel, so `close` first wakes every waiter
with `Closed`.

### IO that cannot be made non-blocking

| Case | Problem | Handling |
| --- | --- | --- |
| Regular files | epoll returns `EPERM`, and a page-cache miss blocks on disk | `std.rt.OffPoolTasks` |
| DNS | `getaddrinfo` blocks and cannot be cancelled | `std.rt.OffPoolTasks` |
| stdin/stdout | `O_NONBLOCK` on a shared tty affects the parent shell | `std.rt.OffPoolTasks` |
| FFI doing its own IO | the scheduler cannot see it | runs on the carrier stack and blocks the carrier |

### Scheduling

- Scheduling is cooperative. A task gives up its carrier only at a wait or `yield_now`; a compute loop
  that never waits holds its carrier. The `StackTasks` docs say so.
- `yield_now(frame)` switches to the scheduler and, when resumed, returns `det_yield_rng(frame)`, the
  scope's next deterministic schedule word, as `PoolTasks` does.
- `width()` is the number of carriers (CPU count or `BLOOD_THREADS`, as today).

### Targets

Native Linux x86-64 runs `StackTasks` as described. Under the VM (`compiler/eval/`) it maps onto the
existing cooperative fibres. On any other target, `provide { std.tasks.StackTasks }` is a `blood check`
error that names the target.

### Signals and sanitizers

- Every carrier installs a `sigaltstack`, so a signal handler never runs on a small task stack.
- Every switch calls the TSan and ASan fibre hooks (`__tsan_switch_to_fiber`,
  `__sanitizer_start_switch_fiber` and their pairs).

### Acceptance

- The sieve with N=20000 completes, and the thread count equals the width.
- The ring of 8 tasks has a per-hop time close to Go's.
- An echo server written as sequential per-connection tasks handles 1000 connections on a few threads,
  compared with `kqueue_server.blood`.
- The tests pass under `--tsan` and under `BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1`.

## Step 2: static stack bounds

Every function gets an inferred stack bound. A `fork` body under `StackTasks` must have one, so each
task's stack is sized exactly: no guessed sizes, no growable stacks.

### Two phases

```
blood check: decide whether a bound exists (structural)
             -> error, for example: fork body reaches recursive cycle sieve -> sieve
link:        compute the bound in bytes
             LLVM decides frame sizes after inlining; read them with -stack-size-section
             -> used only for sizing
```

The bound in bytes depends on the build (`--dev`, `--release`, sanitizers). Only its existence is a
language rule. The analysis reuses the SCC machinery of `compiler/bir/suspends.blood`, which infers the
colourless `Suspends` property over the call graph.

### The `@bound` marker

Boundedness is inferred for every function, like `Suspends`. `@bound` on a function asserts it, and
`blood check` reports an error when the inference fails. Unmarked functions are still inferred, so
helpers need no annotation.

A function is bounded when:

1. every direct callee is bounded;
2. every call edge inside its call-graph cycle (SCC) is a `become`, so the SCC costs its largest member
   frame, not a frame per iteration;
3. every reachable extern is bounded (see "Extern bounds");
4. every indirect call is bounded (see "Closures, function pointers and generics").

Suspending does not affect boundedness: a parked stack stays in place.

### The rule applies under `StackTasks` only

An unbounded `fork` body under `StackTasks` is a `blood check` error. Under `PoolTasks` and the other
providers, a `fork` body runs on a carrier thread's stack as today, and existing code keeps compiling.

Blood specializes every function and layer with evidence-bearing `needs` on its concrete `Evidence`
tree (`compiler/own/sig/provider_cycle.blood`). A function that only `needs { Tasks }` therefore has a
separate instance per provider:

```blood
pub fn spawn_workers(n: u64) needs { Tasks } {
    scope { fork { worker() } }
}

provide { std.tasks.StackTasks } { spawn_workers(4u64) }   // worker() must be bounded
provide { std.tasks.PoolTasks }  { spawn_workers(4u64) }   // no requirement
```

The check runs on the `StackTasks` instances. It reports at the `provide { std.tasks.StackTasks }`
site, prints the path down to the `fork` and on to the cycle, and adds notes at the `fork` and at the
cycle. A wrapping layer that forwards `Tasks` (`needs { Tasks }` and `..`) is checked at the provider
that actually serves `fork`. Library code needs no annotation.

### Extern bounds

The compiler cannot see into a C function. An extern's stack use comes from one of three sources, in
order of preference:

1. **Inline `syscall`.** On Linux, an extern bound to `= "syscall"` lowers to the `syscall`
   instruction instead of a call into libc. Its user-stack cost is 0, because the kernel runs on its own
   stack. This covers the hot paths (futex, epoll, recv, send). A return value in `-4095..=-1` is an
   error and maps to the extern's `fails { std.os.Errno }`, with the same meaning as the libc path and
   without writing the TLS `errno`.
2. **`@bound(N)` on the extern declaration.** The author states that the call uses at most `N` bytes
   of stack, callees included:

   ```blood
   priv shareable extern service RtFutex {
       @bound(64)
       fn wake(nr: i64, ...addr: u64, op: i32, n: i32) -> i64 = "syscall";
   }
   ```

3. **The carrier stack.** An extern with no bound runs on the carrier thread's own stack, so the task
   stack pays only a trampoline frame. `Suspends` must infer false for it, because the scheduler needs
   the carrier stack.

**`@bound(N)` is unsafe.** It is an unchecked claim in the same trust class as the extern's signature:
a wrong signature is undefined behaviour, and so is a wrong bound. Only code that may declare and
`provide` an extern service (std, the compiler, or a package granted `allow_ffi: true`) can write it.

The claim stays inside the `provide` boundary:

| What | Spreads to callers? | Why |
| --- | --- | --- |
| Trust (who may write the claim) | no | checked where the extern is declared, like the signature |
| The bound in bytes | yes | inference treats `N` as a leaf frame and adds it up the call graph |

A caller sees an ordinary bounded function and writes nothing. `blood show` lists the claims a bound
relies on:

```
sieve: bound 1.8 KB
  relies on: RtFutex.wake @bound(64), RtNet.recv @bound(96)
```

Choosing `N` for a libc wrapper:

- simple wrappers are shallow: on glibc x86-64, `syscall` uses almost no stack and `mmap64` about 16 B;
- link with `-z now`, because a lazy PLT bind runs `_dl_runtime_resolve`, which saves vector state
  (over 1 KB with AVX-512);
- under `--tsan` or ASan, interceptors replace these functions, so sanitizer builds run every
  `@bound(N)` extern on the carrier stack;
- the libc loaded at run time may not be the one measured: leave a margin, and pair each claim with a
  stack-painting test (fill the stack with a pattern, make the call, check the deepest byte touched).

A wrong claim must crash, not write into a neighbour's stack:

- every task stack keeps a guard page, even when sized exactly;
- LLVM stack probing (`"probe-stack"="inline-asm"`, as with clang's `-fstack-clash-protection`) makes a
  frame larger than a page touch each page in turn, so it cannot jump over the guard;
- guard pages cost address space and page-table entries, not physical memory: about 400 MB of address
  space for 100k tasks.

### Closures, function pointers and generics

Blood has two kinds of callable and no trait objects:

| Kind | Captures | Can be stored | Target known at compile time |
| --- | --- | --- | --- |
| `A -> B` closure | yes | no: passed straight to a call, flows only down | yes: each call site passes a literal or forwards a parameter |
| `fn(A) -> B` pointer | no (no `needs`, no `fails`) | yes | no |

Closures lower to a thunk plus an environment, an indirect call at run time. Because a closure cannot
be stored, its body can be traced at compile time to a literal along call arguments.

**Closure parameters.** A function's bound is a summary over its closure parameters:

```blood
pub fn retry(times: u64, body: () -> bool) -> bool {
    loop (i: u64 = 0u64) {
        if i >= times { return false }
        if body() { return true }
        continue(i + 1u64)
    }
}
```

```
B(retry) = frame(retry) + B(body)

retry(3u64) { ch.try_send(x) }
  = frame(retry) + frame(thunk) + B(Channel.try_send)
```

A summary has the form `max(C0, C1 + B(f1), C2 + B(f2), ...)`: constants plus the bounds of the closure
parameters `fi`. It composes:

- each function is analysed once, and its summary is cached in `Stage<R>` or the store;
- the bound is exact per call site: `retry` with a shallow closure costs little, with a deep one more;
- forwarding substitutes: when `g(f)` passes `f` on to `h(f)`, `B(g)` contains `B(h)[f := f]`.

**Recursion through a closure.** Substituting a literal can close a cycle, for example `walk → thunk →
walk`. The cycle follows the same rule as any other: every edge in it must be a `become`. Source code
has finitely many closure literals, so substitution terminates.

**`@inline` trailing closures** are spliced into the caller, so their calls are direct.

**The `fork` job is a stack boundary.** `fork(frame, job)` runs `job` on the new task's stack. The
caller's bound does not include `B(job)`; `B(job)` is the stack size that the fork site allocates.

**`fn(A) -> B` pointers are unbounded.** A call through a function pointer under `StackTasks` must sit
inside `std.tasks.on_carrier { ... }`.

**Generics.** A trait method called on a type parameter is treated like a closure parameter:
`B(f<T: Hash>)` keeps a `B(T.hash)` term, and monomorphization substitutes the concrete impl. An
unbounded impl is reported at the instantiation that uses it.

**Service ops** are direct calls, because each function is specialized on its concrete evidence.

| Case | Bound |
| --- | --- |
| `A -> B` closure parameter | summary over parameters, literal substituted at the call site |
| `@inline` trailing closure | spliced: direct calls |
| `fork` job | not counted in the caller; sizes the new task's stack |
| `fn(A) -> B` pointer | unbounded: needs `on_carrier` |
| generic `T.method` | summary over trait methods, impl substituted at instantiation |
| service op | direct call after specialization |

### Sizing the std runtime

Frame sizes measured on v0.0.22 (release, x86-64, the sieve program, 994 functions):

| Frame size | Functions |
| --- | --- |
| 0 | 704 |
| 1–255 B | 246 |
| 256 B–1 KB | 35 |
| 1–4 KB | 6 |
| ≥ 4 KB | 3 (unwind, trap and profiling cold paths) |

Worst-case chains, following direct calls only:

| Entry | Worst case | Main contributors |
| --- | --- | --- |
| `Channel.recv` | ~13.5 KB | `park_u32_timeout_since` → `std.os.uname_arch_raw` (~1.5 KB) |
| `Channel.send` | ~18 KB | `pool_wait` → `pool_help_on` → `pool_run_on_exec` → `scope_meta_publish_trap_chain` (~2.7 KB) |
| `sieve` | ~14.6 KB | `fork` → inject → mutex slow path → `uname` |

The hot suspend path of `recv` is about 1 KB; rare cold branches make up the rest. The std runtime has
cycles (`mutex_lock_slow_inner`, `pool_wait`, `pool_p_handoff`, `pool_block_hint`,
`cancel_hub_ensure_linked` / `cancel_hub_detach_tree`) and five to seven reachable indirect calls.

To make the runtime bounded and reach about 1–2 KB per task:

1. **Remove inline helping.** In `pool_wait` → `pool_help_on`, a waiting thread runs other jobs on its
   own stack. Under `StackTasks`, waiting switches to another task instead.
2. **Remove the cycles.** Rewrite the recursion in cancel-tree walks and lock slow paths as loops with
   explicit stacks.
3. **Move cold, heavy paths off the task stack.** Run them under `on_carrier`, or shrink them.
4. **Bound every extern** as in "Extern bounds".

| Model | Per task | 100k tasks |
| --- | --- | --- |
| OS threads (`PoolTasks`) | 1 thread | impossible (carrier limit) |
| `StackTasks`, std runtime as measured | ~15 KB | ~1.5 GB |
| `StackTasks`, after items 1–3 | ~1–2 KB | ~100–200 MB |
| Go goroutine (2 KB initial, growable), for reference | 2 KB+ | 200 MB+ |

## Step 3: the recursion rule and `become`

A recursive call reachable from a `fork` body under `StackTasks` must be one of these:

1. **A loop.** A stateful `loop (i: u64 = 0, ...) { ... continue(...) }` already exists.
2. **A call on the carrier stack**, a std function with a trailing closure and no parser change:

   ```blood
   let n = std.tasks.on_carrier { count_nodes(tree) }
   ```

   The closure runs on the carrier thread's own stack, so the analysis treats the call as a stack
   boundary: the task stack pays only the switch trampoline's frame. The body may be unbounded, but
   `Suspends` must infer false for it, or `blood check` errors.

   | Aspect | Rule |
   | --- | --- |
   | Captures | borrows from the task stack stay valid; the task stack does not move during the call |
   | Nesting | inside a carrier-stack call it is an ordinary call |
   | Overflow | the carrier stack is 8 MiB; deep recursion can still overflow it, as a thread stack does |
   | Traps | unwinding crosses the switch boundary |
   | Fairness | the carrier's other tasks wait while it runs, as with any long computation |

   The compiler never moves an unbounded call to the carrier stack by itself, so the cost and the
   no-suspend rule stay visible. The diagnostic suggests it:

   ```
   error: fork body has no stack bound
     --> app.blood:12   fork { process(tree) }
     path: process → count_nodes → count_nodes (recursive, not `become`)
     help: if count_nodes never waits, run it on the carrier stack:
           std.tasks.on_carrier { count_nodes(tree) }
   ```

3. **A guaranteed tail call**, the new syntax `become f(x)`.

### `become`

`become f(x)` ends the current frame and calls `f` in its place, lowered to LLVM `musttail`. It may
appear in any function. The callee's parameter and return types must match the current function's
exactly. Mutually recursive functions with different arguments pack them into a shared state struct,
and the diagnostic says so.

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

`become` is refused when a `defer` is pending, a `scope` is open, an argument views the current
frame, or a linear value is still live. Views passed in by the caller may be forwarded.

| Stage | Where | Work |
| --- | --- | --- |
| Parse | `compiler/syntax/parse/control.blood`, `compiler/syntax/ast.blood` | Add the new AST variant **last**, because variant order is the wire tag order. |
| Resolve and check | `compiler/resolve/`, `compiler/check/` | The callee's parameter and return types match the current function's exactly. |
| Ownership | `compiler/own/` (`own/flow/tasks.blood`) | The frame is dead: no pending `defer`, no open `scope`, no views into the frame, every linear value moved. |
| Lowering | `compiler/bir/`, `compiler/llvm/` | Emit `musttail`. |
| VM | `compiler/eval/` | Fibers already swap heap frame vectors. |
| Tooling | `print/`, `lint/`, `lsp/`, `diag/` | Run the editor and skill drift tests and `blood-dev check-examples`. Test the syntax on agent evals. |

New syntax can be used in `std/` and `compiler/` only once the seed understands it: self-host twice,
building with the new compiler and then using that build as the seed.

## Open items

To verify while building:

- How a trap that a recovering frame catches (an `@export` boundary in a library) unwinds on a
  task stack. The frame chain now moves with the task; no test covers it yet.
- How the byte count reaches each `fork` site at run time. It is known only after codegen, so it
  needs a per-site size table emitted before the final link.
- What `carrier_limit()` returns under `StackTasks`, where a parked task holds no carrier.

To measure after v1:

- Copying only the live entries of the deferred-drop and clone queues, instead of the whole inline
  arrays, to bring the switch closer to the bare 14 ns.
- Back-edge safepoints for compute loops. `compiler/llvm/preempt.blood` already emits opt-in
  cooperative safepoints on loop back-edges (polled through `TLS_PREEMPT_PTR`); measure them under
  `StackTasks` and extend them to `become`.
- Arena use in fork bodies, to replace the 1 MiB arena block per task.
- Task stack sizes on real programs, to decide whether bounded heavy calls should move to the carrier
  stack automatically above some size.
- How often fork bodies call through `fn` pointers. If often, bound them by the worst function whose
  address is taken with that signature, within one image.
- The cost of the `StackTasks` bound check on the full repo.
- Whether `become` between differing signatures (the `tailcc` convention) is worth it, on agent evals.
- io_uring for regular files.

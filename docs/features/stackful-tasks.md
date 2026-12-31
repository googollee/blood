# Stackful tasks

Status: draft design for this experimental branch. Step 1 (the runtime) is built. Step 2 (stack
bounds) is built as an opt-in: the report and stacks sized by their bound; the link rule is not.
Step 3 (`become`) is not built. See "Status".

`std.tasks.StackTasks` is a stackful provider of `std.tasks.Tasks`. A task that waits on a `Channel`,
a `Mutex`, `sleep`, a join or a socket parks a small stack of its own instead of holding an OS thread.
User code does not change and functions are not coloured: sequential code runs over non-blocking IO.

```blood
provide { std.tasks.StackTasks } { primes_upto(20000) }
```

The goal is for each task stack to be sized exactly from a static bound that the compiler infers. A
`fork` body under `StackTasks` must have a bound. Recursion reachable from it is a loop, a call on the
carrier stack, or a guaranteed tail call (`become`), the one new piece of syntax.

## Problem

Under `PoolTasks`, a task that waits holds its OS thread, and the pool runs at most `carrier_limit`
carriers (254 on 1 to 16 CPUs, at most `std.rt.POOL_MAX_SLOTS`). A concurrent prime sieve with one
task per prime hangs at N=20000 with no diagnostic; `std.tasks.sleep` blocks a thread; a ring of 8
tasks takes about 2.6 µs per hop, against about 153 ns in Go. Readiness-based IO already works
(`skills/blood/examples/kqueue_server.blood` serves 1000 connections on one thread); what is missing
is a task model that uses it without callbacks.

## Design at a glance

| Piece | Design | Built |
| --- | --- | --- |
| Stack switch | assembly emitted by the compiler runtime; 48 bytes saved on the task stack | yes |
| Per-task state | two compiler-emitted functions save and restore the task-owned thread-locals | yes |
| Scheduler | one ready queue per carrier; a task stays on the carrier that started it | yes |
| Waits | `Channel`, `Mutex`, `sleep`, joins and socket waits park the task | yes |
| Blocking IO | files, DNS and ttys go to `std.rt.OffPoolTasks` | yes |
| Fairness | cooperative: a task yields at a wait or `yield_now` | yes |
| Targets | native Linux x86-64 and the VM; elsewhere forks run inline | yes |
| Stack size | inferred static bound per fork job; an unbounded `fork` body fails the link | opt-in (`BLOOD_STACK_BOUNDS=1`): a bounded job's stack is sized by its bound; any other job, and every build without it, gets 256 KiB |
| `@bound` | asserts that the inferred bound exists; `@bound(N)` on an extern is an unsafe claim | `@bound(N)` on externs; not on functions |
| `on_carrier` | `std.tasks.on_carrier { ... }` runs unbounded, non-suspending code on the carrier stack | runtime only (`std.rt.stack_on_carrier`, used by the pool handoff) |
| `become` | `become f(x)`: a guaranteed tail call with an identical signature | no |

## Status

The runtime is in `std/rt/stack.blood` (task stacks and the switch), `std/rt/stack_sched.blood`
(carriers, park and wake), `std/tasks_stack.blood` (the `Tasks` layer) and
`compiler/llvm/runtime/` (`stack_switch.blood`, `task_ctx.blood`). Tests:
`std/rt/stack_tests.blood` and `std/tasks_stack_tests.blood`.

The seed cannot build this branch; build the compiler with the previous build of this branch.
Changes to `std/` take effect without a rebuild.

| Check | Result |
| --- | --- |
| Sieve, N=20000 | 2262 tasks; release build 1.5 s on 2 carriers, 3.6 s on 1; threads = width |
| Ring of 8, one carrier | about 590 ns per hop, release (`PoolTasks`: 7.2 µs) |
| Ring of 8, two carriers | about 6 µs per hop, every hop crosses threads (`PoolTasks`: 5.7 µs) |
| Resume plus suspend | 220 ns, of which 160 ns copies task state; the bare switch round trip is 14 ns |
| Echo server, 1000 connections | one task per connection on each side, 204 ms in a dev build |
| Overflow on a carrier | faults on the guard page; the report names a possible stack overflow |
| Sieve stack size | each stage job bounded at 2904 B, run on a 16 KiB stack (`BLOOD_STACK_BOUNDS=1`) |
| Sanitizers | the tests pass under `--asan`, `--tsan` and `BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1` |

Times are from a 2-vCPU KVM guest.

### Limits

- Without `BLOOD_STACK_BOUNDS`, stacks are a fixed 256 KiB with a guard page, and nothing checks
  that a fork body fits. With it, an unbounded job still gets 256 KiB and the link does not fail;
  a bounded job's stack holds only what the bound counts (see "Stack bounds: limits").
- Stacks switch only on native Linux x86-64. On every other target (wasm, Linux aarch64, macOS,
  Windows) a fork runs at once, inline on the forking stack, so a fork that waits for a later fork
  cannot finish. Nothing refuses `StackTasks` there, and no test builds it for those targets.
- A task never moves between carriers. Forks are dealt round-robin, so tasks that hand work to each
  other often sit on different carriers, and each hop costs a cross-thread wake.
- Scheduling is cooperative: a compute loop that never waits holds its carrier.
- Each task maps its own 1 MiB arena block the first time it uses the arena.
- Waits that still block the carrier: a second `accept` on one listener (`net_turn_take`), FFI that
  does its own IO, Windows sockets, and the runtime's short raw locks.
- A parked socket wait sees a cancel only when its poll slice ends (20 to 250 ms), and sees a `close`
  only through `epoll` dropping the descriptor.
- A task must not switch inside a C callback: the trampoline's callback context
  (`@__blood_cbctx_*`) is a thread-local the rt unit cannot reach.
- A task's heap and copy budgets are compared against counters the thread owns, so another task's
  allocations count against them. `@budget` limits do not reach a forked job.
- A `fork { .. }` body cannot name its `ScopeFrame`, so it cannot call `Tasks.yield_now`; the tests
  call `std.rt.stack_sched_yield`.
- The native link refuses (`bad_callback`) a fork body that calls the function it is in.
- The kernel-waiter count is one count for the process: any thread asleep in a raw park makes every
  hooked wake do the futex system call.
- Carriers run for the life of the process, waking once a second when idle.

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

## Step 2: static stack bounds

Every function gets an inferred stack bound. A `fork` body under `StackTasks` must have one, so each
task's stack is sized exactly.

The check runs at link time, in `blood build` and `blood test`: only the link sees the whole program
after each function is specialized on its provider, and only codegen knows frame sizes. `blood check`
works unit by unit and does not report it. Whether a bound exists is the language rule; the bytes
depend on the build (`--dev`, `--release`, sanitizers).

```
error: fork body has no stack bound
  --> app.blood:12   fork { process(tree) }
  path: process → count_nodes → count_nodes (recursive, not `become`)
```

### Computing the bound

- **Call graph.** The link reads the BIR of every unit: direct calls, closure calls resolved by
  following closure values, C calls. SCCs come from `csr_sccs` (`compiler/bir/scc.blood`).
- **Frame sizes.** On the libLLVM path, every function carries `"warn-stack-size"="0"`, so LLVM reports
  each nonzero frame through the diagnostic the 16 MiB frame ceiling already parses
  (`stack frame size (N) exceeds limit (M)`); a function with no report has an empty frame. Sizes
  are kept beside each object as `<obj>.frames`.
- **The bound.** `B(f)` is `f`'s frame, plus 8 bytes for the return address, plus the largest `B` of
  its callees. A cycle is bounded only when every edge in it is a `become`; it then costs its largest
  member frame.

### `@bound`

Boundedness is inferred for every function; `@bound` asserts it, and the link reports a function
marked `@bound` that has none. A function is bounded when every direct callee is bounded, every call
edge inside its SCC is a `become`, and every reachable extern and indirect call is bounded.
Suspending does not affect boundedness.

The rule applies only under `StackTasks`. Functions with evidence-bearing `needs` are specialized per
provider (`compiler/own/sig/provider_cycle.blood`), so only the `StackTasks` instances are checked,
and the report gives the path from the `provide { std.tasks.StackTasks }` site down to the `fork` and
the cycle. Under `PoolTasks` existing code keeps building.

### Extern bounds

An extern's stack use comes from, in order of preference:

1. **Inline `syscall`.** An extern bound to `= "syscall"` lowers to the instruction; it costs 0 bytes
   of user stack. A return in `-4095..=-1` maps to `fails { std.os.Errno }` without writing `errno`.
   Today such an extern calls libc's `syscall()`.
2. **`@bound(N)` on the extern declaration**, an unsafe claim that the call uses at most `N` bytes,
   callees included. Only code that may declare and `provide` an extern service can write it. The
   graph counts the call as a leaf of `N` bytes plus the return address (`extern <symbol>` in the
   report). Callers see an ordinary bounded function; `blood show` lists the claims a bound relies
   on. Sanitizer builds run every `@bound(N)` extern on the carrier stack, because interceptors
   replace the functions. Link with `-z now`, and pair each claim with a stack-painting test.
3. **The carrier stack.** An extern with no bound runs on the carrier stack; `Suspends` must infer
   false for it.

`@sanitizer_hook` marks an extern op that only a sanitizer image calls (the ASan and TSan fibre
entry points); the graph leaves its calls out. A call through a `@c_symbol` address is not an
edge either.

A wrong claim must crash: every task stack keeps its guard page, and LLVM stack probing
(`"probe-stack"="inline-asm"`) stops a large frame from jumping over it.

### Closures, function pointers and generics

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

### A bounded runtime

What a fork job reaches in `std` must be bounded. The runtime keeps its cold and unbounded paths off
the task stack:

- The pool's handoff before a wait, the root's scheduler turn, a thread's native futex wait and
  sleep, lockdep's checks and the cross-carrier `eventfd` write run through `std.rt.stack_on_carrier`
  ("Calls on the carrier stack").
- The cancel-hub walks and `Mutex`'s slow lock are loops; the stack switch, `clock_gettime` and the
  sanitizer fibre hooks carry `@bound(N)` or `@sanitizer_hook`.

The sieve's stage job (`Channel.recv`, `Channel.send`, joins) is bounded at 2904 B, with 6 of its
functions counted as empty for want of a reported frame. Still unbounded on other paths: inline
helping (`pool_wait` → `pool_help_on`) and the externs with no `@bound`.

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
chain shows its frame. Its last line says how many jobs the table sizes.

- **The fork boundary** is [[std.rt.stack_sched_fork]]: the closure literals that reach its `job`
  parameter are the fork jobs, and its inline fallback call of `job` is not an edge.
- **The carrier boundary** is [[std.rt.stack_on_carrier]]: its call of `work` is not an edge.
- **Closures** are followed context-insensitively: each closure parameter (and each captured
  closure) stands for every literal that reaches it anywhere in the program, so a bound can be larger
  than the summary in the table above would give. A closure call that no literal reaches is
  indirect.
- **No bound.** For a job with no bound the report gives a floor (C calls with no `@bound` and
  indirect calls counted as empty, each cycle run once through its deepest member) and lists every
  cause the job reaches: each C call with no `@bound`, with one caller and the shortest chain to it,
  each unresolved indirect call, and each cycle with the chain that enters it and its members.

The code is `blood.link.stack_graph` (`compiler/link/stack_graph.blood`), `blood.link.stack_bounds`
(`compiler/link/stack_bound.blood`), `compiler.stack_bounds_table_ll`
(`compiler/llvm/runtime/stack_switch.blood`) and the lookup in `std/rt/stack_sched.blood`.

### Stack bounds: limits

- A function with no reported frame (inlined, or built by the clang or direct x64 backend) counts as
  empty; the report counts how many such functions a bound includes. Frames come from libLLVM only.
- Calls that codegen adds below BIR (drop glue, runtime helpers) are not in the graph.
- A sanitizer build's bound is not computed: its fibre hooks are left out and its frames differ.
- An unbounded fork job gets 256 KiB and the build does not fail.

### Progress

| Part | State |
| --- | --- |
| Frame sizes, call graph, the report | built |
| Stacks sized by their bound, size classes, the sorted table | built, opt-in (`BLOOD_STACK_BOUNDS`) |
| Carrier boundary, runtime loops, `@bound(N)` and `@sanitizer_hook` on externs | built |
| Frames always collected and cached, so a normal build sizes stacks | not built |
| The rule: an unbounded fork body fails the link; `@bound` on functions | not built |
| Inline `syscall`, the `blood show` claim listing, stack-painting tests, sanitizer bounds | not built |
| Direct x64 backend frames | not built |

## Step 3: the recursion rule and `become` (not built)

A recursive call reachable from a `fork` body under `StackTasks` must be one of:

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

3. **A guaranteed tail call**, `become f(x)`.

### `become`

`become f(x)` ends the current frame and calls `f` in its place, lowered to LLVM `musttail`. The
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

## Open items

- How a trap caught by a recovering frame (an `@export` boundary in a library) unwinds on a task
  stack; no test covers it.
- What `carrier_limit()` should return when a parked task holds no carrier.
- Moving tasks between carriers, or placing a fork on its parent's carrier, to cut cross-thread hops.
- A per-bucket kernel-waiter count.
- Waking every waiter of a descriptor on `close`.
- Copying only the live entries of the deferred-drop and clone queues on a switch.
- Back-edge safepoints for compute loops (`compiler/llvm/preempt.blood`) under `StackTasks`.
- io_uring for regular files.

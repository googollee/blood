# Stackful tasks

Status: draft design for this experimental branch. Step 1 (the runtime) is built; steps 2 and 3
(static stack bounds, `become`) are not. See "Status".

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
| Blocking IO | files, DNS and ttys go to `std.rt.OffPoolTasks` | as today |
| Fairness | cooperative: a task yields at a wait or `yield_now` | yes |
| Targets | native Linux x86-64 and the VM; elsewhere forks run inline | yes |
| Stack size | inferred static bound per `fork` site; an unbounded `fork` body is a `blood check` error | no: fixed 256 KiB |
| `@bound` | asserts that the inferred bound exists; `@bound(N)` on an extern is an unsafe claim | no |
| `on_carrier` | `std.tasks.on_carrier { ... }` runs unbounded, non-suspending code on the carrier stack | no |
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
| Sanitizers | the tests pass under `--asan`, `--tsan` and `BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1` |

Times are from a 2-vCPU KVM guest.

### Limits

- Stacks are a fixed 256 KiB with a guard page. Nothing checks that a fork body fits.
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
  another thread. Finished stacks go on the carrier's free list (up to 64). With no stack to be had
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

## Step 2: static stack bounds (not built)

Every function gets an inferred stack bound. A `fork` body under `StackTasks` must have one, so each
task's stack is sized exactly.

```
blood check: decide whether a bound exists (structural)
             -> error, for example: fork body reaches recursive cycle sieve -> sieve
link:        compute the bound in bytes from LLVM's -stack-size-section, used only for sizing
```

Only the bound's existence is a language rule; the bytes depend on the build. The analysis reuses the
SCC machinery of `compiler/bir/suspends.blood`.

### `@bound`

Boundedness is inferred for every function; `@bound` asserts it. A function is bounded when every
direct callee is bounded, every call edge inside its SCC is a `become`, and every reachable extern and
indirect call is bounded. Suspending does not affect boundedness.

The rule applies only under `StackTasks`. Functions with evidence-bearing `needs` are specialized per
provider (`compiler/own/sig/provider_cycle.blood`), so the check runs on the `StackTasks` instances and
reports at the `provide { std.tasks.StackTasks }` site, with the path down to the `fork` and the
cycle. Under `PoolTasks` existing code keeps compiling.

### Extern bounds

An extern's stack use comes from, in order of preference:

1. **Inline `syscall`.** An extern bound to `= "syscall"` lowers to the instruction; it costs 0 bytes
   of user stack. A return in `-4095..=-1` maps to `fails { std.os.Errno }` without writing `errno`.
2. **`@bound(N)` on the extern declaration**, an unsafe claim that the call uses at most `N` bytes,
   callees included. Only code that may declare and `provide` an extern service can write it.
   Callers see an ordinary bounded function; `blood show` lists the claims a bound relies on.
   Sanitizer builds run every `@bound(N)` extern on the carrier stack, because interceptors replace
   the functions. Link with `-z now`, and pair each claim with a stack-painting test.
3. **The carrier stack.** An extern with no bound runs on the carrier stack; `Suspends` must infer
   false for it.

A wrong claim must crash: every task stack keeps its guard page, and LLVM stack probing
(`"probe-stack"="inline-asm"`) stops a large frame from jumping over it.

### Closures, function pointers and generics

| Case | Bound |
| --- | --- |
| `A -> B` closure parameter | a summary `max(C0, C1 + B(f1), ...)` over closure parameters; the literal is substituted at the call site |
| `@inline` trailing closure | spliced: direct calls |
| `fork` job | not counted in the caller; it sizes the new task's stack |
| `fn(A) -> B` pointer | unbounded: must sit inside `on_carrier` |
| generic `T.method` | a summary over trait methods; the impl is substituted at instantiation |
| service op | a direct call after specialization |

Closures cannot be stored, so each closure parameter traces to a literal along call arguments.
Summaries are computed once per function and cached in `Stage<R>`. A cycle closed by substituting a
literal (`walk → thunk → walk`) follows the same `become` rule.

### Sizing the std runtime

Measured on v0.0.22 (release, the sieve, 994 functions): 704 frames are empty, 246 are under 256 B, and
9 are over 1 KB. Following direct calls, `Channel.recv` reaches about 13.5 KB and `Channel.send` about
18 KB, mostly through cold paths (`uname`, `pool_help_on`, trap-chain publishing); the hot suspend
path of `recv` is about 1 KB. To reach 1–2 KB per task (about 100–200 MB for 100k tasks):

1. Remove inline helping (`pool_wait` → `pool_help_on`) under `StackTasks`.
2. Rewrite the runtime's recursion (`mutex_lock_slow_inner`, `pool_wait`, `pool_p_handoff`,
   `pool_block_hint`, the cancel-hub walks) as loops.
3. Move cold, heavy paths under `on_carrier`, or shrink them.
4. Bound every extern.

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
- How each `fork` site's byte count reaches it at run time (a per-site size table before the final
  link).
- What `carrier_limit()` should return when a parked task holds no carrier.
- Moving tasks between carriers, or placing a fork on its parent's carrier, to cut cross-thread hops.
- A per-bucket kernel-waiter count.
- Waking every waiter of a descriptor on `close`.
- Copying only the live entries of the deferred-drop and clone queues on a switch.
- Back-edge safepoints for compute loops (`compiler/llvm/preempt.blood`) under `StackTasks`.
- io_uring for regular files.

# stack-tasks

A concurrent prime sieve under `std.tasks.StackTasks`. A `generate` task sends `2..20000` down a
chain of `Channel`s of capacity 16. `main` reads the chain's far end: each number that arrives is a
prime, and for it `main` forks a `filter` task that drops its multiples and extends the chain, so
the 2262 filters are forked as their primes are found. Every task parks on its own task stack, so
the process runs on as many OS threads as `BLOOD_THREADS` says. It exits 0 when the sieve finds
2262 primes. The design is in [Stackful tasks](../../docs/features/stackful-tasks.md).

Build it with a compiler built from this branch, with and without stack bounds:

```sh
blood build bench.stack_tasks.main -o /tmp/sieve-fixed                        # 256 KiB stacks
BLOOD_STACK_BOUNDS=report blood build bench.stack_tasks.main -o /tmp/sieve    # sized by bound
```

`BLOOD_STACK_BOUNDS` compiles every object again, so that build takes minutes. The report gives
each job's bound and its chain. To go back to fixed stacks after a sized build, build with
`BLOOD_QUERY_V2_COLD=1`: an unchanged program is not linked again.

```sh
BLOOD_THREADS=2 /usr/bin/time -f '%e s, %M KB' /tmp/sieve
BLOOD_THREADS=1 /tmp/sieve & sleep 1; grep -E 'VmSize|Threads' /proc/$!/status; wait
```

Watch the wall time, the thread count (the width) and the virtual size: a sized stack maps
24 KiB plus a guard page, a fixed one 264 KiB. The resident set is the same either way, since a
stack's pages are touched only as deep as its task runs.

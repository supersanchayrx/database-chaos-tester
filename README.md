# Database Chaos Tester

A Go tool that breaks databases on purpose and checks whether they kept their promises. It runs concurrent clients against a database in Docker, kills, pauses and partitions it while they work, records every request and reply, then checks that history for writes that were acknowledged and lost, or reads that returned stale data.

**Status:** design stage. No results are claimed until they are measured.

## Why build it

A database that says "OK" to a write has made a promise. Unit tests rarely check that promise under failure, because the interesting cases need concurrency and a fault at the same moment. [Jepsen](https://jepsen.io) made this style of testing well known. This is a small version built to understand how it works from the inside: fault injection, history recording and the consistency checker.

## Design

| Part | What it does | Key decisions |
|---|---|---|
| Cluster control | Starts the target in Docker and applies process faults | `SIGKILL`, pause/unpause, restart, network disconnect |
| Fault proxy | A TCP proxy between clients and the database, and between replicas | Added latency, dropped connections, one-way partitions |
| Workload | Concurrent clients, one goroutine each, one request in flight per client | Reads and writes on a small set of keys, every written value unique, compare-and-set where the target supports it |
| History | Every call and reply with a monotonic timestamp | A timeout is recorded as *unknown*, never as *failed*: the write may still have happened |
| Checker | Decides whether some legal order of operations explains the history (linearizability) | Wing & Gong search with Lowe's memoisation, one search per key to keep it tractable |
| Seeds | One seed fixes the workload and the fault schedule | Re-runs the same schedule. It does not reproduce exact timing inside the database |
| Report | A timeline of the smallest failing window | Shows which client saw what, and which fault was active |

## Targets

| Target | Expectation |
|---|---|
| A deliberately broken key-value store | Must be caught. This tests the tester |
| [redis-from-scratch](https://github.com/supersanchayrx/redis-from-scratch) | No acknowledged write lost to a process kill |
| Redis, single node with AOF | Same |
| Redis, primary and replica, replica promoted after a kill | Can lose acknowledged writes, because replication is asynchronous by default |
| Postgres with an asynchronous standby | Reads from the standby can be stale |

## Limits

- A process kill does not lose the operating system's page cache, so this does not test `fsync` honesty. That needs simulated power loss, which is out of scope for the first version.
- Passing a run is not proof of correctness. It means no violation was found in that history.
- Checking linearizability is NP-complete in general, so histories are kept short and split by key.

## Testing

- Checker: hand-written legal and illegal histories, plus random histories cross-checked against [Porcupine](https://github.com/anishathalye/porcupine)
- Proxy: each fault verified against a plain echo server
- The whole tool under `go test -race`
- End to end: the broken store must fail and the single-node targets must pass, in CI

## Roadmap

- [x] Scope, design and test plan
- [ ] Workload clients and history recording against one Redis container
- [ ] Linearizability checker for a single register, with hand-written histories
- [ ] Per-key partitioning and cross-checks against Porcupine
- [ ] Process faults: kill, pause, restart
- [ ] Broken key-value store that the tool must catch
- [ ] TCP fault proxy: latency, drops, one-way partitions
- [ ] Redis failover and Postgres standby scenarios
- [ ] Failure timeline report
- [ ] `RESULTS.md` with measured runs and what each failure turned out to be

## Requirements

- Go 1.26
- Docker

## References

- M. Herlihy and J. Wing, *Linearizability: A Correctness Condition for Concurrent Objects* (1990)
- J. Wing and C. Gong, *Testing and Verifying Concurrent Objects* (1993)
- G. Lowe, *Testing for Linearizability* (2017)
- A. Horn and D. Kroening, *Faster Linearizability Checking via P-compositionality* (2015)

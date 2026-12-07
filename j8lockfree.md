# j8lockfree

## Introduction

j8's hand-written lock-free building blocks (`no_std` + `alloc`), shared by [[j8framework]], [[j8taskqueue]] and [[j8executor]].

| Type | What it is |
|---|---|
| `Fifo` | MPMC FIFO queue (monotonic positions, segmented slot table) |
| `SegVec` | append-only segmented vector: stable indices, concurrent reads |
| `PushList` | push-only Treiber stack: take all, or seal (later pushes are handed back) |
| `Stock` | read-only array when exclusive, claimed in batches by an atomic cursor when shared |
| `Deque` | Chase–Lev work-stealing deque (`Owner` pushes / pops, others steal) |
| `OnceBox` | a value published once (racing initializers compute, the winner stays) |
| `AtomicRefCell` | a cross-thread `RefCell`: a conflict is an error, never a wait |

## Architecture

One file per structure (`fifo.rs`, `segvec.rs`, `pushlist.rs`, `stock.rs`, `deque.rs`, `once.rs`, `refcell.rs`, …) plus shared pieces (`segments.rs`, `chain.rs`, `prefix.rs`, `oneshot.rs`).

The common rule: **while shared, memory only grows** (new segments, old buffers kept); freeing waits for exclusive access (`&mut` or drop). Hence no hazard pointers, no epochs, no ABA.

| User | Uses |
|---|---|
| j8taskqueue | `Fifo` (ready queue), `PushList` (successor lists) |
| event loops | message queues, work stealing |
| j8framework / executor | host-object cells, inline caches, load tables |

## Extending

- **A new structure** goes here, in its own file, `no_std`. Follow the grow-while-shared / free-when-exclusive rule; if a design needs reclamation while shared, rethink the design.
- Source files carry no comments: explain the design and memory orderings in the commit message and this crate's README.
- Unit tests pin only certain facts; run one at a time under a timeout (see [[Testing]]).
- ⛔ crossbeam, ⛔ locks.

## Design philosophy

- **Lock-free throughout, by hand.** The heap and the scheduler never block; owning the code means owning its guarantees.
- **Use the natural exclusive moments.** Event loops and task graphs always have points where nobody else touches the structure — tidy up there instead of paying for safe memory reclamation.
- **Errors, not waits.** `AtomicRefCell` reports a conflict; nothing in j8 spins on a lock.

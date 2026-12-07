# j8taskqueue

## Introduction

A lock-free dataflow task queue (`no_std` + `alloc`, depends only on [[j8lockfree]]). Every j8 event loop is one `Queue`. Tasks run in parallel on the host's thread pool as soon as their dependencies finish, or on the calling thread.

## Architecture

| Name | Role |
|---|---|
| `ITask<'a>` | a task: `recursable()`, `depend()` (task ids that must finish first), `exec(poll, quota) -> Flow` |
| `Flow` | `Done`, `Again` (run me again), `Yield` (quota spent, requeue) |
| `ITaskPoll` / `TaskQueue` | `add` a task ⇒ `TaskId`; `run` the loop on a `Pool` |
| `Queue` | the queue without threads, kept by the host: `run` on the calling thread or `run_on` a pool |
| `TaskId` | `family()` (union-find root), `cancel()` (cancels the whole family) |
| `Quota` | a bytecode quota; the executor `spend`s one per instruction; each `run` also has a total budget (`Stop::Budget`) |
| `Pool` | the host's thread pool (`j8framework::Pool` is this one) |

Inside: atomic dependency counts, sealable `PushList` successor lists, a segmented MPMC `Fifo` ready queue.

## Extending

- **A new kind of work**: implement `ITask`:

  ```rust
  struct Job<'a> { deps: [TaskId<'a>; 1], data: &'a Data }
  impl<'a> ITask<'a> for Job<'a> {
      fn recursable(&self) -> bool { false }
      fn depend(&self) -> &[TaskId<'a>] { &self.deps }
      fn exec(&mut self, _poll: &mut dyn ITaskPoll<'a>, quota: &mut Quota) -> Flow { …; Flow::Done }
  }
  ```

  Return `Flow::Yield` when the quota runs out instead of blocking.
- Dependencies may only name tasks already added (no cycles by construction).
- Tasks borrow for `'a` and only need `Send` — don't add `'static` bounds.
- Changing the scheduler itself: keep it lock-free and use structures from [[j8lockfree]]; no crossbeam, no mutexes.

## Design philosophy

- **Dataflow, no barriers.** A task is ready the moment its inputs are; nothing waits for unrelated work.
- **No spinning.** A thread that finds nothing leaves; whoever makes work ready runs it.
- **Fair by quota.** Quotas count bytecodes, so a long script yields and cannot starve other loops.
- **Borrow, don't `'static`.** Tasks live in the caller's lifetime.

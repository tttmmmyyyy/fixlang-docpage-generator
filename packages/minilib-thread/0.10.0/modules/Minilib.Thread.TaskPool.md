# Minilib.Thread.TaskPool

Defined in minilib-thread@0.10.0

A task pool that can be used parallel computation.

A task pool creates IOTasks and starts them.
Each task waits for request until shutdown.
When the task receives the request, it performs the request as a computation.
When the task pool is shutdown, all tasks are stopped.
Computations are never performed after shutdown.

## Examples

```fix
import Minilib.Thread.Future;
import Minilib.Monad.IO;
import Minilib.Common.TimeEx;
do {
  let pool = *TaskPool::make(4);
  let futures = *Iterator::range(0, 10).map(|i|
      Future::make(pool, do {
          // performs some IO operation...
          sleep(0.1 * ((i * 7) % 10).f64).try(undefined);;
          println("i="+i.to_string);;
          pure $ i * 2
      })
  ).collect_m;
  let total = *futures.to_iter.fold_m(
      0, |future, sum| pure $ sum + *future.get
  );
  assert_eq(|_|"", 45 * 2, total).lift
}.try(undefined)
```

## Values

### namespace Minilib.Thread.TaskPool

#### cancel_all_pendings_futures

Type: `[m : Minilib.Monad.IO::MonadIO] Minilib.Thread.TaskPool::TaskPool -> m ()`

Cancel all pending futures and clears the queue.

#### is_shutdown

Type: `[m : Minilib.Monad.IO::MonadIO] Minilib.Thread.TaskPool::TaskPool -> m Std::Bool`

Checks whether the taskpool has been shutdown.

#### make

Type: `[m : Minilib.Monad.IO::MonadIO] Std::I64 -> m Minilib.Thread.TaskPool::TaskPool`

`TaskPool::make(task_count)` creates a TaskPool.

#### register_future

Type: `[m : Minilib.Monad.IO::MonadIOFail] Minilib.Thread.Future::FutureToken -> Minilib.Thread.TaskPool::TaskPool -> m ()`

Register a future.
It sends a future token to the channel.

#### shutdown

Type: `[m : Minilib.Monad.IO::MonadIO] Minilib.Thread.TaskPool::TaskPool -> m Minilib.Thread.TaskPool::TaskPool`

Shutdowns a taskpool.

## Types and aliases

### namespace Minilib.Thread.TaskPool

#### TaskPool

Defined as: `type TaskPool = box struct { ...fields... }`

A task pool that manages a collection of IOTasks.

##### field `chan`

Type: `Minilib.Thread.Channel::Channel Minilib.Thread.Future::FutureToken`

##### field `tasks`

Type: `Std::Array (AsyncTask::AsyncIOTask::IOTask ())`

## Traits and aliases

## Trait implementations
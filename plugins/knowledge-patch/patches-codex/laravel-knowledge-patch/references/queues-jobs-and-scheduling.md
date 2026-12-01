# Queues, Jobs, and Scheduling

## Queue contracts and routing

### Bus dispatcher contract

(`13.0-upgrade`)

Custom implementations of `Illuminate\Contracts\Bus\Dispatcher` must add `dispatchAfterResponse($command, $handler = null)`.

### Queue metrics contract

(`13.0-upgrade`)

Custom implementations of `Illuminate\Contracts\Queue\Queue` must provide `pendingSize`, `delayedSize`, `reservedSize`, and `creationTimeOfOldestPendingJob`.

### Queue monitor contract

(`laravel-13-framework-changelog-part-002`)

Custom implementations of `Illuminate\Contracts\Queue\Monitor` must provide `starting()` to register worker-start callbacks.

### Queue routing by class, positional names, and enums

(`13.0.0`)

Set a default connection and queue centrally with `Queue::route(ProcessPodcast::class, connection: 'redis', queue: 'podcasts')`.

(`2026-04`)

`Queue::route(GenerateReport::class, 'reports')` sets the queue name and leaves the connection selection alone.

(`2026-06`)

Use an enum case in a queue route, for example `Queue::route(GenerateReport::class, queue: QueueName::Reports)`.

### Enum queue names for event listeners

(`2025-05`)

A queued listener can select its queue with an enum case. For example, return a string-backed `QueueName::Emails` case from the listener's `viaQueue()` method.

### Background queue dispatch and configuration

(`2025-11`)

Dispatch a job with `ProcessReport::dispatch($report)->onConnection('background')` to run it in a separate PHP process after the HTTP response is sent.

(`2026-10-laravel-framework-release-notes`)

In 13.36, the framework's default queue config includes a `background` connection. Check for the entry in `connections` if the application maintains its own queue config.

### Redis Cluster for queues and concurrency limits

(`2026-04`)

Redis-backed queues and `ConcurrencyLimiter` now support Redis Cluster connections.

## Dispatch, attributes, and chains

### Adding several jobs to a chain

(`2025-05`)

From a job already in a chain, pass an array of job instances to `appendToChain()` or `prependToChain()`. For example, `$this->appendToChain([new RebuildIndex, new NotifyOwner])` adds both jobs in that order.

### Conditional after-response dispatch

(`2025-12`)

Pass a boolean to `afterResponse()` to choose whether dispatch waits until the HTTP response is sent. For example, `ProcessReport::dispatch($report)->afterResponse($defer)` uses normal dispatch when `$defer` is `false`.

### Queue job attributes, backoff, and retry windows

(`13.0.0`)

Declare queue worker settings on a job class with attributes such as `#[Tries(3)]` and `#[Timeout(120)]`. The available attributes also include `#[Backoff]` and `#[FailOnTimeout]`.

(`laravel-13-framework-changelog-part-001`)

Starting in 13.2, pass successive retry delays as separate arguments to the queue attribute, for example `#[\Illuminate\Queue\Attributes\Backoff(10, 30, 60)]`.

(`2026-11-laravel-framework-release-notes`)

In 13.43, the `#[RetryFor]` queue attribute sets how long a job stays eligible for retries.

### Delay attributes and batched or bulk dispatch

(`2026-04`)

Use `#[Delay(30)]` from `Illuminate\Queue\Attributes` to set a 30-second delay on a queued job, queued notification, or queued mailable.

(`2026-07`)

Starting in 13.22, `Bus::batch()` and `Bus::bulk()` honor a job's `#[Delay]` attribute when dispatching it.

### Queue attribute inheritance and precedence

(`2026-04`)

An explicit `onQueue()` setting takes precedence over the queue declared on the job class by an attribute.

(`2026-06`)

Queue attributes can be declared on traits used by jobs. A child job's explicit queue properties take precedence over inherited attributes.

### Job preparation before dispatch

(`2026-05`)

Implement `PreparesForDispatch` on a job that needs to run preparation code before dispatch.

### Conditional dispatch configuration

(`2026-05`)

`PendingDispatch` supports `when()` and `unless()` for configuring a job before it is dispatched. For example, `SendReceipt::dispatch($order)->when($priority, fn ($dispatch) => $dispatch->onQueue('priority'))` selects the priority queue only when the condition is true.

### Bulk job dispatch

(`2026-06`)

Use `Bus::bulk([new GenerateReport, new RefreshDashboard])` to enqueue several job instances in one call.

### Naming queued closures

(`laravel-12.0.0-framework-changelog-12-part-002`)

Starting in 12.13, give a queued closure a name so it is easier to identify in queue output. For example, `dispatch(function () { logger('Import complete'); })->name('Log import completion');` assigns a display name to the job.

### After-commit bulk pushes to database queues

(`laravel-13-framework-changelog-part-001`)

Starting in 13.25, bulk pushes to the database queue honor after-commit dispatch. Jobs configured for after-commit dispatch wait for the surrounding transaction to commit.

## Job middleware, retries, and missing models

### Retry delay for rate-limited jobs

(`2025-05`)

Use `(new RateLimited('imports'))->releaseAfter(30)` in a job's middleware to release a rate-limited job back to the queue with a 30-second delay.

### Exception throttling, deletion, and failure callbacks

(`2025-05`)

Configure `ThrottlesExceptions` with `->deleteWhen(fn (\Throwable $e) => $e instanceof InvalidImport)` to remove a queued job when it throws an exception matching the predicate.

(`2025-07`)

On `ThrottlesExceptions`, `when()` and `report()` callbacks receive the rate limiter as a second argument after the exception. Use `(new ThrottlesExceptions(5, 60))->failWhen(fn (\Throwable $e) => $e instanceof InvalidArgumentException)` to fail a job immediately for a matching exception.

### Failing jobs on selected exceptions

(`2025-06`)

Add `new \Illuminate\Queue\Middleware\FailOnException([InvalidArgumentException::class])` to a queued job's `middleware()` array to fail the job immediately when it throws a matching exception.

### Dynamic retries for queued listeners

(`2025-09`)

Define `tries()` on a queued listener to calculate its attempt limit. For example, `public function tries(): int { return (int) config('orders.listener_tries', 3); }` reads the limit from application config.

### Redis connections for queue middleware

(`2026-02`)

Redis-based queue middleware can use a named Redis connection for its rate-limiting or throttling state.

### Dynamic missing-model handling for queued listeners

(`laravel-13-framework-changelog-part-002`)

Define `deleteWhenMissingModels()` on a queued listener to decide at runtime whether its job should be discarded when a serialized model is missing.

```php
public function deleteWhenMissingModels(): bool
{
    return (bool) config('orders.discard_missing_models');
}
```

### Debouncing jobs and queued listeners

(`2026-04`)

Use `#[DebounceFor(5)]` to set a five-second debounce window on a debounceable queued job. Child job classes can inherit the attribute.

(`laravel-13-framework-changelog-part-001`)

Laravel 13.26 extends debouncing to queued event listeners, so a listener can run once after a burst of events.

### Release queue middleware

(`2026-07`)

Laravel 13.18.1 adds `Illuminate\Queue\Middleware\Release` for returning a job to its queue from `middleware()`.

### Enum overlap keys

(`2026-07`)

Laravel 12.64 and 13.20 accept enum cases as overlap keys. For a backed enum, use `(new WithoutOverlapping(LockKey::DailyReport))->shared()` to share that key across job classes.

### Queue job access in failure hooks

(`laravel-12.0.0-framework-changelog-12-part-002`)

Starting in 12.12, Laravel attaches the underlying queue job to the command before calling its `failed()` hook. If the command uses `InteractsWithQueue`, the hook can inspect `$this->job`.

### Counting worker crashes against exception limits

(`2026-09-laravel-framework-release-notes`)

In 13.34, jobs can opt in to counting worker crashes toward their `maxExceptions` limit.

(`2026-10-laravel-framework-release-notes`)

In 13.38, `#[CountCrashesAsExceptions]` also applies to queued listeners, mailables, and notifications. Worker crashes can count against their job exception limits.

### Releasing a job with its backoff

(`2026-11-laravel-framework-release-notes`)

In 13.43, call `$this->releaseUsingBackoff()` from a job using `InteractsWithQueue` to return it to the queue using its configured backoff.

## Unique jobs and model serialization

### Unique job locks after rollback

(`2025-04`)

Rolling back a transaction releases the unique lock for a `ShouldBeUnique` job dispatched with `afterCommit()`. This allows a subsequent dispatch of the same job.

### Unique job locks when middleware ends processing

(`2025-07`)

When middleware ends processing before the handler and the job is finished, Laravel releases its `ShouldBeUniqueUntilProcessing` lock. The same unique job can then be dispatched again.

### Unique queued listeners

(`2026-02`)

Add `Illuminate\Contracts\Queue\ShouldBeUnique` to a queued listener to prevent duplicate dispatches while its uniqueness lock is held.

### Morph aliases in queued model identifiers

(`2026-02`)

Serialized model identifiers can use the model's registered morph alias. Keep aliases resolvable by the workers that restore queued models.

### Skipped unique jobs

(`laravel-13-framework-changelog-part-001`)

Listen for `UniqueJobSkipped` in 13.25 to observe dispatches skipped because another job holds the unique lock.

## Job batches

### Per-job batch failure callbacks

(`2025-09`)

Pass a callback to `allowFailures()` to handle each job failure while letting the rest of the batch continue. For example, `Bus::batch($jobs)->allowFailures(fn ($batch, $exception) => report($exception))->dispatch()` reports each failure.

### Queue settings on chained batches

(`2025-11`)

A batch nested in a job chain retains its own queue and connection settings. Set them on the batch if its jobs should go to a dedicated queue.

### Conditional jobs in batches and chains

(`2026-01`)

`Bus::batch()` and `Bus::chain()` discard falsy entries, so a job list can include a conditional entry such as `$sendReceipt ? new SendReceipt($orderId) : null`.

### Batch completion event

(`2026-01`)

Listen for `BatchFinished` to observe when a job batch is marked finished.

### Batch cancellation events

(`2026-02`)

The Laravel 12.51.0 changelog lists a batch cancellation event under the name `BatchCancelled`.

(`13.0.0`)

On Laravel 13, listen for `BatchCanceled` to react when a job batch is cancelled. The event can carry the exception that caused the cancellation.

(`2026-09-laravel-framework-release-notes`)

Laravel 13.33.0 passes a fresh batch to `BatchCanceled` and `BatchFinished`.

### Batch start event

(`2026-04`)

Listen for `BatchStarted` to observe when a job batch starts.

### Finished job batches

(`2026-06`)

`Batchable::batching()` returns `false` after the batch finishes.

### Missing models in batched jobs

(`2026-11-laravel-framework-release-notes`)

In 13.40, Laravel records a batch job failure when the job fails because a serialized model is missing.

## Queue drivers and credentials

### Beanstalkd client compatibility

(`2025-04`)

The Beanstalkd queue driver supports version 7 of `pda/pheanstalk`.

### SQS fair queues and job-defined message groups

(`2025-09`)

Set a message group on jobs sent to a standard SQS queue so SQS can limit the impact of one tenant's backlog on other tenants. For example, `ImportOrders::dispatch($tenantId)->onConnection('sqs')->onQueue('imports')->onGroup((string) $tenantId)` groups messages by tenant.

(`2025-10`)

Define a `messageGroup()` method on a job to compute its SQS message group for a FIFO or standard fair queue.

```php
public function messageGroup(): string
{
    return (string) $this->tenantId;
}
```

### Queue failover exceptions

(`2025-10`)

On a `failover` queue connection, Laravel tries the configured connections in order when dispatch fails. A listener for `Illuminate\Queue\Events\QueueFailedOver` can inspect the triggering exception on the event's `$exception` property.

### Wider database queue attempt counters

(`2026-04`)

New database queue migrations use a small integer for `jobs.attempts`. Widen the column in an existing database if jobs need a higher attempt count.

### SQS named credential providers and shared credential cache

(`2026-04`)

SQS queue connections can select a named credential provider starting in Laravel 12.57 and 13.6.

(`laravel-13-framework-changelog-part-001`)

Starting in 13.27, SQS queue connections can share cached credentials across processes, so several workers can reuse the same cached credentials.

### Managed queue setup, metrics, request IDs, and polling

(`2026-05`)

Version 12.59 backports managed queues, and 12.60 and 13.11 add dedicated managed queues. Managed workers disable pausing, and 12.60.2 and 13.11.2 initialize managed queues before service providers boot.

(`2026-05`)

Version 13.9 supports configuration caching with managed queues and honors `after_commit` when recording their metrics.

(`2026-05`)

Managed queue request IDs appear in logs. Update request correlation tooling to read `Cloud-Request-ID` starting in 12.60.1 and 13.11.1.

(`2026-05`)

Versions 12.61 and 13.12 throw `ManagedQueueNotFoundException` when a managed queue is missing.

(`laravel-12.0.0-framework-changelog-12-part-001`)

Managed queue workers fetch jobs through the cloud agent starting in 12.63. Starting in 12.66, cloud-agent requests are isolated from the application's global HTTP client configuration.

### SQS payload overflow

(`2026-05`)

Configure a filesystem disk to store job payloads that exceed the SQS message size limit. `queue:clear` can also flush the overflow store.

## Worker controls and diagnostics

### Queue worker memory limits and exit status

(`12.0.0`)

`php artisan queue:work --memory=0` disables the worker’s memory-limit check.

(`2025-09`)

Set `\Illuminate\Queue\Worker::$memoryExceededExitCode = 75;` during bootstrap to use status 75 when the worker exits for exceeding its memory limit. A process supervisor can use that status in its restart policy.

(`2026-10-laravel-framework-release-notes`)

In 13.35, `queue:work --memory` accepts percentages as well as an absolute limit. For example, run `php artisan queue:work --memory=75%`.

### Verbose queue worker output

(`2025-07`)

Run `php artisan queue:work --verbose` to include each job's queue and connection names in the worker output.

### Queue pause controls and enum queue names

(`2025-11`)

Run `php artisan queue:pause redis:emails` to stop workers from taking new jobs from the named queue. Run `php artisan queue:continue redis:emails` to resume it. A pause can also have a duration in seconds.

(`laravel-13-framework-changelog-part-001`)

Laravel 13.25 adds a global pause switch for queues. Use it to stop workers from taking new jobs across queues.

(`2026-09-laravel-framework-release-notes`)

Queue pause and resume methods accept enum queue names in 13.32. In 13.34, the same queue name can be used to check pause status, for example `Queue::isPaused(QueueName::Emails)`.

### Queue worker interruption polling

(`2025-12`)

Call `Queue::withoutInterruptionPolling()` in a service provider's `boot()` method to stop workers from polling the cache for restart and pause signals. Set `\Illuminate\Queue\Worker::$restartable` or `\Illuminate\Queue\Worker::$pausable` to `false` to disable only the corresponding check.

### Worker timeout exits and lost-connection behavior

(`2026-05`)

Version 13.9 lets you override the worker's timeout exit code for process supervision. Version 13.12 lets workers opt out of restarting when they lose a connection.

(`2026-09-laravel-framework-release-notes`)

In 13.33, workers can opt out of being killed when a job times out. The timeout-specific worker exit code is also reachable in 13.33 and 12.69.3, so a process supervisor can use it in its restart policy.

### Queue inspection details

(`2026-06`)

`InspectedJob` includes the job payload starting in 13.13 and the queue name starting in 13.14.

### Clearing several queues

(`2026-07`)

Starting in 13.22, `php artisan queue:clear` can clear multiple queues on the selected connection in one invocation.

### Resetting sticky database state between jobs

(`2026-10-laravel-framework-release-notes`)

In 13.36, queue workers can opt in to clearing sticky database connection state between jobs. This lets the next job start with normal read routing even after the previous job wrote to the database.

### Queue worker JSON event fields

(`2026-10-laravel-framework-release-notes`)

In 13.36, the `queue:work --json` pause and resume records include `connection`. Stop records include both `connection` and `queue`.

## Worker and job events

### Queue worker startup events

(`2025-06`)

Listen for `Illuminate\Queue\Events\WorkerStarting` to run code when a queue worker daemon starts.

### Queue lifecycle events

(`2026-01`)

Queue pauses and resumes emit events, and the sync queue now emits `JobAttempted`. Listeners for `JobPopping` receive the queue name, and listeners for `JobReleasedAfterException` receive the backoff delay.

### Job attempt exceptions and durations

(`13.0-upgrade`)

Read `Illuminate\Queue\Events\JobAttempted::$exception` for the exception object or `null`. Replace reads of `$exceptionOccurred` with `$event->exception !== null` when you need the boolean.

(`2026-10-laravel-framework-release-notes`)

In 13.39, read `$event->duration` from `JobAttempted` to measure a job attempt. The sync queue supplies the duration too.

### Busy queue event connection name

(`13.0-upgrade`)

Laravel renamed `Illuminate\Queue\Events\QueueBusy::$connection` to `$connectionName`. Update listeners to read `$event->connectionName`.

### Worker stop reasons, metrics, and context

(`13.0.0`)

The `WorkerStopping` event carries a reason so listeners can distinguish why a queue worker stopped.

(`2026-06`)

`WorkerStopping` exposes the number of jobs processed and `lastJobProcessedAt`. The timestamp is `null` when the worker processed zero jobs.

(`2026-07`)

In 13.20, `WorkerStopping` includes memory usage for workers at shutdown.

(`laravel-13-framework-changelog-part-001`)

`php artisan queue:work` reports the stop reason starting in 13.30.0. In 13.30.1, `WorkerStopping` also carries the connection and queue so listeners can identify which worker stopped.

### Worker and job interruptions

(`2026-04`)

Listen for `WorkerInterrupted` to observe worker interruptions. Jobs can also react to signals received by the worker.

(`2026-09-laravel-framework-release-notes`)

Listen for `JobInterrupted` in 13.31 to observe interruptions at the job level.

### Queue worker events

(`2026-05`)

Listen for `WorkerPausing`, `WorkerResuming`, and `WorkerIdle` to observe worker state. `WorkerPausing`, `WorkerResuming`, `WorkerInterrupted`, and `Looping` now carry `WorkerOptions`.

### Exceptions when a job is released

(`2026-07`)

In 13.22, `JobReleasedAfterException` carries the exception that caused the job to be released, so event listeners can inspect the cause.

### Queue job release events

(`laravel-13-framework-changelog-part-001`)

Starting in 13.26, listen for `JobReleased` to observe jobs the worker returns to the queue. This gives listeners a release event for jobs that explicitly release themselves.

### Job timeout events and callbacks

(`laravel-13-framework-changelog-part-001`)

In 13.25, `JobTimedOut` includes the timeout value, which listeners can include in monitoring or failure reports.

(`2026-09-laravel-framework-release-notes`)

In 13.34, a job can receive a callback when the worker is about to handle its timeout.

### Job processing duration

(`2026-09-laravel-framework-release-notes`)

In 13.34, `JobProcessed` carries the job's processing duration, so listeners can record timing from the event.

### Slow queue job callbacks

(`2026-11-laravel-framework-release-notes`)

In 13.40, use `Queue::whenJobRunsLongerThan()` to register a callback for jobs whose runtime exceeds a threshold.

## Queue metrics and failed jobs

### Queue size by state and across queues

(`2025-06`)

`Queue::size('imports')` reports the total queue size. Use `Queue::pendingSize('imports')`, `Queue::delayedSize('imports')`, or `Queue::reservedSize('imports')` to inspect individual job states on drivers that expose those counts.

(`2026-09-laravel-framework-release-notes`)

In 13.31, `totalSize()` reports the size across queues. The Cloud queue driver also exposes aggregate counts by job state starting in 13.30.

### Oldest pending jobs in queue monitoring

(`2026-03-laravel-12`)

`php artisan queue:monitor` includes the oldest pending job in its output so you can spot queues with work that has been waiting.

### Failed-job JSON output and queue filtering

(`2026-05`)

In 13.10, `php artisan queue:failed` can emit JSON for scripts that consume the failed-job listing.

(`2026-10-laravel-framework-release-notes`)

In 13.37, run `php artisan queue:failed --queue=emails` to list failed jobs for the `emails` queue.

### Flushing failed jobs from a single queue

(`2026-09-laravel-framework-release-notes`)

In 13.34, run `php artisan queue:flush --queue=emails` to delete failed jobs for the `emails` queue.

### Forgetting several failed jobs

(`2026-10-laravel-framework-release-notes`)

In 13.37, `queue:forget` accepts several failed-job IDs in one invocation. For example, run `php artisan queue:forget 123 124` on a failed-job store that uses numeric IDs.

## Schedule registration and configuration

### Scheduled output email default

(`12.0.0`)

Scheduled commands now email output only when they produce it. Use `->emailOutputTo('ops@example.com', false)` on the scheduled event to send mail even when the output is empty.

### Seconds in daily schedules

(`2025-07`)

`dailyAt('09:30:45')` schedules the task at 09:30. `dailyAt()` uses the hour and minute and ignores the seconds component.

### Quiet scheduler workers

(`2025-09`)

Run `php artisan schedule:work --whisper` to suppress the output from its `schedule:run` child processes.

### Enum cache stores for the scheduler

(`2025-10`)

Pass a string-backed enum case to `Schedule::useCache(CacheStore::Redis)` to use the cache store named by its backing value for scheduler mutexes.

### Scheduling on days of the month

(`2025-11`)

Use `daysOfMonth()` to schedule one task on several dates. For example, `Schedule::command('reports:send')->dailyAt('09:00')->daysOfMonth([1, 15])` runs at 09:00 on the first and fifteenth.

### Context propagation to scheduled tasks

(`2025-11`)

Scheduled tasks inherit the scheduler's Laravel Context. For example, a scheduled command can read a correlation ID set with `Context::add()` before the task is launched.

### Scheduling macros on groups

(`2026-02`)

A macro registered on `Illuminate\Console\Scheduling\Event` can be applied to a schedule group to share the macro's configuration across its tasks.

### Deferred schedule registration

(`13.0-upgrade`)

`ApplicationBuilder::withScheduling()` runs its registration callback when `Schedule` is resolved. Move work that must happen during bootstrap outside that callback.

### Termination signals for scheduled groups

(`2026-04`)

Set `releaseOnTerminationSignals()` on a schedule group to apply the setting to its tasks.

### Schedule group callbacks

(`2026-05`)

Register lifecycle or output callbacks on a schedule group to apply them to its tasks. In 13.12, type-hint `Illuminate\Console\Scheduling\Event` to receive the scheduled task in a callback.

```php
use Illuminate\Console\Scheduling\Event;
use Illuminate\Support\Facades\Schedule;

Schedule::daily()
    ->before(fn (Event $task) => logger()->info($task->getSummaryForDisplay()))
    ->group(function () {
        Schedule::command('reports:send');
    });
```

### Scheduler timezone and time windows

(`2026-06`)

`between()` and `unlessBetween()` use the task timezone regardless of call order. For example, `->between('08:00', '17:00')->timezone('Europe/Helsinki')` applies the window in Helsinki time.

### Single-server scheduler defaults and listings

(`2026-10-laravel-framework-release-notes`)

In 13.35, call `Schedule::alwaysOnOneServer()` to make single-server execution the scheduler default. The `schedule:list --json` output includes each task's `onOneServer` setting.

## Schedule controls, listings, and events

### Scheduled command failures and runtime

(`2025-06`)

A foreground scheduled command that exits with a nonzero status now dispatches `Illuminate\Console\Events\ScheduledTaskFailed`. Listeners can observe failed exit codes through the same event they use for thrown exceptions.

(`2026-10-laravel-framework-release-notes`)

In 13.37, `ScheduledTaskFailed` includes the task's runtime, so event listeners can report how long the task ran before it failed.

### Schedule JSON metadata

(`2025-11`)

`php artisan schedule:list --json` includes the environments configured on each scheduled task, so tooling can read the restrictions set with `environments()`.

(`2026-11-laravel-framework-release-notes`)

In 12.72 and 13.43, `php artisan schedule:list --json` reports each task's own cron expression and timezone. Consumers can use those fields to interpret tasks with different schedules or timezones.

### Pausing scheduled tasks

(`13.0.0`)

Run `php artisan schedule:pause` to suspend scheduled task execution and `php artisan schedule:resume` to restore it. Both commands dispatch an event for the corresponding change.

### Schedule listing environment filter

(`2026-05`)

`schedule:list` can filter by environment so you can inspect environment-specific schedules.

### Scheduler polling and interruption

(`2026-06`)

The scheduler can opt out of polling the cache for pause and interruption signals. `php artisan schedule:pause` returns an error when pausing is disabled.

(`2026-10-laravel-framework-release-notes`)

In 13.35, the scheduler can observe `schedule:interrupt` while a long-running scheduled command is active. In 13.39, `php artisan schedule:interrupt` returns a failure status when interruption polling is disabled.

### Slow scheduled task callbacks

(`2026-11-laravel-framework-release-notes`)

In 13.40, use `Schedule::whenTaskRunsLongerThan()` to register a callback for scheduled tasks whose runtime exceeds a threshold.

### Skip events for single-server tasks

(`2026-11-laravel-framework-release-notes`)

In 13.40, the scheduler dispatches `ScheduledTaskSkipped` when a task configured with `onOneServer()` already ran on another server.

### Scheduled task output on Laravel Cloud

(`2026-11-laravel-framework-release-notes`)

In 12.74, scheduled task output is sent to the Laravel Cloud log socket.

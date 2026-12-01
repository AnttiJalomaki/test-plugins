# Queues, Concurrency, Scheduling, and Processes

## Adding several jobs to a chain

Source: `2025-05`.

From a job already in a chain, pass an array of job instances to `appendToChain()` or `prependToChain()`. For example, `$this->appendToChain([new RebuildIndex, new NotifyOwner])` adds both jobs in that order.

## After-response dispatch in tests

Source: `laravel-12.0.0-framework-changelog-12-part-002`.

In 12.11, call `Bus::withoutDispatchingAfterResponses()` before exercising code that calls `dispatchAfterResponse()`. The jobs run synchronously, so the test can assert their effects immediately.

Source: `2026-10-laravel-framework-release-notes`.

In 13.39, `Bus::withoutDispatchingAfterResponses()` is also available after `Bus::fake()` has been installed.

## Asserting jobs in a fake batch

Source: `2026-02`.

Pass the expected jobs directly to `Bus::assertBatched([ImportCustomers::class, ImportOrders::class])`. In a callback assertion, `PendingBatchFake::assertJobs()` can check the jobs in the matched batch.

## Background queue connection and configuration

Source: `2025-11`.

Dispatch a job with `ProcessReport::dispatch($report)->onConnection('background')` to run it in a separate PHP process after the HTTP response is sent.

Source: `2026-10-laravel-framework-release-notes`.

In 13.36, the framework's default queue config includes a `background` connection. Check for the entry in `connections` if the application maintains its own queue config.

## Batch cancellation event

The Laravel 12.51.0 changelog lists a batch cancellation event under the name `BatchCancelled` (`2026-02`).

On Laravel 13, listen for `BatchCanceled` to react when a job batch is cancelled. Starting in 13.0.0, the event can carry the exception that caused the cancellation (`13.0.0`).

Laravel 13.33.0 passes a fresh batch to `BatchCanceled` and `BatchFinished` (`2026-09-laravel-framework-release-notes`).

## Batch completion event

Source: `2026-01`.

Listen for `BatchFinished` to observe when a job batch is marked finished.

## Batch start event

Source: `2026-04`.

Listen for `BatchStarted` to observe when a job batch starts.

## Batchable job generation

Source: `2025-06`.

Run `php artisan make:job ImportOrders --batch` to generate a queued job that already uses the `Illuminate\Bus\Batchable` trait.

## Bulk dispatch and database after-commit behavior

Source: `2026-06`.

Use `Bus::bulk([new GenerateReport, new RefreshDashboard])` to enqueue several job instances in one call.

Source: `laravel-13-framework-changelog-part-001`.

Starting in 13.25, bulk pushes to the database queue honor after-commit dispatch. Jobs configured for after-commit dispatch wait for the surrounding transaction to commit.

## Bus dispatch assertions

Source: `13.0.0`.

After `Bus::fake()`, `Bus::assertNothingDispatched()` also checks synchronous and after-response dispatches.

## Busy queue event connection name

Source: `13.0-upgrade`.

Laravel renamed `Illuminate\Queue\Events\QueueBusy::$connection` to `$connectionName`. Update listeners to read `$event->connectionName`.

## Cache-backed concurrency limits

Source: `2026-02`.

`Cache::funnel()` limits how many workers can run an operation simultaneously through any cache driver. For example, `Cache::funnel('reports')->limit(3)->then($generateReport, $onBusy)` allows three concurrent executions for that key.

## Callback-scoped queue fakes

Source: `2025-07`.

Use `Queue::fakeFor($callback, [ImportOrders::class])` to fake only the listed jobs inside the callback, or use `Queue::fakeExceptFor()` to let the listed jobs dispatch normally. Make assertions inside the callback. Laravel restores the original queue manager afterward, including when the callback throws.

## Carbon interval process timeouts

Source: `laravel-13-framework-changelog-part-002`.

Pass a `CarbonInterval` to set a process timeout, for example `Process::timeout(\Carbon\CarbonInterval::minutes(2))->run('php -v')`.

## Clearing several queues

Source: `2026-07`.

Starting in 13.22, `php artisan queue:clear` can clear multiple queues on the selected connection in one invocation.

## Concurrency task results and timeouts

Source: `12.0-upgrade`.

`Concurrency::run()` preserves the keys of an associative task array in its results.

```php
use Illuminate\Support\Facades\Concurrency;

$results = Concurrency::run(['total' => fn () => 2 + 3]);
$results['total']; // 5
```

Source: `2026-05`.

Concurrent tasks launched with `Concurrency::run()` can be given a timeout starting in 13.9.

## Conditional after-response dispatch

Source: `2025-12`.

Pass a boolean to `afterResponse()` to choose whether dispatch waits until the HTTP response is sent. For example, `ProcessReport::dispatch($report)->afterResponse($defer)` uses normal dispatch when `$defer` is `false`.

## Conditional dispatch configuration

Source: `2026-05`.

`PendingDispatch` supports `when()` and `unless()` for configuring a job before it is dispatched. For example, `SendReceipt::dispatch($order)->when($priority, fn ($dispatch) => $dispatch->onQueue('priority'))` selects the priority queue only when the condition is true.

## Conditional jobs in batches and chains

Source: `2026-01`.

`Bus::batch()` and `Bus::chain()` discard falsy entries, so a job list can include a conditional entry such as `$sendReceipt ? new SendReceipt($orderId) : null`.

## Counting worker crashes as job exceptions

Source: `2026-09-laravel-framework-release-notes`.

In 13.34, jobs can opt in to counting worker crashes toward their `maxExceptions` limit.

Source: `2026-10-laravel-framework-release-notes`.

In 13.38, `#[CountCrashesAsExceptions]` also applies to queued listeners, mailables, and notifications. Worker crashes can count against their job exception limits.

## Debouncing jobs and listeners

Source: `2026-04`.

Use `#[DebounceFor(5)]` to set a five-second debounce window on a debounceable queued job. Child job classes can inherit the attribute.

Source: `laravel-13-framework-changelog-part-001`.

Laravel 13.26 extends debouncing to queued event listeners, so a listener can run once after a burst of events.

## Deferred schedule registration

Source: `13.0-upgrade`.

`ApplicationBuilder::withScheduling()` runs its registration callback when `Schedule` is resolved. Move work that must happen during bootstrap outside that callback.

## Delay attributes and dispatch

Source: `2026-04`.

Use `#[Delay(30)]` from `Illuminate\Queue\Attributes` to set a 30-second delay on a queued job, queued notification, or queued mailable.

Source: `2026-07`.

Starting in 13.22, `Bus::batch()` and `Bus::bulk()` honor a job's `#[Delay]` attribute when dispatching it.

## Deleting jobs on selected exceptions

Source: `2025-05`.

Configure `ThrottlesExceptions` with `->deleteWhen(fn (\Throwable $e) => $e instanceof InvalidImport)` to remove a queued job when it throws an exception matching the predicate.

## Duration on attempted jobs

Source: `2026-10-laravel-framework-release-notes`.

In 13.39, read `$event->duration` from `JobAttempted` to measure a job attempt. The sync queue supplies the duration too.

## Dynamic missing-model handling for queued listeners

Source: `laravel-13-framework-changelog-part-002`.

Define `deleteWhenMissingModels()` on a queued listener to decide at runtime whether its job should be discarded when a serialized model is missing.

```php
public function deleteWhenMissingModels(): bool
{
    return (bool) config('orders.discard_missing_models');
}
```

## Dynamic retries for queued listeners

Source: `2025-09`.

Define `tries()` on a queued listener to calculate its attempt limit. For example, `public function tries(): int { return (int) config('orders.listener_tries', 3); }` reads the limit from application config.

## Enum cache stores for the scheduler

Source: `2025-10`.

Pass a string-backed enum case to `Schedule::useCache(CacheStore::Redis)` to use the cache store named by its backing value for scheduler mutexes.

## Enum overlap keys

Source: `2026-07`.

Laravel 12.64 and 13.20 accept enum cases as overlap keys. For a backed enum, use `(new WithoutOverlapping(LockKey::DailyReport))->shared()` to share that key across job classes.

## Enum queue names for event listeners

Source: `2025-05`.

A queued listener can select its queue with an enum case. For example, return a string-backed `QueueName::Emails` case from the listener's `viaQueue()` method.

## Enum queue names in tests

Source: `2026-05`.

After `Queue::fake()`, pass a backed enum case as the queue name, for example `Queue::assertPushedOn(QueueName::Emails, SendReceipt::class)`.

## Exception throttling callbacks

Source: `2025-07`.

On `ThrottlesExceptions`, `when()` and `report()` callbacks receive the rate limiter as a second argument after the exception. Use `(new ThrottlesExceptions(5, 60))->failWhen(fn (\Throwable $e) => $e instanceof InvalidArgumentException)` to fail a job immediately for a matching exception.

## Failing jobs on selected exceptions

Source: `2025-06`.

Add `new \Illuminate\Queue\Middleware\FailOnException([InvalidArgumentException::class])` to a queued job's `middleware()` array to fail the job immediately when it throws a matching exception.

## Failover event frequency

Source: `2026-01`.

`CacheFailedOver` and `QueueFailedOver` fire only on the first failure.

## Faked process starts with exit codes or exceptions

Source: `2026-10-laravel-framework-release-notes`.

In 13.39, `Process::start()` honors exit-code and exception shorthands in fake command mappings. For example, `Process::fake(['php worker.php' => 1])` configures a failing fake process for `Process::start('php worker.php')`.

## Filtering the failed-job listing

Source: `2026-10-laravel-framework-release-notes`.

In 13.37, run `php artisan queue:failed --queue=emails` to list failed jobs for the `emails` queue.

## Finished job batches

Source: `2026-06`.

`Batchable::batching()` returns `false` after the batch finishes.

## Flushing failed jobs from a single queue

Source: `2026-09-laravel-framework-release-notes`.

In 13.34, run `php artisan queue:flush --queue=emails` to delete failed jobs for the `emails` queue.

## Forgetting several failed jobs

Source: `2026-10-laravel-framework-release-notes`.

In 13.37, `queue:forget` accepts several failed-job IDs in one invocation. For example, run `php artisan queue:forget 123 124` on a failed-job store that uses numeric IDs.

## Inspecting jobs on a fake queue

Source: `2026-07`.

After `Queue::fake()`, queue inspection can include delayed jobs in 13.18.1 and reserved jobs in 13.19. In 13.22, the fake also implements `creationTimeOfOldestPendingJob()`.

## Job attempt exception payload

Source: `13.0-upgrade`.

Read `Illuminate\Queue\Events\JobAttempted::$exception` for the exception object or `null`. Replace reads of `$exceptionOccurred` with `$event->exception !== null` when you need the boolean.

## Job notification before timeout

Source: `2026-09-laravel-framework-release-notes`.

In 13.34, a job can receive a callback when the worker is about to handle its timeout.

## Job preparation before dispatch

Source: `2026-05`.

Implement `PreparesForDispatch` on a job that needs to run preparation code before dispatch.

## Job processing duration

Source: `2026-09-laravel-framework-release-notes`.

In 13.34, `JobProcessed` carries the job's processing duration, so listeners can record timing from the event.

## Job-defined SQS message groups

Source: `2025-10`.

Define a `messageGroup()` method on a job to compute its SQS message group for a FIFO or standard fair queue.

```php
public function messageGroup(): string
{
    return (string) $this->tenantId;
}
```

## JSON output for failed jobs

Source: `2026-05`.

In 13.10, `php artisan queue:failed` can emit JSON for scripts that consume the failed-job listing.

## Managed queues, metrics, and worker polling

Source: `2026-05`.

Version 12.59 backports managed queues, and 12.60 and 13.11 add dedicated managed queues. Managed workers disable pausing, and 12.60.2 and 13.11.2 initialize managed queues before service providers boot.

Source: `2026-05`.

Version 13.9 supports configuration caching with managed queues and honors `after_commit` when recording their metrics.

Source: `2026-05`.

Managed queue request IDs appear in logs. Update request correlation tooling to read `Cloud-Request-ID` starting in 12.60.1 and 13.11.1.

Source: `2026-05`.

Versions 12.61 and 13.12 throw `ManagedQueueNotFoundException` when a managed queue is missing.

Source: `laravel-12.0.0-framework-changelog-12-part-001`.

Managed queue workers fetch jobs through the cloud agent starting in 12.63. Starting in 12.66, cloud-agent requests are isolated from the application's global HTTP client configuration.

## Missing models in batched jobs

Source: `2026-11-laravel-framework-release-notes`.

In 13.40, Laravel records a batch job failure when the job fails because a serialized model is missing.

## Morph aliases in queued model identifiers

Source: `2026-02`.

Serialized model identifiers can use the model's registered morph alias. Keep aliases resolvable by the workers that restore queued models.

## Named event arguments

Source: `2026-02`.

Event dispatch and broadcast methods accept named constructor arguments. For example, use `OrderPlaced::dispatch(order: $order)` when the event constructor takes an `$order` parameter.

## Named SQS credential providers

Source: `2026-04`.

SQS queue connections can select a named credential provider starting in Laravel 12.57 and 13.6.

## Naming queued closures

Source: `laravel-12.0.0-framework-changelog-12-part-002`.

Starting in 12.13, give a queued closure a name so it is easier to identify in queue output. For example, `dispatch(function () { logger('Import complete'); })->name('Log import completion');` assigns a display name to the job.

## Per-job batch failure callbacks

Source: `2025-09`.

Pass a callback to `allowFailures()` to handle each job failure while letting the rest of the batch continue. For example, `Bus::batch($jobs)->allowFailures(fn ($batch, $exception) => report($exception))->dispatch()` reports each failure.

## Process fake assertions for command arrays

Source: `laravel-13-framework-changelog-part-001`.

Starting in 13.26, process fake assertions accept the argument-array form of a command. After `Process::fake()` and `Process::run(['php', '-v'])`, verify the call with `Process::assertRan(['php', '-v'])`.

## Queue failover exceptions

Source: `2025-10`.

On a `failover` queue connection, Laravel tries the configured connections in order when dispatch fails. A listener for `Illuminate\Queue\Events\QueueFailedOver` can inspect the triggering exception on the event's `$exception` property.

## Queue failure attributes on mailables

Source: `2026-10-laravel-framework-release-notes`.

In 13.36, a queued mailable can use `#[DeleteWhenMissingModels]` to discard the job if a serialized model is missing and `#[FailOnTimeout]` to fail the job if it times out.

## Queue fake push callbacks

Source: `2026-07`.

`QueueFake` supports `beforePushing()` and `afterPushing()` in 13.20, so code can register the same push hooks when the queue is faked.

## Queue inspection details

Source: `2026-06`.

`InspectedJob` includes the job payload starting in 13.13 and the queue name starting in 13.14.

## Queue job access in failure hooks

Source: `laravel-12.0.0-framework-changelog-12-part-002`.

Starting in 12.12, Laravel attaches the underlying queue job to the command before calling its `failed()` hook. If the command uses `InteractsWithQueue`, the hook can inspect `$this->job`.

## Queue job attributes, inheritance, and retry delays

Source: `13.0.0`.

Declare queue worker settings on a job class with attributes such as `#[Tries(3)]` and `#[Timeout(120)]`. The available attributes also include `#[Backoff]` and `#[FailOnTimeout]`.

Source: `2026-06`.

Queue attributes can be declared on traits used by jobs. A child job's explicit queue properties take precedence over inherited attributes.

Source: `laravel-13-framework-changelog-part-001`.

Starting in 13.2, pass successive retry delays as separate arguments to the queue attribute, for example `#[\Illuminate\Queue\Attributes\Backoff(10, 30, 60)]`.

Source: `2026-11-laravel-framework-release-notes`.

In 13.43, the `#[RetryFor]` queue attribute sets how long a job stays eligible for retries.

## Queue metrics contract

Source: `13.0-upgrade`.

Custom implementations of `Illuminate\Contracts\Queue\Queue` must provide `pendingSize`, `delayedSize`, `reservedSize`, and `creationTimeOfOldestPendingJob`.

## Queue pauses, global pause, and enum names

Source: `2025-11`.

Run `php artisan queue:pause redis:emails` to stop workers from taking new jobs from the named queue. Run `php artisan queue:continue redis:emails` to resume it. A pause can also have a duration in seconds.

Source: `laravel-13-framework-changelog-part-001`.

Laravel 13.25 adds a global pause switch for queues. Use it to stop workers from taking new jobs across queues.

Source: `2026-09-laravel-framework-release-notes`.

Queue pause and resume methods accept enum queue names in 13.32. In 13.34, the same queue name can be used to check pause status, for example `Queue::isPaused(QueueName::Emails)`.

## Queue release and interruption events

Source: `2026-01`.

Queue pauses and resumes emit events, and the sync queue now emits `JobAttempted`. Listeners for `JobPopping` receive the queue name, and listeners for `JobReleasedAfterException` receive the backoff delay.

Source: `2026-07`.

In 13.22, `JobReleasedAfterException` carries the exception that caused the job to be released, so event listeners can inspect the cause.

Source: `laravel-13-framework-changelog-part-001`.

Starting in 13.26, listen for `JobReleased` to observe jobs the worker returns to the queue. This gives listeners a release event for jobs that explicitly release themselves.

Source: `2026-04`.

Listen for `WorkerInterrupted` to observe worker interruptions. Jobs can also react to signals received by the worker.

Source: `2026-09-laravel-framework-release-notes`.

Listen for `JobInterrupted` in 13.31 to observe interruptions at the job level.

## Queue routing and dispatch precedence

Source: `13.0.0`.

Set a default connection and queue centrally with `Queue::route(ProcessPodcast::class, connection: 'redis', queue: 'podcasts')`.

Source: `2026-04`.

`Queue::route(GenerateReport::class, 'reports')` sets the queue name and leaves the connection selection alone.

Source: `2026-06`.

Use an enum case in a queue route, for example `Queue::route(GenerateReport::class, queue: QueueName::Reports)`.

Source: `2026-04`.

An explicit `onQueue()` setting takes precedence over the queue declared on the job class by an attribute.

## Queue settings on chained batches

Source: `2025-11`.

A batch nested in a job chain retains its own queue and connection settings. Set them on the batch if its jobs should go to a dedicated queue.

## Queue sizes, states, and monitoring

Source: `2025-06`.

`Queue::size('imports')` reports the total queue size. Use `Queue::pendingSize('imports')`, `Queue::delayedSize('imports')`, or `Queue::reservedSize('imports')` to inspect individual job states on drivers that expose those counts.

Source: `2026-09-laravel-framework-release-notes`.

In 13.31, `totalSize()` reports the size across queues. The Cloud queue driver also exposes aggregate counts by job state starting in 13.30.

Source: `2026-03-laravel-12`.

`php artisan queue:monitor` includes the oldest pending job in its output so you can spot queues with work that has been waiting.

## Queue worker events

Source: `2026-05`.

Listen for `WorkerPausing`, `WorkerResuming`, and `WorkerIdle` to observe worker state. `WorkerPausing`, `WorkerResuming`, `WorkerInterrupted`, and `Looping` now carry `WorkerOptions`.

## Queue worker interruption polling

Source: `2025-12`.

Call `Queue::withoutInterruptionPolling()` in a service provider's `boot()` method to stop workers from polling the cache for restart and pause signals. Set `\Illuminate\Queue\Worker::$restartable` or `\Illuminate\Queue\Worker::$pausable` to `false` to disable only the corresponding check.

## Queue worker JSON event fields

Source: `2026-10-laravel-framework-release-notes`.

In 13.36, the `queue:work --json` pause and resume records include `connection`. Stop records include both `connection` and `queue`.

## Queue worker memory limits and exit codes

Source: `12.0.0`.

`php artisan queue:work --memory=0` disables the worker’s memory-limit check.

Source: `2025-09`.

Set `\Illuminate\Queue\Worker::$memoryExceededExitCode = 75;` during bootstrap to use status 75 when the worker exits for exceeding its memory limit. A process supervisor can use that status in its restart policy.

Source: `2026-10-laravel-framework-release-notes`.

In 13.35, `queue:work --memory` accepts percentages as well as an absolute limit. For example, run `php artisan queue:work --memory=75%`.

## Queue worker shutdown context and metrics

Source: `13.0.0`.

The `WorkerStopping` event carries a reason so listeners can distinguish why a queue worker stopped.

Source: `2026-06`.

`WorkerStopping` exposes the number of jobs processed and `lastJobProcessedAt`. The timestamp is `null` when the worker processed zero jobs.

Source: `2026-07`.

In 13.20, `WorkerStopping` includes memory usage for workers at shutdown.

Source: `laravel-13-framework-changelog-part-001`.

`php artisan queue:work` reports the stop reason starting in 13.30.0. In 13.30.1, `WorkerStopping` also carries the connection and queue so listeners can identify which worker stopped.

## Queue worker startup events

Source: `2025-06`.

Listen for `Illuminate\Queue\Events\WorkerStarting` to run code when a queue worker daemon starts.

## Queue worker timeouts and exit behavior

Source: `2026-05`.

Version 13.9 lets you override the worker's timeout exit code for process supervision. Version 13.12 lets workers opt out of restarting when they lose a connection.

Source: `2026-09-laravel-framework-release-notes`.

In 13.33, workers can opt out of being killed when a job times out. The timeout-specific worker exit code is also reachable in 13.33 and 12.69.3, so a process supervisor can use it in its restart policy.

## Quiet scheduler workers

Source: `2025-09`.

Run `php artisan schedule:work --whisper` to suppress the output from its `schedule:run` child processes.

## Redis Cluster for queues and concurrency limits

Source: `2026-04`.

Redis-backed queues and `ConcurrencyLimiter` now support Redis Cluster connections.

## Redis connections for queue middleware

Source: `2026-02`.

Redis-based queue middleware can use a named Redis connection for its rate-limiting or throttling state.

## Release queue middleware

Source: `2026-07`.

Laravel 13.18.1 adds `Illuminate\Queue\Middleware\Release` for returning a job to its queue from `middleware()`.

## Releasing a job with its backoff

Source: `2026-11-laravel-framework-release-notes`.

In 13.43, call `$this->releaseUsingBackoff()` from a job using `InteractsWithQueue` to return it to the queue using its configured backoff.

## Resetting sticky database state between jobs

Source: `2026-10-laravel-framework-release-notes`.

In 13.36, queue workers can opt in to clearing sticky database connection state between jobs. This lets the next job start with normal read routing even after the previous job wrote to the database.

## Retry delay for rate-limited jobs

Source: `2025-05`.

Use `(new RateLimited('imports'))->releaseAfter(30)` in a job's middleware to release a rate-limited job back to the queue with a 30-second delay.

## Schedule group callbacks

Source: `2026-05`.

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

## Schedule JSON metadata and filters

Source: `2025-11`.

`php artisan schedule:list --json` includes the environments configured on each scheduled task, so tooling can read the restrictions set with `environments()`.

Source: `2026-05`.

`schedule:list` can filter by environment so you can inspect environment-specific schedules.

Source: `2026-10-laravel-framework-release-notes`.

In 13.35, call `Schedule::alwaysOnOneServer()` to make single-server execution the scheduler default. The `schedule:list --json` output includes each task's `onOneServer` setting.

Source: `2026-11-laravel-framework-release-notes`.

In 12.72 and 13.43, `php artisan schedule:list --json` reports each task's own cron expression and timezone. Consumers can use those fields to interpret tasks with different schedules or timezones.

## Schedule pauses and interruption polling

Source: `13.0.0`.

Run `php artisan schedule:pause` to suspend scheduled task execution and `php artisan schedule:resume` to restore it. Both commands dispatch an event for the corresponding change.

Source: `2026-06`.

The scheduler can opt out of polling the cache for pause and interruption signals. `php artisan schedule:pause` returns an error when pausing is disabled.

Source: `2026-10-laravel-framework-release-notes`.

In 13.35, the scheduler can observe `schedule:interrupt` while a long-running scheduled command is active. In 13.39, `php artisan schedule:interrupt` returns a failure status when interruption polling is disabled.

## Scheduled command failures and runtime

Source: `2025-06`.

A foreground scheduled command that exits with a nonzero status now dispatches `Illuminate\Console\Events\ScheduledTaskFailed`. Listeners can observe failed exit codes through the same event they use for thrown exceptions.

Source: `2026-10-laravel-framework-release-notes`.

In 13.37, `ScheduledTaskFailed` includes the task's runtime, so event listeners can report how long the task ran before it failed.

## Scheduled output email default

Source: `12.0.0`.

Scheduled commands now email output only when they produce it. Use `->emailOutputTo('ops@example.com', false)` on the scheduled event to send mail even when the output is empty.

## Scheduled task output on Laravel Cloud

Source: `2026-11-laravel-framework-release-notes`.

In 12.74, scheduled task output is sent to the Laravel Cloud log socket.

## Scheduler interruption during reload

Source: `2026-02`.

`php artisan reload` also signals the scheduler to interrupt its current loop. A deployment that uses sub-minute schedules can use the same reload command to signal that loop.

## Scheduler timezone and time windows

Source: `2026-06`.

`between()` and `unlessBetween()` use the task timezone regardless of call order. For example, `->between('08:00', '17:00')->timezone('Europe/Helsinki')` applies the window in Helsinki time.

## Scheduling macros on groups

Source: `2026-02`.

A macro registered on `Illuminate\Console\Scheduling\Event` can be applied to a schedule group to share the macro's configuration across its tasks.

## Scheduling on days of the month

Source: `2025-11`.

Use `daysOfMonth()` to schedule one task on several dates. For example, `Schedule::command('reports:send')->dailyAt('09:00')->daysOfMonth([1, 15])` runs at 09:00 on the first and fifteenth.

## Seconds in daily schedules

Source: `2025-07`.

`dailyAt('09:30:45')` schedules the task at 09:30. `dailyAt()` uses the hour and minute and ignores the seconds component.

## Shared SQS credential cache

Source: `laravel-13-framework-changelog-part-001`.

Starting in 13.27, SQS queue connections can share cached credentials across processes, so several workers can reuse the same cached credentials.

## Skip events for single-server tasks

Source: `2026-11-laravel-framework-release-notes`.

In 13.40, the scheduler dispatches `ScheduledTaskSkipped` when a task configured with `onOneServer()` already ran on another server.

## Skipped unique jobs and broadcasts

Source: `laravel-13-framework-changelog-part-001`.

Listen for `UniqueJobSkipped` in 13.25 to observe dispatches skipped because another job holds the unique lock.

Source: `2026-10-laravel-framework-release-notes`.

In 13.38, Laravel dispatches `UniqueJobSkipped` when a unique broadcast event is skipped. Existing listeners for skipped jobs can observe skipped broadcasts as well.

## Slow queue job callbacks

Source: `2026-11-laravel-framework-release-notes`.

In 13.40, use `Queue::whenJobRunsLongerThan()` to register a callback for jobs whose runtime exceeds a threshold.

## Slow scheduled task callbacks

Source: `2026-11-laravel-framework-release-notes`.

In 13.40, use `Schedule::whenTaskRunsLongerThan()` to register a callback for scheduled tasks whose runtime exceeds a threshold.

## SQS fair queues

Source: `2025-09`.

Set a message group on jobs sent to a standard SQS queue so SQS can limit the impact of one tenant's backlog on other tenants. For example, `ImportOrders::dispatch($tenantId)->onConnection('sqs')->onQueue('imports')->onGroup((string) $tenantId)` groups messages by tenant.

## SQS payload overflow

Source: `2026-05`.

Configure a filesystem disk to store job payloads that exceed the SQS message size limit. `queue:clear` can also flush the overflow store.

## Termination signals for scheduled groups

Source: `2026-04`.

Set `releaseOnTerminationSignals()` on a schedule group to apply the setting to its tasks.

## Timeout values in queue events

Source: `laravel-13-framework-changelog-part-001`.

In 13.25, `JobTimedOut` includes the timeout value, which listeners can include in monitoring or failure reports.

## Unique job locks after rollback

Source: `2025-04`.

Rolling back a transaction releases the unique lock for a `ShouldBeUnique` job dispatched with `afterCommit()`. This allows a subsequent dispatch of the same job.

## Unique job locks when middleware ends processing

Source: `2025-07`.

When middleware ends processing before the handler and the job is finished, Laravel releases its `ShouldBeUniqueUntilProcessing` lock. The same unique job can then be dispatched again.

## Unique queued listeners

Source: `2026-02`.

Add `Illuminate\Contracts\Queue\ShouldBeUnique` to a queued listener to prevent duplicate dispatches while its uniqueness lock is held.

## Verbose queue worker output

Source: `2025-07`.

Run `php artisan queue:work --verbose` to include each job's queue and connection names in the worker output.

## Waiting on fake processes

Source: `2025-10`.

With `Process::fake()` enabled, a process returned by `Process::start()` now supports `waitUntil()`. Tests can fake subprocesses whose callers wait for a readiness message.

## Wider database queue attempt counters

Source: `2026-04`.

New database queue migrations use a small integer for `jobs.attempts`. Widen the column in an existing database if jobs need a higher attempt count.

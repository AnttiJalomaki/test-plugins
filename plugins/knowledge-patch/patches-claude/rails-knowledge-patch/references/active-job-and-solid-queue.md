# Active Job and Solid Queue

## Transaction deferral and compatibility

### Enqueueing and transaction boundaries (7.2; 8.0-guide; 8.1; 2026-09-rails-rails-release-notes)

In 7.2, Active Job defers enqueueing inside an Active Record transaction until it commits and drops the job on rollback. Queue adapters can disable deferral, and a job class can opt out with `self.enqueue_after_transaction_commit = :never`.

The default separate Solid Queue database makes queue writes independent of application transactions. When jobs and app records share a connection, an enqueue can participate in the app transaction. In Rails 8, set `self.enqueue_after_transaction_commit = true` in a job class to defer the enqueue until commit regardless of queue connection (8.0-guide).

In 8.1, set `self.enqueue_after_transaction_commit = true` or `false` on the job class. The application-wide setting and the symbolic values `:always`, `:never`, and `:default` have been removed. Since 8.1.2, `ActiveJob.perform_all_later` also defers jobs with this setting enabled until the transaction commits.

`retry_job` keeps `wait_until`, `queue`, and `priority` when `enqueue_after_transaction_commit` defers the enqueue (2026-09-rails-rails-release-notes).

### Legacy Active Job timestamps and retry waits (7.2)

Active Job removed numeric values for `scheduled_at` and `wait: :exponentially_longer` for `retry_on`.

### BigDecimal job arguments (7.2)

Active Job removed the primitive `BigDecimal` serializer and deprecated `config.active_job.use_big_decimal_serializer`.

### Active Job adapters and serializers (8.1)

Use the Sucker Punch adapter from the `sucker_punch` gem. The built-in Sidekiq adapter is deprecated in favor of the adapter from the `sidekiq` gem, and custom serializers must expose `klass` as a public method.

## Resumable jobs

### Active Job continuations (8.1-guide)

Include `ActiveJob::Continuable` and break a long-running job into named steps so completed steps are skipped after a restart. A step can call a method by name or take a block. In a block, `advance! from:` updates the cursor that is saved on interruption and available as `step.cursor` on resumption.

```ruby
class ProcessImportJob < ApplicationJob
  include ActiveJob::Continuable

  def perform(import_id)
    @import = Import.find(import_id)
    step :process do |step|
      records = @import.records
      records = records.where("id > ?", step.cursor) if step.cursor
      records.find_each do |record|
        record.process
        step.advance! from: record.id
      end
    end
    step :finalize
  end

  private

  def finalize
    @import.finalize
  end
end
```

## Queue installation and worker configuration

### Solid Queue with one database (8.0-guide)

To install the queue tables in the main database, put the table definitions from `db/queue_schema.rb` into a normal migration, delete that schema file, and remove `config.solid_queue.connects_to` from the environment config. Run the migration before starting `bin/jobs`.

### Solid Queue supervisor modes (8.0-guide)

`bin/jobs --mode async` or `SOLID_QUEUE_SUPERVISOR_MODE=async` runs all supervised roles as threads in the supervisor process and ignores the worker `processes` setting. With Puma's `plugin :solid_queue`, use `solid_queue_mode :async` to select this mode. The plugin requires app preloading, which rules out phased restarts.

### Solid Queue worker queues and pool sizing (8.0-guide)

A worker polls a `queues:` list in order, and numeric job priority applies within each queue. A trailing wildcard such as `staging*` can appear in the list alongside exact names. A standalone `"*"` anywhere in the list makes that worker poll all queues. Size the queue database pool at least two connections above the worker's `threads` count to allow for polling and heartbeats.

### Solid Queue configuration files and scheduler switch (8.0-guide)

Use `bin/jobs -c config/workers.yml` or `SOLID_QUEUE_CONFIG` to load a different worker configuration. Use `--recurring_schedule_file` or `SOLID_QUEUE_RECURRING_SCHEDULE` for the recurring schedule, and `--skip-recurring` or `SOLID_QUEUE_SKIP_RECURRING=true` to skip the scheduler.

### Solid Queue locking compatibility (8.0-guide)

Set `config.solid_queue.use_skip_locked = false` on databases without `FOR UPDATE SKIP LOCKED`, including MySQL before 8, MariaDB before 10.6, and PostgreSQL before 9.5.

## Failures, shutdown, and process hooks

### Solid Queue enqueue and execution failures (8.0-guide)

Active Record enqueue errors raise `SolidQueue::Job::EnqueueError` to the caller. The recurring scheduler catches and logs this exception. For retained failures, look up the record with `SolidQueue::FailedExecution.find(id)`, inspect `error`, and call `retry` to re-enqueue or `discard` to delete the job.

### Solid Queue fork-mode shutdown (8.0-guide)

`TERM` and `INT` start graceful shutdown and escalate to `QUIT` after `config.solid_queue.shutdown_timeout` (five seconds by default). `QUIT` stops processes immediately and returns in-flight jobs to the queue when workers deregister. Jobs still claimed by a pruned process fail with `SolidQueue::Processes::ProcessPrunedError`, while an unexpectedly exited worker can leave failures with `SolidQueue::Processes::ProcessExitError`.

### Solid Queue lifecycle hooks (8.0-guide)

Register blocks before startup, for example in an initializer. `SolidQueue.on_start` and `SolidQueue.on_stop` yield the supervisor. The `on_worker_start`, `on_dispatcher_start`, and `on_scheduler_start` hooks and their corresponding `_stop` hooks yield the process instance.

## Concurrency limits

### Solid Queue concurrency conflicts (8.0-guide)

Set `on_conflict: :discard` to drop jobs that encounter a full concurrency limit. The default `:block` queues them until a slot opens. Share a `group:` across job classes to apply the same limit to matching keys. A key proc can return an Active Record object, which Solid Queue identifies by class and ID.

```ruby
limits_concurrency key: ->(account) { account }, group: "AccountWrites",
  duration: 5.minutes, on_conflict: :discard
```

Scheduled jobs acquire their concurrency slot when they come due. For blocked jobs, dispatcher maintenance checks for expiry at `concurrency_maintenance_interval`, and job priority determines unblocking order independently of worker queue order. Jobs that run past `duration` can overlap with later jobs.

## Recurring jobs and scheduling

### Solid Queue recurring command jobs (8.0-guide)

A recurring `command:` runs through `SolidQueue::RecurringJob` on `solid_queue_recurring` by default. Set `SolidQueue::RecurringTask.default_job_class = MyRecurringCommandJob` in `after_initialize` or `to_prepare` to use your own job class.

### Solid Queue recurring enqueue deduplication (8.0-guide)

Redundant schedulers must use the same schedule. They enqueue a Solid Queue job once per task key and scheduled time while `config.solid_queue.preserve_finished_jobs` is enabled and the job is retained. Tasks that use another Active Job adapter can enqueue duplicates.

### Solid Queue dynamic recurring tasks (8.0-guide)

Set `dynamic_tasks_enabled: true` under `scheduler:` in `config/queue.yml` to manage recurring tasks at runtime. Dynamic tasks survive restarts, and attempting to unschedule a YAML task raises `ActiveRecord::RecordNotFound`.

```ruby
SolidQueue.schedule_recurring_task("refresh", class: "RefreshJob", schedule: "every 10 minutes")
SolidQueue.unschedule_recurring_task("refresh")
```

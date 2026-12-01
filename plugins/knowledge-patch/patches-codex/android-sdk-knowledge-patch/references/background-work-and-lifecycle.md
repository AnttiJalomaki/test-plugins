# Background Work and Lifecycle

## Job quotas and completion

### Job execution quotas and diagnostics (api-36)

On Android 16, both regular and expedited jobs consume runtime quota in the active standby bucket, while a foreground service is running, and after the app leaves the top state if the job started there. Check `JobScheduler.getPendingJobReasonsHistory` for jobs that have yet to run and `JobParameters.getStopReason()` or `WorkInfo.getStopReason()` for jobs that stopped.

Use these compatibility overrides to test with the corresponding new quota rules disabled.

```sh
adb shell am compat enable OVERRIDE_QUOTA_ENFORCEMENT_TO_TOP_STARTED_JOBS com.example.app
adb shell am compat enable OVERRIDE_QUOTA_ENFORCEMENT_TO_FGS_JOBS com.example.app
```

### Abandoned jobs get a distinct stop reason (api-36)

Android 16 reports `STOP_REASON_TIMEOUT_ABANDONED` when a job times out after its `JobParameters` were collected before completion was signaled, and repeated abandonment can reduce how often jobs run. Keep a strong reference to the parameters for the lifetime of asynchronous work and pass them to `jobFinished` on completion.

### Foreground job importance hint has no effect (api-36)

On Android 16, the scheduler ignores `JobInfo.Builder.setImportantWhileForeground` and `JobInfo.isImportantWhileForeground()` always returns `false`.

### Missed fixed-rate executions are coalesced (api-36)

For apps targeting API 36 or higher, `scheduleAtFixedRate` executes at most one missed invocation immediately when the app returns to a valid process lifecycle. Test this behavior with `STPE_SKIP_MULTIPLE_MISSED_PERIODIC_TASKS`.

## Background audio and activity launches

### Background audio requires an eligible lifecycle (api-37)

On Android 17, playback and volume changes attempted outside an eligible lifecycle fail silently, and audio focus returns `AUDIOFOCUS_REQUEST_FAILED`. For apps targeting API 37 or higher, background audio requires a running foreground service plus either while-in-use capabilities or exact alarm permission for a stream using `USAGE_ALARM`.

### Background activity launch restrictions extend to IntentSender (api-37)

At target API 37 or higher, account for background activity launch restrictions when using `IntentSender`. Replace `MODE_BACKGROUND_ACTIVITY_START_ALLOWED` with a scoped opt-in such as `MODE_BACKGROUND_ACTIVITY_START_ALLOW_IF_VISIBLE` when the launch should depend on caller visibility.

## Memory limits and profiling

### App memory limits and diagnostics (api-37)

Android 17 can enforce RAM-dependent app limits on supported devices. An affected process exit reports `ApplicationExitInfo.REASON_OTHER` with `MemoryLimiter:AnonSwap` in `getDescription()`, and profiling with `TRIGGER_TYPE_ANOMALY` can collect a heap dump when the limit is hit.

```sh
adb shell am memory-limiter status
adb shell am memory-limiter manual <pid> 30
adb shell am memory-limiter manual <pid> none
```

The manual limit is in MB. On supported devices, `adb shell am memory-limiter ignore <uid>` excludes the UID from automatic enforcement and `ignore none` clears the exclusions.

### New profiling triggers (api-37)

`ProfilingManager` adds triggers for cold starts (`COLD_START`), out-of-memory events (`OOM`), and kills for excessive CPU use (`KILL_EXCESSIVE_CPU_USAGE`).

## Alarms and time changes

### Exact idle alarms can use a listener (api-37)

`AlarmManager.setExactAndAllowWhileIdle` has an overload that accepts an `OnAlarmListener` for direct callbacks during Doze or Battery Saver.

### UTC-offset change broadcast (api-37)

Listen for `ACTION_TIMEZONE_OFFSET_CHANGED` when an app needs to respond to UTC-offset changes such as daylight saving transitions.

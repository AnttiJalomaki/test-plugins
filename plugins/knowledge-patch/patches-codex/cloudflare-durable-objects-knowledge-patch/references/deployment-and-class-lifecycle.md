# Deployment and class lifecycle

## Namespace provisioning and declarative class lifecycle

### New KV-backed namespaces require existing account usage

*Attribution: `2026`.*

Accounts without an existing KV-backed Durable Object namespace must use SQLite for new namespaces. On those accounts, a `new_classes` migration fails, so declare the class with `new_sqlite_classes` when using migrations.

```toml
[[migrations]]
tag = "v1"
new_sqlite_classes = ["MyDurableObject"]
```

### Declare class lifecycle with `exports`

*Attribution: `2026`.*

Use `exports` in place of `migrations` within a Worker, with class names as keys, `created` as the default state, `deleted`, `renamed`, and `transferred` as tombstones, and `expecting-transfer` for the receiving class. At deploy time Wrangler reconciles the map against deployed classes and lists bindings in other Workers that reference namespaces being renamed or deleted.

```jsonc
{
  "exports": {
    "ChatRoom": {
      "type": "durable-object",
      "state": "renamed",
      "renamed_to": "Room"
    },
    "Room": { "type": "durable-object", "storage": "sqlite" }
  }
}
```

### Every provisioned namespace needs an entry

A class exported by the code alone does not provision a namespace. A live `exports` entry must name a class exported by the code, and every provisioned namespace must have a live entry or a tombstone. Removing both an entry and its class leaves an orphaned namespace and fails the deploy.

### Adopt existing namespaces with their current storage

Replace the legacy `migrations` array with live entries for the existing namespaces and run `wrangler deploy` to adopt them in place. Set `storage: "sqlite"` for classes originally created with `new_sqlite_classes` and `storage: "legacy-kv"` for those created with `new_classes`.

New namespaces declared through `exports` require `sqlite`. The backend is immutable after provisioning, and a mismatch fails with `storage_type_mismatch`. Set `storage` on live and `expecting-transfer` entries and omit it on tombstones.

### Lifecycle changes require a full deploy

After a Worker adopts `exports`, switching back to `migrations` is rejected. Omitting both fields reconciles against an empty map. Apply changes with `wrangler deploy`, since `wrangler versions upload` rejects configurations with `exports` entries and gradual deployments cannot apply these changes. Rollbacks cannot cross an `exports` lifecycle change.

### Named environments inherit lifecycle declarations

Named environments inherit top-level `exports` unless they set `env.<name>.exports`. Each environment has its own namespaces, so an inherited tombstone acts on that environment’s namespace when you deploy it.

## Delete, rename, and transfer namespaces

### Clear bindings before deleting a class

Remove the class export and its local binding when deploying a `deleted` tombstone. The deploy permanently deletes the namespace and its stored data once other Workers in the account have dropped their bindings. If the deploy returns `tombstone_delete_blocked_by_external_bindings`, redeploy the listed Workers without those bindings first.

### Free an occupied `exports` rename target in a prior deploy

If the destination name already owns a namespace, deploy a `deleted` tombstone for that namespace before deploying the rename. An occupied target fails reconciliation with `tombstone_renamed_to_occupied`.

### Keep both class names available during a rename

The namespace pointer and Worker code can roll out at different times. The destination must be a live entry in the same `exports` map and its name must be free of an existing namespace.

1. Deploy the new class export while retaining the old name as a code alias, for example `export { Room as ChatRoom };`, with the old class declaration still in `exports`.
2. Deploy the rename with both names still exported in code. The resulting `tombstone_class_still_in_code` notice is informational.
3. Once the rename has fully rolled out, deploy again with the alias removed.

### Prepare a transfer on the target and commit it on the source

The Workers must be in the same account and dispatch namespace context. The source must already own the namespace, and the target must have the class in code and the name available for the incoming namespace.

1. Deploy this entry on `target-worker` before adding a local binding to `MyDO`. Wrangler reports `Transfer pending`.

   ```toml
   [exports.MyDO]
   type = "durable-object"
   state = "expecting-transfer"
   storage = "sqlite"
   transfer_from = "source-worker"
   ```

2. Deploy this replacement entry on `source-worker` while still shipping `MyDO` in its code. This deploy reassigns the namespace to the target.

   ```toml
   [exports.MyDO]
   type = "durable-object"
   state = "transferred"
   transferred_to = "target-worker"
   ```

3. After the source deploy has rolled out, deploy the target with a normal live entry matching the backend and add its local binding. If the source still needs access, repoint its binding with `script_name = "target-worker"`. Remove the source class export after the handoff has rolled out.

### Cancel a pending transfer from the target

Redeploy the target without the `expecting-transfer` entry, or replace it with a live entry, to clear the pending record while the source retains its namespace. Cancel before preparing a transfer for the same target class from a different source.

### Use reconciliation output to clean up tombstones

Wrangler reports `stale_tombstone` when the entry no longer changes namespace state, but an old rename or transfer tombstone can still be needed by external bindings. Repoint the bindings of any Workers in `referencing_scripts` to the new class or Worker and redeploy them. Remove the tombstone once Wrangler lists it under `Safe to remove from exports`.

## Legacy migrations

### Legacy migration lists inherit by environment

Named environments inherit the top-level `migrations` array unless `env.<name>.migrations` replaces it. Each unique `tag` is applied once per environment, and later deployments of a Worker that has a migration tag must continue to include one.

### New legacy migrations require a full deploy

Apply a new legacy migration with `wrangler deploy`. `wrangler versions upload` rejects versions that introduce a migration because the change must apply atomically.

### Combine legacy migration directives under one tag

Wrangler keeps legacy migration entries in list order and accepts multiple directives in a single entry. This entry creates `RoomIndex` and renames the existing `ChatRoom` class to `Room`.

```toml
[[migrations]]
tag = "v2"
new_sqlite_classes = ["RoomIndex"]
renamed_classes = [{ from = "ChatRoom", to = "Room" }]
```

### Legacy migrations provision the destination class

For a legacy rename or transfer, export the destination class in code and let the move provision it. For a cross-Worker transfer, add `transferred_classes` to the destination Worker's migration list and deploy that Worker.

```toml
[[migrations]]
tag = "v2"
transferred_classes = [{ from = "OldRoom", from_script = "old-worker", to = "Room" }]
```

### Legacy bindings forward after a rename or transfer

Bindings already deployed against the source class automatically forward to the destination. Before redeploying a Worker with one of those bindings, update its `class_name` and adjust `script_name` if the namespace moved to another Worker.

## Code rollout and RPC compatibility

### Deferred code updates by default

*Attribution: `2026-10-cloudflare-durable-objects-release-notes`.*

After a deployment, an active Durable Object can keep running its current code for up to 300 seconds by default. If it hibernates within that window, it runs the new code on the next request and hibernatable WebSockets stay connected. If the delay expires first, the object resets to adopt the new code. A runtime update can still reset it sooner.

Set `max_delay` in seconds from `0` to `86400`, with millisecond precision.

```toml
[durable_objects.code_update_strategy]
mode = "deferred"
max_delay = 60
```

For one deployment, pass `--durable-objects-code-update-mode` with `immediate` or `deferred <duration>`.

```sh
npx wrangler versions deploy <VERSION_ID>@100% --durable-objects-code-update-mode immediate
```

### Keep Worker and Durable Object RPC compatible across versions

An updated Worker can call a Durable Object still running the previous code, and that version skew can last for the duration of a gradual deployment. Keep the RPC interface compatible across both versions.

## Account spending controls

### Durable Object spending limits

*Attribution: `2026-11-cloudflare-durable-objects-release-notes`.*

In **Billing** → **Spend limits**, configure a separate account-wide limit for Durable Objects for the current billing period. Turn off **Block usage** for email alerts alone.

```sh
cf billing spend-policies create \
  --name 'Durable Objects $50 spending limit' \
  --product-id durable_objects \
  --enabled true \
  --threshold-cents 5000 \
  --action usage_block
```

Thresholds are in US cents and count spend already recorded in the current period. Reporting and blocking can lag, so spend can exceed the limit. Raise the limit above current spend, disable or remove it, or wait for the next billing period to resume blocked operations.

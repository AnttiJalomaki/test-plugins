# Files, Caches, and Upload Workflows

## Download planning, revisions, and offline behavior

### Download dry runs

Pass `dry_run=True` to `hf_hub_download` or `snapshot_download` to get the download plan without transferring file contents.

```python
from huggingface_hub import snapshot_download

plan = snapshot_download("org/model", dry_run=True)
```

### Repository-scoped resolved revisions

*Source: `2026-09-huggingface-hub-release-notes`.*

A `ResolvedRevision` records the `repo_id` and `repo_type` it pins. Passing it to `resolve_revision` for the same repository returns the same object, while passing it for another repository resolves the original revision, such as `main`, against that repository.

### Metadata timeout fallback

`HF_HUB_ETAG_TIMEOUT` sets how long the client waits for Hub metadata before falling back to available cached state. A short timeout can leave a mutable branch or tag resolved to an older cached commit.

### Download metadata in local directories

Downloads using `local_dir` write reuse metadata under `.cache/huggingface` inside the destination. Exclude that directory when publishing the downloaded tree.

### Hub redirects during file resolution

*Source: `2026-09-huggingface-hub-release-notes`.*

File resolution follows redirects between Hub hosts. A CDN redirect ends resolution at the Hub response, where the client can read the LFS metadata.

### Offline downloads pinned to a revision

*Source: `2026-10-huggingface-hub-release-notes`.*

Version 2.2.0 fixes offline `snapshot_download` for cached snapshots addressed by a pinned revision. In 2.3.0, `hf_hub_download` with `HF_HUB_OFFLINE=1` can reuse an existing `local_dir` file at a pinned commit without a stale cached tree listing causing the file to be deleted.

### Forced snapshot downloads

*Source: `2026-11-huggingface-hub-release-notes`.*

If Hub resolution fails, `snapshot_download(force_download=True)` surfaces the failure even when a cached snapshot exists.

## Cache storage and transfer configuration

### Hub and Xet cache cleanup

Use `hf cache ls` to inspect the Hub cache, `hf cache rm` to remove selected entries, and `hf cache prune` to remove unreferenced content. These operations can leave chunks in the separate cache configured by `HF_XET_CACHE`.

### Cache sizes with shared blobs

*Source: `2026-11-huggingface-hub-release-notes`.*

Cache revision totals count each shared blob once. The cache CLI also deduplicates shared blobs when using `--limit` or `--filter`.

### Xet transfer configuration

In v1, remove the `hf_transfer` extra and `HF_HUB_ENABLE_HF_TRANSFER`. Use `HF_XET_HIGH_PERFORMANCE=1` to opt into Xet's high-performance transfer mode.

### Xet installation on Windows ARM64

*Source: `2026-10-huggingface-hub-release-notes`.*

Starting with 2.2.0, installing the client on Windows ARM64 installs `hf-xet`.

### Legacy Git LFS interoperability

Compatible legacy Git LFS clients can clone, pull, and push Xet-backed repositories through the Hub's LFS bridge. A successful Git clone can still leave large-file pointers in the working tree if the appropriate filter is missing.

## Upload progress, ordering, and local paths

### Resume large-folder uploads

`upload_large_folder` stores progress in `.cache/huggingface` inside the source folder. Retry with the same folder and destination to reuse completed work, and use a staging destination if consumers must see the files together, since the upload can create multiple commits.

For the 2.0 removal and replacement, see [Python API removals](client-migration.md#python-api-removals-in-20) and [CLI removals](client-migration.md#cli-removals-in-20).

### Background upload ordering

Uploads queued with `run_as_future=True` run in order on the same client. Keep the process alive and call `future.result()` to surface any upload error.

### CLI glob arguments and literal upload paths

*Source: `2026-10-huggingface-hub-release-notes`.*

On Windows, the CLI passes quoted patterns such as `hf download org/repo --include "*.json"` through to the download filter. If a local path passed to `hf upload` exists and contains glob characters, the CLI uploads that path literally.

## Filesystem listings and bucket transactions

### Refreshing HfFileSystem listings and cached misses

*Source: `2026-10-huggingface-hub-release-notes`.*

`exists(path, refresh=True)` and `invalidate_cache(path)` now clear a cached miss for a newly created repo, branch, or bucket. Refreshing a directory listing drops deleted entries, and `ls()` returns an empty list for a newly created empty bucket.

### Live Bucket listings

*Source: `2026-10-huggingface-hub-release-notes`.*

`HfFileSystem(live_follow=True)` opens a background connection per listed bucket and invalidates affected listing and metadata caches as changes arrive. The option defaults to off and also works as an fsspec storage option. Use `refresh=True` to see new commits in model, dataset, and Space repositories.

```python
import fsspec

fs = fsspec.filesystem("hf", live_follow=True)
files = fs.ls("buckets/my-org/my-bucket/data", detail=False)
```

### Recursive listing controls

*Source: `2026-10-huggingface-hub-release-notes`.*

`HfFileSystem(max_workers=16)` is the default for parallel recursive listing requests. Set `max_workers=1` for sequential listing. `find()` and `glob()` apply `maxdepth` during traversal, limiting which levels the client requests.

### Bucket write transactions

*Source: `2026-11-huggingface-hub-release-notes`.*

`HfFileSystem.transaction` uploads staged bucket writes on successful block exit and discards them if the block raises. Commit uploads files individually and can leave earlier files uploaded after a failure, while repository writes, `rm`, and `cp_file` raise `NotImplementedError` inside a transaction.

```python
from huggingface_hub import HfFileSystem

fs = HfFileSystem()
with fs.transaction:
    with fs.open("buckets/my-org/my-bucket/output.txt", "wb") as f:
        f.write(b"result\n")
```

## Dataset queries and model files

### DuckDB dataset queries

*Source: `2026-11-huggingface-hub-release-notes`.*

`hf datasets sql` installs and loads the DuckDB extension for `hf_dataset('org/name')` and supports `COPY ... TO 'hf://datasets/username/dataset-name/...'` to write results back. The extension requires DuckDB 2.0 or later, and `read_parquet(...)` remains available if extension installation fails.

```bash
hf datasets sql "SELECT * FROM hf_dataset('stanfordnlp/imdb') LIMIT 3"
```

### Safetensors shard metadata

*Source: `2026-10-huggingface-hub-release-notes`.*

`get_sharded_safetensors_metadata(repo_id)` reads all shard headers from `main` in one request. It returns a `SafetensorsRepoMetadata` object with per-file results in `files_metadata`.

### Local PyTorch checkpoints

*Source: `2026-11-huggingface-hub-release-notes`.*

PyTorch Hub mixins can load `pytorch_model.bin` from a local model directory.

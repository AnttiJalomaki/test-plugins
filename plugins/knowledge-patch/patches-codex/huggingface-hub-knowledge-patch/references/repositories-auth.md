# Repository operations and authentication

## API contracts and configured endpoints

### Published OpenAPI schema

Use the Hub's live OpenAPI document to check HTTP methods and payloads. The repository metadata and collection APIs are grouped under `/api/models`, `/api/datasets`, and `/api/spaces`. [OpenAPI document](https://huggingface.co/.well-known/openapi.json)

### Explicit Hub endpoints (2026-10-huggingface-hub-release-notes)

In 2.2.0, repository card validation honors the configured endpoint. In 2.3.0, the affected webhook, access request, user and organization information, follower, and member methods honor `HfApi(endpoint=...)` and send the instance token to that endpoint.

### Webhook updates require complete configuration (2026-11-huggingface-hub-release-notes)

Send the complete webhook configuration on update, including any settings you want to retain.

## Authentication and access control

### Authentication on file redirects

Hub `/resolve/` URLs can redirect to content-addressed storage. When implementing downloads over HTTP, follow the redirect and strip the Hub `Authorization` header if the origin changes. The SDK download methods handle this flow.

### Explicit authentication for reads

Set `HF_HUB_DISABLE_IMPLICIT_TOKEN=1` to make ordinary Hub reads anonymous by default even when the SDK can resolve a token. Pass `token=True` to use the resolved token for a private read. Where anonymous access is supported, `token=False` forces it for that call.

```bash
export HF_HUB_DISABLE_IMPLICIT_TOKEN=1
```

```python
from huggingface_hub import HfApi

info = HfApi().model_info("org/private-repo", token=True)
```

### Override the token file

Set `HF_TOKEN_PATH` to read the saved token from a specific file while keeping the existing cache locations. If `HF_TOKEN` is set, its value takes precedence over the file.

```bash
export HF_TOKEN_PATH=/run/secrets/hub-token
```

### Personal tokens for organization repositories

Organization API tokens are deprecated. Authenticate with a personal token whose scope covers the resource and operation, issued to a user with the required organization role.

### Private and gated access errors

A gated repository checks approval for the user who issued the token. An inaccessible repository can return a not-found response, so check the caller's identity, repository type, and token scope before treating the repository as absent.

### Gated access requests with hidden identities (2026-10-huggingface-hub-release-notes)

`AccessRequest` exposes `request_id`. Pass it to `accept_access_request`, `reject_access_request`, or `cancel_access_request` to handle requests on repositories that hide requester identities. `username` and `fullname` can be `None` on these repositories.

```python
from huggingface_hub import accept_access_request, list_pending_access_requests

repo_id = "my-org/gated-repo"
for request in list_pending_access_requests(repo_id):
    accept_access_request(repo_id, request_id=request.request_id)
```

### Revoke leaked tokens (2026-11-huggingface-hub-release-notes)

`hf auth revoke` accepts raw token values without login, and the top-level Python function `revoke_tokens([...])` sends them in batches of 1,000. The Hub emails the owners of revoked tokens and returns the same acknowledgment for existing and unknown tokens.

```bash
hf auth revoke "$LEAKED_TOKEN"
```

### Egress limit exception (2026-11-huggingface-hub-release-notes)

Catch `EgressLimitError` for HTTP 402 responses with the `EgressLimitReached` error code.

## Commits and repository metadata

### Guard commits against concurrent writes

Pass the branch head you inspected as `parent_commit` to `HfApi.create_commit`. The commit fails if another writer advances the branch before the write.

### Re-add files in a deleting commit (2026-10-huggingface-hub-release-notes)

In 2.3.0, `create_commit` keeps an add with unchanged contents if an earlier operation in the same commit deletes the file or a parent directory. This lets a single commit clear a directory and re-add selected files.

### Writes to kernel repositories (2026-10-huggingface-hub-release-notes)

Version 2.3.0 supports uploads and commits to kernel repositories.

### Repository card encoding (2026-10-huggingface-hub-release-notes)

Version 2.3.0 reads card templates and metadata as UTF-8. `metadata_update` recognizes existing README metadata when the file starts with a UTF-8 BOM.

### Nested paper metadata (2026-11-huggingface-hub-release-notes)

`list_daily_papers` and `list_papers` preserve nested metadata fields in returned `PaperInfo` objects.

## Discussions and pull requests

### Discussion and pull request attachments (2026-10-huggingface-hub-release-notes)

`HfApi.upload_attachment(path)` uploads an image, video, or audio file and returns a URL for the discussion body or comment. On `hf discussions create`, `comment`, and `edit`, repeat `--attach FILE[#alt text]` to replace matching local Markdown image links with uploaded URLs or append attachments that the body does not reference.

```bash
hf discussions create "$REPO_ID" --pr --title "Fix rendering"   --body "![Before](./before.png)" --attach ./before.png --attach "./after.png#After"
```

### Pull request diff URLs (2026-11-huggingface-hub-release-notes)

`DiscussionWithDetails.diff_url` exposes the diff URL that `hf discussions diff` uses.

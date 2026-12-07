# clickhouse-code-interpreter (unofficial builds)

CI builds of [ClickHouse/code-interpreter](https://github.com/ClickHouse/code-interpreter)
published to GHCR. New builds are `linux/amd64` only (older tags may be
multi-arch, see below).

**Not affiliated with ClickHouse.** Images are stock upstream Dockerfiles at a
pinned commit; this repo only holds the build workflow and pin.

## Images

| Image | GHCR |
|---|---|
| API | `ghcr.io/precoss-ai/codeapi-api` |
| Worker | `ghcr.io/precoss-ai/codeapi-worker` |
| Sandbox runner | `ghcr.io/precoss-ai/codeapi-sandbox-runner` |
| File server | `ghcr.io/precoss-ai/codeapi-file-server` |
| Tool call server | `ghcr.io/precoss-ai/codeapi-tool-call-server` |
| Egress gateway | `ghcr.io/precoss-ai/codeapi-egress-gateway` |
| Package init | `ghcr.io/precoss-ai/codeapi-package-init` |

Tags:

- `sha-<12>` — tag from the upstream commit (preferred). A rebuild of the same
  pin pushes it again and overwrites it; pin by digest (`@sha256:…`) for a
  reference that never changes
- `latest` — moves with the pin on `main`

Each build pushes `linux/amd64` only. Older tags that were not rebuilt since
may still be multi-arch manifest lists (`amd64` + `arm64`).

```bash
docker pull ghcr.io/precoss-ai/codeapi-api:sha-4b72e9d01654
docker buildx imagetools inspect ghcr.io/precoss-ai/codeapi-api:sha-4b72e9d01654
```

**Visibility:** org GHCR packages are created **private**. GitHub provides no API
to flip org package visibility — after the first successful publish of a *new*
package name, open Package settings → Change visibility → Public (one-time).

## Upstream pin

[`UPSTREAM_SHA`](UPSTREAM_SHA) is the single source of truth.

To bump:

1. Edit `UPSTREAM_SHA` to the new ClickHouse/code-interpreter commit.
2. Merge to `main` (or run **Build and publish** via `workflow_dispatch`).
3. Pin the new `sha-<12>` tags (or digests from the Actions summary) in your
   cluster Helm values.

## License

Upstream is Apache-2.0. This repository’s workflow/docs are also Apache-2.0.
See [ClickHouse/code-interpreter](https://github.com/ClickHouse/code-interpreter)
for NOTICE and third-party terms.

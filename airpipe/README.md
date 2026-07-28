# Air Pipe — MCP Registry listing (staging for review)

**This directory is not the publish mechanism.** It exists so the Air Pipe `server.json` can be
reviewed before it is published. Merging or pushing it changes nothing in any registry.

## How the official registry actually works

The official MCP Registry (`registry.modelcontextprotocol.io`) is **API-driven, not PR-driven**.
Servers are published with the `mcp-publisher` CLI, which authenticates and POSTs to the registry
API. There is no path where adding a file to this repository lists a server.

This fork is only useful for contributing code or docs to the registry project itself.

PulseMCP, Glama, Smithery and mcp.so ingest from the official registry (or crawl), so publishing
once here is what propagates outward.

## The listing

[`server.json`](./server.json) — validated against
`docs/reference/server-json/draft/server.schema.json` (Draft-07). All values verified against the
live server on 2026-07-28:

```
$ curl -X POST https://api.airpipe.io/mcp -d '{"jsonrpc":"2.0","id":1,"method":"initialize",...}'
"serverInfo": {"name":"airpipe","version":"1.38.2","title":"Air Pipe"}
```

| Field | Value | Source |
|---|---|---|
| `name` | `io.airpipe/airpipe` | requires **DNS auth** — see below |
| `title` | Air Pipe | live `serverInfo.title` |
| `version` | 1.38.2 | live `serverInfo.version` |
| `description` | 86 chars | schema max is 100 |
| `remotes[0].type` | `streamable-http` | `GET` returns 405, `POST initialize` returns 200 |
| `remotes[0].url` | `https://api.airpipe.io/mcp` | publicly reachable, unauthenticated `initialize` succeeds |
| `headers[0]` | `Authorization`, required, secret | from the working client config |

No `packages` block — Air Pipe's MCP is remote-only, so there is no npm/PyPI artifact and **no
package-ownership verification step**. No `repository` — Air Pipe is not open source, and the field
is optional.

## Namespace decision — this is the one real choice

| Auth method | Resulting name | Reads as |
|---|---|---|
| GitHub | `io.github.kav91/airpipe` | a personal side project |
| **DNS (recommended)** | **`io.airpipe/airpipe`** | the vendor |

`server.json` is written for **DNS auth**. For a company listing next to competitors, the namespace
is the credibility signal — worth the one-time DNS record.

DNS auth requires a TXT record on the **apex** of `airpipe.io` (not a `_mcp-auth.` selector — the
registry follows SPF-style placement; a selector fails with a generic signature error):

```bash
openssl genpkey -algorithm Ed25519 -out key.pem     # keep private, do not commit
PUBLIC_KEY="$(openssl pkey -in key.pem -pubout -outform DER | tail -c 32 | base64)"
echo "airpipe.io. IN TXT \"v=MCPv1; k=ed25519; p=${PUBLIC_KEY}\""
```

Requires OpenSSL 3.0+ for the Ed25519 path.

If DNS is not wanted, change `name` to `io.github.kav91/airpipe` and use `mcp-publisher login github`
instead — nothing else in the file changes.

## Publishing (interactive — needs a human)

Both auth paths need credentials that should not be handled by an agent. Run from a directory
containing `server.json`:

```bash
# install
curl -L "https://github.com/modelcontextprotocol/registry/releases/latest/download/mcp-publisher_$(uname -s | tr '[:upper:]' '[:lower:]')_$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/').tar.gz" | tar xz mcp-publisher && sudo mv mcp-publisher /usr/local/bin/

mcp-publisher login dns --domain airpipe.io --private-key <hex>   # or: mcp-publisher login github
mcp-publisher publish

# verify
curl "https://registry.modelcontextprotocol.io/v0.1/servers?search=io.airpipe/airpipe"
```

## Where this file should ultimately live

Not in this fork. `server.json` belongs beside the server it describes — the Air Pipe repo that owns
the `api.airpipe.io/mcp` deployment — so the `version` field can be bumped in the same commit that
ships an engine release. Publishing can then be automated on release; see
[`docs/modelcontextprotocol-io/github-actions.mdx`](../docs/modelcontextprotocol-io/github-actions.mdx).

Keeping it here permanently means the registry listing silently goes stale every time the engine
version moves — it is already pinned to 1.38.2.

## Before publishing — open questions

1. **DNS or GitHub namespace?** Recommend DNS.
2. **`io.airpipe/airpipe`, or a distinct slug** like `io.airpipe/platform`? Current value matches
   live `serverInfo.name`, which keeps clients consistent.
3. **Version policy.** Pinned to engine 1.38.2 today. Registry versions are immutable per version —
   republishing on every engine release needs either automation or a decision to version the MCP
   surface separately from the engine.
4. **Token guidance.** The `Authorization` description points at `https://app.airpipe.io/` for token
   creation — confirm that is the right page for a new user.

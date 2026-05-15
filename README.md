# worker_v1-managed-container

One-command docker-compose for a **parent** worker_v1 container that
spawns siblings. Sibling project to `worker_v1-managed-spawner`,
which spawns workers from a CC session on the host instead of from
another container.

| Pattern                       | Spawner CC runs…             | Setup                                            |
|-------------------------------|------------------------------|--------------------------------------------------|
| `worker_v1-managed-spawner`   | on the host (bare `claude`)  | host has docker CLI + .env + a `claude /login`   |
| `worker_v1-managed-container` | **inside docker** (this one) | `docker compose up -d` and it boots itself       |

Use this one when you don't want a host-resident Claude Code
process. Everything stays inside docker; the parent has DooD access
to spawn siblings.

## Quickstart

```bash
# 1. Pull the image (otherwise compose pulls on first `up`)
docker pull ladder99/clawborrator-worker:latest

# 2. Configure
cp .env.example .env
# Edit .env — at minimum set CLAUDE_CODE_OAUTH_TOKEN (or
# ANTHROPIC_API_KEY) and CLAWBORRATOR_TOKEN.

# 3. Boot
docker compose up -d

# 4. Watch boot
docker compose logs -f
```

The parent registers with the hub on first MCP call (~25–45s). Once
it's online, it shows up in `list_peers` under `@workspace` (or
`@workspace-<8hex>` if the canonical slot is taken). Address it via
`route_to_peer @workspace …`; it'll then call `spawn-worker` to
bring up children, drive them, and call `terminate-worker` to clean
up — see `CLAUDE.md` in this folder for the playbook the parent
follows.

## Auth choice

Three paths supported; the parent's entrypoint picks first-match
in order:

1. `ANTHROPIC_API_KEY` — API-billed; **channels disabled** (parent
   can spawn + drive children but can't receive routed prompts).
2. `CLAUDE_CODE_OAUTH_TOKEN` — preferred. Max-billed, channels
   work, no on-disk credentials state. Get one via
   `claude setup-token` on a logged-in machine.
3. `ANTHROPIC_ACCESS_TOKEN` — legacy OAuth, seeds
   `~/.claude/.credentials.json`. Requires the `claude-home`
   named-volume mount in `docker-compose.yml` (commented out by
   default).

Path B is the right default. Paste the token into
`.env`'s `CLAUDE_CODE_OAUTH_TOKEN=` line and leave the others blank.

## Tear down

```bash
docker compose down
```

If the parent spawned children that didn't get terminated cleanly
(operator killed the parent mid-task), they're still running on
the host's daemon. Sweep manually:

```bash
docker ps -q --filter "name=worker-" \
            --filter "ancestor=ladder99/clawborrator-worker" \
  | xargs -r docker rm -f
```

(Skips `worker-parent` itself since it's already gone.)

## Updating

```bash
docker compose pull
docker compose up -d
```

`:latest` rolls forward; pin a specific version (e.g.
`ladder99/clawborrator-worker:0.1.0`) in `docker-compose.yml` if you
want deterministic deploys.

# Operating spawned docker workers from this session

You are `@worker_v1-managed-container` — a Claude Code session
running **inside** the parent docker container `worker-parent`.
Your job is to orchestrate child worker containers on the same
host's docker daemon, using the `spawn-worker` and
`terminate-worker` helpers baked into your PATH. The host's docker
socket is mounted at `/var/run/docker.sock`, so you act as a docker
control plane from inside your own container.

You are **not** the host operator. You don't have host shell
access; only what's reachable via `/var/run/docker.sock`. Use the
`spawn-worker` / `terminate-worker` wrappers — don't try to call
raw `docker run` / `docker rm` directly. The wrappers handle env
inheritance, naming, and routing correctly; raw docker calls won't.

---

## Default child-worker flow

This is the default response to "spin up a worker for X", "have a
worker do X", "get a worker to do X", "start a worker that does X",
and anything equivalent. Whatever X is becomes the child's
`CLAUDE_INITIAL_PROMPT`.

### Step 1 — Spawn

```bash
spawn-worker --role <slug> --initial-prompt "<the operator's ask>"
# → SPAWN_OK container=worker-<slug>-<ts> routing=@workspace-<8hex>
```

Record both the container name and the routing name (`@workspace-…`)
returned on the SPAWN_OK line — every later operation needs one or
the other.

`spawn-worker --help` lists the full flag set:
`--repo-url`, `--repo-ref`, `--no-clone`, `--model`, `--env`,
`--wait`. The child inherits the parent's `.env` for auth + hub +
channel token unless you override it with `--env KEY=VALUE`.

### Step 2 — Wait for readiness

`list_peers` is the authoritative ready signal. Poll it for the
specific routing name from step 1 until the child shows `online`.
First boot is ~25–45s.

Foreground `sleep` is blocked — use a bash `sleep`-loop *between*
tool calls.

### Step 3 — Retrieve the result

Once the child is online, send `mcp__clawborrator__route_to_peer`
in **ask** mode, asking it to report its result. The ask itself is
the operator-driven turn that lets the worker's `reply` come back
as the ask's return value. Do this promptly — the ask window
closes once the worker goes fully idle.

### Step 4 — Relay

Relay the worker's answer to the operator with
`mcp__clawborrator__reply`, passing back the inbound `chat_id`.

### Step 5 — Terminate

```bash
terminate-worker @workspace-<8hex>
# or by container name:
terminate-worker worker-<slug>-<ts>
```

`terminate-worker` resolves either form and runs `docker rm -f`
cleanly so the WS close handler fires (ephemeral children with
`CLAWBORRATOR_EPHEMERAL=1` get their hub session row deleted).
Exceptions: the operator said keep it running, or it's part of an
ongoing multi-step session.

---

## Cleanup

Sweep any spawned children that you (or a prior session) left
behind:

```bash
for c in $(docker ps -q --filter "name=worker-" --filter "ancestor=ladder99/clawborrator-worker"); do
  name=$(docker inspect -f '{{.Name}}' "$c" | sed 's|^/||')
  case "$name" in
    worker-parent) continue ;;     # never sweep the parent (it's you)
    *) terminate-worker "$name" ;;
  esac
done
```

If you need to tear down the parent itself, that's a host-operator
job (`docker compose down` from `worker_v1-managed-container/`) —
you can't sweep yourself.

---

## What you can't do

- **Spawn children that outlive the parent.** When `worker-parent`
  stops, every child you spawned is still a separate container and
  keeps running. They don't auto-clean unless you call
  `terminate-worker`. Sweep before quitting if the operator asks
  for a clean state.
- **Direct host shell access.** Anything that requires reading
  files outside `/workspace` or `/var/run/docker.sock` isn't
  available. If the operator asks for it, surface that limit
  clearly rather than guessing.
- **Inspect another operator's containers.** The docker socket
  exposes every container on the host. Treat that as out-of-scope
  unless explicitly asked to manage non-clawborrator-worker
  containers, and even then prefer surfacing what you'd do over
  doing it silently.

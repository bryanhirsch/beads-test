# Syncing beads with GitHub in proxied-server mode

Findings from testing on 2026-12-18 with bd 1.3.4 / 1.4.0, Dolt 2.7.9, and this repo
(`git@github.com:bryanhirsch/beads-test.git`) as the Dolt remote.

## Summary

- In proxied-server mode, `bd sync`, `bd dolt push` and `bd dolt remote list` all refuse with
  `... is not supported in proxied-server mode`.
- The proxy still fronts a normal `dolt sql-server`, so Dolt's own stored procedures work through
  `bd sql`. Push, fetch, pull, diffs and time-travel queries against the remote all work.
- A full round trip (push from proxy → edit and push from a separate clone → pull back into proxy)
  succeeded.
- A second local clone in embedded mode is **not** needed. It would only add a second database to keep in sync.

## How it works with GitHub

GitHub runs no SQL. Dolt's `git+ssh://` remotes store the database as ordinary git objects under
dedicated refs:

| Ref | Purpose |
|---|---|
| `refs/dolt/data` | Dolt chunk/commit data |
| `refs/heads/__dolt_remote_info__` | Dolt remote metadata (shows up as a branch in the GitHub UI; do not delete) |

Push and fetch are plain git transfers over SSH. Every query runs locally against the fetched copy,
so `origin/main` reflects the last fetch, not live remote state.

Prerequisite: the git repo on GitHub must have at least one branch. Before `main` was pushed, a fetch
failed with `git remote has no branches ... initialize the repository with an initial branch/commit first`.

## Commands

The `origin` Dolt remote (`git+ssh://git@github.com/bryanhirsch/beads-test.git`) was already present
in the proxied database after `bd init` and a consented `bd dolt push --yes` attempt.

```bash
# Sync
bd sql "CALL DOLT_PULL('origin','main')"   # branch is required; DOLT_PULL('origin') errors
bd sql "CALL DOLT_PUSH('origin','main')"

# Inspect the remote (after a fetch)
bd sql "CALL DOLT_FETCH('origin')"
bd sql "SELECT name, url FROM dolt_remotes"
bd sql "SELECT name, hash FROM dolt_remote_branches"
bd sql "SELECT id, title FROM issues AS OF 'origin/main'"
bd sql "SELECT * FROM dolt_diff('main','origin/main','issues')"
bd sql "SELECT message FROM dolt_log('origin/main') LIMIT 5"

# Check local and remote heads match
bd sql "SELECT (SELECT hash FROM dolt_branches WHERE name='main')
             = (SELECT hash FROM dolt_remote_branches WHERE name='remotes/origin/main') AS in_sync"
```

## Setting up a new clone

`bd bootstrap` on a fresh `git clone` does **not** pull the beads database from GitHub in
proxied-server mode. It writes `sync.remote` to `.beads/config.yaml` but then creates a new, empty
database with unrelated history and no Dolt remote, so `DOLT_PULL` cannot merge with GitHub.
`bd init --remote <url> --reinit-local` (even with `--destroy-token`) refuses because `.beads/dolt`
already exists.

Working procedure: let bootstrap create the proxy scaffolding, then replace the empty database with a
Dolt clone while the proxy is stopped.

```bash
git clone git@github.com:bryanhirsch/beads-test.git beads-test2
cd beads-test2
bd bootstrap                      # creates proxy scaffolding (and an empty DB)
bd dolt stop
cd .beads/dolt
rm -rf beads_test                 # the empty DB bootstrap created; name = dolt_database in .beads/metadata.json
dolt clone git+ssh://git@github.com/bryanhirsch/beads-test.git beads_test
cd ../..
bd list                           # proxy restarts on demand
```

Verify the clone shares history with GitHub and has the remote:

```bash
bd sql "SELECT message FROM dolt_log LIMIT 3"   # should match the other clone
bd sql "SELECT name, url FROM dolt_remotes"     # origin -> git+ssh://...
```

Side effects to expect: bootstrap leaves an uncommitted `sync.remote` change in `.beads/config.yaml`
and an empty `.beads/embeddeddolt/` directory; both are harmless.

Tested: an issue created and pushed from `beads-test` appeared in `beads-test2` after
`CALL DOLT_PULL('origin','main')`; deleting it in `beads-test2`, pushing, and pulling back into
`beads-test` left both clones and GitHub in sync.

## Round-trip test

| Step | Result |
|---|---|
| Create issue, `CALL DOLT_PUSH('origin','main')` from proxy | Pushed |
| `dolt clone git+ssh://...` into a separate directory | 5s |
| Edit issue title, `dolt commit`, `dolt push origin main` from the clone | 22s, `main -> main` |
| `CALL DOLT_PULL('origin','main')` in proxy | 5s, `fast_forward=1, conflicts=0, merge successful` |
| `bd show` / `bd ready` | Showed the remotely edited title |
| Delete test issue, push, fetch, compare heads | `in_sync=1`, 0 issues on remote |

## Caveats

- **Not what `bd sync` does.** Raw `DOLT_PULL`/`DOLT_PUSH` skip `bd sync`'s conflict check, its
  recompute of the denormalized `is_blocked` flag, and its bounded retry on push races. After a pull
  that brings in dependency changes, `bd ready` may be stale.
- **Conflicts:** check the `conflicts` column returned by `DOLT_PULL`; non-zero means manual resolution.
- **Possibly intentional block.** Proxied-server mode is experimental and bd disables remotes there
  on purpose. The reason is unknown. Check upstream before relying on this for shared or Gas City workspaces.
- **One unexplained hang.** An early `dolt push` from a separate CLI clone showed a progress spinner
  for over 6 minutes and never completed. The clone was lost before it could be diagnosed. Later pushes
  took 5–22s.

## External server vs. GitHub remote

The DoltHub post [Introducing Proxied-Server Mode in Beads](https://www.dolthub.com/blog/2026-07-22-introducing-beads-proxied-server-mode/)
(2026-07-22) shows sharing beads in proxied-server mode with the `--proxied-server-external-*` flags:

```bash
export BEADS_PROXIED_SERVER_EXTERNAL_PASSWORD=...
bd init --proxied-server \
  --proxied-server-external-host <host>.dbs.hosted.doltdb.com \
  --proxied-server-external-port 3306 \
  --proxied-server-external-user root \
  --database beads_1 \
  --proxied-server-external-tls
```

This is **not** a remote. The proxy connects to a live Dolt SQL server, and the database lives there.
It cannot point at GitHub, because GitHub only stores git objects and does not run a MySQL-protocol server.

| | External server (blog) | GitHub remote (this doc) |
|---|---|---|
| Where the database lives | One live Dolt `sql-server` (e.g. Hosted Dolt) | A full copy on each machine; GitHub stores git objects |
| How machines share | Every `bd` command reads and writes the shared DB live | Each copy pushes and pulls through `refs/dolt/data` |
| Needs | Always-on server reachable on port 3306; credentials; online | Any git host with SSH access; works offline |
| Conflicts | None (single database) | Possible on pull; resolve by hand |
| Supported by bd in proxied mode | Yes (documented) | No: `bd sync`/`bd dolt push` are blocked; `bd sql` workaround only |

The post does not mention remotes, push/pull, `bd sync` or GitHub. It notes that proxied-server mode
"does not support everything that the other server modes do, some of this is by design", and that
missing features can be requested via a beads issue.

Options:

1. **Hosted Dolt / external server**: live sharing across machines and agents with no sync step.
   The server can also back itself up to GitHub through its own Dolt remote.
2. **Self-hosted `dolt sql-server`** reachable from your machines (e.g. over Tailscale), using the same
   external-host flags.
3. **GitHub remote via `bd sql`** (this doc): no hosting and works offline, but unsupported and manual.
   Fits a single user on one or two machines.

## Follow-ups

- Ask upstream (gastownhall/beads) for `bd sync` support in proxied-server mode.
- Optionally add shell aliases for the two sync commands.

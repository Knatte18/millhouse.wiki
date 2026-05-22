# V3 wiki module -- background

## Why

V2 wiki access is scattered: `_wiki.py` helpers, ad-hoc `git -C <wiki_path>` calls, and `wiki_lock` usage spread across dozens of scripts. Multiple worktree CC sessions can race on concurrent writes. There is no in-process cache -- every read hits disk.

## What the module does

Standalone document store. All mutations go through this module; no direct file writes to the wiki clone elsewhere.

Responsibilities:
- Read/write Home.md, proposal files, sidebar
- Mutex / wiki lock (serialises concurrent writes from multiple worktree sessions)
- Operations: `read-only` (no side effects), `commit` (write + local commit), `push` (commit + remote sync)
- In-process cache with event-based invalidation -- valid until `write_commit_push` or `sync_pull` is called; no TTL

API:
```
wiki.read(path) -> str
wiki.write_commit_push(files, message) -> sha
wiki.sync_pull() -> None
wiki.lock() / wiki.unlock()
```

## Layout

```
plugins/mill/scripts/
  _daemon.py          -- shared daemon base (lazy-start, socket/pipe, PID lifecycle)
  wiki/
    _client.py        -- caller-side: connect to daemon, send commands, get responses
    _server.py        -- daemon process: owns the git clone, serialises writes, holds cache
    _store.py         -- in-process document store (read/parse/render Home.md, proposals, sidebar)
    _sync.py          -- git operations: clone_or_init, pull, push, lock
```

`_server.py` (not `_daemon.py`) avoids naming collision with the shared base. The server is the wiki-specific daemon; `_daemon.py` is the reusable infrastructure both wiki and future modules share.

## Daemon design

- Lazy-start: `_client.py` checks if the server is running; starts it on first use via `_daemon.py`
- Orchestrator pays startup cost once per session; all subsequent calls are socket/pipe latency
- Multiple CC worktree sessions connect to the same server process -- serialisation happens inside the server
- Server exits after N seconds idle (configurable, default 600s)
- Cache invalidation: server holds the in-process store; cache is valid until `write_commit_push` or `sync_pull` is called -- the server knows when data is stale because all mutations go through it

## Migration path

V2 `_wiki.py` stays functional. V3 wiki module is a drop-in replacement: same function signatures, adds the daemon layer underneath. Scripts are ported one at a time. V2 is the fallback until all callers are on V3.

## Dependencies / open questions

- Socket vs named pipe for IPC on Windows -- named pipe is more idiomatic but socket is cross-platform
- Whether `_store.py` should own Home.md parsing (currently in `_tasks_md.py`) or delegate
- Test strategy: unit tests can test `_store.py` and `_sync.py` in isolation; integration tests need a real git repo fixture

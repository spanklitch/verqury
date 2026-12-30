# 0018. Search uses Node's built-in SQLite, in-process

- **Status:** Accepted
- **Date:** 2026-12-30
- **Supersedes:** [ADR-0006](0006-search-runs-out-of-process.md),
  [ADR-0008](0008-packaged-search-uses-electron-node.md)

## Context

Search ran the CLI under whatever `node` was on PATH, because `better-sqlite3` is a native
module that only loads in the Node version it was built for. ADR-0008 accepted that risk for a
developer audience. It then happened: a desktop moved from Node 20 to 24, every search failed,
and the app showed "Results (0)" with no error.

Electron 44 embeds Node 24, whose `node:sqlite` module includes FTS5. There is no longer a
native module to match.

## Decision

- `core/src/search.js` uses `node:sqlite`. `better-sqlite3` is removed.
- The app calls search in-process. The subprocess, `configureNode` and `$VERQURY_NODE` are gone.
- `runSearch` returns `{ hits, problem }`, and the sidebar shows `problem`.
- The app refreshes the index at startup, to catch up on changes made while it was closed.

## Consequences

- The installed app needs no `node` for search, and works whatever version is present.
- The index file format is unchanged, so existing indexes keep working.
- **Trade-off:** the CLI and the tests now need Node 22.16 or later. Node 20 is end-of-life.
- A refresh still blocks the main process while it runs, as the synchronous subprocess did.

## Alternatives considered

- **Rebuild `better-sqlite3` for Electron at package time**: the route ADR-0008 found blocked by
  electron-builder pruning the workspace.
- **Run the CLI under Electron's embedded Node**: works with `node:sqlite` too, but keeps a
  subprocess that no longer has a purpose.

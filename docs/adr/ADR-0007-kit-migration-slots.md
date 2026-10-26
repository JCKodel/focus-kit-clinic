# ADR-0007: Process slots filled during the kit migration

**Date:** 2026-10-26

Chosen by the agent during the focus-kit 2026.10.27 migration, on
2026-10-26, taking the kit's default where the documents said nothing.
The person may revisit each one.

## Context

focus-kit 2026.10.27 asks docs/05 §5 for slots the project never filled:
the Verify slot's slow tests, Context, Delivery review and Milestone
review. The documents did not settle them.

## Decision

* **Slow tests:** none. The Playwright tests, the slowest the project
  has, already run in `npm run verify`.
* **Context:** there is no `context/` folder yet. When the first item
  arrives, `context/` is listed in `.gitignore` before anything is put in
  it, because the repository is public on GitHub and git keeps a removed
  file in its history.
* **Delivery review:** a read-only agent on the session's model reads the
  whole delivery against its base: `git diff HEAD` of the delivery's
  paths, staged and unstaged, the commits a blocked delivery already made
  on its worktree's branch, and the files it created.
* **Milestone review:** the kit's readers, one per area, split by the
  feature folders of docs/01: `appointments`; `professionals` and
  `weeklyHours`; `clinic`, `signIn` and `health`; `src/server`, `src/lib`
  and `src/app`; `docs/` against the code. Readers and checker run on the
  session's model.

## Consequences

* Moving the Playwright tests out of verify names a slow tests command in
  docs/05 §5, run by each milestone review.
* Committing `context/` instead is a decision for when the repository
  becomes private, or when every item is safe to publish.
* A new feature folder joins one of the review's areas, or makes its own.

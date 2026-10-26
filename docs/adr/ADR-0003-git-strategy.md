# ADR-0003: Git strategy

**Date:** 2026-09-28

## Context

One person reviews every delivery, one delivery at a time. The kit offers
trunk, a branch per delivery, or a worktree per delivery.

## Decision

Trunk: every delivery is built on `main`. The agent stages and suggests the
commit message; the person reviews and commits. The agent never commits and
never merges.

## Consequences

* No merges and no conflicts between deliveries.
* Deliveries cannot be built in parallel. If that becomes needed, amend this
  ADR to a branch or a worktree per delivery.

## Amendment (2026-09-30)

The decision above is kept as history. It held up to and including the
`git-worktrees` delivery, the last one built on trunk.

### Context

Building one delivery at a time is now the limit: the person wants several
deliveries built at once, each one reverting in one step. The first
consequence above foresaw it: "if that becomes needed, amend this ADR".

### Decision

A worktree per delivery. `/propose <slug>` creates it from the main folder
with `git worktree add ../focus-kit-clinic-<slug> -b <slug> main`, and
writes the page and the docs/06 mark there. `/apply <slug>` runs in a fresh
session opened in that folder. The person commits the delivery on branch
`<slug>`, then from the main folder runs `git merge --no-ff <slug>` into
`main`: one merge per delivery. The person resolves any conflict, then runs
`git worktree remove ../focus-kit-clinic-<slug>` and `git branch -d <slug>`.

The agent stages and suggests the commit message. It never commits, merges,
resolves a merge conflict or removes a worktree. docs/05 §5 holds the
commands.

### Consequences

* Reverting a delivery is `git revert -m 1 <merge>`.
* `docs/06` is edited by every delivery, so two deliveries in flight can
  conflict on neighbouring queue lines. The person resolves it by keeping
  both marks.
* Before building two deliveries at once, the person checks that they do
  not touch the same files.
* Each worktree costs a folder and its own `node_modules`.
* The e2e ports (3100 and 5174, in `playwright.config.ts`) and the e2e
  database (`e2eDatabasePath`, in the system temp folder) are shared by
  every worktree today. Whether that needs a fix is decided after
  worktrees have been used in parallel.

## Amendment (2026-10-26)

The amendment above is kept as history. Its sibling worktrees
(`../focus-kit-clinic-<slug>`, branch `<slug>`) end with this one; no
delivery was in flight in them when it was written.

### Context

focus-kit 2026.10.27 claims a line with `claim.sh` and reads the queue
with `queue.sh`. Both expect a worktree per delivery to live in a
container: the checkout in `main/`, the bare repository and every
delivery's worktree in a hidden folder beside it, each delivery on a
prefixed branch created on origin. A worktree made by hand beside the
project, on a branch without the prefix, is invisible to them: `queue.sh`
does not see the line as taken, and `claim.sh` would start a second
worktree for it. The person chose the kit's container over keeping the
siblings.

### Decision

A worktree per delivery, in the kit's container:

* the folder `focus-kit-clinic/` holds `main/`, the checkout of `main`,
  and the hidden folder `.focus-kit/`, which holds the bare repository
  (`.focus-kit/repo.git/`) and each delivery's worktree
  (`.focus-kit/worktrees/<slug>/`);
* a delivery's branch is `focus-kit/<slug>`;
* `/propose <slug>`, in a session opened in `main/`, claims the line with
  `claim.sh`, which creates the worktree from origin's main branch and the
  branch on origin, so the line is taken in every clone, and writes the
  page and the docs/06 mark in the worktree. `/apply <slug>` runs in a
  session opened in the worktree, never in `main/`.

The clone is converted by hand, once, by docs/manuals/move-into-container.md,
which also lets a session in `main/` edit `.focus-kit/worktrees/`. The agent
moves no folder.

Kept from the amendment of 2026-09-30: the person commits the delivery on
its branch, then in `main/` runs `git merge --no-ff focus-kit/<slug>` into
`main`, one merge per delivery, resolves any conflict, then runs
`git worktree remove ../.focus-kit/worktrees/<slug>` and
`git branch -d focus-kit/<slug>`. The agent stages and suggests the commit message.
It never commits, merges, resolves a merge conflict or removes a worktree.
docs/05 §5 holds the commands.

### Consequences

* Until the conversion is done, /propose does not claim: `claim.sh` must
  run from `main/`, and run from the plain checkout it would put the
  worktree outside the project.
* Every delivery starts from `origin/main`, so a commit on `main` reaches
  the next delivery only once it is pushed.
* A delivery's branch is on origin from its claim; after the merge the
  person deletes it there too (`git push origin --delete focus-kit/<slug>`).
* The merge commit's default message becomes
  `Merge branch 'focus-kit/<slug>'`.
* Reverting a delivery is still `git revert -m 1 <merge>`. The other
  consequences of 2026-09-30 still hold: neighbouring docs/06 lines can
  conflict, each worktree has its own `node_modules`, and the e2e ports
  and database are shared by every worktree.

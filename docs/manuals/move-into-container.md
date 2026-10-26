# Move this clone into the worktree container

## What it does and when

Turns the plain checkout `/Volumes/Data/Projects/focus-kit-clinic` (a
`.git` folder inside it) into the container docs/05 §5's Git slot asks
for (ADR-0003, amendment of 2026-10-26):

    focus-kit-clinic/
      .focus-kit/repo.git/          the repository, bare
      .focus-kit/worktrees/<slug>/  one worktree per delivery, branch focus-kit/<slug>
      main/                         the checkout of main: everything the folder holds today

Run it once, before the next /propose. Until then /propose does not
claim: `claim.sh` must run from `main/`, and run from the plain checkout
it would put the worktree outside the project, in
`/Volumes/Data/Projects/.focus-kit/worktrees/`. The worktrees themselves
are created later, one per delivery, by /propose through `claim.sh`; this
manual creates none.

`~/Projects` is a link to `/Volumes/Data/Projects`; the commands use the
real path, which is the one git and Claude Code record.

## What must be in place

- No Claude Code session, terminal, editor or `npm run dev` with its
  folder inside `focus-kit-clinic/`. After the move the code is in
  `focus-kit-clinic/main/`; reopen them there.
- `main` checked out, and `git status` showing nothing you do not expect.
  What is uncommitted or staged survives the move, but a clean tree is
  easier to check afterwards.
- `main` pushed: `claim.sh` starts every delivery from `origin/main`, so a
  commit that is only local is missing from every new worktree. Today
  `main` is one commit ahead of origin (the kit update).
- No delivery in flight: `git worktree list` shows only this folder, and
  no `../focus-kit-clinic-<slug>` folder from the old layout exists.
- Nothing named `main` or `.focus-kit` at the folder's top level.

## Commands, in order

    cd /Volumes/Data/Projects/focus-kit-clinic
    git push origin main
    git worktree prune
    mkdir .focus-kit
    mv .git .focus-kit/repo.git
    git -C .focus-kit/repo.git config core.bare true
    git -C .focus-kit/repo.git worktree add --no-checkout /Volumes/Data/Projects/focus-kit-clinic/main main
    for f in * .[!.]*; do case "$f" in main|.focus-kit) ;; *) mv "$f" main/ ;; esac; done
    mv .focus-kit/repo.git/index .focus-kit/repo.git/worktrees/main/index
    mkdir .focus-kit/worktrees

The loop moves every entry except `main` and `.focus-kit` into `main/`,
the ignored ones included: `data/` (the local database), `node_modules/`,
`dist/` and `test-results/` go along, so `npm run dev` works in `main/`
without `npm ci` or `npm run setup`.

Then let a session opened in `main/`, where /propose runs, edit the
delivery worktrees, which sit outside `main/`. In Claude Code, create
`main/.claude/settings.json` with:

    {
      "permissions": {
        "additionalDirectories": ["../.focus-kit/worktrees"]
      }
    }

Then, in `main/`, delete the `Not converted yet` bullet at the end of
docs/05 §5's Git slot: /propose follows that slot, and while the bullet
is there it does not claim. Commit the settings file and that edit
together, and push, so every worktree created afterwards has both:

    cd /Volumes/Data/Projects/focus-kit-clinic/main
    git add .claude/settings.json docs/05-Process.md
    git commit -m "Move the clone into the worktree container"
    git push origin main

 If Claude Code still asks for folder permission there, put the
absolute path, `/Volumes/Data/Projects/focus-kit-clinic/.focus-kit/worktrees`,
in `permissions.additionalDirectories` of `main/.claude/settings.local.json`.
Another host needs its own equivalent: write access to
`../.focus-kit/worktrees` for a session opened in `main/`.

Claude Code keeps its memory by the folder a session opens, so a session
in `main/` does not find the one of `focus-kit-clinic/`. Before the first
new session, copy it:

    mkdir -p ~/.claude/projects/-Volumes-Data-Projects-focus-kit-clinic-main
    cp -R ~/.claude/projects/-Volumes-Data-Projects-focus-kit-clinic/memory ~/.claude/projects/-Volumes-Data-Projects-focus-kit-clinic-main/

From then on, /propose runs in a session opened in
`/Volumes/Data/Projects/focus-kit-clinic/main`, and /apply in a session
opened in the worktree /propose printed,
`/Volumes/Data/Projects/focus-kit-clinic/.focus-kit/worktrees/<slug>`.

## How to tell it worked

- `ls -A /Volumes/Data/Projects/focus-kit-clinic` shows only `.focus-kit`
  and `main`.
- `git -C /Volumes/Data/Projects/focus-kit-clinic/main status` shows what
  the folder showed before the move, staged entries included, and says
  `main` is up to date with `origin/main`.
- `git -C /Volumes/Data/Projects/focus-kit-clinic/main worktree list`
  shows the bare repository and `main/` on `[main]`.
- In `main/`,
  `git -c "alias.fq=!sh .agents/skills/propose/scripts/queue.sh" fq worktree .focus-kit focus-kit/`
  reads the queue with no error and names the next line. Do not test
  `claim.sh` by hand: it pushes a branch, which claims a line.

## How to undo it

With no session open and no delivery worktree in `.focus-kit/worktrees/`
(a delivery in flight is merged or removed first):

    cd /Volumes/Data/Projects/focus-kit-clinic
    for f in main/* main/.[!.]*; do case "$f" in main/.git) ;; *) mv "$f" . ;; esac; done
    mv .focus-kit/repo.git/worktrees/main/index .focus-kit/repo.git/index
    git -C .focus-kit/repo.git worktree remove --force /Volumes/Data/Projects/focus-kit-clinic/main
    mv .focus-kit/repo.git .git
    git config core.bare false
    rmdir .focus-kit/worktrees .focus-kit

Check with `git status`, which shows what `main/` showed. The
`remove --force` only drops the registration and the `.git` file of the
emptied `main/`, since everything else has left it. The Git slot of
docs/05 and ADR-0003 still describe the container; going back to plain
checkouts is a new amendment of ADR-0003.

## What breaks if a step is skipped

- Without `git push origin main`, every delivery starts from an
  `origin/main` that lacks the local commits.
- Without `core.bare true`, git treats `.focus-kit/repo.git` as a
  repository with a working tree and refuses to add `main/` on `main`.
- Without moving the index, `git status` in `main/` shows every file as
  deleted and again as new, and what was staged is lost from the stage.
- Without the `additionalDirectories` setting, a /propose run in `main/`
  asks for permission at every file it writes in the delivery's worktree.
- Without copying the memory, the first session in `main/` starts with
  none of what earlier sessions remembered.

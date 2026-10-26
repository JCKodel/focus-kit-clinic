# Run from a fresh clone

## What it does and when

Starts the app on the developer's machine: the client (Vite) and the
server (Node) together, with a local SQLite file in `data/`. Use it on a
fresh clone, and in a new delivery worktree, whose `data/` starts empty
because `data/` is not in git. `npm run verify` does not need any of this:
the e2e run sets up its own throwaway database.

## What must be in place

- Node 24 or later (`node -v`), as `package.json` asks.
- The repository cloned, or the delivery's worktree created; a terminal
  in its folder.
- Ports 3000 (server) and 5173 (Vite) free. `PORT` changes the server's
  port, and Vite's proxy follows it.

## Commands, in order

1. `npm ci`, when `node_modules/` is missing.
2. `npm run setup`, once per database: it asks the clinic name, the time
   zone (an IANA name such as `Europe/Lisbon`), the appointment length in
   minutes (30 when left empty), the owner's email and password, and
   creates `data/clinic.sqlite`. Run against a database that already has a
   clinic, it refuses and changes nothing.
3. `npm run dev`: the server and Vite together; migrations apply at start.
   Stop it with Ctrl+C.

## How to tell it worked

- `npm run setup` ends with `Clinic <name> is set up. Sign in at /owner.`
- With `npm run dev` running, the address Vite prints
  (`http://localhost:5173`) shows the client's booking screen, and
  `/owner` shows the owner's sign in, which accepts the email and password
  given to setup.

## How to undo it

Stop `npm run dev` with Ctrl+C. To start again from no clinic, delete
`data/clinic.sqlite` (it holds every booking made locally) and run
`npm run setup` again. `npm ci` is undone by deleting `node_modules/`.

## What breaks if a step is skipped

- Without `npm ci`, `npm run dev` fails at once: Vite and the server's
  dependencies are missing.
- Without `npm run setup`, the app starts but has no clinic: the owner
  cannot sign in and no client can book.

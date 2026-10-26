# focus-kit-clinic

A scheduling app for one neighbourhood clinic: clients book and cancel from
their phones, the owner manages professionals and their weekly hours. Prose in
English; identifiers in English.

## Read before acting
- the product: docs/00 · the vocabulary: docs/03
- how it is built: docs/01 · the server: docs/02
- style and tests: docs/04 · process: docs/05 · queue: docs/06
- running it, and what a person does by hand (publish, roll back):
  docs/manuals/

## Non-negotiables
- Every business rule is a pure use case with a test. The server enforces
  it; the client reuses it only for display (docs/01).
- No payments, no notifications, no health data, one clinic (docs/00).
- A client has no account: a name, a phone number, a booking code, nothing
  more (ADR-0004).
- Instants are stored in UTC and reasoned in the clinic time (docs/03).
- No paid service (ADR-0001).
- An open decision in docs/00 is asked, never assumed.
- One delivery = one page in work/<slug>.md: /propose to define, /apply
  to build. Code changes only inside /apply: a change asked outside it,
  however small, becomes a `[ ]` line in docs/06, with a draft page for
  what the line cannot hold, and the answer stops there, naming /propose
  (docs/05 §2).
- No em dash in any text a user reads (docs/04).
- The agent stages and suggests the commit message. It never commits,
  merges, resolves a merge conflict or removes a worktree (ADR-0003).
- Stage only this delivery's changes as docs/05 §6 says; preserve unrelated
  edits and existing index entries.

## Do not rebuild
- Nothing removed yet.

## How to work
- FOCUS whole, one folder per feature in `src/features/`; client code never
  imports `*.server.ts` (docs/01, ADR-0002).
- Errors are `Result` values from repository to view; `throw` is never flow.
- `npm run verify` before declaring anything done.
- Abstraction on the second concrete occurrence, and the delivery says
  which was the first (docs/01).
- Ambiguity → ask. Documents are living: a delivery that changes behaviour
  updates the document that owns it, in the same delivery.
- Asked where things stand, answer from docs/06 and work/, and from the
  delivery branches after `git fetch`: the lines in flight, their marks,
  and the next command, as this host invokes it.
  Asked what a delivery decided or why, answer from its page and the
  ADRs it names.

# Decisions

Durable product and architecture decisions, oldest first.

## Foundations

- **Server-side storage.** Collections, rounds and answers live on the server so every device sees the same history: SQLite in the container and D1 on Cloudflare Workers.
- **Portable runtime.** The container uses Node's built-in `node:sqlite`, so it needs no database service. Cloudflare has its own entry point on D1. The original static Sites packaging entry stays intact.
- **Immutable history.** Each round keeps its own copy of the cards it started with, and a later round starts with the cards kept in the previous one. (Rating rounds, added on 2026-11-07, carry every card forward.) Undo marks an answer as undone instead of deleting it.
- **Container trust boundary.** An access proxy in front of the container authenticates users. The container has no accounts and never trusts identity headers, so it must be reachable only through that proxy. Writes must come from one configured HTTPS origin. That check prevents cross-site request forgery but isn't authentication.

## 2026-11-01: Cloudflare hosting

- **Workers and D1** are the cloud host, and container hosting remains supported.
- **Authentication by hostname.** The app hostname sits behind Cloudflare Access, and the Worker verifies the signed Access token itself. A separate API hostname accepts named, revocable bearer keys. Keys are created and revoked only in the signed-in app, shown once and stored as SHA-256 digests.
- **Key defaults.** New keys are read-only and expire after 90 days unless the owner picks read/write, 30 days or no expiry.
- **Card context.** Cards gain an optional description, pros and cons. Older cards read as having none, so no destructive migration was needed, and edits keep card IDs stable.

## 2026-11-03: Sort plans and revisions

- **Plans belong to each sort.** A collection is a reusable set of cards. Each sort has its own plan: one round named Round 1 by default, with custom names, optional keep limits and more rounds added at any time.
- **Changing the past forks.** Changing an answer after later rounds exist creates a revised path. The original answers and later rounds stay intact, and a round's keep limit can't change once it has started.
- **Skip for now** moves a card to the end of the current round's queue without recording an answer or using up a keep, and it persists across devices.
- **Dark draggable cards.** Cards are dark navy with light text and follow the finger, glowing green toward Keep and red toward Let go. A release past the threshold commits; anything short snaps back, and only completed actions are saved.
- **Safe migrations and concurrency.** Schema changes are additive and tested on both runtimes before any production migration. Forks copy the full answer history, writes check the revision they were based on, and conflicting writes fail without partial changes.

## 2026-11-06: Portable transfer

- **Explicit import and export, no automatic sync.** The website and the native app exchange versioned `.sift.json` archives. Accounts and databases stay separate.
- **Imports never overwrite.** Imports are previewed and atomic. Identical records are skipped, and conflicting ones become separate complete versions. No secrets, CloudKit state or account bindings travel in a file.
- **Recorded state, not invented chronology.** The website stores no full event stream. Where it lacks one, an export adds normalization actions that reproduce the recorded plan and queue state. Those actions take their timestamps from stored row times, so they don't claim to be the original sequence of events.

## 2026-11-07: Numeric values and rating rounds

- **Numeric facts belong to cards, ratings to rounds.** Collections define numeric fields such as cost or weight, with optional per-card values. Rating answers belong to a specific round and path.
- **Rating rounds.** Each uses a fixed named scale (default 0–10, step 1) instead of a keep limit and carries every card into the next round. Only an explicit Save records an answer, and zero is a valid answer distinct from unanswered.
- **Explicit version gates.** Records with numeric data use transfer version 2, and everything else stays version 1. New readers accept both, and older apps reject version 2 instead of silently dropping numeric data.

## 2026-11-20: Public release

- **Fresh history.** The public repository started from one clean commit, because the private history carries personal identifiers. Later changes are synced file by file, each push approved by the owner and preceded by a leak check.
- **Hostnames come from configuration.** The Worker reads its hostnames from `SIFT_APP_HOST` and `SIFT_API_HOST` and refuses requests without them, so the repository carries only placeholders.

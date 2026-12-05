# Roadmap

Product direction and milestones. Actionable AI work is tracked in a local Beads issue store, which is not part of the public repository.

## Next, each needing owner approval

- **Alerting.** Add an uptime check and alerts before anyone else relies on the hosted copy.
- **One API implementation.** `server/index.js` and `cloudflare/index.js` duplicate the API. Move to one shared request core with two storage adapters.
- **Public privacy and support pages.** Decide the public contact and data-removal policy, then plan the Cloudflare Access change that makes only those two pages public.
- **Public read-only demo.** Visitors can't use the Access-protected site. A demo mode with sample data would need its own security review.
- **Capacity.** Measure production CPU on the Workers Free plan with realistic libraries and first requests.
- **Physical devices.** Verify home-screen installation on iPhone and iPad, launching the installed app, and Access session renewal.

## Shipped

- **2026-12-04: showcase cleanup.** Final README; internal QA captures, superseded plans and tracker data removed from the public repository.
- **2026-11-26: configured hostnames and refreshed UI.** Hostnames come from configuration and the Worker fails closed without them. A cleaner interface, a front end split into views, dialogs, components and libraries, and History grouped by sort.
- **2026-11-21: public repository.** Fresh-history source release with CI.
- **2026-11-09: collection actions and responsive forms.** Start or Resume as the primary action, compact icon actions with accessible names, and round and rating forms that resize without overlap.
- **2026-11-09: numeric values and rating rounds.** Cards carry numeric facts such as cost or weight, and rating rounds score every card on a named scale. Archives with numeric data use transfer version 2, so older apps reject that data instead of dropping it.
- **2026-11-06: portable transfer.** Export one collection with its history, or the whole library, as `.sift.json`. Imports are previewed, skip identical data and keep conflicts as separate versions.
- **2026-11-03: round plans, review and compact phones.** Named rounds with optional keep limits, browsing and changing earlier answers through revised paths, Skip for now, draggable dark cards, and a compact phone layout.
- **2026-11-02: mobile and PWA reliability.** Safe swipe handling (scrolling, cancelled and multitouch gestures never record choices), offline read-only mode with reconnect checks, and reuse of imported Access signing keys in the Worker.
- **2026-11-01: Cloudflare launch.** Workers and D1 with Cloudflare Access for the app and revocable, hashed bearer keys for the API. Also shipped: optional card descriptions, pros and cons, and H/L/Z keyboard shortcuts.
- **First version.** Sorting, collections and history, keep limits, offline read-only browsing and container hosting on Node.js with SQLite, under the MIT license.

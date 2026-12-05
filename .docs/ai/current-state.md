# Current state

Last updated 2026-12-04. These notes are written for the project owner, and AI coding agents keep them current between sessions. Release receipts are in [`docs/cloudflare-deployment.md`](../../docs/cloudflare-deployment.md) and [`docs/reviews/`](../../docs/reviews/).

## Live site

- Released 2026-11-26 with owner approval. The Worker now reads its two hostnames from `SIFT_APP_HOST` and `SIFT_API_HOST` and refuses requests without them. The release also shipped the refreshed web UI and the front-end restructure.
- Checks after release: all D1 tables matched their pre-release fingerprints, no migration was needed, anonymous app requests redirect to Cloudflare Access, and the API rejects requests without a valid key.
- Still open: an owner sign-in check that the refreshed UI loads.
- Rollback is code-only to the previous Worker version, keeping all data. The production config, D1 backups and raw receipts stay in a git-ignored, owner-only folder on the operator's machine.

## Public repository

- Published 2026-11-21 at https://github.com/TaylorFinklea/sift as a fresh history, so earlier commits with personal identifiers never left the private working repository. CI runs the build and full test suite on every push to `main` and every pull request.
- Changes reach the public repository by syncing files from the private working copy. Each push needs owner approval and passes a leak check first (gitleaks, plus searches for the owner's email and personal hostnames).
- Cleaned for showcase on 2026-12-04: the README is final, and internal QA captures, superseded plans and task-tracker data were removed.

## Native iPhone app

- Sift Sorter lives in a separate repository. Build 1.0(4) is in private TestFlight testing and shares the `.sift.json` transfer format with the website.

## App Store preparation

- The Worker can serve `/privacy` and `/support` without sign-in, but Cloudflare Access still guards the whole app hostname, so both pages stay private for now.
- Before they go public, the owner needs to decide on a public contact and data-removal policy. A Cloudflare Access change then needs its own plan and approval. Nothing has been submitted to App Review.

## Not yet verified

- No uptime monitoring or alerts.
- Production CPU headroom on the Workers Free plan with realistic library sizes.
- Installing the PWA on a physical iPhone or iPad, and renewing the Access session from the installed app.
- Live sync between two native devices, and several native layout cases (landscape, large accessibility text, physical devices).

# 0027 — The bet closes, the doors stay open

Date: 2026-12-15
Spec: none — a direction-level call (kill/ship, pricing), recorded per R4.

Position: **Tondo is no longer pursued commercially.** The owner's call, recorded rather
than re-argued: the app keeps running — `dailytondo.com` and the App Store listing stay
live, the daily work keeps publishing — but nobody expects it to make money. From here it
is a hobby project, kept for amusement.

This closes the bet without a verdict. The Sep 30, 2026 kill review that `decisions/0020`
set was never written: no `decisions/` entry, no `SHIPLOG.md` row after the 2026-09-16
release row. The last scoreboard on record, so nobody reconstructs a friendlier one later:

- App live on the App Store: **yes**, 1.2 released 2026-09-16.
- Ranked keywords: **0 of 3** at the pre-release baseline (2026-09-15, `decisions/0026`).
  Not re-run after release.
- Teardown posts: **0 of 4** at the Aug 31 review. None logged since.
- User conversations: **0 of 5** as recorded on Aug 31; `user-research/0009` later graded
  the August DM exchanges as 3 clean + 1 borderline.
- Installs: never recorded in this repo.

`BET.md`'s prediction (ASO alone reaches 50 installs by Sep 30) is therefore **unread, not
confirmed and not falsified** — the review that would have read it did not happen. This
entry does not hold it now. It retires it.

## What this retires

- **`BET.md`** — closed. Its thresholds, its single distribution channel and its deferred
  "New" slot stop gating anything. R2 (bet before commit) is retired with it.
- **The kill review** — not held, not rescheduled. `decisions/0020`'s deadline lapses.
- **The traction scoreboard** — posts, keywords, conversations, installs are no longer
  scored, at session start or anywhere else. `decisions/0026`'s three terms stop being
  counted; `script/aso-rank` stays in the tree as a tool nothing reads.
- **Premium unlock** — dropped, not parked. No billing, no StoreKit/IAP, no ads. The app
  is free and stays free.
- **Predictions keyed to the kill review or to `BET.md`'s five conversations** in earlier
  entries (0001, 0003–0008, 0010–0013, 0019, 0022, 0023) go unread. Those files are not
  rewritten — they record what was believed when.
- **`decisions/0007`'s second-rename hold** was keyed to the kill review, to protect
  keyword ranking for the bet. That reason is gone. A rename still needs its own entry.

## What stays

- The app, live and free, with the daily publish job running.
- The craft rules: hand-written editorial text, no AI-generated descriptions, the stack,
  the Better-bucket quality bars.
- The working process: specs before features, WIP = 1, one "New" slot (now named in a
  `decisions/` entry instead of `BET.md`), `decisions/` for direction calls, `SHIPLOG.md`
  rows with receipts.
- Session-start gate 6 (backups, secrets, error tracking, privacy labels) — real readers
  still use the app.

## Prediction (falsifiable, time-bound)

Through **Jun 30, 2027**: `dailytondo.com` and the App Store listing are still live and
free, a new work still publishes daily, and the repo holds no billing code, no ads and no
monetization spec. Falsified if the app is taken down or left to stop publishing, or if a
premium / pricing / threshold document is reopened, before that date — either would mean
"keep it running as a hobby" was not the stable position this entry says it is.

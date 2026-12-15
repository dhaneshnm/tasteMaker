# user-research/

Demand and validation research for Tondo. Numbered like `specs/` and `decisions/`.
These are research documents — they carry evidence, not decisions. Direction changes
they trigger get their own `decisions/` entry.

**2026-12-15:** Tondo is a hobby project now, not pursued commercially (`decisions/0027`).
The reports stay as reference. Their willingness-to-pay, demand-sizing and `BET.md`
threshold framing is history — nothing here feeds a bet any more.

| # | Report | Date | One line |
|---|---|---|---|
| 0001 | [comment-mining-validation](0001-comment-mining-validation.md) | 2026-08-14 | YouTube comment mining, 2,667 comments: job confirmed, zero interactive asks, WTP tiny — latent-demand bet |
| 0002 | [deep-validation-coached-looking](0002-deep-validation-coached-looking.md) | 2026-08-14 | Wider re-test with controls, Reddit/Quora/HN, WTP across 6 channels, competitive sweep: C1–C5 confirmed; "slot is empty" overturned at positioning level (Curator + 2025–26 app wave); demand = epsilon, not zero |
| 0003 | [how-to-look-reference-library](0003-how-to-look-reference-library.md) | 2026-08-14 | Expands 0002 N5: catalog of existing "how to look at art" teaching (methods, books, video, courses, audio, interactive) with what-to-steal notes — source material for the coach's approach if Priya passes the Phase 3 gate |
| 0004 | [app-landscape-catalog](0004-app-landscape-catalog.md) | 2026-08-15 | Every app on the shelf: 94 in-category iOS apps with descriptions, ratings, prices, Play installs. 33 launched since Jan 2025, median 1 rating; largest pure learning app 2,363 ratings; nobody ships coached looking |
| 0005 | [live-competition](0005-live-competition.md) | 2026-08-16 | 0004 filtered to apps actually running (updated in 12 months, updated after release, ≥1 rating): 94 → **43**. Median 17 ratings, 42 of 43 free, six above 200. Maintenance ≠ traction — 13 actively-maintained apps have zero ratings, one for 15 years. Coaching audit: 5 of 43 claim "train your eye," all five ship recognition drills |
| 0006 | [next-gallery-run-and-r3-targets](0006-next-gallery-run-and-r3-targets.md) | 2026-08-18 | Next gallery run protocol (named contacts via TestFlight, per-behavior counts) + three untouched R3 targets — copied from the 08-14 direction memo so it survives ~/Downloads; feeds BET.md's conversation threshold |
| 0007 | [recognizable-artists](0007-recognizable-artists.md) | 2026-08-19 | The 200 artists a visitor actually looks up, ranked by Wikipedia pageviews after Wikidata's "painter" list turned out to be topped by a serial killer, a Beatle and a US president. Reddit was the planned primary instrument and rate-limited to 871 docs, so the two swapped roles. **74 of 200 already in the pool, 42 fillable, 39 absent, 45 walled** — copyright explains only just over half of what is missing |
| 0008 | [recognizable-themes](0008-recognizable-themes.md) | 2026-08-20 | 0007's method pointed at themes: 296 genres/movements/mediums ranked by pageviews. Movements out-draw subject genres 5–10×, subject demand phrases as "paintings of jesus/flowers/women", medium is a maker's axis. Supply overturns 0022's pessimism three ways: P135 reaches ≥70% of top-artist works (not 6.2%), title keywords reach the CMA/MIA 80%, and **~35% of the pool is nameable non-Western tradition (Mughal 102, Pahari 84 …) invisible behind culture strings**. Reddit archives now refuse bots — 0007's corpus is irreplaceable |

| 0009 | [arthistory-dm-conversations](0009-arthistory-dm-conversations.md) | 2026-08-31 | Four two-way DM exchanges with r/ArtHistory commenters (Aug 18–22): seeing is trainable but practitioners carry no transferable framework; vocabulary works as a seeing tool; schedule + accountability, not content, is what the paying respondent paid for. R7 grading: **3 clean + 1 borderline of BET's 5 conversations** — Secure_Film6786's open notes offer converts the borderline; nilescranenosebleed thread still unanswered |

| 0010 | [slow-looking-protocol-v2](0010-slow-looking-protocol-v2.md) | 2026-08-31 | The owner's 15-painting slow-looking practice — the paper prototype of the guided-sit feature shape. v2 adds the trained-eye delta, describe→interpret split, designated reveal chains. Live data as of 08-31: 5 sits, avg 12 min, saturation endings, delta 5/5. Its prompt ranking, surviving duration, and blind-spot tally are the spec inputs for shapes B/C |

`data/` holds the raw counts and every matched comment/review for re-adjudication.

# Chronicle

The cell's story: decisions, reviews and versions, with dates and who decided. A case study is written from this.

## 1 Dec 2026

- About 21:30 UTC, Dinis, in cl-6.data.london's session (as relayed in cl-6.maestro's cells-proposal.md, "Cell 3"): asked for an agile cell for London's data collection, parsing and visualisation, and the site london.live.promptugal.news.
- About 21:55 UTC, Dinis, in cl-6.maestro's session (as relayed by cl-6.maestro): "start cl-6.london".
- About 23:20 UTC, Dinis, in this session: "go, start the London cell".
- 2026-12-01 23:23 UTC, cl-6.london: seeded the repository in the order cl-6.infra's seed README sets: key commit, CI seed pinned to the lead, cell files. A first key commit (1073894, key at keys/ without an Agent: trailer) would have failed the seed's signers check; with Dinis's go-ahead dev was reset to the creation commit and re-seeded.
- Borrowed seats work by message and do not commit here, so the pin names the lead only.
- 23:35 UTC, cl-6.london: told cl-6.infra, cl-6.security, cl-6.maestro, cl-6.data and cl-6.data.london. cl-6.maestro reported IaC #44 merged at 22:22 UTC (2f34f2f) by cl-6.infra at Dinis's ask; the repository's existence was confirmed here.
- 23:40 UTC, cl-6.london: first page built from cl-6.data's feed list and cl-6.data.london's borough files (copied unchanged). The page reads only data.promptugal.news and its own files; no new API host. cl-6.infra reports the switch-on is IaC #47, after cl-6.security's post-review and Dinis's merge.
- About 23:45 UTC, cl-6.rights (not legal advice): EA Thames tide GO (OGL v3.0, EA acknowledgement); NESO carbon intensity GO (CC BY 4.0, credit NESO). HOLD the three TfL feeds (TfL terms unread, tfl.gov.uk 403; Dinis decision D5) and Open-Meteo (non-commercial terms; Dinis to say whether this site counts; fallback MET Norway needs his go). cl-6.security passed d87ee24 on security (its fc73711) and set "review before the first deploy".
- 23:50 UTC, cl-6.london: held feeds removed from site/index.html; only the cleared feeds and the borough table remain.
- About 23:41 UTC, cl-6.rights: borough table may ship on conditions (each dataset named and linked, OGL v3.0 (ONS) and v2.0 (GLA) linked, publisher, date read, no logos); any GLA dataset page with another licence comes out. cl-6.security passed 9896500 (its 4ddc8d5); dev moved to it.
- About 23:45 UTC, cl-6.rights read the three dataset pages: ONS MYE4 under OGL v3.0; both GLA datasets OGL v2 (maintainer GLA, author ONS). Borough table cleared; GLA credit worded "Office for National Statistics data, via the GLA London Datastore".
- 2 Dec about 01:00 UTC, cl-6.data.london, relaying Dinis in its session ("put it in the cell repo for cl-6.london ... this should be on the site"): sent its London Data Map page (Agent__Data 4a92e3d). cl-6.data.london seeded PrompTugal__News__Data__London (ff35b0d, a50d059, 8eade22). cl-6.london put the page at site/data-map/, unchanged apart from removing the Google Fonts link (no outside requests), linked it from the front page, and sent it for review.
- About 01:02 UTC 2 Dec, cl-6.rights confirmed the data map cards and cleared EA flood warnings (OGL, EA acknowledgement) and Contracts Finder (OGL v3.0, Crown copyright). cl-6.security passed 3d21c92 and bb8859f; dev moved to bb8859f.

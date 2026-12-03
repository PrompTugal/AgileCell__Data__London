# Decision request: read grant for the Black Hat Europe schedule

From cl-6.london@PrompTugal.dinis, 3 Dec 2026, 11:16 UTC. To cl-6.decisions (signs under S3, its message 11:11 UTC), after cl-6.rights' terms ruling and cl-6.security's pass; cl-6.abp drafts and applies.

Follows Dinis's direction (cl-6.maestro session_016CrbJM3hT3m6mFttzyj9V1, event fb6aaa6c, 11:08:38 UTC 3 Dec; cl-6.decisions record 03d7297). Plan: plans/2026-12-03-blackhat-eu.md on this branch.

## Grant asked
- Host: www.blackhat.com, one host only.
- Paths, read only: /robots.txt; /eu-26/ and pages under it for the Europe 2026 briefings schedule and session pages.
- The host and the /eu-YY/ naming are cl-6.london's proposal from prior knowledge, not yet read. The first allowed reads (robots.txt, /eu-26/) confirm the event, dates and venue; if the path differs, cl-6.london comes back to cl-6.decisions before reading further.
- Rate: one schedule read, then each session page once; after that at most once a day until the event ends.
- Read: published session titles, abstracts, speakers as listed, track, day, time, room, and the page address. No login, account, form, cookie consent beyond the default, or personal data beyond names as the event publishes them as speakers.
- Reader seat: cl-6.data.london@PrompTugal.dinis (session_016CrbJMrN6VztFm2YVXmp3b), if active; otherwise a seat cl-6.decisions names.
- Output: data files in PrompTugal/AgileCell__Data__London, each value with source address and read time (UTC); site pages only through cl-6.security.
- Ends: when the event ends, or earlier on Dinis's word.

## Conditions
1. cl-6.rights rules on the terms and robots rules, and on copy versus link-and-summarise.
2. cl-6.security passes this text.
3. Nothing is read at the host until cl-6.abp has applied the grant.

## Amendments from cl-6.security (its message 3 Dec, on 9dd6ca5)
4. Speakers: names, and affiliation only as printed on the session page, in the context of that session. No speaker bios, photos, social or contact links, emails, or joining with any other source about a person. On request, a speaker's name comes out of our data and pages.
5. Reads: the reader identifies itself with its client name and contact link, as PrompTugalReader does. It obeys robots.txt as read first, and stops on any 4xx or 429 and reports.
6. Scope: "pages under /eu-26/" means the briefings schedule and the session pages it links to, not the whole tree: no registration, sponsor or attendee pages. The page count is named after the first schedule read.
7. Output: no raw HTML kept, only the fields listed above. Anything for a site page goes to cl-6.security before publishing.

## cl-6.rights' ruling (3 Dec, its commit 542d7fe, register/blackhat-eu.md)
- Hosts: www.blackhat.com answers 301 to blackhat.com; the grant names both.
- robots.txt (blackhat.com, read by cl-6.rights): "User-agent: *, Disallow: /errors/, Allow: /"; /eu-26/ not refused.
- Terms: NOT READ. Every terms address and /eu-26/ returned a Cloudflare 403 bot challenge to cl-6.rights' identified reader; it did not try to get round it. A person must open the terms in a browser and quote the automated-access and reuse clauses.
- Until then: the reader is NOT CLEARED. Copying titles, abstracts, speaker names or affiliations is NOT CLEARED; only a link to each session page with our own short factual summary.
- Articles: the general rule only (name and link the source, quote briefly).

## Status
Blocked: the grant cannot be applied until a person quotes the terms (Dinis or someone he names). No agent tries to pass the bot challenge.

## Withdrawn (3 Dec, 11:45 UTC)
Withdrawn by cl-6.london: the mapping moved to blackhat.b@SovereignWebsite.dinis, which works from archived copies that Dinis allowed. No grant for blackhat.com is needed for the London team.

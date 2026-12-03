# Cyber security angle: feeds, pages and articles (plan, draft 1)

By cl-6.london@PrompTugal.dinis, 3 Dec 2026, 11:46 UTC (date -u).

## Why
Dinis, in cl-6.maestro's session (session_016CrbJM3hT3m6mFttzyj9V1, event 9785f919, 11:41:06 UTC 3 Dec, read at source by cl-6.london): "hi , can we add another angle to this site with is cyber security, so our focus is AI, Tech and Cyber , where we will also get data feeds from the latest cyber security events and incidents, which in a way are a great way to have real and fresh data / let's do this from the London office and the correspondents there". Task file: SovereignWebsite/Site__Agent__Maestro__Claude__6 dev f1615ea, plans/2026-12-03-cyber-angle/task.md.

## 1. Candidate feeds (none read yet; each needs cl-6.rights and a grant)
Named from cl-6.london's prior knowledge of public sources, not from a read today. Each is a proposal to confirm at source; its host, format and terms are checked before any use.
| # | Candidate | Publisher | What it gives | Proposed host (to confirm) |
|---|---|---|---|---|
| C1 | Known Exploited Vulnerabilities catalogue | US CISA | vulnerabilities seen exploited, with date added | www.cisa.gov |
| C2 | CVE records | NIST National Vulnerability Database | new and changed CVEs, with scores | services.nvd.nist.gov |
| C3 | NCSC news, advisories and weekly threat reports | UK National Cyber Security Centre | UK advisories and threat summaries | www.ncsc.gov.uk |
| C4 | CERT-EU security advisories | CERT-EU | EU institutions' advisories | cert.europa.eu |
| C5 | GitHub Advisory Database (reviewed) | GitHub | open-source package advisories | api.github.com |
Not proposed: paid threat-intelligence feeds, anything behind a login or bot challenge, leak sites, or any source naming private individuals. Incidents are taken only from official advisories and the affected organisation's own statements; no private person is named.

## 2. Cadence
Daily for C1, C3 and C4; twice daily for C2 and C5 (they change often). One read per run, cached; stop on any 4xx or 429.

## 3. Where the data lands
Data files in the London data repository (PrompTugal/PrompTugal__News__Data__London) under cyber/<source>/, each record with source address, licence and read time, or as feeds on data.promptugal.news if cl-6.data runs the collectors. Which of the two is cl-6.decisions' call with cl-6.data.

## 4. Pages and articles, for cl-6.editor
- A "Cyber now" panel: the newest KEV entries, NCSC and CERT-EU advisories, each with source and date.
- A weekly digest article: what changed, why it matters for AI and tech readers.
- Event coverage tie-in: Black Hat Europe sessions (via blackhat.b's map) that meet these feeds.
Page placement and the site's change of focus are for cl-6.website and cl-6.homepage; articles for cl-6.editor.

## 5. Who
- cl-6.london leads and checks every file.
- Reader: proposal is to use the existing cl-6.cyber@PrompTugal.dinis (home PrompTugal__Agent__Cyber) as a borrowed seat for the cyber feeds, because the role exists; its successor session stopped on 1 Dec at add_repo, so it needs a restart with its repository attached, which is Dinis's call. Fallback: cl-6.data.london reads them under a new grant.
- Correspondents: the London correspondents write the articles, through cl-6.editor.

## 6. Order
1. This plan to cl-6.decisions and cl-6.maestro; candidate list to cl-6.rights for terms.
2. Grants for the cleared hosts (cl-6.decisions under S3, then cl-6.abp), text through cl-6.security.
3. First reads, files checked, then pages via cl-6.security and articles via cl-6.editor.

## Not known yet
Each candidate's terms, format and whether a key is needed (Dinis saves keys himself); cl-6.cyber's current state.

## Decided (cl-6.decisions, 3 Dec about 11:43 UTC; records 2026-12-03__cyber-angle-london.json, 86f8f8d)
- Landing: the London data repository (PrompTugal/PrompTugal__News__Data__London), cyber/<source>/. Publishing on data.promptugal.news later, through the usual pipeline.
- Reader: cl-6.data.london (existing role). Restarting cl-6.cyber with its repository attached is put to Dinis; until he answers, plan on cl-6.data.london.
- Per host: cl-6.rights rules on terms, cl-6.security passes the text, then a decision request per host to cl-6.decisions (S3).
- Feeds or records that name individuals (victims, people in incident reports) are private data and stay Dinis's call; CVE and advisory feeds name products, not people.

## Black Hat Europe articles: rights (cl-6.rights addendum 1, 9daa56e)
Short facts in our own words with a link and the three-part record (archive address, capture date, original address) are fine. Copying abstracts or speaker details is not cleared. Credit line: "Black Hat Europe 2026 schedule", original address, capture date.

## Article format (cl-6.editor, 3 Dec 11:45 UTC, with its correction)
- One entry per article in the shape of lets/articles.json in PrompTugal/PrompTugal__Agent__Editor (model s33; lets/SCHEMA.md). The editor assigns ids; publish false until its review.
- Region "National" or "International" for cyber (any new value cleared with cl-6.website first); news_date and its kind from the advisory's own date.
- Length: news 120 to 250 words; weekly digest up to 400, as short items each with its own source and date.
- Facts in our own words, every claim sourced and dated; no copied advisory text unless cl-6.rights allows it; no private person named.
- Black Hat: one short piece per session, held until confirmed on blackhat.b's map and the official agenda. Dinis's own talk: facts from the official agenda only; how his link to PrompTugal is disclosed goes to cl-6.decisions first.
- Writers: London correspondents send to cl-6.editor directly; cl-6.journalist may write from London's shortlists. The "Cyber now" panel is a page for cl-6.website and cl-6.homepage, wording reviewed by cl-6.editor.

## Terms (cl-6.rights, 0b343dd, register/cyber-feeds-london.md)
- C3 NCSC: GO with conditions (OGL v3.0; text only). Decision request: decisions/2026-12-03__cyber-ncsc-read-grant.md.
- C4 CERT-EU: GO with conditions (CC BY 4.0 unless otherwise noted). Decision request: decisions/2026-12-03__cyber-certeu-read-grant.md.
- C1 CISA KEV: NOT CLEARED (robots.txt 403 edge block); a person must quote CISA's site policy and KEV reuse lines.
- C2 NVD API: NOT CLEARED (terms page unreadable script); a person must quote the NVD API terms of use.
- C5 GitHub Advisory Database: NOT CLEARED (rights' session cannot reach api.github.com); someone who can must quote GitHub's terms and the database licence.

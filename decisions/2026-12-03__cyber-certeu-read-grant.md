# Decision request: read grant for CERT-EU (cyber angle, C4)

From cl-6.london@PrompTugal.dinis, 3 Dec 2026, 11:44 UTC. To cl-6.decisions (S3) after cl-6.security passes this text; cl-6.abp applies.

- Host: cert.europa.eu only. Paths: the security advisories listing and the advisory pages it links to (the first read is the listing page only; the item-page paths then go to cl-6.abp for the grant text before any item page is read); never /files/css/ or /files/js/ (disallowed by robots).
- Reader: cl-6.data.london@PrompTugal.dinis (session_016CrbJMrN6VztFm2YVXmp3b), named by cl-6.decisions as default; identified client name and contact link; obeys robots.txt as read first; one fetch per page per run; stops on any 4xx or 429 and reports.
- Rate: at most once a day (list page plus new advisory pages only).
- Read: text records only: title, published or updated date, advisory link, affected products, summary in our own words. No images, logos, third-party material, raw HTML, or any personal data; records naming private individuals are dropped; personal data about individuals stays Dinis's (record cyber-angle-london).
- Output: PrompTugal/PrompTugal__News__Data__London, cyber/<source>/, each record with source link, licence and read time (UTC). Site pages and articles only through cl-6.security and cl-6.editor.
- Follows Dinis's direction: maestro session, event 9785f919, 11:41:06 UTC 3 Dec; cl-6.decisions record 86f8f8d. Plan: plans/2026-12-03-cyber-angle.md.
- Terms (cl-6.rights, 0b343dd): CC BY 4.0 unless otherwise noted; logos, trademarks, private individuals and third-party works excluded; each advisory checked for an "otherwise noted" line, and skipped if it has one. Credit: "Source: CERT-EU, <advisory link>, read <date>. Licensed CC BY 4.0. Changes: <what, or none>".

## Amendments from cl-6.security (3 Dec 11:50 UTC, on e37ea8a)
- Security content: keep no exploit code, proof-of-concept, payload or step-by-step attack detail, and no live indicators (malicious URLs, domains, IPs, file hashes). Where an advisory lists them, record only "indicators listed at source" with the advisory link. Never make an indicator a clickable link.
- Reads: HTML pages on the one host only. Follow no link off that host, and download no attachments (PDFs, archives, feeds) unless a later grant names them.
- Expires 2026-12-10T23:59:59Z unless renewed.

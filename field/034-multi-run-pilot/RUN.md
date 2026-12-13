# Field Run 034 — Multi-Run Pilot

FIELD: DOMAIN MARKET
STAGE: PILOT (three runs, two domains, comparison)
STATUS: CLOSED
RESULT: fragment synthesis confirmed; economic layer closed

## Objective

Test the fragment-synthesis hypothesis from Run 032:
no single node sees all flows, but the picture can be
assembled from multiple partial views.

Pilot: collect data on one domain from multiple
sources, compare what each source gives.

Expanded after first pilot: run the same domain
through three different environments (Lead on nova,
GPT-6 clean chat, Grok clean chat) to see whether
different environments give different fragments.

## Domains

1. `swedsec.info` — archived case (WIPO D2025-4649,
   transfer, 2026-01-02). Two runs: Lead + GPT-6.
2. `desembocase.cfd` — live domain (phishing campaign,
   December 2026, no UDRP). Three runs: Lead + GPT-6
   + Grok.

## Result

### Domain 1: swedsec.info (archived)

| Node | Lead (nova) | GPT-6 |
|---|---|---|
| UDRP | basic facts | full chronology (dates, expert name) |
| WHOIS | registrar, dates, privacy | registrar, date, privacy |
| DNS | 4 historical IPs | 0 (env limit) |
| CT | Censys "no logs" | not obtained |
| Wayback | 5 snapshots (Feb-Apr 2025) | not obtained |
| Marketplace | Sedo redirect hint | not found |
| Scanners | ScanMalware: phishing, 85% | not obtained |

### Domain 2: desembocase.cfd (live)

| Node | Lead (nova) | GPT-6 | Grok |
|---|---|---|---|
| Registrar | not obtained | zone only | **Cosmotown (IANA 1509)** |
| Dates | 2026-06-25 or 2026-12-03 | not obtained | **2026-06-25 → 2027-06-25** |
| NS | Cloudflare (wrong) | not obtained | **ndns1/2.cosmotown.com** |
| A | 66.85.46.240 | 66.85.46.240 | 66.85.46.240 |
| Site now | phishing signals | not obtained | **static Colorlib template** |
| Phishing history | DMCA, Trustpilot, Legitsonar | **ThreatCluster: first seen 11.12.2026, PHP impersonation** | not found |
| CT | urlscan: autoconfig subdomain | not obtained | crt.sh 502 |

### Verification of discrepancies

Two discrepancies checked on nova (2026-12-13):

1. **NS:** `dig NS desembocase.cfd` → `ndns1/2.cosmotown.com`. Grok correct, Lead wrong.
2. **Site now:** `curl https://desembocase.cfd` → HTTP 200, Colorlib template (2019). Grok correct, Lead wrong (Lead saw cached/urlscan data).

## Key findings

1. **Fragment synthesis confirmed.** No single run gave the full picture. Three runs together gave it.

2. **Different environments see different fragments.**
   - Grok: RDAP access (registrar, dates, NS).
   - GPT-6: ThreatCluster IOC feed.
   - Lead (nova): DMCA, Trustpilot, Legitsonar, CT subdomain.

3. **Economic layer closed in all three runs.** No price, no seller, no payment. Stable result.

4. **The live domain is currently a static template, but was recently used for phishing.** ThreatCluster first seen 11.12.2026; site now returns 2019 Colorlib template. Either phishing was taken down or template is a placeholder for the next campaign.

5. **Lead made two errors** (NS, site state), corrected by verification. This is the first time in Envoy's history that a Lead claim was wrong and caught by cross-run comparison.

## Decision

- Fragment synthesis is real: multiple environments are required.
- Economic layer remains inaccessible from public sources.
- Lead errors are catchable via cross-run verification — this validates the multi-run approach.

## Next Observation

Two directions, to be decided by Architect:

1. Use this multi-run method on a sample of domains (5-10) to see whether the pattern holds: fragments, economic gap, Lead errors catchable.
2. Accept that the economic layer is closed and decide whether to continue the domain field at all.

## Provenance

- Domain 1: Lead run in chat; GPT-6 artifact in chat.
- Domain 2: Lead run in chat; GPT-6 artifact in chat; Grok artifact in chat.
- Verification: this file.

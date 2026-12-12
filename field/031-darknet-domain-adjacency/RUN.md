# Field Run 031 — Darknet Domain Adjacency

FIELD: DOMAIN MARKET
STAGE: ADJACENCY MAPPING
STATUS: CLOSED
RESULT: darknet has no domain cluster; activity exists around it

## Objective

Check whether the darknet has its own "domain cluster" —
activities built around domain names — or uses a
different addressing scheme.

If adjacency exists, map where darknet-related activity
touches the regular domain market.

## Method

Lead-level reconnaissance from public sources (web
search, previously verified domain-market artifacts).
No GPT-6 session in this run — scope was narrow enough
to answer directly.

## Result

### 1. Darknet addressing is not domain-based

[ФАКТ] Tor uses .onion addresses (56 characters,
suffix .onion), derived cryptographically from the
service key. No registry, no purchase, no renewal,
no name disputes.

Conclusion: no domain cluster *inside* Tor.

### 2. Activity *around* darknet uses regular domains

[ФАКТ] Darknet markets and forums use regular domains
as entry points. BreachForums after takedown returned
on breachforums[.]st — a regular domain, not .onion.

[ФАКТ] Criminal operators distribute activity across
multiple domains (IEEE 2026 study: most operators
either mirror identical content on several domains
or run several domains with similar content).

[ФАКТ] Offshore domain services and bulletproof
hosting market grew in Q1 2025. Conti, Medusa,
RansomedVC used such services.

[ФАКТ] Law enforcement confiscates domains linked to
darknet markets. US filed for seizure of Egypt.com,
alleging its owner was operator of Abacus Market.

### 3. Intersection with regular domain market

[ФАКТ] 87% of "darknet-style" mirror domains
(e.g. mega.darknet.ru) are phishing, not actual
darknet mirrors (Kaspersky 2023-2024). These are
regular domains living by regular domain-market
rules: registered, blocked, listed.

[ФАКТ] Domain fronting uses an allowed domain
(e.g. microsoft.com) in the TLS outer layer to mask
a forbidden inner domain. Used by Tor bridges (meek,
WebTunnel) and by malicious actors.

## Key finding

Darknet does not create a separate domain field.
But *around* darknet there is activity that uses
regular domains:

1. Entry points (mirrors, forums).
2. Trust exploitation (87% phishing).
3. Criminal infrastructure (offshore, bulletproof).
4. Law enforcement (seizure, blocking).

This is not a separate field. It is the *criminal
segment* of the same domain contour, already mapped
in Run 030 (bulk malicious, phishing). Run 031 adds
the observation that this segment uses domains as
consumables, not as resale assets.

## Impact on Run 030 map

Run 030 identified criminal layer (bulk malicious,
phishing, hijacking) and grey layer (no scale).
Run 031 shows the criminal layer is *infrastructure*
for darknet-adjacent activity. This does not change
the map, only labels part of it.

## Unknown

- Total volume of offshore domain services market.
- Share of darknet-adjacent domains among all
  malicious registrations (NetBeacon counts don't
  separate by destination).
- Economics of bulletproof hosting (who pays whom,
  how much).
- Role of domain fronting in criminal vs legitimate
  circumvention.

## Decision

Run 031 CLOSED. Adjacency mapped at reconnaissance
level. No deep dive — the finding is "no separate
field", which is enough to close.

## Next Observation

Return to the proposed Run 032 (intermediary map),
which was the standing proposal before this
darknet check.

## Provenance

Lead-level reconnaissance. Sources cited inline.
No raw artifact — scope was narrow.

# Field Run 035 — Domain Field Closure

FIELD: DOMAIN MARKET
STAGE: FIELD CLOSURE
STATUS: CLOSED
RESULT: field investigated, economics not accessible

## Decision (Architect, 2026-12-13)

Domain market field is closed. It was investigated
across Runs 030-034. The mechanics are known. The
economic layer is not accessible through public
sources.

Per DDA §9: stopping is a valid result.

## What was established (Runs 030-034)

### Run 030 — Grey zone activity map

13 activity types in two layers:
- criminal (documented scale): bulk malicious
  registration (391k domains/year), phishing/BEC
  (1.24M attacks/quarter), hijacking;
- grey (no scale): typosquatting, brand parking,
  expired abuse, tasting, layered proxy, UDRP
  manipulation, settlement, RDNH, shill bidding,
  impersonation.

Key finding: profitable parts are already criminal;
truly grey parts are undocumented in scale.

### Run 031 — Darknet adjacency

Darknet has no separate domain field (Tor uses
.onion, cryptographic addressing). Activity around
darknet uses regular domains as entry points,
consumables, and phishing mirrors.

### Run 032 — Intermediary nodes

16 nodes mapped. No single node sees all flows.
Data fragmented across registrars, brokers, parking
operators, escrow, dispute providers, registries.

### Run 034 — Multi-run pilot

Two domains, three environments (Lead/nova, GPT-6,
Grok). Fragment synthesis confirmed: no single run
gives full picture; multiple runs together do.

Economic layer closed in all runs: no price, no
seller, no payment.

## Why the field is closed

1. **Mechanics are known.** Flows, nodes, grey zones,
   criminal layer — all mapped.

2. **Economics are structurally hidden.** WHOIS is
   privacy-redacted, secondary deals are private,
   escrow terms are confidential. No amount of
   public-source synthesis exposes a specific
   transaction price.

3. **The gap is not methodological.** It is
   structural: the data does not exist in public
   sources. More runs would produce the same result.

## What is retained

- Knowledge: Runs 030-034 in repository.
- Method: multi-run verification (Lead errors
  caught by cross-environment comparison) is a
  reusable quality-control mechanism.
- Lesson for future field selection: prefer fields
  where economic data is public (public procurement,
  court records, patent disputes, licensing).

## Next Observation

Return to Run 029 (field selection) with corrected
understanding: fields where economic data is
structurally public are preferable.

## Provenance

Full record in field/030-034.
Multi-run method documented in field/034.

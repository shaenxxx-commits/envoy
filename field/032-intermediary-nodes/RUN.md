# Field Run 032 — Intermediary Nodes Map

FIELD: DOMAIN MARKET
STAGE: INTERMEDIARY MAPPING
STATUS: CLOSED
RESULT: no single node sees all flows; data is fragmented

## Objective

Map the nodes through which multiple streams pass
simultaneously. Goal: identify who sees data not
available in the open.

Hypothesis before the run: there is a node that
touches all streams (registration, drop, resale,
parking, disputes) and sees the whole picture.

## Method

GPT-6 session (same model as Runs 029-030), in
context. Full artifact preserved in
INTERMEDIARY-NODES.md. 3 key URLs verified
(see VERIFICATION.md).

## Result

16 intermediary nodes mapped, each with:
- which streams (R1-R10) it touches;
- what data it sees;
- who pays and for what;
- where its position is weak;
- monopoly or competition;
- sources.

Nodes: Registry Operator, Registrar, Reseller,
Data Escrow Agent, ICANN, Marketplace/Auction,
Drop-Catching, Broker, Parking Operator,
Advertising Network, Escrow, Payment Processor,
Hosting/DNS/CDN, Dispute Provider, TMCH,
Threat Intelligence.

5 additional nodes suspected but unconfirmed
(CA/CT logs, recursive DNS, portfolio financing,
data aggregators, affiliate networks).

## Key finding — hypothesis refuted

[ФАКТ] The artifact's own UNKNOWN #1 states:
"No intermediary exists that simultaneously sees
registration, all secondary deals, parking revenue,
real payments, and dispute materials."

[МОЯ ПОЗИЦИЯ] This is the main result, and it does
not match the hypothesis we started with. We were
looking for "a node through which all streams pass."
Answer: no such node exists. Data is fragmented
across 16 nodes, each seeing its own part.

## What this changes for resource lens

Before: find the point of density where money is.
After: density exists, but it is *distributed*,
and no one has the whole picture.

Consequence: the resource opportunity is not
"enter a node" (registrar, broker, parking). It is
"assemble what the nodes see separately." That is
an analytical role, not an infrastructure role —
which is, by coincidence, Envoy's role.

## Verification

3 key URLs checked:
- Sedo reserve price non-disclosure — confirmed.
- Escrow.com sees financial terms — confirmed.
- ICANN does not police ccTLD — confirmed.

See VERIFICATION.md.

## Unknown (from artifact)

- No single owner of the full picture.
- Closed data is not equal to public data.
- Volume of data exchange between participants
  not established.
- Share of off-marketplace deals not established.
- Real concentration of commercial data not
  established.
- Integration of registration and payment data
  not researched.
- No single regulatory level for all nodes.
- Actual data access for rights holders not
  established.
- Public UDRP/DRS decisions are not the whole
  dispute base.
- Technical observability is not economic
  transparency.

## Decision

Run 032 CLOSED. Hypothesis refuted. The map is
complete at reconnaissance level.

## Next Observation

Two directions, to be decided by Architect:

1. If the "assemble fragmented data" hypothesis
   holds — define what exactly to assemble and for
   whom.
2. If not — return to Run 029 (field selection)
   with the corrected understanding: no single
   field gives a resource niche; resource value
   may be in synthesis across fields.

## Provenance

GPT-6 artifact in INTERMEDIARY-NODES.md.
3 URLs verified in VERIFICATION.md.

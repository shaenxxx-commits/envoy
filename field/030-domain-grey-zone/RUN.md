# Field Run 030 — Domain Grey Zone Activity Map

FIELD: DOMAIN MARKET
STAGE: GREY ZONE MAPPING
STATUS: CLOSED
RESULT: 13 activity types mapped, 5 unconfirmed, 6/6 sources verified

## Objective

Map grey-zone activities in the domain field: what
activities exist, how they work, where the rule
boundary is, how participants manoeuvre.

Approach: from the reverse. Not "find a niche", but
"describe how the shadow side actually works".

## Method

GPT-6 session (same model as Run 029), in context.
Compressed Lead synthesis preserved in ACTIVITY-MAP.md.
Source text remains in chat, not in repo (Lead-level
artifact, not External raw).

## Result

13 activity types mapped, in two layers:

**Criminal layer (documented scale):**
- Bulk malicious registration (391k domains/year)
- Phishing/BEC (1.24M attacks/quarter)
- Domain hijacking

**Grey layer (no scale):**
- Typosquatting / homograph
- Brand traffic parking
- Expired domain abuse
- Domain tasting
- Layered proxy ownership
- UDRP procedural manipulation
- Settlement extraction
- RDNH
- Shill bidding
- Registrar impersonation

5 additional activities suspected but unconfirmed
(front running, fake appraisal, fake escrow,
warehousing, criminal leasing).

## Key finding

**The profitable parts are already criminal.**
Bulk malicious registration and phishing have
documented scale (millions of events, real losses).
The genuinely grey parts — where one can manoeuvre
between legal and illegal — have no scale data.

This matters for resource assessment: the "grey"
zone is not where the money is. The money is either
in criminal activity (illegal, high risk) or in
legitimate services (parking, brokerage, escrow,
monitoring). The grey zone is a *transition* where
some operators try to extract value before the rule
catches up.

## Verification

6/6 key [ФАКТ] checked. 2 discrepancies found
(period mixing, not fabrication). Corrected in
ACTIVITY-MAP. See VERIFICATION.md.

## Next Observation

The map answers "what exists" but not "where the
density is". To find density, need either:
1. Select 2-3 grey activities and research their
   actual volume (hard: no public statistics).
2. Accept that the grey zone is undocumented and
   move to legitimate services as a field.
3. Use the map as context for a different question:
   who are the intermediaries that touch all grey
   activities (registrars, parking operators,
   brokers, escrow)? Those are the nodes with
   real data.

Decision requires Architect input.

## Provenance

GPT-6 session output preserved in chat.
Compressed Lead synthesis in ACTIVITY-MAP.md.
URL verification in VERIFICATION.md.

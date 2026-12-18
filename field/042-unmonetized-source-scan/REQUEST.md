# REQUEST — Run 042
DATE SENT: 2026-12-18T03:23:10+02:00
MODELS: GPT-6, Grok 4.5, Namazu
IDENTICAL INPUT: yes

## Prompt (verbatim)

MS1
[EXTERNAL]
Model: <actual model name>
Provider: <provider>

RUN 042 — UNMONETIZED PUBLIC PROCUREMENT DATA SOURCES

QUESTION

Public procurement data is published by many authorities worldwide.
Some of these sources have a commercial layer above them: companies
that sell access, alerts, analytics or derived products over that data.
Others appear to have no such layer.

Identify which public procurement data sources have NO identifiable
commercial seller layer, and establish why.

This is a search for an unoccupied position, not a survey of the market.
A source with many sellers is not interesting here. A source with none
is interesting only if the reason is knowable.

TASKS

1. SOURCE INVENTORY
   List public procurement data sources you can actually verify exist.
   For each: name, jurisdiction, operator, what data it publishes,
   access method (bulk download / API / web only / registration required),
   licence terms if stated, languages, coverage period.
   Include national portals, supranational portals, and any
   standard-format infrastructure or aggregator you can verify.
   Do not list a source you cannot name an operator for.

2. SELLER LAYER PER SOURCE
   For each source in your inventory, state one of:
   SELLERS CONFIRMED — name at least one company selling a product
     whose primary input is this source, with a URL
   SELLERS PARTIAL — sellers exist but use this source as secondary
     or supplementary input; name them
   NO SELLERS FOUND — you searched and found none; state what you searched
   UNKNOWN — you could not determine either way
   Absence of sellers you happen to know is NOT "no sellers found".
   Distinguish "I did not find" from "there are none".

3. REASON ANALYSIS — only for sources marked NO SELLERS FOUND
   For each, propose candidate reasons and mark each as
   VERIFIED (with evidence), PLAUSIBLE (argued, not evidenced),
   or UNKNOWN. Candidate reason types:
   - legal: licence forbids commercial reuse, or terms unclear
   - technical: no bulk access, unstable format, no identifiers,
     poor update reliability, volume too small or too large
   - content: data too sparse, too late, too shallow to build on
   - language / jurisdiction: market too small or fragmented
   - demand: nobody needs derived products from this source
   - already served: the authority itself provides the useful views
   - other: state it
   If several reasons apply, say which is decisive and how you know.

4. BARRIER REMOVABILITY
   For each verified barrier: could a single operator with no funding
   and no special access remove or work around it? State what would
   be required. If the barrier is legal or requires institutional
   permission, say so plainly.

5. DEMAND EVIDENCE
   Independent of whether sellers exist: is there any public evidence
   that someone pays for derived products over this class of data?
   Acceptable evidence: published prices, tender purchases of such
   services, paid subscription tiers, job postings for this work,
   documented budgets. Name the evidence and its URL.
   If you find none, say NONE FOUND — do not infer demand from
   the existence of the data.

6. ECONOMIC FLOOR TEST
   The operator's minimum viable target is 500 USD per month recurring.
   For any position you consider promising, state arithmetically what
   it would take to reach that: number of subscribers at a stated price,
   or query volume at a stated per-query price, or contracts per year.
   If the plausible ceiling of the source is below that floor, say so
   explicitly and mark the source as NOT VIABLE AT THIS FLOOR.

RULES

- Keep distinct: FACT / OBSERVATION / HYPOTHESIS / UNKNOWN.
  Never convert OBSERVATION->FACT, HYPOTHESIS->FACT, UNKNOWN->ASSUMPTION.
- Every claim about a source, seller, price or licence needs a URL you
  actually retrieved. No URL -> mark UNKNOWN, do not assert.
- Do not invent access. If you could not retrieve a page, say so.
- Do not present a recommendation as a decision. You may recommend;
  you do not decide.
- Negative results are valid and useful. "All sources I checked have
  sellers" is an acceptable answer. So is "I could not verify enough
  to answer".
- Do not pad the inventory with sources you cannot verify.
- Prefer depth on three sources over breadth on twenty.

NOT SUPPLIED TO YOU

- Any prior Envoy run records, syntheses, or conclusions. You have no
  Envoy context and should not assume any.
- The identity of a source referred to internally as "OCP" in earlier
  work. That abbreviation is unresolved and is deliberately not given
  to you. Do not guess what it meant; work from verifiable sources only.
- Any repository access, file listing, or terminal.
- Other models' answers in this run. You are independent.
- Any budget, tooling, or paid data access. Assume none.
- Any customer contacts, interviews, or private correspondence.

RESPONSE FORMAT

Begin with the four header lines exactly as shown.
Then sections 1-6 in order. Use tables where they help.
End with two lines:
UNMONETIZED SOURCES FOUND: <count> | NONE | UNKNOWN
STRONGEST CANDIDATE: <source name or NONE> — <one sentence: decisive reason>

## Attachments supplied
None. All work is from public sources the model retrieves itself.

## Not supplied
See NOT SUPPLIED TO YOU section above.

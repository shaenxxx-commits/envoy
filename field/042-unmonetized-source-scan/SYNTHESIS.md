# Field Run 042 — Synthesis

STATUS: COMPLETE. Negative result. No corrections applied.
METHOD: handoff-protocol §12 — agreements, non-overlapping observations,
genuine conflicts, per-model assumptions kept separate.
EVIDENCE BASE: EXTRACTS.md (verbatim). Full raw not committed, see RUN.md.

## 1. Principal result — negative

[FACT] Three independent passes, no verified national procurement data
source without a commercial seller layer. Grok and Namazu returned
STRONGEST CANDIDATE: NONE. GPT-6 named one subnational dataset with
unverified reuse rights and unproven demand.

[LEAD INTERPRETATION] The hypothesis that motivated this Run is refuted
in practice. Not logically — an unmonetized source may exist somewhere
unexamined — but operationally: the market closes faster than this
project can search it.

## 2. The decisive new fact

[FACT] Namazu: Thailand's e-GP open data launched 2026-11-16 with 316,200
contracts and 433,000 bids. Within four weeks: three separate Apify
actors, Anysite API endpoints, Sell to State coverage, TheCompanyAtlas
MCP server.

[LEAD INTERPRETATION] This is a measured window, not an argument about
competition. A newly opened, well-structured, high-volume source is
monetized in weeks. Any niche premised on "we noticed the source first"
has a window of that order. At this project's operating tempo — one
human channel, sequential steps — that window is not reachable.

This closes a class of approaches, not one source.

## 3. Two structural mechanisms named

[FACT] Alberta: the government portal is rich in fields and highly usable
for manual search, with no API or bulk export. Namazu marks "already
served" as VERIFIED and identifies government usability as suppressing
demand for intermediaries.

[LEAD INTERPRETATION] Absence of sellers can mean absence of need, not
presence of opportunity. This project has consistently read emptiness as
opportunity. Here emptiness is explained by the task already being solved
adequately and freely.

[FACT] Saskatchewan: competitive tenders run through MERX, itself a
commercial platform; only sole-source awards remain on the open web
portal without API.

[LEAD INTERPRETATION] The procedure operator takes the liquid layer
first. What remains open is what was not worth taking. This is structure,
not accident, and it predicts what any similar residual will contain.

## 4. Genuine conflict between Externals

### K10 — Does an unoccupied position exist?
GPT-6: OpenLGP/OPA (Albania, 61 municipalities) — NO SELLERS FOUND.
Namazu: Albania PPA has sellers (openprocurement.al, Polikum, Overit);
zero unmonetized national sources.
Grok: did not examine Albania.

RESOLUTION [LEAD POSITION]: the conflict is apparent, resolved by level.
GPT-6 speaks of the AIS-maintained enriched municipal dataset; Namazu of
the national APP portal. Different objects. GPT-6 stated this distinction
explicitly and it is correct.

RESIDUAL [UNKNOWN]: GPT-6 did not check whether Polikum or Overit ingest
OPA. Namazu did not check the reverse. Both claims about coverage remain
unverified. The distinction is valid; the coverage question is open.

## 5. Non-overlapping contributions

GPT-6 only:
- OCP identified as Open Contracting Partnership Data Registry, 137
  datasets, seller status UNKNOWN — not NO SELLERS FOUND
- OCDS is a standard, the Registry is an aggregator; a product using TED
  is not thereby a product using the Registry
- OpenLGP barriers: licence unspecified, no documented bulk API,
  municipal-only coverage, donor-funding continuity risk
- Explicit refusal to mark NOT VIABLE without evidence of a ceiling

Namazu only:
- Thailand four-week monetization lag
- Alberta government usability suppressing intermediary demand
- MERX bifurcation in Saskatchewan
- Finland Hilma resale prohibition, Hungary OpenTender CC BY-NC-SA
- Tussell NAO contract £29,000 — a documented public purchase

Grok only:
- South Africa eTenders as SELLERS PARTIAL rather than confirmed
- Explicit observation that smaller/newer OCDS feeds show thinner but
  still present secondary use

## 6. Defects recorded, not removed

[FACT] Four defects, listed in RUN.md: Namazu header format; Grok version
unstated; Namazu unsourced volume estimates driving a VIABLE verdict;
Grok substituting contract value for revenue ceiling. Plus Namazu's
recommendation to ignore an NC licence.

[LEAD POSITION] The last is excluded by FIELD-SELECTION §3.1 Q2 before
Resource Fit is reached, regardless of how attractive the market appears.
The other four weaken specific conclusions but do not invalidate the
convergent negative result, which rests on named sellers with URLs, not
on the defective arithmetic.

## 7. What this closes and what it leaves open

CLOSED: the source-level search axis. Looking for a public procurement
data source nobody sells over is not a viable path at this tempo.

ALSO WEAKENED: the Run 037 observation that motivated this Run. "OCP not
monetized" was an absence of confirmation among five models, not an
established fact. GPT-6 gave it UNKNOWN; the other two did not flag it as
an anomaly at all. The anomaly was not reproduced.

OPEN, and requiring a different question: not "where are there no
sellers" but "what work do existing sellers not do". Run 037 already
refuted "nobody sells interpretation" — PropertyData, Searchland and
LandTech sell interpretation. So the gap is not in product type either.

[LEAD POSITION] Both axes tried so far — empty source, missing product
type — are closed. A third axis is needed and is not yet formulated.
Proposing one now would repeat the pattern this Run just exposed:
building a search on an insufficiently grounded premise.

## 8. Admin assumptions declared

1. The Run was built on a Run 037 observation that was weaker than
   presented. Admin overstated its basis in ADM-MS72/74 and again
   proceeded before checking. Acknowledged.
2. Namazu examined roughly twelve times more sources than GPT-6 at
   identical input. This is difference of effort, not of knowledge.
   Volume divergence is neither consensus nor conflict.
3. The 500 USD/month floor was embedded in a prompt for the first time.
   All three applied it; none refused. GPT-6 declined to declare a
   source dead without ceiling evidence — the stricter reading.
4. Extract-based preservation weakens verification relative to full raw.
   Accepted by Architect decision; stated in RUN.md.

## 9. What this Run does not establish

- No claim that no unmonetized source exists anywhere.
- No validated demand for any specific product.
- No niche identified.
- No assessment of whether OpenLGP is commercially usable — licence
  unresolved, demand unproven.
- Nothing about the DDA method itself.

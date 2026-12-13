# Lead Synthesis — Multi-Run Pilot

## FACT — Run-Level

- Two domains piloted: swedsec.info (archived),
  desembocase.cfd (live).
- Three environments used: Lead (nova), GPT-6, Grok.
- Fragment synthesis confirmed: no single run gave
  full picture; three runs together did.
- Economic layer closed in all runs: no price, no
  seller, no payment.
- Lead made two errors on desembocase.cfd (NS,
  site state), corrected by verification.
- Grok gave RDAP data (registrar, dates, NS) that
  others did not.
- GPT-6 gave ThreatCluster IOC data that others
  did not.
- Lead gave DMCA/Trustpilot/Legitsonar signals
  that others did not.

## OBSERVATION

- Different environments have different access.
  This is not random: Grok has RDAP, GPT-6 has
  threat-intel feed, nova has full HTTP and CT.
- Cross-run verification catches Lead errors.
  This is the first time this happened in Envoy.
- The economic layer (price, seller, payment) was
  closed in all runs. This is not an environment
  limitation — it is a structural gap: public
  sources do not expose secondary market economics.

## LEAD INTERPRETATION

The fragment-synthesis hypothesis from Run 032 is
now empirically supported. One domain requires
multiple partial views; no single view is complete.

This changes the resource lens: the opportunity is
not "enter a node" (registrar, broker, parking).
It is "assemble what nodes see separately" — an
analytical role, not an infrastructure role.

But the economic layer is closed. Without it, the
assembled picture is about *conflict* (phishing,
trademark abuse, UDRP), not about *money* (price,
sale, payment). Whether that is enough depends on
what the resource goal is.

## Decision

- Fragment synthesis is real and operational.
- Economic layer is closed to public sources.
- Cross-run verification is a new quality-control
  mechanism, not just a comparison.

## Next Observation

Two directions:

1. Scale: repeat multi-run on 5-10 domains to
   check whether the pattern holds.
2. Close: accept the economic gap and decide
   whether the domain field is worth continuing.

Decision requires Architect input.

## Provenance

All three run artifacts in chat. Verification
in this file.

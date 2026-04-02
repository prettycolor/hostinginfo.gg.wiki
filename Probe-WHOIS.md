# WHOIS and RDAP

Raw WHOIS protocol client that connects to registrar servers on port 43. Falls back to RDAP (JSON over HTTPS) when WHOIS is unavailable. Infers registrar from response patterns since every registrar formats output differently.

## Source files

`whois/protocol-parser.ts, whois/registrar-inference.ts`

## External dependency

None

## What it returns

Structured evidence with:
- Raw probe data (the actual DNS records, TLS cert fields, header values, etc.)
- Source tag identifying which probe produced the evidence
- Raw confidence value (before fusion weighting)

The evidence feeds into the [[Intelligence Engine|evidence fusion layer]] where it gets merged with signals from other probes and weighted by source reliability.

## Test coverage

Co-located test file covers happy path, malformed input, timeouts, and edge cases specific to this probe type. See [[Testing Strategy]] for the full test breakdown.

---

Back to [[Probe Modules]] · [[Intelligence Engine]] · [[Home]]

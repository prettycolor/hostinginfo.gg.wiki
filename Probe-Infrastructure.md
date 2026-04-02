# Infrastructure Attribution

Combines ASN data, HTTP headers, DNS records, and response patterns to identify the hosting provider and technology stack. Canonicalizes provider names so 'Amazon Web Services' and 'AWS' map to the same entity.

## Source files

`infrastructure-attribution.ts, hosting-provider-canonical.ts`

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

# TLS Certificate Validator

Walks the certificate chain from leaf to root. Checks cipher suite strength, protocol version (TLS 1.2 vs 1.3), certificate expiry, and issuer details. Flags self-signed certs and weak ciphers.

## Source files

`tls-certificate.ts`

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

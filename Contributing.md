# Contributing

## Getting set up

1. Fork the repo
2. Follow the [[Quick Start]] guide to get it running locally
3. Create a branch off `master` for your change
4. Make your changes, run `npm test` to make sure nothing breaks
5. Open a PR against `master`

## Branch naming

Use descriptive branch names:
- `feat/add-caa-record-probe` — new feature
- `fix/whois-timeout-handling` — bug fix
- `refactor/split-evidence-fusion` — code cleanup

## Commit style

Short imperative subjects. Explain what the change does, not what you did.

```
Good:  Fix WHOIS parser failing on .io domains
Bad:   Fixed the bug where WHOIS wasn't working
Bad:   Updated whois parser
```

## Where things live

If you're adding a new probe module, it goes in `src/server/lib/` with a co-located test file. If you're adding a new API route, create a directory under `src/server/api/` matching the existing pattern.

See [[System Architecture]] for how the layers connect.

## Tests are required

Any change to the intelligence engine or probe modules needs a test. UI changes should have a component test if there's meaningful logic. The CI pipeline runs all 44 suites on every PR.

```bash
npm test              # Runs everything
npm test -- --watch   # Watch mode while you work
```

## Code review

All PRs get reviewed before merging. The reviewer checks:
- Does the change do what the PR description says?
- Are there tests?
- Does it follow the patterns already in the codebase?
- Any security concerns? (especially for probe modules that make outbound requests)

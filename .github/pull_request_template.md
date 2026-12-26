## Summary

<!-- What capability behavior changed and why? -->

## Capability contract (advisory)

- [ ] Before behavior changes, proposed the spec delta and concrete positive and negative acceptance examples; recorded unresolved owner decisions
- [ ] Verified the examples and synchronized affected spec, examples, configuration, and guidance in this PR; or explained why an internal refactor has no observable impact and identified regression evidence
- [ ] Recorded affected owners and versions, checks actually run, and remaining gaps

## Validation

- [ ] Formatting, linting, typechecking, tests/coverage, and build pass
- [ ] Platform conformance passes
- [ ] `capability-profiles.json` passes the pinned Platform validator and conformance suite
- [ ] Metadata, OpenAPI generation, and packed-artifact smoke pass
- [ ] Production dependency audit and secret scan pass
- [ ] Profile dimensions, required secret names, and provider prerequisites remain truthful
- [ ] No operator-specific state or secret value was added

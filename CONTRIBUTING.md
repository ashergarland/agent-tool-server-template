# Contributing

Use Node.js 22 and install with `npm ci`.

Keep domain behavior under `src/domain/` and `src/tools/`. Consume shared runtime and safety
mechanics from Agent Tool Platform rather than adding local copies. Keep
`capability-profiles.json`, package metadata, and capability tests truthful when behavior or
delivery changes.

Before opening a pull request, run the validation list in `README.md`. Never commit credentials,
secret values, operator desired state, account identifiers, live endpoints, or generated
deployment evidence.

## Proposed documentation-impact rule

The template maintainers own this proposed, advisory mapping for `0.0.0-development`; approval and
integration of the shared Platform checker are pending. The
[capability specification](docs/capability-specification.md) is the corresponding local authority
for changes to:

- Tool definitions and routing guidance in `src/tools/`, and domain logic in `src/domain/`.
- Capability assembly, manifest and public entry points in `src/capability.ts`, `src/manifest.ts`,
  `src/public.ts` and `src/stdio.ts`; package, server, registry and profile metadata in
  `package.json`, `server.json`, `examples/central-registry-entry.json` and
  `capability-profiles.json`.
- Configuration schema inputs in `schemas/`.

For example, changing `src/tools/definitions.ts` and updating the capability specification supplies
documentation evidence; changing that tool and only `README.md` does not. A docs-only change or an
unmapped internal file does not match a mapped surface; it is not proof of no impact. Deleting a
mapped document is not an update.

The proposed check would flag paths, not determine whether behavior changed or documentation is
correct. Human reviewers must examine the change and decide whether the specification and other
affected guides, examples and configuration need updates. Findings are advisory and do not replace
existing checks or owner approval. When adapting the template, maintainers should update the mapping
alongside the capability's own contracts.

# Capability migration

Migrate the integration boundary, not the domain engine.

## Preserve

- capability-owned domain semantics and public tool behavior;
- domain tests and fixtures;
- capability-specific configuration and validation;
- provider/domain adapters that translate external behavior;
- domain readiness checks and lifecycle hooks that are actually needed.

## Replace with Platform

- application assembly and runtime startup;
- HTTP, MCP stdio/HTTP, OpenAPI, authentication, rate limiting, and error normalization;
- lifecycle state, cancellation, shutdown, scratch workspaces, and generic process/filesystem
  safety where Platform already supplies them;
- generic registry, transport, metadata, and deployment-contract validation;
- duplicated conformance tests;
- common CI, security, package, and release workflow logic.

## Sequence

1. Map existing tools, services, adapters, configuration, tests, and supported deployment shapes.
2. Define the tools with Platform schemas and preserve their domain handlers.
3. Compose services in `src/capability.ts`; add only truthful domain readiness/lifecycle hooks.
4. Replace custom startup with the Platform application helper and host-neutral stdio entrypoint.
5. Adopt testkit conformance beside—not instead of—domain tests.
6. Declare actual profiles and validate them with the pinned Platform contract.
7. Adopt reusable workflows and prove the packed package.

Do not require an existing capability to rewrite its domain engine. A justified non-TypeScript
worker may remain capability-owned; the Platform-facing TypeScript capability can supervise or
delegate to it through Platform process primitives and a narrow adapter. The worker does not own
transport, generic lifecycle, or agent-host composition.

Agent routing across capabilities, agent manifests/locks, registries, and host adapters do not
belong in a capability migration.

## Platform 0.5.0 migration procedure

Apply this procedure to a thin capability that already follows this template. The template change
that introduced it is the reference diff. Consume only published npm packages; never use Platform
source checkouts, workspace links, unpublished tarballs, or prerelease builds.

### Generic changes (every template-derived capability)

1. **Dependencies.** Pin `@agent-tool-platform/runtime` and `@agent-tool-platform/testkit` to
   exactly `0.5.0`. Pin `zod` to `4.6.6`, matching runtime, so one copy resolves. Pin `vitest` and
   `@vitest/coverage-v8` to `4.1.12`. Avoid unrelated upgrades.
2. **Lockfile.** Run `npm install --ignore-scripts`. If an audit gate fails, run
   `npm audit fix --ignore-scripts` without `--force` and confirm that only vulnerable transitive
   entries changed. Do not add `overrides`, audit exceptions, or suppressions. Verify that every
   lockfile entry resolves from `https://registry.npmjs.org/` with an `sha512` integrity, and that
   runtime and testkit integrity match `npm view <package>@0.5.0 dist.integrity`.
3. **Platform references.** Replace the previous Platform commit with
   `dbbce0130d468aeb8424d616ea504d03550974d4` in the `uses:` lines and pin comments of `ci.yml`,
   `security.yml`, and `release.yml`, and in README and documentation links. Keep the canonical
   reusable workflows and their inputs unchanged.
4. **Deployment contract.** Delete `scripts/platform-reference.mjs` and
   `scripts/validate-deployment-contract.mjs`. Set `deployment:validate` to
   `agent-tool-validate-deployment --declaration capability-profiles.json`. Make
   `scripts/run-deployment-conformance.mjs` import `@agent-tool-platform/testkit/deployment`.
   Remove the Platform checkout and build steps and the `AGENT_TOOL_PLATFORM_CHECKOUT` variable
   from CI. The published `dist/deployment` and validator bin are byte-identical to a source build
   of `dbbce01`.
5. **Local artifact conformance.** Copy `scripts/local-artifact-conformance.mjs` and the
   `artifact:conformance` script. Copy the CI `local-artifact` matrix job (Linux and Windows,
   Node.js 22, `npm ci`, `format:check`, `artifact:conformance`). The script derives the package
   name, version, and single bin from `package.json`. Change it only when the capability's
   observable behavior on closed input differs, as described below.
6. **Validate locally** on Node.js 22: `format:check`, `lint`, `typecheck`, `test:coverage`,
   `build`, `openapi:emit`, `metadata:validate`, `package:smoke`, `deployment:validate`,
   `deployment:conformance`, `artifact:conformance`, `npm audit --omit=dev --audit-level=high`,
   and `npm audit --audit-level=critical`.
7. **Hosted evidence.** Open a draft PR and require green CI, including both `Local artifact`
   jobs, and green Security. Re-enable Security if GitHub disabled it for inactivity. Then
   dispatch `Release` from the default branch with `dry_run=true` only after merge.
   Manual dry runs must start from the default branch.

### Local-artifact requirements

- The package must declare exactly one `bin`, which is the Platform launch target. It runs as
  `node <entrypoint>` from its own directory, with a minimal environment and no arguments.
- The package must declare no `preinstall`, `install`, `postinstall`, `preprepare`, `prepare`, or
  `postprepare` scripts and ship no `binding.gyp`. Preparation always uses `--ignore-scripts`, so a
  capability that needs install-time work cannot claim local artifact execution until that work is
  removed.
- When input closes immediately, the entrypoint must exit `0` without writing stdout. Logging to
  stderr is allowed within the testkit bound. A capability whose bin behaves differently must set
  a truthful `expectedOutput` and record the reason.
- Runtime dependencies resolve from the npm registry during preparation. Bundling is not required.
- Registry `localExecution` metadata (schema 1.2.0) is curated in the Platform capability registry
  with the published version and its `dist.integrity`. A capability repository does not author it,
  and the template has no curated entry.

### Linux and Windows expectations

Linux on Node.js 22 runs the full reusable CI, deployment contract, and local artifact jobs.
Windows runs the focused local artifact job by default, including `format:check` as an LF checkout
proof. Remove the `windows-latest` matrix entry only when the capability truthfully does not
support local execution on Windows, and document why. Hosted-only capabilities do not claim Windows
support. Platform-specific capabilities claim only the platforms they actually support.

### Security gates

The reusable Security workflow gates `npm audit --omit=dev --audit-level=high` and
`npm audit --audit-level=critical`, plus gitleaks and CodeQL. Do not change thresholds. Report
findings below the thresholds separately; do not hide them.

### Hosted proxy trust

Platform 0.5.0 rejects `TRUST_PROXY=true` and hop counts. It accepts only explicit IPv4 `/24`–`/32`
or IPv6 `/64`–`/128` proxy addresses or CIDRs. Local-only capabilities, including this template,
leave `TRUST_PROXY` unset. A hosted capability must replace a boolean or hop-count value with the
exact ingress proxy ranges in private operator configuration, then verify client-address handling
and rate limiting in its deployment instance. Never commit live ranges to the public repository.

### Release and registry boundaries

Migration does not publish, tag, deploy, or register. After merge, a normal release is a pushed
stable `vX.Y.Z` tag through the reusable release workflow with npm Trusted Publishing. The
checked-in version remains `0.0.0-development`. Registry registration, including `localExecution`
and its integrity, is a separate Platform registry change made after the published package is
verified.

### Capability-specific work (not covered by the template diff)

- domain behavior, tool schemas, fixtures, and domain tests, which stay unchanged;
- truthful `expectedOutput`, platform support, and any provider or secret-dependent startup;
- hosted profiles, proxy-trust ranges, and deployment assets in private operator Git;
- non-TypeScript workers, native dependencies, and install-time work, which must fit the
  no-lifecycle-script rule before claiming local artifact execution.

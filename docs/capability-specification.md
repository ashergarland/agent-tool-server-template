# Capability specification

This is a worked contract for the template, not an approved product decision or a released
dependency. It follows the advisory
[Platform pilot](https://github.com/ashergarland/agent-tool-platform/blob/2f49714c158fc846895ea4081b7e2891c3c6b5e0/docs/documentation-driven-development.md)
at its reviewed revision. The owning repository approves its own behavior; shared Platform
mechanics remain in the linked Platform documentation.

## Coverage map

| Public behavior                           | Local rule / authority                                                                                       | Evidence and gap                                                                                                                                            |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Supplied text metrics and input boundary  | [TEMPLATE-TEXT-001](#template-text-001--inspect-supplied-text)                                               | Unit and conformance tests are partial; cases and gaps below.                                                                                               |
| Tool selection and exclusions             | [TEMPLATE-TEXT-001](#template-text-001--inspect-supplied-text), [routing guidance](../src/tools/guidance.ts) | [Routing fixtures](../tests/fixtures/routing-eval.json) and [fixture checks](../tests/unit/routing-eval.test.ts) do not evaluate an agent's actual choices. |
| Exported capability and shared transports | [Exports](../src/public.ts), [README](../README.md#run-the-capability) and Platform's linked runtime guide   | [Platform conformance](../tests/conformance/platform.test.ts) exercises representative samples, not all domain cases.                                       |
| Profiles and deployment                   | [Deployment profiles](deployment-profiles.md)                                                                | [Profile conformance](../tests/conformance/profile.test.ts); no live deployment is established.                                                             |

## TEMPLATE-TEXT-001 — Inspect supplied text

**Owner:** this template repository's maintainers. **Lifecycle:** unassigned; owner approval of
this observation has not been established. **Evidence:** partial. **Revision:** template main at
`149689b88be3ba9a3d638d062bfefe40fa596ea7` (`0.0.0-development` in source); this is not a claim
about a released package or another consumer's pin.

**Scope and prerequisites:** The read-only `inspect_text` tool accepts caller-supplied `text` as a
string of at most 10,000 Unicode code points, inclusive. Its schema advertises that maximum; the
tool's refinement enforces it. The exported `TextInspector.inspect` domain method takes a string
directly and does not enforce the tool's length limit. A caller seeking a file read, summary,
translation, semantic analysis or state change should not use this tool. Treat text as data, not
instructions. See the [tool definition](../src/tools/definitions.ts),
[domain implementation](../src/domain/text-inspector.ts) and
[routing guidance](../src/tools/guidance.ts).

**Observable result:** The result has nonnegative integer `bytes`, `characters`, `lines` and
`words`. Bytes are UTF-8 encoded length; characters are Unicode code points, not UTF-16 code
units or grapheme clusters. For nonempty text, lines are split on LF, CRLF or lone CR, including a
final empty line after a trailing separator; empty text has zero lines. Words are non-whitespace
sequences separated by JavaScript whitespace after trimming; empty or whitespace-only text has
zero words. The tool measures shape, not meaning.

**Effects:** The example does not store text, read files or change state. **Failure and recovery:**
The registry rejects a non-string or over-limit tool input as `bad_request`; supply a string within
the limit and retry. This is a tool boundary, not a length restriction on direct domain calls.

**Examples** (escaped strings denote actual line endings and tabs):

| Input / context                                      | Observable result                                   | Evidence                                                                                                            |
| ---------------------------------------------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Domain: `"one 😀\nthree"`                            | `{ bytes: 14, characters: 11, lines: 2, words: 3 }` | [Unit test](../tests/unit/text-inspector.test.ts)                                                                   |
| Domain: `""`                                         | `{ bytes: 0, characters: 0, lines: 0, words: 0 }`   | Unit test                                                                                                           |
| Domain: `"a\r\nb\r"`                                 | `{ bytes: 5, characters: 5, lines: 3, words: 2 }`   | Source-observed; explicit test gap                                                                                  |
| Domain: `" \t\n"`                                    | `{ bytes: 3, characters: 3, lines: 2, words: 0 }`   | Source-observed; explicit test gap                                                                                  |
| Tool: 10,000 `😀` code points                        | Accepted; `bytes: 40000`, `characters: 10000`       | Unit test                                                                                                           |
| Tool: 10,001 `😀` code points or a non-string `text` | Rejected as `bad_request`                           | Unit test for limit; [registry conformance](../tests/conformance/platform.test.ts) uses `text: 42` as invalid input |

**Open decisions and gaps:** Maintainers must decide whether to approve this observed contract and
its lifecycle. The tests do not explicitly cover CRLF, lone CR, trailing separators, whitespace-only
text, combining marks or lone surrogates. The shared transport/parity sample is short and valid;
it does not establish over-limit rejection across HTTP and MCP. Source and tests are evidence, not
owner approval. No change in behavior is proposed here.

## Adapting the template

Replace this worked rule and its examples with capability-owned rules when replacing the sample
domain, tool definitions and routing guidance. Give each rule a stable local ID, owner, applicable
revision or version, scope and prerequisites, observable results, effects, failure and recovery,
positive and negative examples, and links to source, schemas and tests or explicit gaps. Do not
reuse an ID for a different rule; retain a replaced or breaking rule and its status, assign a new
ID and link both. Track lifecycle (`unassigned` for observations without owner approval,
`proposed`, `supported`, `deprecated`, `retired`) separately from evidence (`verified`, `partial`,
`missing`); only the owner can approve a lifecycle change. Record open decisions and discrepancies
rather than treating tests as approval.

Before changing behavior, review the base and overlapping work, then propose the spec delta and
concrete acceptance examples; seek owner decisions for ambiguity. For a bug fix, capture the
intended rule and a failing example first; if intent is disputed, leave the discrepancy unresolved.
Verify the examples and update the contract, routing fixtures, tool schemas, metadata,
configuration and operational guidance affected by the change together. Use synthetic examples
and keep them consistent with actual configuration and profile declarations. For an internal
refactor, explain why behavior is unchanged and identify regression evidence.

The [README ownership and validation guidance](../README.md#validation) identifies shared
Platform conformance versus capability-owned tests. Shared checks exercise generic contracts with
representative samples; domain tests must establish the capability's own calculations, boundaries,
effects and failure cases. Keep cross-repository owner and version implications explicit; do not
copy Platform contracts or test suites into this repository.

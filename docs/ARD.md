# NodeProof — Agent Requirement Document

**Decision:** Put deterministic verification between a coding assistant's completion claim and acceptance. NodeProof is a supervisor/evidence tool, not the coding agent, evaluator of every product property, or a certifier of any run by filename alone. **Status:** code-backed discovery draft; evidence below is historical, not rerun or newly certified. [Anthropic FDE method](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents)

## Problem and manual baseline
The developer usually reads a summary, runs a test command independently, inspects logs, and reopens artifacts before accepting a change. That becomes costly when assistants stop prematurely, sessions switch, or outputs don't prove the user action. Measure false completion on planted regressions, time from claim to reproducible verdict, percentage of changed workflows with actual artifact checks, reload recovery and manual review minutes. No portfolio-wide baseline is checked in. For simple scripts with an existing trustworthy CI gate, ordinary CI alone may be sufficient.

## Scope and results
- **Users:** repository owner, coding agent under review, and independent reviewer. **Triggers:** explicit local CLI `gate`, read-only cached `gate --check`, or configured host hook; hosted intake is a separate lane.
- **Inputs:** named checks and commands from maintainer-controlled config, repository context, native test schedule, optional host/runner receipts. **Outputs:** status and checks with timing/exit code in the local state file, separate tool/runner receipts where enabled, and actionable failure text.
- Do not ask the model to determine pass/fail where an executable check can do it. No automatic release, universal tool authority, claim of hosted coverage from a local run, proof of live origin from an imported browser-labelled row, or assertion that every host can enforce hooks.

## Current local gate

```mermaid
flowchart LR
  A["Developer defines checks"] --> B["ProofLoop CLI"]
  C["Coding agent / configured hook"] --> B
  B --> D["Owner-selected commands or npm test fallback"]
  D --> E["Local gate state: check results and status"]
  E --> F["Reviewer decides whether evidence is sufficient"]
  E --> G["Check-only status for later attempts"]
```

```mermaid
flowchart TD
  A["Run gate on candidate bytes"] --> B{"Checks present and executable?"}
  B -->|No| C["No usable gate: exit 2"]
  B -->|Yes| D{"Every check exits zero?"}
  D -->|No| E["Failed: exit 1, inspect and repair"]
  D -->|Yes| F["Passed: exit 0, local evidence only"]
  E --> A
  F --> G["Independent app or artifact check if required"]
```

The cache is a last-verdict read, not a fresh gate on current bytes; rerun after changes. [CLI dispatcher](../src/cli.ts) · [Gate implementation](../src/gate.ts) · [Receipt boundary evidence](../CHANGELOG/cli/receipt-boundaries.md)

## Authority and security
The project owner chooses checks and controls any protected policy; the coding agent must not weaken prerequisites or treat missing evidence as completion. Do not execute gate configs from untrusted repositories outside an appropriately isolated workspace; the gate executes owner-chosen shell commands, rather than sandboxing them itself. Hosted intake requires authorized targets and scoped budget; keep credentials out of intake fields and published receipts. Report local gate, proxy benchmark and live/official scoring separately. Human release owner retains merge and deployment approval.

## Acceptance and evaluation
| Test | Reproducible entry point or evidence | Expected gate |
|---|---|---|
| Planted failing change, then fix | `npm test`; `node dist/cli.js gate`; [recorded terminal proof](media/gate-demo-narrow-transcript.txt) | Broken exits 1, fixed exits 0, no weakened check |
| Resume and missing state | `node dist/cli.js gate --check` before and after real run | Distinguish unavailable from last verdict; no commands in check-only mode |
| Imported transfer receipts | `transfer-check sample` and `transfer-check gate` | Disagreement/malformed inputs stay visible; source and sample provenance remain unverified |
| Generated app evidence | [Consumer handoff](CONSUMER_HANDOFF.md) | Mutation followed by actual consumer check; new process observes the same verdict |
| Live production claim | Proposed: check the real entry point at the candidate commit and reopen emitted artifact in an independent reader | False pass on planted regression is a blocker; runtime and manual costs measured before target is signed off |

## Release and sustain
Maintainer owns gate defaults and verification docs; adopting repo owner owns command scope, baselines and release decision; independent reader signs off on app-specific outputs. First run on a scratch repo, then protect checks in CI, then sample live user flows under separate authorization. Roll back to manual acceptance if live evidence is missing or the gate changes unexpectedly. Retain passing and failing receipts with candidate hash and timestamps. No current hosted run or company adoption is certified by this file. Named approvers, latency thresholds and release dates are TBD.

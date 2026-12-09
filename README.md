# AI4Research / Solar

> **2026-08-30 New-machine handoff:** [Current implementation, pipeline, per-stage schemas/validators, issues, and environment requirements](harness/metadata/NEW-MACHINE-START-HERE.md).
> The current migration/fix branch is `codex/safety-before-intent-rollback-20260828`, separate from the historical release line described below.
> The default formal path is **Intent Compiler → Requirement Compiler → Elastic Planner → frozen SchedulerInput → Scheduler → Operators/Gates**.
> The PRD/Contracts/task_graph compilation diagram below describes the legacy compatibility path, not the current typed path.
> The Requirement Compiler is still deterministic, and Discovery semantic defects remain unresolved. See the handoff guide; do not confuse architectural goals with validated behavior.

> A local-first, multi-agent execution framework for software engineering and scientific research. It compiles natural-language goals into governed task graphs, executes them through interchangeable AI, CLI, and tool operators, and delivers results with evidence, review, and replayable state.

AI4Research is the productized branch of the Solar ecosystem in `Stellven/AI4Research`. Its mainline is neither a cloud SaaS nor simply a way to "launch multiple agents in tmux." It is an **AI-native execution fabric** running on a developer workstation, designed to:

- Turn ambiguous requirements into verifiable `Requirement IR`, contracts, and `TaskGraph` artifacts.
- Decouple logical roles such as Planner, Builder, and Evaluator from particular models, CLIs, browsers, or local operators.
- Govern concurrent execution through DAGs, dependencies, write scopes, leases, policies, and human gates.
- Externalize state, context, routing, reviews, and delivery evidence as auditable artifacts.
- Support both code delivery (Product Delivery) and scientific research workflows (AutoSci / DeepResearch).

> **Current release line:** `VERSION` is `1.0.0-rc.9`. The root Bun package metadata still says `3.0.0`; this is not the current installer release version.  
> **Current main branch:** `openJiuwen-Solar`.  
> **Maturity:** Release Candidate. Suitable for local trials, architecture research, and controlled internal team experiments, not a production multi-tenant control plane.

---

## Table of Contents

- [Core Capabilities](#core-capabilities)
- [System Boundaries and Maturity](#system-boundaries-and-maturity)
- [Architecture Overview](#architecture-overview)
- [End-to-End Execution Flow](#end-to-end-execution-flow)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Common Commands](#common-commands)
- [Component System](#component-system)
- [Runtime Artifacts](#runtime-artifacts)
- [AutoSci and DeepResearch](#autosci-and-deepresearch)
- [Dashboard and Desktop](#dashboard-and-desktop)
- [Configuration and Model Routing](#configuration-and-model-routing)
- [Development and Testing](#development-and-testing)
- [Security Boundaries](#security-boundaries)
- [Known Limitations](#known-limitations)
- [Code Structure](#code-structure)
- [Contribution Guidelines](#contribution-guidelines)
- [Documentation](#documentation)
- [License](#license)

---

## Core Capabilities

### 1. Requirement Compiler

Instead of passing requests directly to a Builder, the system first compiles them into a collection of versioned, traceable, and verifiable artifacts:

```text
raw request
  └─ request_envelope.json
      └─ requirement_ir.json
          ├─ prd.md
          ├─ Contracts.yaml
          ├─ task_graph.json
          ├─ task_dag.state.json
          └─ closure.json
```

The compilation layer handles request classification, requirement normalization, artifact references, digest hashes, traceability, and delivery objectives. Current canonical request types include:

- `implementation`
- `full_prd`
- `research`

Legacy labels `short_impl` and `full_spec` are also supported.

### 2. Governed TaskGraph

Task graphs produced by the Planner undergo compile-time checks before scheduling rather than being executed blindly. Key constraints include:

- The DAG must not contain duplicate nodes, dangling dependencies, or cycles.
- Each task type must be admitted by its capability capsule.
- Logical operator, physical role, and node kind must be consistent.
- Read/write scopes must resolve and remain within permitted artifact roots.
- Gate types, gate commands, and pytest paths must satisfy allowlists.
- Node counts, repair budgets, and operator constraints must be valid.
- Successful validation produces a plan certificate to prevent silent tampering with certified plans.

### 3. Capability-Aware Scheduling

The scheduler considers more than which model is idle. It evaluates:

- Dependency readiness
- Write-scope conflicts
- Capability/capsule compatibility
- Operator availability, health, quota, and policy
- Actor leases
- Concurrency budgets
- Evaluator/human-gate status

Nodes with overlapping `write_scope` values cannot be placed in the same concurrent batch. Nodes without a declared write scope are treated as exclusive writers.

### 4. Separation of Logical and Physical Operators

A TaskGraph binds logical operators such as:

- `DeepArchitect`
- `ImplementationWorker`
- `PatchWorker`
- `TestDesigner`
- `Verifier`
- `ResearchScout`
- `ResearchSynthesizer`
- `ContextCompressor`
- `SecurityGate`
- `QuotaBroker`
- Scientific / Browser operators

At runtime, logical operators are resolved to physical operators such as Codex CLI, Claude Code, Gemini, GLM, DeepSeek, local models, command-line tools, or browser executors. Changing the model or execution backend does not require rewriting the DAG.

### 5. Evidence-First Completion

The project defines "completion" as a verifiable state rather than an agent's self-reported success. The runtime records:

- Dispatch and routing
- Reasons for actor/operator selection
- Context packets
- Leases and write scopes
- Action contracts
- Test/verifier evidence
- Human verdicts
- Repair attempts
- Artifact lineage
- Closure projections

A parent sprint can close only when its nodes, required gates, and acceptance traceability all satisfy their completion criteria.

### 6. Context Projection

Context is not the source of truth; it is a traceable projection of the session event log. The system records:

- Event IDs included verbatim
- Event ranges that were summarized
- Ranges omitted because of token budgets
- KB / Mirage / QMD / Obsidian / Solar DB hits
- Degraded sources
- Secret redaction
- Context-injection audit events

This means context compression no longer has to be equivalent to irreversible "forgetting."

### 7. AutoSci / DeepResearch

The research path covers discovery, ingestion, analysis, experiments, review, paper writing, and knowledge capture. Its underlying capabilities also include:

- Deterministic IDs and SHA-256 content hashes
- Source/evidence/claim/citation data models
- Claim–evidence links
- UTF-8 character/byte span verification
- SQLite + JSONL persistence
- Unsupported-claim, citation-span, and consistency checks
- Report ASTs and compiled outputs

---

## System Boundaries and Maturity

| Subsystem | Current Status | Notes |
|---|---|---|
| Bash/Python Harness | **Primary runtime** | Most complete local control and execution plane; used by default |
| Requirement Compiler | **Implemented** | Produces request, IR, contract, graph, state, closure, and related artifacts |
| DAG Scheduler | **Implemented** | Supports dependencies, write conflicts, concurrency, gates, and parent closure |
| Gate / Evidence Ledger | **Implemented** | Append-only records and fail-closed verdict consumption |
| React Dashboard | **Implemented** | Sessions, process streams, deliverables, settings, usage, and human gates |
| AutoSci | **Implemented; integration depends on environment** | Local skills and workflows are available; remote/browser capabilities depend on configuration |
| Bun/TypeScript `core/` | **Optional; evolving** | Daemon/dashboard and some compatibility implementations; not an equivalent replacement for the main control plane |
| Electron Desktop | **Packageable; needs hardening** | macOS / Windows / Linux shell; not a signed production desktop release |
| Multi-machine distributed scheduling | **Incomplete** | Persistence and leases currently center on a single machine's filesystem, SQLite, and tmux |
| Multi-tenant isolation | **Out of scope** | Do not expose the local status server as a public internet service |

---

## Architecture Overview

```mermaid
flowchart LR
    U[User Goal] --> I[Intake]
    I --> RC[Requirement Compiler]
    RC --> REQ[Request Envelope / Requirement IR]
    REQ --> C[Contracts]
    REQ --> G[TaskGraph]

    G --> PC[Plan Compiler & Validator]
    PC -->|PASS certificate| S[DAG Scheduler]
    PC -->|compile errors| P[Planner Repair]

    S --> R[Logical Operator Router]
    R --> O[Physical Operators]
    O --> A[Actor Runtime / Mailbox / Lease]
    A --> B[Execution Broker]
    B --> E[Artifacts & Evidence]

    E --> V[Evaluator / Deterministic Gates]
    V -->|FAIL| P2[Repair / Re-plan]
    V -->|Human required| H[Human Gate]
    V -->|PASS| CL[Closure Projection]

    A --> EL[Event / Route / Gate Ledgers]
    EL --> CP[Context Projection]
    EL --> UI[Status Server + React Dashboard]
    E --> UI
```

### Architectural Layers

| Plane | Primary Responsibilities | Key Code |
|---|---|---|
| Intent / Requirement Plane | Intake, classification, IR, PRD, contracts, traceability | `harness/lib/requirement_compiler/`, `compiled_sprint_planner.py` |
| Planning Plane | TaskGraph, capsules, logical operators, plan certificates | `plan_validator.py`, `workflow_contract.py`, `apo_plan_compiler.py` |
| Scheduling Plane | Readiness, conflicts, parallelism, quota, routing | `graph_scheduler.py`, `multi_task_runner.py`, `concurrency_policy.py` |
| Execution Plane | Actors, leases, mailboxes, action contracts, tool execution | `actor_runtime.py`, `actor_lease.py`, `actor_mailbox.py`, `execution_broker.py` |
| Evidence / State Plane | Events, gates, routes, evidence, closure | `event_ledger.py`, `gate_ledger.py`, `evidence_ledger.py` |
| Context Plane | Event projection, budgets, redaction, knowledge recall | `context_projection.py`, `context_store.py`, `solar-unified-context.py` |
| Presentation Plane | HTTP API, SSE, dashboard, deliverables, desktop shell | `harness/lib/symphony/status-server.py`, `harness/status-server/react-app/`, `desktop/` |
| Research Plane | AutoSci workflows, evidence/claim/citation infrastructure | `harness/plugins/autosci/`, `harness/lib/research/`, `.agents/skills/` |

---

## End-to-End Execution Flow

### 1. Intake

When a user submits a goal, the system creates a sprint/request identity and writes the original input, classification, repository context, and attachments into the request envelope.

### 2. Requirement Compilation

The Requirement Compiler outputs the PRD, contract manifest, TaskGraph, initial DAG state, and closure record. Every critical artifact has a stable path and schema version.

### 3. Planning and Compile Checks

The Planner maps requirements to nodes, dependencies, logical operators, capability capsules, read/write scopes, acceptance IDs, and gates.

The validator then checks:

```text
schema
→ graph validity
→ capsule admission
→ scope containment
→ operator resolvability
→ gate legality
→ repair budget
→ certificate
```

A plan that fails compilation is not passed to a Builder. Errors are written to a plan-compile artifact for the Planner to repair.

### 4. Scheduling

The Scheduler selects only ready nodes and excludes write conflicts within the same execution wave. At runtime, physical operators may be rebound based on quota, authentication, health, and availability without changing the certified logical plan.

### 5. Dispatch and Execution

The Actor Runtime:

1. Validates capability tokens and safety boundaries.
2. Resolves the logical operator.
3. Acquires an actor lease.
4. Loads the context packet.
5. Writes to the file mailbox inbox.
6. Writes scheduler/evidence records.
7. Has the executor process the task envelope.
8. Writes machine-readable results to the outbox.

For governed actions, the Execution Broker uses the following finite-state machine (FSM):

```text
proposed
  → validated
  → policy_passed
  → leased
  → executing
  → verified
  → committed
```

Failure states include:

```text
schema_failed
policy_denied
lease_denied
exec_failed
verify_failed
```

### 6. Evaluation, Repair, and Human Gates

An Evaluator verdict is consumed only if its source, generation, author, and supporting evidence satisfy gate-consumability rules. Self-evaluations, stale generations, doctor backfills, and verdicts from unassigned evaluators cannot serve as final gates by default.

Failures can enter a bounded repair process. Once the repair budget is exhausted, the task is marked failed or escalated for human handling; unlimited self-repair loops are not permitted.

### 7. Closure

The closure projection summarizes:

- Whether all nodes passed
- Whether all required gates passed
- Acceptance traceability coverage
- Tests/evaluations
- Changed files
- Residual risks
- Open, failed, or human-review nodes

---

## Installation

### Supported Platforms

- macOS: highest priority
- Linux: x86_64 / arm64 supported
- Windows: via WSL2; currently an experimental path
- Native Windows shell: not a direct runtime environment for the Harness

### Prerequisites

The installer itself can run on older system Bash versions, but launching the Harness cockpit requires:

- Python 3.11+
- Bash 4+
- Git
- tmux
- jq
- At least one of Codex CLI or Claude Code CLI
- Optional: Bun for `core-runtime`
- Optional: Cargo for browser skills

### Install from the Current Branch

```bash
git clone --branch openJiuwen-Solar https://github.com/Stellven/AI4Research.git
cd AI4Research

# Preview actions without modifying the system
./install.sh --dry-run

# Interactive installation
./install.sh

# Or unattended installation of default components
./install.sh --yes
```

The default installation locations are:

```text
~/.solar/          # runtime, config, db, bin, harness
~/.claude/solar/   # Claude kernel overlay, rules, hooks, agents
```

The installer does not require root access and attempts to limit writes to the user's home directory.

### Select Components Explicitly

```bash
./install.sh --list-components

./install.sh --yes \
  --components kernel,harness,autosci

./install.sh --yes \
  --components kernel,harness,autosci,core-runtime
```

### Verify Installation

```bash
export PATH="$HOME/.solar/bin:$PATH"

solar version
solar status
solar doctor --json
solar harness preflight
```

---

## Quick Start

### 1. Select a Runtime

```bash
solar harness runtime show

# Use Codex
solar harness runtime use codex

# Or use Claude Code
solar harness runtime use claude
```

### 2. Authenticate the Selected Runtime

Codex:

```bash
codex login --device-auth
```

Claude Code:

```bash
claude
```

You only need to authenticate the runtime you actually select. `doctor` and `preflight` can verify dependencies and configuration, but neither replaces a real model launch.

### 3. Start the Dashboard

```bash
solar harness status-server start
solar harness status-server status
```

Default URL:

```text
http://127.0.0.1:8765/
```

If that port is occupied, the server falls back within the `8765–8775` range. The actual port is written to:

```text
~/.solar/harness/run/status-server.port
```

### 4. Start the Product Delivery Cockpit

```bash
cd /path/to/your/project
solar harness start "$(pwd)"
solar harness status
```

Typical roles include:

```text
PM → Planner → Builder → Evaluator
```

This is only a view of responsibilities. Actual execution uses a capability-routed DAG and should not be understood as a fixed linear pipeline.

### 5. Submit a Requirement

```bash
solar harness intake \
  "Add resumable background task execution to the current project, including tests and migration notes"
```

### 6. Handle Human Gates

```bash
solar harness plan-verdict <sprint-id> approve "plan reviewed"
solar harness eval-verdict <sprint-id> pass "acceptance evidence verified"
```

Reject or fail:

```bash
solar harness plan-verdict <sprint-id> reject "scope is too broad"
solar harness eval-verdict <sprint-id> fail "regression test failed"
```

---

## Common Commands

### Lifecycle

```bash
solar version
solar status
solar doctor [--json]
solar update
solar repair
solar backup [--out FILE]
solar restore <archive>
solar components list
solar uninstall [--yes] [--keep-data] [--dry-run]
```

### Harness

```bash
solar harness preflight
solar harness start [workdir]
solar harness status
solar harness refresh
solar harness doctor
solar harness intake "request"
```

### Runtime and Models

```bash
solar harness runtime show
solar harness runtime use codex
solar harness runtime use claude

solar harness models show
solar harness models doctor
solar harness models set-main opus [--apply]
solar harness models set-main anthropic-sonnet [--apply]
solar harness models set-lab-matrix \
  anthropic-sonnet,anthropic-sonnet,anthropic-sonnet,anthropic-sonnet \
  [--apply]
```

### Dashboard

```bash
solar harness status-server start
solar harness status-server stop
solar harness status-server restart
solar harness status-server status
```

### Integrations / Capabilities

```bash
solar harness integrations status
solar harness integrations plugins
solar harness integrations list
solar harness integrations validate
```

### Mermaid and Benchmarks

```bash
solar harness mermaid
solar harness mermaid --open path/to/graph.mmd
solar harness benchmark --help
```

---

## Component System

The default selection is `kernel + harness + autosci`; `core-runtime` is automatically included if Bun is detected.

| Component | Default | Dependencies | Purpose |
|---|---:|---|---|
| `kernel` | on | Python | Claude Code kernel overlay, rules, hooks, agents |
| `harness` | on | Python, kernel | Primary Python/Bash runtime |
| `autosci` | on | Python, harness | Research skills, tools, and workflow assets |
| `core-runtime` | auto | Bun, kernel | TypeScript daemon/dashboard/compatibility runtime |
| `skills-md` | off | kernel | General Markdown skills |
| `skills-office` | off | kernel | Office productivity skills |
| `skills-obsidian` | off | kernel | Obsidian skills |
| `skills-calendar` | off | macOS, kernel | Calendar skills |
| `skills-browser` | off | Cargo, kernel | Browser automation skills |
| `codex-bridge` | off | Python, kernel | File bridge for external coding agents |
| `mempalace` | off | Python, kernel | Semantic memory MCP |
| `daemons` | off | platform-dependent | User-level background daemons |
| `status-daemon` | off | harness | Background status server |

For the full set of options and component descriptions, see:

- [`INSTALL.md`](INSTALL.md)
- [`docs/COMPONENTS.md`](docs/COMPONENTS.md)
- [`docs/UNINSTALL.md`](docs/UNINSTALL.md)
- [`docs/WINDOWS.md`](docs/WINDOWS.md)

---

## Runtime Artifacts

Default root directory:

```text
~/.solar/harness/
```

### Sprint Artifacts

```text
sprints/
  <sid>.request_envelope.json
  <sid>.requirement_ir.json
  <sid>.prd.md
  <sid>.Contracts.yaml
  <sid>.task_graph.json
  <sid>.task_dag.state.json
  <sid>.closure.json
  <sid>.design.md
  <sid>.plan.md
  <sid>.traceability.json
  <sid>.handoff.md
  <sid>.gate-ledger.jsonl
```

### Actor Runtime

```text
actors/
  <actor-id>/
    inbox/
    outbox/
    logs/
    state.json
    heartbeat.json

run/
  actor-leases/
  actor-evidence/
  context-store/
  multi-task/
  events.db
  events.jsonl
```

### State Separation Principles

| Artifact | Role |
|---|---|
| `task_graph.json` | Relatively stable execution specification |
| `task_dag.state.json` | Runtime node/gate/lease/dispatch state |
| `closure.json` | Parent sprint closure projection |
| `events.db` | Append-only event source of truth |
| `events.jsonl` | Human-readable mirror |
| `gate-ledger.jsonl` | Audit of verdicts, repairs, routes, and transitions |
| Actor evidence | Scheduling rationale, context, capsule, physical plan, verification |
| Mailbox | Actor task/result transport |

Do not treat tmux pane contents or model conversation history as the sole source of state.

---

## AutoSci and DeepResearch

### List AutoSci Skills

```bash
solar harness autosci skills list
```

### Text-Based Invocation

```bash
solar harness autosci "/discover efficient transformer inference"
solar harness autosci "/research KV cache compression"
solar harness autosci "/exp-design speculative decoding benchmark"
solar harness autosci "/paper-draft"
```

Main capabilities include:

- Discovery / daily arXiv
- Ingestion / prefill / survey
- Research / ideation / novelty
- Experiment design / run / status / evaluation
- Review / rebuttal / refinement
- Paper planning / drafting / compilation
- Posters / visualization
- Research wiki / memory / graph updates

Some commands involve remote execution, knowledge-base modifications, resets, compilation, or other external side effects and are therefore subject to approval or policy gates.

### DeepResearch Data Layer

Underlying modules are located at:

```text
harness/lib/research/
```

For standalone documentation, see:

- [`harness/README.research.md`](harness/README.research.md)

---

## Dashboard and Desktop

### Status Server

Primary backend:

```text
harness/lib/symphony/status-server.py
```

Core capabilities include:

- Status / sprints / events
- Server-Sent Events
- DAG / projections
- Intake and human verdicts
- Deliverable browsing and previews
- Usage and runtime settings
- Integration health
- Mermaid viewer
- Authentication/runtime diagnostics

By default, the server binds only to loopback. In WSL NAT environments it may bind to `0.0.0.0`, in which case API token enforcement is enabled by default. Do not expose this service directly to the public internet.

### React App

```text
harness/status-server/react-app/
```

Technology stack:

- React
- TypeScript
- Vite
- React Router
- Radix UI
- React Markdown
- Motion

See [`DESIGN.md`](DESIGN.md) for the design contract.

### Electron Desktop

```text
desktop/
```

Build configurations are provided for macOS DMG, Windows portable, and Linux AppImage. The current desktop shell is intended for development validation; official distribution still requires code signing, notarization, hardened runtime, automatic updates, and supply-chain verification.

---

## Configuration and Model Routing

### User Configuration

Typical configuration file:

```text
~/.solar/harness/config/solar-user-config.json
```

Common fields:

```json
{
  "runtime": "codex",
  "models": {
    "pm": "opus",
    "planner": "opus",
    "builder": "opus",
    "evaluator": "opus"
  },
  "codex": {
    "search": true,
    "effort": "medium"
  }
}
```

Configuration files committed to the repository should be treated as default templates or examples. Do not commit personal credentials, real hostnames, or private paths.

### API-Backed Integrations

Installation itself does not require an API key. When API-backed execution is needed:

```bash
cp .env.template .env
```

Optional providers include:

- Anthropic / Claude
- OpenAI / Codex
- Zhipu GLM
- DeepSeek
- Gemini
- Local OpenAI-compatible runtimes

Do not commit `.env`.

### Logical Operator Catalog

```text
harness/config/logical-operators.json
```

### Physical Operator Catalog

```text
harness/config/physical-operators.json
```

Physical operator configurations may contain privileged launch arguments, subscription authentication, base URLs, quotas, and local commands. Before enabling an operator, review:

- `enabled`
- `available`
- `deprecated`
- `health_status`
- `auth_mode`
- `launch_cmd`
- `risk_constraints`
- `max_concurrency`

---

## Development and Testing

### Bun / TypeScript Core

```bash
bun install --frozen-lockfile
bun test
bun run dev
```

Other scripts:

```bash
bun run dashboard
bun run test:ui
bun run test:llm
bun run smoke:skills
bun run smoke:health-monitor
```

`test:llm` may make real provider calls. Check credentials and cost limits before running it.

### React Dashboard

```bash
cd harness/status-server/react-app
npm ci
npm run typecheck
npm run build
```

Node-actor and run-pipeline checks run before the build.

### Python

Run the relevant test modules from the repository root:

```bash
python3 -m pytest harness/tests -q
python3 -m pytest harness/tests/research/unit -q
python3 -m pytest harness/tests/research/integration -q
python3 -m pytest harness/tests/research/negative -q
```

### Installer / Runtime Smoke Tests

Changes affecting installation should cover, at minimum:

```text
dry-run
fresh install
doctor
status server health
harness preflight
update / repair
clean uninstall
```

Paths involving tmux, Codex, Claude, or browsers require a real runtime/authentication environment. Static tests alone cannot prove that live delegation succeeds.

---

## Security Boundaries

The current code includes the following protections:

- User-level installation; root access is not required by default
- Secrets, environment files, databases, and runtime artifacts ignored by Git by default
- Status server bound to loopback by default
- Token enforcement for non-loopback scenarios
- Sprint/path slug validation
- Secret redaction
- Write-scope containment
- Gate-command allowlists / option denylists
- Capability tokens, leases, and policy checks
- Human approval for high-risk actions
- Fail-closed consumption of Evaluator verdicts
- Append-only event/gate/evidence records

These mechanisms do not constitute a complete OS sandbox or multi-tenant security boundary. In particular:

1. Shell, CLI, browser, and command operators still inherit the local user's permissions.
2. Keyword-based safety classification is only a guardrail and does not replace structured policy.
3. Privileged CLI arguments should be used only in trusted working directories and with controlled accounts.
4. WSL NAT binding to `0.0.0.0` must be accompanied by token enforcement and firewall rules.
5. Do not expose the dashboard on untrusted networks.
6. Do not enable unattended privileged execution on unknown repositories.
7. Before production use, add a formal threat model, security policy, and vulnerability reporting process.

---

## Known Limitations

### 1. Single-Machine First

Current leases, mailboxes, event mirrors, tmux, and SQLite assume a shared local filesystem. They are suitable for workstation-level orchestration, not equivalent to a fault-tolerant distributed scheduler.

### 2. Two Evolving Runtime Tracks

`harness/` is the current primary product runtime. Some TypeScript modules in `core/` remain compatibility or scaffold implementations. The two have not yet converged into a single canonical runtime.

### 3. Multiple State Surfaces

Specifications, runtime state, closure records, event ledgers, gate ledgers, evidence ledgers, mailboxes, and tmux/process state coexist. Although auditable, this increases reconciliation and schema migration costs.

### 4. Doctor Cannot Fully Verify Live Providers

Successful installation, dependency, and filesystem checks do not guarantee successful model authentication, adequate quotas, network access, tool permissions, or actual delegation.

### 5. Version Metadata Still Needs Unification

Current version references include at least:

- `VERSION`: `1.0.0-rc.9`
- pipx package: `1.0.0rc9`
- Root Bun package: `3.0.0`

The release process should define a single source of truth for versions.

### 6. Fork and Upstream Links Still Need Cleanup

Some historical installation, pipx, and documentation metadata still reference OpenSolar upstream. When maintaining this fork, these should be standardized to `Stellven/AI4Research`, or the components that continue tracking upstream should be explicitly identified.

### 7. Desktop Is Not Yet a Formal Production Release

Current build configurations do not replace code signing, notarization, hardened runtime, auto-update, or release provenance.

---

## Code Structure

```text
AI4Research/
├── bin/                         # solar / solar-daemon lifecycle entrypoints
├── components.d/                # declarative installer components
├── core/                        # optional Bun/TypeScript runtime
│   ├── daemon/
│   ├── dashboard/
│   ├── orchestrator/
│   └── ...
├── harness/                     # primary Bash/Python execution fabric
│   ├── solar-harness.sh
│   ├── coordinator.sh
│   ├── config/
│   ├── lib/
│   │   ├── requirement_compiler/
│   │   ├── research/
│   │   ├── symphony/
│   │   └── ...
│   ├── plugins/autosci/
│   ├── status-server/react-app/
│   ├── tests/
│   └── workflows/
├── desktop/                     # Electron shell and packaging
├── distribution/pipx/          # thin pipx installer/lifecycle wrapper
├── lib/installer/               # installer implementation
├── kernel/                      # Claude kernel assets
├── skills/                      # skills and capability assets
├── .agents/skills/              # AutoSci / agent skills
├── integrations/                # external provider integrations
├── tests/                       # repository-level tests
├── tools/                       # research and maintenance tools
├── INSTALL.md
├── USER-GUIDE.md
├── DESIGN.md
├── VERSION
└── install.sh
```

---

## Contribution Guidelines

When submitting runtime changes, follow these principles:

1. **Keep requirements, graphs, and state separate.** Do not write mutable runtime fields back into a stable graph specification.
2. **Make state changes auditable.** Every new state writer must record transitions or events.
3. **No execution without a contract.** Do not bypass scope, leases, policies, or verifiers for convenience.
4. **Do not hardcode physical operators in the Planner.** The Planner declares capabilities and constraints; the runtime performs the final binding.
5. **Completion requires evidence.** A natural-language claim of "done" is not sufficient.
6. **Context is a projection.** Do not overwrite or delete original session events with summaries.
7. **Make compatibility explicit.** Old and new schemas, aliases, and migrations must have versions or conversion layers.
8. **Default to safety.** New providers, commands, browsers, and external-write capabilities are disabled by default.
9. **Do not commit runtime artifacts.** Keep sprints, databases, logs, secrets, reports, caches, and personal configurations out of Git.
10. **Keep documentation and versions in sync.** When changing installation entry points, commands, components, or release versions, update the README, INSTALL, pipx metadata, and `VERSION` accordingly.

---

## Documentation

- [Installation Guide](INSTALL.md)
- [Chinese User Guide](USER-GUIDE.md)
- [Component Reference](docs/COMPONENTS.md)
- [Windows / WSL2](docs/WINDOWS.md)
- [Uninstallation](docs/UNINSTALL.md)
- [GUI Design System](DESIGN.md)
- [DeepResearch Module](harness/README.research.md)

---

## License

This project is licensed under the [MIT License](LICENSE).

Copyright © 2026 Sihao Li.

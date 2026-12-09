# AI4Research / Solar

> **2026-08-30 New-machine handoff:** [Current implementation, pipeline, per-stage schemas/validators, issues, and environment requirements](harness/metadata/NEW-MACHINE-START-HERE.md).
> 当前迁移修复线为 `codex/safety-before-intent-rollback-20260828`，不同于下文历史发布主线。
> 默认 formal 路径是 **Intent Compiler → Requirement Compiler → Elastic Planner → frozen SchedulerInput → Scheduler → Operators/Gates**。
> 下文 PRD/Contracts/task_graph 编译图描述的是历史兼容链，不能用来判断当前 typed 路径。
> 当前 Requirement Compiler 仍为 deterministic；Discovery 语义缺陷尚未解决。详见接手入口，勿将架构目标误认为已验收行为。

> 面向软件工程与科学研究的本地优先（local-first）多智能体执行框架：把自然语言目标编译为受治理的任务图，在可替换的 AI / CLI / tool operators 上执行，并以证据、评审和可回放状态闭环交付。

AI4Research 是 Solar 体系在 `Stellven/AI4Research` 仓库中的产品化分支。项目的当前主线不是一个云端 SaaS，也不只是“在 tmux 中启动多个 Agent”；它是一套运行在开发者工作站上的 **AI-native execution fabric**，重点解决以下问题：

- 将模糊需求转化为可验证的 `Requirement IR`、contracts 与 `TaskGraph`；
- 将 Planner、Builder、Evaluator 等逻辑角色与具体模型、CLI、浏览器或本地算子解耦；
- 通过 DAG、依赖、write scope、lease、policy 与 human gate 控制并发执行；
- 将状态、上下文、路由、评审与交付证据外置为可审计 artifacts；
- 同时支撑代码交付（Product Delivery）和科研工作流（AutoSci / DeepResearch）。

> **当前发布线：** `VERSION` 为 `1.0.0-rc.9`。仓库根目录的 Bun package metadata 仍保留 `3.0.0`，它不应被解释为当前安装器发行版本。  
> **当前主分支：** `openJiuwen-Solar`。  
> **成熟度：** Release Candidate；适合本地试用、架构研究与受控团队内实验，不应直接视为多租户生产控制平面。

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

## 安全边界

当前代码包含以下防护：

- 用户级安装，默认不要求 root；
- secrets、env、DB 与运行 artifacts 默认被 Git 忽略；
- status server 默认 loopback；
- 非 loopback 场景 token enforcement；
- sprint/path slug 校验；
- secret redaction；
- write-scope containment；
- gate command allowlist / option denylist；
- capability token、lease 与 policy checks；
- 高风险 action 的 human approval；
- evaluator verdict 的 fail-closed consumption；
- append-only event/gate/evidence records。

这些机制不是完整的 OS sandbox 或多租户安全边界。尤其应注意：

1. shell、CLI、browser 和 command operators 仍继承本机用户权限；
2. keyword-based safety classification 只能作为 guardrail，不能替代结构化 policy；
3. 高权限 CLI 参数只能在可信工作目录和受控账号中使用；
4. WSL NAT 的 `0.0.0.0` 绑定必须配合 token 与防火墙；
5. 不要在不可信网络上暴露 dashboard；
6. 不要对未知仓库启用无人值守、高权限执行；
7. 生产化前应补充正式 threat model、security policy 与漏洞报告流程。

---

## 已知限制

### 1. 单机优先

当前 lease、mailbox、event mirror、tmux 与 SQLite 假设共享本地文件系统。它们适合工作站级 orchestration，不等同于容错分布式 scheduler。

### 2. 两条运行时演进线

`harness/` 是当前产品主线；`core/` 中部分 TypeScript 模块仍是 compatibility / scaffold implementation。两者尚未收敛为单一 canonical runtime。

### 3. 状态面较多

spec、runtime state、closure、event ledger、gate ledger、evidence ledger、mailbox、tmux/process state 同时存在。虽然可审计，但也增加 reconciliation 与 schema migration 成本。

### 4. Live Provider 不可由 Doctor 完全证明

安装、依赖与文件系统检查通过，不意味着模型认证、quota、网络、工具权限与真实 delegation 一定成功。

### 5. 版本 metadata 尚需统一

当前至少存在：

- `VERSION`: `1.0.0-rc.9`
- pipx package: `1.0.0rc9`
- root Bun package: `3.0.0`

发行流程应定义单一 version source of truth。

### 6. Fork 与 upstream 链接仍需清理

部分历史安装、pipx 与文档 metadata 仍引用 OpenSolar upstream。维护此 fork 时应统一到 `Stellven/AI4Research`，或明确声明哪些组件继续跟踪 upstream。

### 7. Desktop 仍非正式生产发行

当前构建配置尚不能替代 code signing、notarization、hardened runtime、auto-update 与 release provenance。

---

## 代码结构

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

## 贡献约束

提交运行时变更时，请遵守以下原则：

1. **Requirement/graph/state 分离。** 不要把易变 runtime 字段重新写回稳定 graph spec。
2. **状态变更可审计。** 新状态 writer 必须记录 transition 或 event。
3. **没有 contract，不执行。** 不要为便利而绕过 scope、lease、policy 或 verifier。
4. **Planner 不固定 physical operator。** Planner 声明 capabilities / constraints；runtime 负责最终 binding。
5. **完成必须有 evidence。** 不接受仅凭自然语言“已完成”的路径。
6. **Context 是 projection。** 不要用摘要覆盖或删除原始 session events。
7. **兼容性显式化。** 新旧 schema、alias 与 migration 必须有版本或转换层。
8. **默认安全。** 新 provider、command、browser 或 external-write 能力默认关闭。
9. **不要提交运行 artifacts。** sprint、DB、logs、secrets、reports、cache 与个人配置保持在 Git 之外。
10. **同步文档和版本。** 修改安装入口、命令、组件或发行版本时同步 README、INSTALL、pipx metadata 与 `VERSION`。

---

## 文档

- [安装指南](INSTALL.md)
- [中文用户指南](USER-GUIDE.md)
- [组件参考](docs/COMPONENTS.md)
- [Windows / WSL2](docs/WINDOWS.md)
- [卸载](docs/UNINSTALL.md)
- [GUI 设计系统](DESIGN.md)
- [DeepResearch 模块](harness/README.research.md)

---

## 许可证

本项目使用 [MIT License](LICENSE)。

Copyright © 2026 Sihao Li.

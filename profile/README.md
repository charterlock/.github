<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/charterlock/.github/main/profile/assets/charterlock-blueprint-horizontal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/charterlock/.github/main/profile/assets/charterlock-blueprint-horizontal.svg">
    <img src="https://raw.githubusercontent.com/charterlock/.github/main/profile/assets/charterlock-blueprint-horizontal.svg" alt="Charterlock — Engineering standards, enforced." width="440">
  </picture>
</p>

**Engineering governance for AI coding agents.**
*Make AI coding agents follow your engineering process — and prove the result.*

---

## The problem

Teams are delegating more and more software work to coding agents (Claude Code, Codex,
Cursor…). What is missing is not the ability to write code. It is **control** and **proof**:

- an agent can declare “done” without demonstrating that the business intent is met;
- it can weaken, disable or bypass tests to make them pass (*specification gaming*);
- gates fail silently, and reviewers trust a summary instead of rerunning the commands;
- architecture and quality rules live in local prompts and hooks — unchecked and unauditable;
- review becomes the bottleneck, and parallel agents collide on files, assumptions and
  decisions;
- the evidence (spec, run, tests, decisions) is scattered and cannot be tied to the state
  that was actually delivered.

## Our promise

We do not replace coding agents. We **govern** their work:

- **intent → workflow → evidence → decision → delivery** is one auditable chain;
- a coding agent proposes and executes;
- a **deterministic program** enforces order, gates and evidence;
- a **human** decides at the boundaries (specification, trade-offs, delivery).

## The workflow

<p align="center">
  <img src="https://raw.githubusercontent.com/charterlock/.github/main/profile/assets/charterlock-workflow.svg" alt="From validated ticket to trusted PR: acceptance tests approved and locked, implementation with tests untouched, deterministic verify-us gate, independent review and human gate, PR opened and merged by a human." width="100%">
</p>

One validated ticket — concrete examples `S1..Sn`, frozen — flows through acceptance tests
(red, approved, locked), implementation, the deterministic `verify-us` gate, independent
review and a named human gate, to an opened pull request. Every claim carries its proof,
tied to the delivered `tree_oid`.

## What we are building

A **craft harness** for software teams — encoded in executable workflows, gates and
evidence, not just in a document.

<p align="center">
  <img src="https://raw.githubusercontent.com/charterlock/.github/main/profile/assets/charterlock-harness-vs-loop.svg" alt="A loop hopes. A harness proves. Ad hoc loop versus Charterlock harness." width="100%">
</p>

### 1. Engineering method

Open-source skills, agents, commands and reference workflows distilled from established
software engineering practice: DDD, Clean Architecture, BDD/TDD, refactoring, code review,
product discovery.

### 2. Engineering runtime

A deterministic workflow runner:

- versioned **workflow graph contracts** (validated before execution);
- executable gates, independent reviews and human gates;
- append-only journal, evidence, reports and resumable runs;
- budgets and cost/usage metering;
- no agent self-assessment as a definition of done.

### 3. Engineering assurance and control plane

The layer that turns runs into trustworthy delivery:

- **traceability**: specification → validated graph → run/evidence → commit/`tree_oid` →
  human decisions → pull request → verifiable manifest;
- **structured decisions**: approvals, rejections and waivers tied to attempts and content;
- **parallel work by boundaries**: bounded contexts/modules, context packs, ownership,
  contract freeze, integration verification;
- **mobile notifications and gate inbox**: “tickets wait, humans don’t”.

### The craft harness: architecture + tests/TDD

We also encode **how** the product should be built:

- **Architecture**: event storming, bounded contexts, context map, versioned glossary and
  ADRs; module-first layouts; ports and adapters; executable fitness functions
  (`import-linter`, architecture tests, anti-anemic-model rules); stronger human gates on
  core domain modules.
- **Tests & TDD**: executable acceptance scenarios; red → green → refactor actually
  enforced; red proven and replayed; reference tests protected from the implementing agent;
  independent reviewer reruns checks; “not executed” is never counted as “passed”;
  intentional, short, behavior-focused tests with shared immutable fixtures and builders;
  traceability from scenario `S<n>` to test, evidence and commit.

## MVP

In scope:

- local CLI runtime executing a versioned, validated workflow graph;
- executable gates, human gates, suspensions, resume and checkpoints;
- append-only journal, evidence, reports, `tree_oid`-bound review scope;
- independent code review before the human gate;
- TDD contracts (cycle lock, red replay, proofs);
- cost/token/time metering with budget caps;
- one coding-agent adapter to start;
- continuous dogfooding: the runner is used to build itself.

Not in the MVP:

- multi-tenant SaaS dashboard, billing or marketplace;
- a generic agent-orchestration framework;
- AI-generated workflows or predictive analytics;
- 100% “dark factory” delivery: no automatic merge, humans stay at the boundaries;
- a general-purpose enterprise knowledge graph, a code assistant, or consulting.

## Anatomy of a node contract

<p align="center">
  <img src="https://raw.githubusercontent.com/charterlock/.github/main/profile/assets/charterlock-graph-contract.svg" alt="A graph is a contract, not a drawing: node with executable check, named human gate, bounded max, pass and fail edges, observable stop and suspension with owner." width="100%">
</p>

## What we believe

- **A graph is a contract, not a drawing.** A workflow should be explicit, inspectable,
  versioned and executable.
- **The pipeline decides “done”, not the agent.**
- **Every edge should be decided by something executable** — a check, a test, a reviewed
  artifact, or a named human decision.
- **No orphan evidence.** Every proof is tied to the state that was delivered.
- **The human approves the specification and the judgment calls** — not every line of code.
- **Craft is a multiplier.** Good architecture and disciplined tests make AI agents faster,
  safer and parallelizable.

## What Charterlock is not

- not another coding assistant or prompt generator;
- not a generic graph-orchestration or observability dashboard;
- not a “100% autonomous” factory that removes human responsibility;
- not a consulting firm: our clients own their domain, their decisions and their product.

## Who it is for

Software teams (10–100+ developers) already using coding agents, where quality, auditability
and engineering discipline matter — from internal platforms to regulated products.

## Status

Charterlock is at an early stage: the open-source method is available in
[`agent-kit`](https://github.com/charterlock/agent-kit), and the runtime/assurance platform
is under active development and continuous dogfooding. We are validating the problem,
the workflow and the value with early users before opening the platform more broadly.

---

**Charterlock** — *Engineering governance for AI coding agents.*

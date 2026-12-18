# Pari V12 Roadmap

## Phase 0 — Foundation documents

- [x] Repository guide, architecture, Agent rules, version/branch/release policy.
- [x] Kernel, plugin, definition, vocabulary, GUI, storage, quality, and migration specifications.
- [x] Six-stage task workflow specification, schemas, and reusable JSON flow definition.
- [x] Organisation HR operations reference specification.
- [ ] Approve documentation baseline.

## Phase 1 — Kernel proof

- [x] Initial request/command/action/plugin/rule/flow/result schemas.
- [ ] Audit, capability, authority-policy, and error schemas.
- [ ] Command, action, capability, and authority registries.
- [ ] JSON-only execution kernel.
- [ ] Memory and local JSON adapter.
- [ ] Syntax and Kernel fixture tests.

## Phase 2 — Core plugins

- [ ] `pari.entity` plugin.
- [ ] `pari.flow` plugin with ordered actions.
- [ ] `pari.rules` plugin with simple declared conditions.
- [ ] `pari.project` plugin for tasks, changes, decisions, and assets.

## Phase 3 — Interfaces

- [ ] MCP transport over the Kernel.
- [ ] Browser reference UI over the Kernel.
- [ ] Agent request-planning interface.
- [ ] CLI reference interface.

## Phase 4 — Definition authoring

- [ ] JSON schemas and validator enforcement.
- [ ] Form editor that writes JSON.
- [ ] Natural-language parser that creates proposed JSON only.

## Phase 4A â€” Organisation HR reference application

- [ ] Organisation, people, employment, and structure definitions.
- [ ] Attendance, leave, check-in/out, and correction definitions and Browser proof.
- [ ] Expense, reimbursement, payroll-input, and salary-slip definitions and Browser proof.
- [ ] Process/SOP, approval, audit, role, and reporting definitions and Browser proof.

## Phase 5 — Hosts and release

- [ ] Node.js and Browser conformance.
- [ ] Planned GAS/Tauri adapters and host proof.
- [ ] Version migration tooling.
- [ ] Validated release flow from Pari WIP to Pari Live.

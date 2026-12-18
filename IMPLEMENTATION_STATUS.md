# Pari WIP Implementation Status

This is the authority for what this repository actually contains.

| Capability | Status | Current boundary |
|---|---|---|
| Repository documentation baseline | Implemented | Root and V12 governing documents exist. |
| V12 execution-kernel specification | Documented | No Kernel runtime code exists yet. |
| V12 plugin specification | Documented | No plugin runtime code exists yet. |
| Kernel JSON schemas | Implemented foundation | Request, command, action, plugin, rule, flow, and result shapes are defined; runtime enforcement is not implemented. |
| Task workflow definitions | Implemented foundation | Task, stage-gate, and workflow-profile schema shapes plus the reusable six-stage JSON flow exist; runtime enforcement is not implemented. |
| Organisation HR operations specification | Documented | Scope and delivery increments exist; a V12 reference application is not implemented in this repository. |
| Semantic GUI policy | Documented | No V12 CSS/template/runtime implementation exists in this repository yet. |
| Storage/adapter policy | Documented | No V12 adapter implementation exists in this repository yet. |
| Multi-Agent coordination register | Implemented foundation | Shared active-work register exists; no automated lock/assignment service exists. |
| V11 | Reference only | V11 source remains outside this repository until deliberately imported/migrated. |
| Pari Live release | Not started | No release has been prepared from this repository. |

## Status meanings

- **Implemented**: usable artifact exists in this repository.
- **Implemented foundation**: usable initial artifact exists but is not full runtime capability.
- **Documented**: target contract exists; implementation does not.
- **Not started**: no usable artifact exists.

Update this file with every material implementation change.

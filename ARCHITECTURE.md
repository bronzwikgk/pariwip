# Pari V12 Target Architecture

## Core rule

Every Pari interface sends a declared request to one execution kernel. Interfaces do not own hidden business logic.

```text
UI / MCP / Agent / CLI / Host
           -> request
Pari Execution Kernel
           -> command, plugin, rule, flow, authority, adapter registries
           -> result and audit
Storage or host capability
```

## Dependency direction

```text
definitions -> kernel -> plugins -> adapters -> hosts
```

Definitions do not call host APIs. Plugins do not bypass the kernel. Hosts do not decide business rules. Adapters do not define entities or workflows.

## Main packages

| Package | Responsibility |
|---|---|
| `kernel/` | Request validation, command resolution, authority, execution, audit, errors |
| `definitions/` | JSON schemas, vocabulary, commands, entities, rules, flows, plugin manifests |
| `plugins/` | Reusable declared capability modules such as entity, flow, rules, project, parser |
| `adapters/` | Local storage, JSON files, future IndexedDB, Sheets, Drive, and other storage |
| `hosts/` | Browser, Node.js, GAS, Tauri transport/capability layers |
| `examples/` | Minimal proof applications using pinned Pari definitions |
| `tests/` | Syntax, schema, kernel, plugin, adapter, host, and conformance tests |

## V12 boundary

V12 is a clean Kernel-first implementation. V11 is a reference/prototype source, not code to copy blindly. Any V11 concept entering V12 must be defined, tested, and migrated deliberately.

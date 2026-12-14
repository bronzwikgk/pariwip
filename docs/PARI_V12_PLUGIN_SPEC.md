# Pari V12 Plugin Specification

## Purpose

A plugin is a versioned, declared Pari capability package. It may add entities, commands, actions, rules, flows, templates, adapters, or host integrations without bypassing the Kernel.

## Manifest minimum

```text
id
metadata name/version/status
dependencies
provided entities
provided commands/actions/rules/flows
required capabilities
storage requirements
authority policy
schemas
tests
documentation
migration/uninstall policy
```

## Initial plugin set

`pari.entity`, `pari.flow`, `pari.rules`, `pari.project`, and `pari.parser`.

## Rules

- Plugins register declared handlers only.
- Plugins cannot execute code from definitions.
- Dependency versions must be compatible and validated.
- Disable/uninstall must preserve or migrate user data safely.
- Every plugin has conformance tests and documentation before release.

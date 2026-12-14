# Pari V12 Execution Kernel Specification

## Purpose

The Kernel executes any declared and authorised Pari command request. It never executes arbitrary code supplied by a UI, MCP client, Agent, CLI, or definition.

## Request path

```text
request -> validate -> resolve command -> check plugin/capability/authority
-> validate input -> evaluate rules -> execute action or flow -> audit -> result
```

## Core definitions

`definition_request`, `definition_command`, `definition_action`, `definition_plugin`, `definition_capability`, `definition_authority_policy`, `definition_rule`, `definition_flow`, `definition_result`, `definition_audit_event`, and `definition_error`.

Initial machine-readable shapes for request, command, action, plugin, rule, flow, and result are in `definitions/schemas/kernel-definitions.schema.json`. Runtime schema enforcement remains planned.

## Request minimum

```js
{
  request_id: 'request_...',
  command_id: 'record.create',
  actor_id: 'actor_...',
  channel: 'ui',
  target: {},
  input: {},
  context: { dry_run: false }
}
```

## Kernel rules

- Resolve only registered commands/actions/plugins.
- Validate input before persistence.
- Check declared authority and host capabilities.
- Return structured completed, blocked, failed, or pending-approval outcomes.
- Record audit outcome through an approved adapter.
- UI/MCP/Agent/CLI are transports, not alternative execution engines.

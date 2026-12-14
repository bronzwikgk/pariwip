# Branch and Release Policy

## Intended branches

| Branch | Purpose |
|---|---|
| `main` | Latest integrated working code in Pari WIP |
| `wip` | Optional unfinished or risky work |
| `agent` | Optional Agent work awaiting review |

Use only `main` unless parallel/risky work genuinely needs separation. Short-lived backup branches may be created before major restructuring.

For shared human and Agent work, follow `MULTI_AGENT_WORK_POLICY.md`. Agents work through `wip` and do not create branches unless explicitly requested.

## Release path

```text
Pari WIP main
  -> validation and review
  -> version/release candidate
  -> Pari Live distribution
```

No direct development occurs in Pari Live. Releases require documentation, tests, changelog, compatibility/recovery notes, and explicit approval.

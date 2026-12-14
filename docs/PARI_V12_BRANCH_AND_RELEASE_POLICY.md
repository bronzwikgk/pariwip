# Pari V12 Branch and Release Policy

## Intended branches

| Branch | Purpose |
|---|---|
| `main` | Latest approved integrated working code in Pari WIP |
| `wip` | Shared ongoing human and Agent development work |

All development begins in `wip`. Gitesh reviews accepted work and moves it to `main`. Short-lived backup branches may be created only before major restructuring.

For shared human and Agent work, follow `MULTI_AGENT_WORK_POLICY.md`. Agents work through `wip` and do not create separate branches unless explicitly requested.

## Release path

```text
Pari WIP main
  -> validation and review
  -> version/release candidate
  -> Pari Live distribution
```

No direct development occurs in Pari Live. Releases require documentation, tests, changelog, compatibility/recovery notes, and explicit approval.

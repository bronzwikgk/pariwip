# Pari V12 Multi-Agent Work Policy

## Branches

| Branch | Purpose |
|---|---|
| `main` | Latest approved integrated working code |
| `wip` | Shared ongoing human and Agent work |

Agents work from `wip`. They do not create additional branches unless Gitesh Kohli explicitly requests one. Agents do not edit `main` or Pari Live directly.

Before editing shared files, Agents reserve them in `agents/ACTIVE_WORK.txt`.

## Agent folders

```text
agents/
  architecture/
  documentation/
  runtime/
  ui/
  quality/
  release/
```

Agent folders contain temporary plans, notes, drafts, task records, and logs. Approved shared code, definitions, documents, and tests belong in normal project folders such as `kernel/`, `definitions/`, `plugins/`, `docs/`, and `tests/`.

## Rules

1. Every Agent change links to a task or change record.
2. Agents must check for active work before editing a shared file.
3. Two Agents must not edit the same file at the same time.
4. An Agent reports changed files, validation evidence, limitations, and next action.
5. Temporary Agent files are archived or removed after their work is accepted.
6. Gitesh reviews `wip`; accepted work moves from `wip` to `main`.
7. `main` remains the latest approved integrated work, not an Agent scratch area.

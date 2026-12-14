# Pari V12 Storage and Adapter Policy

Pari is local-first. Definitions declare adapter, namespace/path, export, reset, backup, recovery, and capability limits.

| Host | Initial adapter direction |
|---|---|
| Browser | memory, localStorage, later IndexedDB |
| Node.js | memory, JSON files, later JSONL/CSV |
| GAS | planned Sheets, Drive, Docs adapters |
| Tauri | planned restricted host bridge over approved storage |

Adapters persist records; they do not decide domain rules. Core Kernel code stays independent from host APIs.

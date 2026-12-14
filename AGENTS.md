# Pari WIP Agent Rules

1. Read `repo_pari_wip.txt`, `INDEX.txt`, `ARCHITECTURE.md`, and relevant `docs/` files before changing work.
2. Work in the shared `wip` branch. Treat `main` as the latest approved integrated working code. Do not push directly to `main` or Pari Live.
3. Use `.js` for Pari runtime code. Do not use `.mjs`, `Map`, `forEach`, or arrow functions in runtime source.
4. Keep definitions JSON-serializable. Do not embed executable code, secrets, credentials, or direct host SDK calls in definitions.
5. Use canonical lowercase `snake_case` definition names such as `definition_application` and `definition_flow`.
6. Ordinary Pari-generated markup must not use CSS classes, `div`, or `span`.
7. UI, MCP, CLI, Agent, and hosts must send declared requests to the Kernel; they must not add hidden business execution paths.
8. Do not delete, publish, deploy, change permissions, move client data, or push to a protected branch without explicit authority.
9. Update relevant documentation, tests, changelog, and status evidence with every material implementation change.
10. State what is implemented, prototype, planned, blocked, or unverified. Never claim unsupported capability.
11. Follow `docs/PARI_V12_MULTI_AGENT_WORK_POLICY.md` for shared `wip` work, coordination, temporary files, and main-branch review.

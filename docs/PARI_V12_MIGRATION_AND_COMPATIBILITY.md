# Pari V12 Migration and Compatibility

| Category | Requirement |
|---|---|
| Non-breaking | Validation and compatibility note |
| Conditional | Migration plan, fixture, export/backup evidence |
| Breaking | Version change, migration instruction, recovery/rollback plan, approval |

- Never silently rename or delete persisted fields.
- Do not replace an active definition/version in place; create a new revision.
- Export/back up before destructive conversion.
- Validate migrated records against the target definition.
- V11-to-V12 import is a proposal/migration process, never blind code copying.

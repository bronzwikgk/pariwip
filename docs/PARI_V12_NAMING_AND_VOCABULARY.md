# Pari V12 Naming and Vocabulary

## Documentation file convention

Active Pari documentation uses `PARI_V<major>_<SUBJECT>.md`, in uppercase
snake case. Example: `PARI_V12_EXECUTION_KERNEL_SPEC.md`.

Repository control files are intentional exceptions: `README.md`, `AGENTS.md`,
`INDEX.txt`, `CHANGELOG.md`, `ARCHITECTURE.md`, `IMPLEMENTATION_STATUS.md`, and
`repo_pari_wip.txt`. They identify the repository rather than a versioned
specification.

## Naming

- Persisted entity/type/field/state names: lowercase `snake_case`.
- Framework definition types: `definition_<noun>`, for example `definition_application`, `definition_entity`, `definition_command`, `definition_rule`, and `definition_flow`.
- Plugin IDs: lowercase dot notation, for example `pari.entity`.
- Action IDs: lowercase dot notation, for example `record.create`.
- Component IDs: lowercase kebab-case, for example `record-form`.
- JavaScript runtime classes: PascalCase only in source code.

## Initial controlled values

Data types: `string`, `text`, `integer`, `number`, `boolean`, `date`, `datetime`, `enum`, `reference`, `array`, `object`, `url`, `email`, `file_reference`.

Host IDs: `browser`, `nodejs`, `gas`, `tauri`.

Definition states: `draft`, `validated`, `previewed`, `awaiting_approval`, `published`, `deprecated`, `archived`.

Project stages: `discover`, `define`, `design`, `develop`, `deploy`, `deliver`.

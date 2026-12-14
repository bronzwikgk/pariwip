# Pari V12 Definition Format

## Canonical format

JSON is the initial canonical format for Pari definitions. It is versioned, schema-validatable, diffable, portable, and safe for Kernel execution.

## Inputs

| Input | Output |
|---|---|
| JSON | Canonical definition/request after validation |
| Form editor | Proposed JSON |
| Visual editor | Proposed JSON |
| Natural language | Proposed JSON plus ambiguity/errors |
| YAML/import | Proposed JSON after parsing |

Natural language, forms, visual editors, and imports never execute directly. They must produce validated JSON and follow the same Kernel request path.

## Definition safety

Definitions contain data and references only. They must not contain JavaScript expressions, functions, secrets, credentials, DOM selectors, raw event handlers, shell commands, or direct host SDK calls.

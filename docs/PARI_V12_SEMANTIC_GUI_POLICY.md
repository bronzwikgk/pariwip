# Pari V12 Semantic GUI Policy

Pari uses semantic HTML as its component foundation.

- Ordinary generated markup must not use CSS classes, `div`, or `span`.
- Use meaningful native structure: `header`, `main`, `nav`, `aside`, `article`, `section`, `footer`, `menu`, `form`, `fieldset`, `label`, and `table`.
- CSS styles semantic relationships and attributes, not a large class-name widget system.
- IDs are only unique JavaScript hooks.
- Use DOM APIs or approved escaped templates; never use data-derived `innerHTML`.
- Every new component requires semantic structure, keyboard behaviour, empty/error state, narrow-screen review, and accessibility evidence.

---
"@fransek/package-a": patch
"@fransek/package-b": patch
---

Fix module format detection and type declarations. The packages now declare `"type": "module"`, mark `dist/cjs` as CommonJS, ship `types` conditions in `exports`, and use explicit `.js` extensions in the ESM declarations.

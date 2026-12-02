# Exercise Prompt 01 - Core Flow: Order Placement to Stock Reservation

Copy and paste the prompt below into your AI agent (Claude Code, Codex, Cursor, or Antigravity Gemini) after setting `BLUEPRINT_SCHEMA_ROOT` to your local clone of `github.com/Archally/blueprint-schema`.

```text
Inspect the application code under `code/` and every document under `sources/`.

Your task is to create a valid Archally Blueprint v2.8 model under `.blueprint/v2.8/` covering one
core business flow first:

  "A customer places an order and stock is reserved."

Requirements:
1. Follow the repository's `blueprint-modeler` agent instructions and load only the Blueprint
   modeling skills you need on demand.
2. Model the bounded contexts, domain concepts, operations, interactions/flows, business rules,
   architectural decisions, open questions/inquiries, and test traceability relevant to this core
   flow, grounded strictly in what exists in `code/` and `sources/`.
3. Cite exact evidence for every modeled fact:
   - link code-backed elements to the real source files and test files under `code/`;
   - cite the original file and location (page, slide, sheet, row, or section) for every fact
     taken from `sources/`.
4. Separate behavior that actually runs in `code/` today from behavior that is only planned or
   proposed in `sources/`.
5. Whenever two sources disagree with each other or with `code/`, record both accounts and keep
   the question explicitly open unless a source with clear authority settles it.
6. Never invent metrics, risk ratings, or test results just to silence a warning.
7. Run the Blueprint validation suite (`/blueprint-check-all`, using `$BLUEPRINT_SCHEMA_ROOT`)
   against `.blueprint/v2.8/` and fix every schema and cross-reference error until validation
   exits 0.

When finished, report:
- Which slices and files you created under `.blueprint/v2.8/`;
- The exact validation command verdicts (validate, check, quality);
- Any source contradictions or unresolved questions you surfaced and recorded.
```

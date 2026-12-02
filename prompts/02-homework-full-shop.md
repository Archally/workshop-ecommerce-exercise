# Exercise Prompt 02 - Homework: Extend the Blueprint to the Full Shop

Use this follow-up prompt after `prompts/01-exercise-order-to-stock.md` passes validation cleanly.

```text
Extend the existing Archally Blueprint v2.8 model in `.blueprint/v2.8/` to cover the rest of the
ecommerce shop based on `code/` and every document in `sources/`.

Requirements:
1. Inspect the existing `.blueprint/v2.8/` model first and extend it cleanly without breaking or
   duplicating already modeled entities and references.
2. Add the remaining bounded contexts, domain concepts, operations, business rules, decisions,
   open questions/inquiries, and test traceability observed across `code/` and `sources/`.
3. Preserve all grounding rules:
   - cite exact code paths and document locations (page, slide, sheet, row, or section);
   - keep current runtime behavior distinct from planned or proposed behavior;
   - record contradictions between sources as explicit open questions rather than guessing;
   - never fabricate numbers, ratings, or test results.
4. Validate after each meaningful batch of edits using `/blueprint-check-all` (via
   `$BLUEPRINT_SCHEMA_ROOT`) and fix all schema and cross-reference errors until validation
   exits 0.

When finished, report:
- Summary of slices and entity counts added across `.blueprint/v2.8/`;
- Exact validation command verdicts (validate, check, quality);
- Open questions and gaps that still require stakeholder input.
```

# Workshop exercise: model an ecommerce shop

> **Reference branch (`blueprint-reference`):** This branch adds the complete validated Archally
> Blueprint v2.8 reference model in `.blueprint/v2.8/`. Switch to `main` for the blank exercise
> starting point.

This repository holds a small ecommerce shop and the documents its team left behind. Your task is
to model the shop from its code and documents with your AI agent, as an Archally Blueprint.

There is no model here, and no answer key. You build the model yourself.

## What is in it

- `code/` - the application: a storefront and a shop administration app, four services (products,
  customers, orders, inventory) and contract tests for the orders service.
- `docs/` - the scattered documentation: meeting notes (DOCX), architecture notes (PDF), boards
  with speaker notes (PPTX), a work plan and an acceptance-test export (XLSX), and a decision record
  (Markdown). The documents do not always agree with each other or with the code.
- `prompts/` - copy-pasteable, hint-free task prompts for your agent:
  - `prompts/01-exercise-order-to-stock.md` - core exercise flow (order placement to stock
    reservation).
  - `prompts/02-homework-full-shop.md` - follow-up homework prompt to model the rest of the shop.

## How to start

1. Clone this repository and open it in your agent host (Claude Code, Codex, Cursor, or Antigravity
   Gemini).
2. Get the public schema and validator from
   [github.com/Archally/blueprint-schema](https://github.com/Archally/blueprint-schema) and follow
   its README to set them up.
3. Export `BLUEPRINT_SCHEMA_ROOT` pointing at your clone of the schema repository, for example
   `export BLUEPRINT_SCHEMA_ROOT=~/src/blueprint-schema`.
4. Copy and paste `prompts/01-exercise-order-to-stock.md` into your agent to model the first core
   flow in `.blueprint/v2.8/` and validate it.
5. For homework, continue with `prompts/02-homework-full-shop.md` to extend the model to the rest
   of the shop, validating after each step.

Tips for a good model:

- Cite the original file and the place in it (page, slide, sheet, row) for every fact you take
  from a document.
- Separate code that runs today from behaviour that is only planned.
- When two documents disagree, record both accounts and keep the question open unless a document
  with clear authority settles it.
- Do not invent numbers, risk ratings or test results to make a warning go away.

## Agent and skills

The repository carries a public blueprint-modeling kit: a `blueprint-modeler` agent, sixteen method
skills (domain discovery, DDD, Event Storming, SBVR business rules, capability mapping, schema
gotchas, release scope and more) and two commands, `/blueprint-new` and `/blueprint-check-all`. It
needs no Archally CLI and no MCP server. Each host picks it up when you open this folder:

- **Claude Code** reads `CLAUDE.md`, which imports `AGENTS.md`, and finds the agent, commands and
  skills in `.claude/`.
- **Codex** reads `AGENTS.md` and the skills in `.agents/skills/`. The custom agent in <!-- public-docs-scan:allow Codex and Cursor read this path -->
  `.codex/agents/` loads once you trust the project; otherwise `AGENTS.md` tells Codex which file to
  follow. Commands are plain files in `.agents/commands/`. <!-- public-docs-scan:allow Codex and Cursor read this path -->
- **Cursor** reads `AGENTS.md`, the skills in `.agents/skills/`, and the agent and commands in <!-- public-docs-scan:allow Codex and Cursor read this path -->
  `.cursor/`.
- **Antigravity (Gemini)** reads `AGENTS.md`, loads skills from `.agents/skills/`, and loads slash <!-- public-docs-scan:allow Antigravity reads this path -->
  commands from `.gemini/commands-skills/` (registered via `.agents/skills.json`). <!-- public-docs-scan:allow Antigravity reads this path -->

The agent finds the schema through the `BLUEPRINT_SCHEMA_ROOT` environment variable, or asks you for
the path. Set it to your clone of the schema repository before you start, for example
`export BLUEPRINT_SCHEMA_ROOT=~/src/blueprint-schema`.

## Reference model

You are currently viewing the `blueprint-reference` branch, which contains the validated Archally
Blueprint v2.8 reference model in `.blueprint/v2.8/`. Switch to `main` to work through the
exercise without the reference model.

## Licence

Everything in this repository, the application code in `code/`, the documents in `docs/` and the
agent and skill files, is licensed under the Apache License, Version 2.0; see `LICENSE`.
Third-party dependencies keep their own licence terms.

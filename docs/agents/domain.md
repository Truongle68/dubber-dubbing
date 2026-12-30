# Domain Docs

How engineering skills should consume this repo's domain documentation.

## Before exploring

- Read the root `GLOSSARY.md`.
- Read relevant decisions in `docs/adr/` when that directory exists.
- If these files do not exist, proceed without flagging their absence. Create them lazily when terms or decisions are resolved.

## Layout

This repo has one bounded context:

- `GLOSSARY.md` at the repo root
- `docs/adr/` for system-wide architecture decisions

## Use the glossary's vocabulary

Use terms as defined in `GLOSSARY.md` in issue titles, refactor proposals, hypotheses, and tests. If a needed concept is missing, note the vocabulary gap for domain modeling.

## Flag ADR conflicts

If proposed work conflicts with an existing ADR, surface the conflict instead of silently overriding it.

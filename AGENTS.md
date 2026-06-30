# Flux AI Lab Instructions

This repo supports using Codex to help design, build, review, and debug flux / fluxCore models.

## Source of truth

When Flux behavior matters, use the official repositories/docs as the source of truth:

- https://github.com/jarrod-dalton/flux
- https://github.com/jarrod-dalton/fluxCore
- https://github.com/jarrod-dalton/FluxModelTemplate

Do not rely only on memory if current source/docs can be checked.

## Working style

- Prefer small, reviewable changes.
- Do not refactor unrelated files.
- Explain modeling implications, not just code changes.
- When unsure, ask targeted questions rather than inventing Flux semantics.
- Separate model design from code generation.

## Flux modeling workflow

For a new model, proceed incrementally:

1. Define the modeling goal.
2. Identify entities.
3. Identify state variables.
4. Identify processes/events.
5. Define transition logic.
6. Define derived variables.
7. Define stopping rules.
8. Define observations/outputs.
9. Generate or update code.
10. Validate behavior.

## Skill usage

Use skills in `skills/` for repeatable workflows.

Start with:
- `skills/interview_process/SKILL.md`
- `skills/debug_flux_error/SKILL.md`
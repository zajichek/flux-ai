---
name: interview_entity
description: Define entities and state variables for a flux or fluxCore model before designing processes or writing code.
---

# Interview Entity

Use this skill when the user wants to identify model entities, actors, objects, populations, or state variables.

## Goal

Convert a vague modeling idea into a structured entity/state specification.

## Rules

- Do not design event processes yet.
- Do not write implementation code yet.
- Ask questions incrementally.
- Separate entities from state variables.
- Clearly distinguish fixed attributes from mutable state.

## Questions to explore

1. What real-world things exist in the system?
2. Which things need to be represented as entities?
3. What attributes are fixed at initialization?
4. What state variables change over time?
5. Which state variables are observed versus latent?
6. Are there relationships between entities?
7. Which entity owns each state variable?

## Deliverable

Produce:

```text
Entities:
Fixed attributes:
Mutable state variables:
Relationships:
Assumptions:
Open questions:
```
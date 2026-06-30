---
name: interview_process
description: Define one event-generating process in a flux or fluxCore model, including eligibility, timing, transitions, repeatability, and interactions.
---

# Interview Process

## Goal

Help the user fully specify **one process** in a flux model before writing code.

## General principles

- Ask questions incrementally.
- Don't overwhelm the user with a long questionnaire.
- Don't generate code until the process is well understood.
- Summarize what has been learned after each major section.
- Clearly distinguish facts from assumptions.

## Questions to explore

1. What is this process called?
2. Which entity or entities participate?
3. Under what conditions is the process eligible?
4. How is the event timing determined?
5. What state changes occur?
6. Can the process happen multiple times?
7. Does it interact with other processes?
8. What observations or outputs should capture this process?

## Deliverable

Produce a structured summary including:

```text
Process:
Entities:
Eligibility:
Timing:
State transitions:
Interactions:
Assumptions:
Open questions:
```

Confirm the summary before proposing implementation.
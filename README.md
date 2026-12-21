# AI User Requirements Reviewer

A prompt for reviewing user requirements before handing them over to an AI agent for system design and implementation.

## The Goal

AI agents tend to fill gaps in requirements by making assumptions and introducing functionality that was never requested.

The goal of this reviewer is to identify missing information, ambiguities, and contradictions **before implementation**, so that the user — rather than the implementing agent — makes the decisions.

## Files

1. **`project_overview.md`** — Defines the project's purpose, scope, and operating principles.
2. **`user_requirements_original.md`** — The initial requirements for a building committee payment application.
3. **`review_user_reqs.md`** — The prompt used to review the requirements.
4. **`user_requirements_revised.md`** — The resulting requirements after an interactive review process.

## How to Use

1. Place the project overview in `.swfactory/project_overview.md` and the initial requirements in `.swfactory/user_requirements.md`.
2. Run `review_user_reqs.md` with an AI agent.
3. Answer the reviewer's clarification questions and evaluate its suggested changes.
4. Update the requirements and repeat until the remaining issues are resolved.

The reviewer proposes changes but does not modify the requirements automatically.

## Key Principles

- User requirements describe observable user–system behavior, not implementation details.
- Actions, terms, conditions, and triggers follow explicit review rules.
- Missing decisions are brought back to the user rather than invented by the AI.
- **Behavior not specified in the requirements is prohibited.**

## Notes

This is an evolving experiment, not a complete solution to requirements engineering.

The example reflects an interactive process involving several hours of review, clarification, and rephrasing.

Feedback and suggestions are welcome.

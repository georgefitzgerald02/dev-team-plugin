---
name: quick-feature
description: Implement small features with minimal changes and test-first development.
---

# Quick feature implementation

Use this skill to implement a small feature on the current working branch.

1. Inspect the relevant code and repository instructions. Before making changes, ask the user any
   questions needed to clarify requirements or significant decisions, and wait for answers.
2. When applicable, write or update focused tests first and run them to confirm they fail for the
   intended reason. Explain if a test-first approach is not applicable or cannot be verified.
3. Implement the requested feature with the smallest cohesive change. Follow existing patterns,
   preserve existing behavior and unrelated work, and avoid unnecessary refactoring or scope growth.
4. Run relevant tests and the repository's required checks. Report the changes and results, including
   any checks that could not be run.
5. Commit the feature changes in a single commit on the current branch, without including unrelated
   work. Use the commit message convention `feat: XXX` unless the user specifies otherwise.

Stay on the current working branch. Do not create a branch or push changes.

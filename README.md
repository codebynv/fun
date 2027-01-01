# Fun

A small GitHub sandbox repository for experimenting with GitHub workflows, pull requests, issues, and lightweight documentation.

## What this repository is for

- Testing GitHub collaboration workflows
- Practicing pull requests and issue management
- Keeping small experiments separate from production projects

## Repository structure

```text
.
├── achievements/
└── README.md
```

## Workflow

Changes are made in focused branches and merged through pull requests when appropriate.

This repository is intentionally lightweight and is used as a safe place to practice GitHub features.

## Safe experiment routine

A useful experiment should be easy to reproduce and easy to discard:

1. Start from an up-to-date `main` branch.
2. Create a descriptive branch for the experiment.
3. Keep the change small enough to review in one diff.
4. Open a pull request and inspect the changed files before merging.
5. Remove the branch after the experiment has been merged or abandoned.

Do not store tokens, passwords, or personal data in test files.

## GitHub workflow practice ideas

Use this sandbox to practice the full collaboration loop without touching production repositories:

1. Open an issue with a clear problem statement and acceptance criteria.
2. Create a branch whose name reflects the issue.
3. Make a focused change and include a concise test or verification note.
4. Open a pull request and review the diff as another contributor would.
5. Merge only after the change and its documentation agree, then close the issue.

## Practice session notes

After trying a language feature or tool, save a minimal example, the output you observed, and one sentence describing the key idea. Prefer small examples that can be rerun independently over large snippets without context.

## Pull request review practice

Use a small practice pull request to review naming, scope, documentation, and unintended file changes. Leave actionable comments tied to specific lines, update the branch in response, and confirm the final diff before merging.

## Pull request review practice

Use a small practice pull request to review naming, scope, documentation, and unintended file changes. Leave actionable comments tied to specific lines, update the branch in response, and confirm the final diff before merging.

## Issue acceptance criteria practice

Write practice issues with a clear problem statement, reproducible steps, expected behavior, and scope boundaries. Keep acceptance criteria observable so a contributor can tell when the issue is resolved without guessing at the author's intent.

## Issue triage exercise

Use practice issues to build a consistent triage habit:

1. Rewrite the report as an observable problem rather than a proposed solution.
2. Add the smallest reproducible example or sequence of steps.
3. Label the expected result and the actual result separately.
4. Note environment details that could affect reproduction.
5. Split unrelated problems into separate issues and link them when they share context.
6. Close the issue only after its stated acceptance conditions have been checked.

## Release tagging practice

Use this sandbox to rehearse lightweight release management:

1. Choose a small, reviewed change that represents a useful checkpoint.
2. Confirm the working tree is clean and the intended commit is present.
3. Create an annotated tag with a concise version and release description.
4. Inspect the tag target to ensure it points to the expected commit.
5. Practice listing and deleting a test tag before using tags in a real project.
6. Keep release notes focused on user-visible changes and known limitations.

## Git stash practice

Use a disposable change to learn how to pause and resume work safely:

1. Modify a tracked file and inspect the working tree.
2. Save the change with a descriptive stash message.
3. Switch branches and confirm the unrelated branch remains clean.
4. Return to the original branch and inspect the available stash entries.
5. Apply the intended stash and review the restored diff.
6. Drop the stash only after confirming the changes are safely restored or committed.


## Git Cherry-Pick Practice

Use a disposable branch to practice `git cherry-pick` with one isolated commit. Inspect the target branch first, resolve any conflict deliberately, and verify the resulting commit and diff. If the pick is no longer needed, stop and document the recovery path instead of stacking unrelated changes.


## Conventional Commit Message Practice

Write commit messages that state the change clearly and use a consistent type such as `feat`, `fix`, `docs`, or `test`. Keep the subject concise and describe the reason in the body when the change is not self-explanatory. Avoid bundling unrelated work into one commit.


## Pull Request Review Checklist

Review each pull request for a clear purpose, focused changes, readable naming, and appropriate error handling. Check edge cases and tests relevant to the change, and confirm that documentation is updated when behavior or setup changes. Leave actionable comments that explain the risk and a suggested direction.


## Git Stash Inspection and Recovery

Before applying a stash, inspect its summary and diff to confirm it contains the intended work. Prefer `git stash apply` when you want to keep the stash until the result is checked; drop it only after confirming the changes are safely restored. Use a descriptive stash message when saving multiple work-in-progress changes.


## Stash Branch Workflow

When a saved change needs a separate review, use `git stash branch` to create a branch from the stash's original base and apply the saved work there. Verify the restored diff before continuing, then confirm the stash lifecycle so the same changes are not accidentally applied twice.


## Merge Versus Rebase Practice

Compare merge and rebase using a disposable branch so their history effects are visible. A merge preserves the branch relationship with a merge commit, while rebase replays commits onto a new base and changes their identifiers. Choose based on the team's history policy, and avoid rebasing shared commits without coordination.


## Signed Commit Verification

When a repository uses commit signing, verify that the local signing setup is configured before creating a signed commit. Check the signature status in the hosting platform and understand the difference between a valid signature and a verified identity. Follow the repository policy for unsigned commits rather than assuming every project requires signing.


## Pull Request Template Practice

Create a lightweight pull request template that prompts contributors to explain the change, motivation, validation performed, and any follow-up risks. Keep the prompts short enough that they encourage useful context rather than boilerplate. Review whether the template helps reviewers understand the scope before inspecting the diff.


## Git Hooks in a Shared Workflow

Use repository hooks to automate lightweight checks such as formatting or commit-message validation, but document how contributors install and run them. Keep hooks fast and deterministic, and do not make local hooks the only enforcement for critical checks. Put required validation in the shared CI workflow as well.


## Bisecting a Regression with a Test Script

When a regression can be reproduced automatically, use a small test script as the `git bisect run` command. Make the script return zero only when the tested revision is good, a documented non-zero code when it is bad, and the designated skip code when it cannot run. Keep setup deterministic so the result reflects the code change rather than environment drift.

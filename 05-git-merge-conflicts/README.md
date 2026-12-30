# Git Merge Conflicts

## Objective

Understand why merge conflicts occur and learn how to resolve conflicting changes when merging Git branches.

## Concepts Covered

1. What is a Merge Conflict?
2. Conflicting Changes
3. Automatic Merge
4. Conflict Markers
5. Manual Conflict Resolution
6. Merge Resolution Commit
7. Git Commit Graph

## Hands-on Exercises

1. Created a feature branch named `feature-heading`.
2. Modified the HTML heading on the feature branch.
3. Committed the feature branch changes.
4. Switched back to the main branch.
5. Modified the same heading differently on main.
6. Committed the main branch changes.
7. Attempted to merge the feature branch.
8. Encountered an actual content merge conflict.
9. Opened the conflicted HTML file using Nano.
10. Manually resolved the conflicting content.
11. Staged the resolved file using `git add`.
12. Created a merge resolution commit.
13. Inspected the commit graph.
14. Pushed the resolved changes to GitHub.

## Important Git Commands

| Command | Purpose |
|---|---|
| `git switch` | Switch branches |
| `git merge` | Merge branches |
| `git status` | Identify conflicted files |
| `git diff` | Inspect changes |
| `git add` | Mark conflict as resolved |
| `git commit` | Complete merge resolution |
| `git log --oneline --graph --all` | Visualize merge history |

## Key Learnings

- Merge conflicts occur when Git cannot automatically combine competing changes.
- Git identifies conflicting sections using special conflict markers.
- Developers must decide which changes should remain.
- Resolved files must be staged.
- A merge resolution commit completes the merge.
- Git history preserves the integration of both branches.

## Verification

Successfully generated a real merge conflict by modifying the same HTML heading on two branches, resolved it manually, committed the resolution, and pushed the changes to GitHub.

## Important Observation

Merge conflicts are a normal part of collaborative development. Understanding how to resolve them is an essential Git skill.

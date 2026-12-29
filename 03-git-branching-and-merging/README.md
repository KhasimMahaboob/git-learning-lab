# Git Branching and Merging

## Objective

Understand Git branches, branch management, switching between branches, and merging changes into the main branch.

## Environment

- Ubuntu 24.04 on WSL 2
- Git
- GitHub
- Linux Terminal

## Concepts Covered

1. What is a Git Branch?
2. Why Branching is Important.
3. Main Branch.
4. Feature Branches.
5. Branch Switching.
6. Branch Merging.
7. Fast-Forward Merge.
8. Three-Way Merge.
9. Branch History.

## Hands-on Exercises

1. Listed existing branches using `git branch`.
2. Renamed the default branch from master to main.
3. Created a feature branch named `feature-about`.
4. Switched between main and feature branches.
5. Modified the HTML project inside the feature branch.
6. Committed feature branch changes.
7. Merged the feature branch into main.
8. Created another feature branch named `feature-heading`.
9. Modified the HTML heading independently.
10. Created another modification in the main branch.
11. Merged feature-heading into main.
12. Inspected the commit graph using Git log.

## Important Git Commands

| Command | Purpose |
|---|---|
| `git branch` | List branches |
| `git branch feature-name` | Create a branch |
| `git switch branch-name` | Switch branches |
| `git switch -c branch-name` | Create and switch branches |
| `git merge branch-name` | Merge a branch |
| `git branch -vv` | View branch tracking information |
| `git log --oneline --graph --all` | Visualize commit history |

## Key Learnings

- Branches allow independent development.
- Feature branches help isolate changes.
- Git merge combines changes from different branches.
- Fast-forward merging moves the branch pointer forward.
- Separate branches can contain different versions of a project.
- Git history helps track development activities.

## Verification

Successfully created feature branches, committed independent changes, merged branches, and inspected the resulting commit history.

## Important Observation

Git branching makes it possible to develop features independently without immediately changing the main branch.

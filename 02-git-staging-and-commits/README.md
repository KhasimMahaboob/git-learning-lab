# Git Staging and Commits

## Objective

Understand how Git tracks file modifications, stages changes, and records project snapshots through commits.

## Learning Environment

- Ubuntu 24.04 on WSL 2
- Git
- GitHub
- Linux Terminal
- Basic HTML project

## Concepts Covered

1. Working Directory
2. Untracked Files
3. Modified Files
4. Git Staging Area
5. Staged Changes
6. Git Diff
7. Git Diff Cached
8. Git Commit
9. Commit Messages
10. Git Commit History

## Hands-on Exercises

1. Created an HTML project.
2. Checked repository status using `git status`.
3. Modified the existing HTML file.
4. Inspected unstaged modifications using `git diff`.
5. Added changes to the staging area using `git add`.
6. Inspected staged modifications using `git diff --cached`.
7. Created a commit using `git commit`.
8. Viewed commit history using `git log --oneline`.
9. Verified the working tree using `git status`.

## Important Git Commands

| Command | Purpose |
|---|---|
| `git status` | Check working-tree status |
| `git diff` | View unstaged changes |
| `git add` | Stage changes |
| `git diff --cached` | View staged changes |
| `git commit -m` | Create a commit |
| `git log --oneline` | View compact commit history |
| `git restore` | Discard unstaged modifications |

## Key Learnings

- Git identifies changes made to tracked files.
- Modified files are not automatically staged.
- The staging area allows selective preparation of changes.
- `git diff` displays changes that have not been staged.
- `git diff --cached` displays changes prepared for committing.
- A commit records a snapshot of the staged project changes.
- Meaningful commit messages make project history easier to understand.

## Verification

Successfully modified an HTML file, inspected changes, staged modifications, created commits, and verified commit history.

## Important Observation

Git separates modification, staging, and committing into different steps. This allows developers to review exactly what they intend to include in each commit.

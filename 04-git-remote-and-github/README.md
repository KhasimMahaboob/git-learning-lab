# Git Remote and GitHub

## Objective

Understand remote repositories and learn how to connect a local Git repository to GitHub.

## Concepts Covered

1. Local Repository
2. Remote Repository
3. GitHub
4. Remote Origin
5. Git Push
6. Upstream Branch
7. Remote Tracking Branch
8. Authentication using Personal Access Tokens

## Hands-on Exercises

1. Created a GitHub repository named `git-learning-lab`.
2. Connected the local repository to GitHub.
3. Configured the remote URL using `git remote add origin`.
4. Verified the remote using `git remote -v`.
5. Pushed the main branch using `git push -u origin main`.
6. Verified upstream tracking using `git branch -vv`.
7. Pushed subsequent commits using `git push`.

## Important Git Commands

| Command | Purpose |
|---|---|
| `git remote -v` | Display remote URLs |
| `git remote add origin URL` | Add a remote |
| `git push -u origin main` | Push and establish upstream |
| `git push` | Push subsequent commits |
| `git branch -vv` | Inspect tracking branches |

## Key Learnings

- Git manages local version control.
- GitHub hosts remote Git repositories.
- The remote named `origin` identifies the configured remote repository.
- Pushing transfers local commits to the remote repository.
- Upstream tracking simplifies subsequent push operations.

## Verification

Successfully connected the local repository to GitHub and pushed the main branch.

## Important Observation

A local Git commit does not automatically appear on GitHub. Changes must be pushed to the remote repository.

# Git Fundamentals

## Objective

Understand Git, version control, repositories, and the basic Git workflow.

## Learning Environment

- Ubuntu 24.04 on WSL 2
- Git
- GitHub
- Linux Terminal

## Concepts Covered

1. What is Version Control?
2. What is Git?
3. What is GitHub?
4. Difference between Git and GitHub.
5. What is a Git Repository?
6. What is the `.git` directory?
7. Working Directory.
8. Git Staging Area.
9. Git Commit.
10. Git Repository Initialization.

## Hands-on Exercises

1. Verified Git installation using `git --version`.
2. Created a project directory.
3. Initialized a Git repository using `git init`.
4. Inspected hidden files using `ls -la`.
5. Created an HTML file using Nano.
6. Checked repository status using `git status`.
7. Added a file to the staging area using `git add`.
8. Created the first commit using `git commit`.
9. Inspected commit history using `git log --oneline`.
10. Verified a clean working tree.

## Important Git Commands

| Command | Purpose |
|---|---|
| `git --version` | Check Git version |
| `git init` | Initialize a repository |
| `git status` | Check repository status |
| `git add` | Stage changes |
| `git commit` | Save a snapshot |
| `git log` | View commit history |
| `ls -la` | View hidden files |

## Key Learnings

- Version control tracks changes in files.
- Git is a distributed version control system.
- GitHub hosts Git repositories remotely.
- The `.git` directory stores repository metadata and history.
- The staging area prepares changes for committing.
- Commits preserve snapshots of project changes.
- Git helps track, compare, and restore project versions.

## Verification

Successfully initialized a Git repository, tracked an HTML file, created commits, and verified the repository history.

## Important Observation

Git does not automatically track every new file. Files must be added to the staging area before they become part of a commit.

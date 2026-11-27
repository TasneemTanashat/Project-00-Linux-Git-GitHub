# Project 00 — Linux + Git + GitHub

## Project Overview

This project covers the basics of the Linux terminal, file manipulation
with shell commands, Git version control, GitHub remote repositories,
and SSH key authentication.

## Project Structure

| Folder | Description |
|--------|-------------|
| `ex00/` | Terminal navigation and directory structure (`tree_structure.txt`) |
| `ex01/` | File manipulation with a shell script (`manage_files.sh`, `run_log.txt`) |
| `ex02/` | Git repository setup (`repo_url.txt`, `git_log.txt`) |
| `ex03/` | README, Git workflow, and SSH public key (`README.md`, `git_workflow.txt`, `id_ed25519_pub.txt`) |

## What I Learned

- **Linux:** `pwd`, `cd`, `ls`, `mkdir -p`, relative vs absolute paths.
- **Files:** `touch`, `echo`, `>` vs `>>`, `cat`, `cp`, `mv`, `rm`, and running
  scripts with `chmod +x`.
- **Git:** `git init`, `git add`, `git commit`, `git remote`, `git push`, `git log`.
- **SSH:** generating an ed25519 key pair and connecting to GitHub without a password.

## Why Git Makes Development Easier

Git makes development easier because it keeps a history of changes to the
code. It allows developers to track what was changed and return to an
earlier version when needed.

Git also helps protect the project by keeping different versions of the
code. It makes collaboration easier because multiple developers can work
on the same project and share their changes through a remote repository
such as GitHub.

## Git Workflow

1. **Edit** files in the working directory.
2. `git add` moves the changes to the staging area.
3. `git commit` saves the changes in the local repository.
4. `git push` sends the commits to GitHub.

Edit → Add → Commit → Push

## SSH Authentication (Bonus)

I generated an ed25519 key pair with `ssh-keygen -t ed25519`. The public key
was added to GitHub, and the remote URL was changed to SSH
(`git@github.com:...`). The private key stays on my machine and is never shared.

## Author

Tasneem Tanashat

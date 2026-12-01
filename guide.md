# The Complete Git Guide

A full reference covering every core concept in Git, from first principles to advanced workflows.

## Table of Contents

1. [Version Control Basics](#1-version-control-basics)
2. [What Is Git?](#2-what-is-git)
3. [Installation and Setup](#3-installation-and-setup)
4. [How Git Works Internally](#4-how-git-works-internally)
5. [The Three Areas and File States](#5-the-three-areas-and-file-states)
6. [Creating and Cloning Repositories](#6-creating-and-cloning-repositories)
7. [Basic Workflow](#7-basic-workflow)
8. [Viewing History and Differences](#8-viewing-history-and-differences)
9. [Undoing Changes](#9-undoing-changes)
10. [Branching](#10-branching)
11. [Merging](#11-merging)
12. [Rebasing](#12-rebasing)
13. [Remote Repositories](#13-remote-repositories)
14. [Tags](#14-tags)
15. [Stashing](#15-stashing)
16. [Cherry-Pick](#16-cherry-pick)
17. [Reset vs Revert vs Restore](#17-reset-vs-revert-vs-restore)
18. [Reflog](#18-reflog)
19. [.gitignore](#19-gitignore)
20. [Git Configuration](#20-git-configuration)
21. [Git Workflows](#21-git-workflows)
22. [Pull Requests and Code Review](#22-pull-requests-and-code-review)
23. [Submodules and Worktrees](#23-submodules-and-worktrees)
24. [Hooks](#24-hooks)
25. [Advanced Tools](#25-advanced-tools)
26. [Best Practices](#26-best-practices)
27. [Troubleshooting](#27-troubleshooting)
28. [Command Cheat Sheet](#28-command-cheat-sheet)
29. [Glossary](#29-glossary)

---

## 1. Version Control Basics

**Version control** is a system that records changes to files over time so you can recall specific versions later.

### Benefits

- **History:** See how a project evolved.
- **Rollback:** Return to any earlier state.
- **Collaboration:** Many people can work on the same project.
- **Branching:** Work on features in isolation.
- **Accountability:** Know who changed what and why.
- **Backup:** History is stored safely, often in several places.

### Types of Version Control Systems

| Type | Description | Examples |
|------|-------------|----------|
| **Local** | Versions stored on one machine. | RCS |
| **Centralized (CVCS)** | One central server holds the history. Single point of failure. | SVN, Perforce |
| **Distributed (DVCS)** | Every user has a full copy of the history. | Git, Mercurial |

---

## 2. What Is Git?

**Git** is a free, open-source, **distributed version control system** created by Linus Torvalds in 2005 for Linux kernel development.

### Key Characteristics

- **Distributed:** Every clone is a full repository.
- **Fast:** Most operations are local.
- **Snapshot-based:** Stores snapshots of your project, not file-by-file differences.
- **Integrity:** Everything is checksummed with SHA-1 (moving to SHA-256), so corruption or tampering is detectable.
- **Cheap branching:** Branches are just lightweight pointers.
- **Non-linear development:** Thousands of parallel branches are supported.

### Git vs GitHub / GitLab / Bitbucket

- **Git** is the tool installed on your computer.
- **GitHub, GitLab, Bitbucket** are online hosting services for Git repositories that add pull requests, issues, CI/CD, and access control.

---

## 3. Installation and Setup

### Install

```bash
# Windows: download from https://git-scm.com or use winget
winget install Git.Git

# macOS
brew install git

# Debian/Ubuntu
sudo apt update && sudo apt install git

# Fedora
sudo dnf install git
```

Verify:

```bash
git --version
```

### First-Time Configuration

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"   # optional: set VS Code as editor
```

Check settings:

```bash
git config --list
```

---

## 4. How Git Works Internally

Understanding Git's data model makes every command easier to reason about.

### Snapshots, Not Differences

Each commit stores a snapshot of all tracked files at that moment. Unchanged files are stored as references to the previous identical version.

### The Object Database

Git stores everything in `.git/objects` as one of four object types:

| Object | Purpose |
|--------|---------|
| **Blob** | The contents of a file (no name, just data). |
| **Tree** | A directory listing: maps names to blobs and other trees. |
| **Commit** | Points to a tree, parent commit(s), author, committer, and message. |
| **Tag** | An annotated, named pointer to a commit with extra metadata. |

Each object is identified by a **hash** (e.g., `a3f5c9e...`) computed from its content.

### References (Refs)

- **Branch:** A file containing the hash of a commit (`.git/refs/heads/main`).
- **Tag:** A fixed pointer to a commit (`.git/refs/tags/`).
- **Remote-tracking branch:** Your local record of a remote branch (`origin/main`).
- **HEAD:** A pointer to the current branch (or commit when detached).

### Commit Graph

Commits form a **directed acyclic graph (DAG)**. Each commit points to its parent(s):

```
A---B---C---D   main
     \
      E---F     feature
```

### The `.git` Directory

```
.git/
├── HEAD          # Current branch pointer
├── config        # Repository-specific configuration
├── index         # The staging area
├── objects/      # All content (blobs, trees, commits, tags)
├── refs/         # Branches and tags
├── hooks/        # Scripts triggered by Git events
└── logs/         # Reflog data
```

---

## 5. The Three Areas and File States

```
Working Directory --git add--> Staging Area --git commit--> Local Repository --git push--> Remote Repository
```

### The Areas

| Area | Description |
|------|-------------|
| **Working Directory** | Files you see and edit on disk. |
| **Staging Area (Index)** | A preview of your next commit. |
| **Local Repository** | The `.git` directory with committed history. |
| **Remote Repository** | A copy hosted elsewhere (GitHub, etc.). |

### File States

| State | Meaning |
|-------|---------|
| **Untracked** | Git is not tracking this file yet. |
| **Unmodified** | Tracked and unchanged since last commit. |
| **Modified** | Tracked and changed, not yet staged. |
| **Staged** | Marked for inclusion in the next commit. |
| **Committed** | Safely stored in the local repository. |

Check states with:

```bash
git status
git status -s     # short format
```

---

## 6. Creating and Cloning Repositories

### Start a New Repository

```bash
mkdir myproject && cd myproject
git init
```

### Clone an Existing Repository

```bash
git clone https://github.com/user/repo.git
git clone https://github.com/user/repo.git newname   # custom folder name
git clone --depth 1 <url>                            # shallow clone (latest snapshot only)
git clone -b develop <url>                           # clone a specific branch
```

---

## 7. Basic Workflow

### Stage Changes

```bash
git add file.txt            # stage one file
git add src/                # stage a folder
git add .                   # stage everything in current directory
git add -p                  # interactively stage chunks (hunks)
git add -u                  # stage modified/deleted tracked files only
```

### Commit

```bash
git commit -m "Add login form"
git commit -am "Fix typo"           # stage tracked files and commit
git commit --amend                  # modify the last commit
git commit --amend --no-edit        # add staged changes to last commit, keep message
```

### Unstage

```bash
git restore --staged file.txt       # modern
git reset HEAD file.txt             # older equivalent
```

### Remove and Rename Files

```bash
git rm file.txt                     # delete and stage the deletion
git rm --cached file.txt            # stop tracking but keep the file on disk
git mv old.txt new.txt              # rename and stage
```

### Writing Good Commit Messages

```
Short summary in imperative mood (50 chars or fewer)

Optional longer explanation of what and why, wrapped at ~72 chars.
Reference issues like: Fixes #123
```

A popular convention is **Conventional Commits**: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`.

---

## 8. Viewing History and Differences

### Log

```bash
git log
git log --oneline
git log --oneline --graph --all --decorate
git log -n 5                        # last 5 commits
git log --author="Alice"
git log --since="2 weeks ago"
git log --grep="bug"
git log -- path/to/file             # history of one file
git log -p                          # show patches
git log --stat                      # show changed-file summary
```

### Show a Commit

```bash
git show <commit>
git show HEAD~2
```

### Diff

```bash
git diff                            # working directory vs staging area
git diff --staged                   # staging area vs last commit
git diff HEAD                       # working directory vs last commit
git diff branchA branchB            # between branches
git diff <commit1> <commit2>
```

### Blame

```bash
git blame file.txt                  # who last changed each line
```

### Relative References

| Syntax | Meaning |
|--------|---------|
| `HEAD` | Current commit |
| `HEAD~1` or `HEAD^` | Parent of HEAD |
| `HEAD~3` | Three commits back |
| `main@{yesterday}` | Where main was yesterday |

---

## 9. Undoing Changes

Choose the right tool based on **where** the change lives.

| Situation | Command |
|-----------|---------|
| Discard edits to a file in working directory | `git restore file.txt` |
| Unstage a file | `git restore --staged file.txt` |
| Fix the last commit message | `git commit --amend` |
| Undo a commit but keep the changes | `git reset --soft HEAD~1` |
| Undo a commit and unstage changes | `git reset --mixed HEAD~1` |
| Undo a commit and delete changes | `git reset --hard HEAD~1` |
| Undo a pushed commit safely | `git revert <commit>` |
| Remove untracked files | `git clean -fd` (use `-n` first for a dry run) |

> **Warning:** `git reset --hard` and `git clean` permanently discard uncommitted work.

---

## 10. Branching

A **branch** is a movable pointer to a commit. Creating one is nearly instantaneous.

### Commands

```bash
git branch                          # list local branches
git branch -a                       # list all, including remote
git branch feature-login            # create a branch
git switch feature-login            # switch to it (modern)
git switch -c feature-login         # create and switch
git checkout feature-login          # older way to switch
git checkout -b feature-login       # older create-and-switch
git branch -m new-name              # rename current branch
git branch -d feature-login         # delete (safe, only if merged)
git branch -D feature-login         # force delete
```

### HEAD and Detached HEAD

`HEAD` normally points to a branch. If you check out a specific commit (`git checkout <hash>`), you enter a **detached HEAD** state. New commits there are not on any branch and can be lost. To keep them:

```bash
git switch -c rescue-branch
```

### Typical Branch Names

`main`, `develop`, `feature/xyz`, `bugfix/xyz`, `hotfix/xyz`, `release/1.2`

---

## 11. Merging

Merging combines the history of two branches.

```bash
git switch main
git merge feature-login
```

### Types of Merge

**Fast-forward merge:** The target branch has no new commits, so Git simply moves the pointer forward.

```
Before:  A---B   main
              \
               C---D   feature

After:   A---B---C---D   main, feature
```

**Three-way merge:** Both branches have diverged. Git creates a new **merge commit** with two parents.

```
A---B---E---M   main
     \     /
      C---D     feature
```

### Merge Options

```bash
git merge --no-ff feature           # always create a merge commit
git merge --squash feature          # combine all changes into one staged change
git merge --abort                   # cancel a conflicted merge
```

### Merge Conflicts

Conflicts occur when both branches change the same lines. Git marks them in the file:

```
<<<<<<< HEAD
your version
=======
their version
>>>>>>> feature-login
```

Resolve by:

1. Editing the file to the desired final content and removing the markers.
2. Staging the file: `git add file.txt`
3. Finishing: `git commit` (or `git merge --continue`)

Helpful commands:

```bash
git status                          # lists conflicted files
git diff --name-only --diff-filter=U
git mergetool                       # launch a visual merge tool
git checkout --ours file.txt        # keep your side
git checkout --theirs file.txt      # keep their side
```

---

## 12. Rebasing

**Rebase** moves or replays your commits on top of another base, creating a linear history.

```
Before:        C---D   feature
              /
         A---B---E---F   main

After rebase:          C'---D'   feature
                      /
         A---B---E---F   main
```

```bash
git switch feature
git rebase main
```

### Interactive Rebase

Rewrite, reorder, squash, or edit recent commits:

```bash
git rebase -i HEAD~4
```

Common actions: `pick`, `reword`, `edit`, `squash`, `fixup`, `drop`.

### Handling Conflicts

```bash
git rebase --continue
git rebase --skip
git rebase --abort
```

### Merge vs Rebase

| | Merge | Rebase |
|---|-------|--------|
| History | Preserves true history, with merge commits | Linear, cleaner history |
| Safety | Non-destructive | Rewrites commits (new hashes) |
| Use for | Integrating shared branches | Tidying local/private branches |

> **Golden rule:** Never rebase commits that have been pushed and shared with others.

---

## 13. Remote Repositories

A **remote** is a version of your repository hosted elsewhere. The default remote name is `origin`.

### Manage Remotes

```bash
git remote -v                       # list remotes
git remote add origin <url>
git remote rename origin upstream
git remote remove origin
git remote set-url origin <new-url>
```

### Fetch, Pull, Push

```bash
git fetch                           # download new data, don't merge
git fetch --all --prune             # fetch from all remotes, remove stale refs
git pull                            # fetch + merge
git pull --rebase                   # fetch + rebase
git push origin main
git push -u origin feature          # push and set upstream tracking
git push --force-with-lease         # safer force push
git push origin --delete feature    # delete remote branch
```

### Fetch vs Pull

- `git fetch` downloads changes but leaves your working files untouched.
- `git pull` = `git fetch` + `git merge` (or rebase).

### Tracking Branches

```bash
git branch -vv                      # show upstream tracking info
git branch --set-upstream-to=origin/main main
```

### Forks and Upstream

When contributing to someone else's project:

```bash
git remote add upstream https://github.com/original/repo.git
git fetch upstream
git merge upstream/main
```

### Authentication

- **HTTPS:** Uses a personal access token (passwords are no longer accepted by most hosts).
- **SSH:** Uses key pairs. Generate with `ssh-keygen -t ed25519`, then add the public key to your host.

---

## 14. Tags

Tags mark specific commits, usually releases (`v1.0.0`).

```bash
git tag v1.0.0                      # lightweight tag
git tag -a v1.0.0 -m "Release 1.0"  # annotated tag (recommended)
git tag                             # list tags
git show v1.0.0
git tag -a v0.9 <commit>            # tag an older commit
git push origin v1.0.0              # push one tag
git push origin --tags              # push all tags
git tag -d v1.0.0                   # delete local tag
git push origin --delete v1.0.0     # delete remote tag
```

**Semantic Versioning:** `MAJOR.MINOR.PATCH` (breaking change . new feature . bug fix).

---

## 15. Stashing

Stash temporarily shelves uncommitted changes so you can switch context.

```bash
git stash                           # stash tracked changes
git stash -u                        # include untracked files
git stash push -m "wip: login"      # with message
git stash list
git stash show -p stash@{0}
git stash apply                     # reapply, keep in stash
git stash pop                       # reapply and remove from stash
git stash drop stash@{0}
git stash clear
git stash branch new-branch         # create a branch from a stash
```

---

## 16. Cherry-Pick

Apply a specific commit from another branch onto the current one.

```bash
git cherry-pick <commit>
git cherry-pick A B C               # several commits
git cherry-pick A^..C               # a range
git cherry-pick --continue
git cherry-pick --abort
```

Useful for hotfixes that need to land on multiple branches.

---

## 17. Reset vs Revert vs Restore

| Command | What it does | Rewrites history? |
|---------|--------------|-------------------|
| `git restore` | Restores files in working dir or staging area. | No |
| `git reset` | Moves the branch pointer to another commit. | Yes |
| `git revert` | Creates a **new** commit that undoes an earlier one. | No |

### The Three Reset Modes

| Mode | Moves HEAD | Updates Staging Area | Updates Working Directory |
|------|:---:|:---:|:---:|
| `--soft` | Yes | No | No |
| `--mixed` (default) | Yes | Yes | No |
| `--hard` | Yes | Yes | Yes |

**Rule of thumb:** Use `revert` for shared/pushed commits; use `reset` for local-only cleanup.

---

## 18. Reflog

The **reflog** records every movement of `HEAD` and branch tips in your local repository. It is your safety net for recovering "lost" commits.

```bash
git reflog
git reset --hard HEAD@{2}           # go back to an earlier state
git switch -c recovered <hash>      # rescue a commit into a branch
```

Reflog entries are local and expire after about 90 days by default.

---

## 19. .gitignore

A `.gitignore` file lists files Git should not track (build output, secrets, dependencies).

```gitignore
# Dependencies
node_modules/

# Build output
dist/
*.o

# Environment and secrets
.env
*.key

# OS and editor files
.DS_Store
.vscode/

# Logs
*.log

# Exception: keep this file
!important.log
```

### Pattern Rules

- `*` matches any characters; `?` matches one character.
- `dir/` matches directories only.
- `/file` matches only in the repository root.
- `!pattern` negates a previous pattern.
- `**/logs` matches in any directory.

### Already-Tracked Files

`.gitignore` does not affect files that are already tracked. Untrack them:

```bash
git rm --cached file.txt
git rm -r --cached folder/
```

### Global Ignore

```bash
git config --global core.excludesfile ~/.gitignore_global
```

Also see `.git/info/exclude` for personal, per-repository ignores.

---

## 20. Git Configuration

Git reads settings from three levels (later ones override earlier):

| Level | Flag | Location |
|-------|------|----------|
| System | `--system` | `/etc/gitconfig` |
| Global (user) | `--global` | `~/.gitconfig` |
| Local (repo) | `--local` | `.git/config` |

### Useful Settings and Aliases

```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.lg "log --oneline --graph --all --decorate"
git config --global pull.rebase true
git config --global core.autocrlf input      # macOS/Linux line endings
git config --global core.autocrlf true       # Windows line endings
git config --global credential.helper cache
```

---

## 21. Git Workflows

### Centralized Workflow

Everyone commits to `main`. Simple, suited to very small teams.

### Feature Branch Workflow

Each feature or fix lives on its own branch and is merged via pull request.

### Gitflow

Long-lived branches with defined roles:

- `main`: production-ready code
- `develop`: integration branch
- `feature/*`: new features, branched from `develop`
- `release/*`: preparation for a release
- `hotfix/*`: urgent fixes, branched from `main`

### GitHub Flow

1. Branch from `main`.
2. Commit changes.
3. Open a pull request.
4. Review and discuss.
5. Merge and deploy.

### Trunk-Based Development

Developers integrate small changes into `main` very frequently, often using feature flags. Pairs well with CI/CD.

### Forking Workflow

Contributors fork the project, push to their fork, and open pull requests to the original ("upstream") repository. Standard for open source.

---

## 22. Pull Requests and Code Review

A **pull request (PR)** (or **merge request** on GitLab) is a request to merge your branch into another, with space for review and discussion.

### Typical Process

```bash
git switch -c feature/search
# ...work and commit...
git push -u origin feature/search
# open a PR on the hosting platform
```

### Good PR Habits

- Keep PRs small and focused.
- Write a clear description with context and testing notes.
- Link related issues.
- Respond to review feedback with new commits (or fixups).
- Ensure automated checks (CI) pass before merging.

### Merge Strategies on Hosting Platforms

- **Merge commit:** Keeps all commits plus a merge commit.
- **Squash and merge:** Combines all PR commits into one.
- **Rebase and merge:** Replays commits linearly onto the target.

---

## 23. Submodules and Worktrees

### Submodules

Embed another Git repository inside your repository at a fixed commit.

```bash
git submodule add <url> path/to/module
git submodule update --init --recursive
git clone --recurse-submodules <url>
git submodule update --remote
```

### Worktrees

Check out multiple branches at once in separate folders sharing one repository.

```bash
git worktree add ../hotfix hotfix-branch
git worktree list
git worktree remove ../hotfix
```

### Sparse Checkout

Check out only part of a large repository:

```bash
git sparse-checkout init --cone
git sparse-checkout set src/app
```

---

## 24. Hooks

Hooks are scripts in `.git/hooks/` that run at specific points in Git's workflow.

| Hook | Runs |
|------|------|
| `pre-commit` | Before a commit is created (linting, tests). |
| `commit-msg` | To validate the commit message. |
| `pre-push` | Before pushing. |
| `post-merge` | After a merge completes. |
| `pre-receive` / `post-receive` | On the server when receiving pushes. |

Example `pre-commit` hook (must be executable):

```bash
#!/bin/sh
npm run lint || exit 1
```

Hooks are not versioned by default. Tools like **Husky** or **pre-commit** help share them across a team.

---

## 25. Advanced Tools

### Bisect: Find the Commit That Introduced a Bug

```bash
git bisect start
git bisect bad                      # current commit is broken
git bisect good v1.0.0              # this older one worked
# Git checks out midpoints; test and mark each as good/bad
git bisect good    # or: git bisect bad
git bisect reset                    # finish
```

### Search Code

```bash
git grep "TODO"
git log -S "functionName"           # commits that add/remove this string
git log -G "regex"
```

### Archive

```bash
git archive --format=zip HEAD -o project.zip
```

### Maintenance

```bash
git gc                              # garbage collect and compress
git fsck                            # verify object database integrity
git count-objects -vH               # repository size info
```

### Removing Sensitive Data from History

Use `git filter-repo` (preferred over `filter-branch`) or BFG Repo-Cleaner, then force-push and rotate any exposed secrets.

### Git LFS (Large File Storage)

Stores large binaries outside the main repository.

```bash
git lfs install
git lfs track "*.psd"
```

### Signing Commits

```bash
git config --global commit.gpgsign true
git commit -S -m "Signed commit"
```

---

## 26. Best Practices

- **Commit often, in small logical units.** Each commit should do one thing.
- **Write meaningful messages** that explain *why*, not only *what*.
- **Never commit secrets** (passwords, API keys, tokens). Use environment variables and `.gitignore`.
- **Pull before you push** to reduce conflicts.
- **Use branches** for every feature or fix; keep `main` stable.
- **Don't rewrite shared history** (no force-pushing public branches).
- **Review changes before committing** with `git diff --staged`.
- **Keep binary and generated files out** of the repository.
- **Protect important branches** with required reviews and passing checks.
- **Tag releases** with semantic versions.

---

## 27. Troubleshooting

| Problem | Solution |
|---------|----------|
| Committed to the wrong branch | `git reset --soft HEAD~1`, switch branch, commit again. |
| Typo in last commit message | `git commit --amend`. |
| Accidentally committed a large/secret file | Remove with `git rm --cached`, amend or rewrite history, rotate secrets. |
| `fatal: refusing to merge unrelated histories` | `git pull --allow-unrelated-histories` (only if intended). |
| Push rejected (non-fast-forward) | `git pull --rebase`, then push again. |
| Detached HEAD | `git switch -c new-branch` to keep your work. |
| Lost commits after a reset | Use `git reflog` to find and recover them. |
| Merge went badly | `git merge --abort` or `git reset --hard ORIG_HEAD`. |
| Wrong author on commits | `git commit --amend --reset-author` or interactive rebase. |
| File shows as modified due to line endings | Set `core.autocrlf` and add a `.gitattributes` file. |

---

## 28. Command Cheat Sheet

### Setup and Creation

```bash
git init
git clone <url>
git config --global user.name "Name"
```

### Daily Workflow

```bash
git status
git add <file>
git commit -m "message"
git push
git pull
```

### Branching and Merging

```bash
git branch
git switch -c <branch>
git merge <branch>
git rebase <branch>
git branch -d <branch>
```

### Inspection

```bash
git log --oneline --graph --all
git diff
git show <commit>
git blame <file>
```

### Undoing

```bash
git restore <file>
git restore --staged <file>
git reset --soft HEAD~1
git revert <commit>
git reflog
```

### Remote

```bash
git remote -v
git fetch
git push -u origin <branch>
git push origin --delete <branch>
```

### Temporary Work

```bash
git stash
git stash pop
git cherry-pick <commit>
```

---

## 29. Glossary

| Term | Definition |
|------|------------|
| **Blob** | Git object storing file contents. |
| **Branch** | A movable pointer to a commit. |
| **Checkout** | Switching branches or restoring files. |
| **Cherry-pick** | Applying a single commit from elsewhere. |
| **Clone** | A full copy of a repository. |
| **Commit** | A snapshot of the project with metadata. |
| **Conflict** | Overlapping changes Git cannot merge automatically. |
| **Detached HEAD** | HEAD points at a commit rather than a branch. |
| **Diff** | The differences between two states. |
| **Fast-forward** | Merge that just moves a branch pointer ahead. |
| **Fetch** | Download remote changes without merging. |
| **Fork** | A personal server-side copy of someone else's repository. |
| **HEAD** | Pointer to the current branch or commit. |
| **Hook** | A script triggered by a Git event. |
| **Index** | Another name for the staging area. |
| **Merge** | Combine histories of two branches. |
| **Origin** | Default name of the remote you cloned from. |
| **Pull** | Fetch and integrate remote changes. |
| **Pull request** | A request to merge a branch, with review. |
| **Push** | Upload local commits to a remote. |
| **Rebase** | Replay commits onto a different base. |
| **Reflog** | Local log of where HEAD and branches have been. |
| **Remote** | A repository hosted elsewhere. |
| **Repository** | A project and its complete history. |
| **Stash** | Temporary shelf for uncommitted changes. |
| **Tag** | A fixed, named pointer to a commit. |
| **Tracking branch** | A local branch linked to a remote branch. |
| **Working directory** | The files you edit on disk. |
| **Worktree** | An additional checked-out working directory for the same repo. |

---

*End of guide.*

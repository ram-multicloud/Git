# Git Basics: Stages, How It Works, Local Repo and Global Config

## 1. What is Git?

**Git** is a **version control system**. It tracks changes to your files over time, so you can:

- Go back to any earlier version of your project
- See who changed what, and when
- Work on features in parallel (branches) and merge them later
- Collaborate with others through a shared remote (GitHub, GitLab, etc.)

Git is **distributed**: every developer has a full copy of the project history on their own machine, not just a single shared server.

**Analogy:** Think of Git as a photo album for your project. Each *commit* is a snapshot photo. You can flip back to any photo, and you choose exactly which changes go into the next photo.

---

## 2. The Stages (Areas) in Git

Git has **four areas** that your changes move through:

| Area | Where it lives | What it holds |
|---|---|---|
| **Working Directory** | Your project folder | Files you are editing right now |
| **Staging Area (Index)** | Inside `.git/` | Changes you have marked to go into the next commit |
| **Local Repository** | Inside `.git/` | The committed history (snapshots) on your machine |
| **Remote Repository** | A server (GitHub, GitLab) | A shared copy of the repo |

### Diagram: How changes flow

```
 Working Directory        Staging Area         Local Repository        Remote Repository
  (your files)             (index)              (.git history)         (GitHub / GitLab)
        |                     |                       |                       |
        |    git add          |                       |                       |
        |-------------------->|                       |                       |
        |                     |     git commit        |                       |
        |                     |---------------------->|                       |
        |                     |                       |      git push         |
        |                     |                       |---------------------->|
        |                     |                       |                       |
        |                     |                       |      git fetch        |
        |                     |                       |<----------------------|
        |        git pull = git fetch + merge into your working directory     |
        |<--------------------------------------------------------------------|
        |                     |                       |                       |
        |  git restore --staged (unstage)             |                       |
        |<--------------------|                       |                       |
```

### The life cycle of a file

Every file in your project is in one of these states:

```
 Untracked  --git add-->  Staged  --git commit-->  Committed (Unmodified)
                             ^                            |
                             |                            | edit the file
                         git add                          v
                             +---------------------  Modified
```

| State | Meaning |
|---|---|
| **Untracked** | A new file Git does not know about yet |
| **Modified** | A tracked file that you changed but have not staged |
| **Staged** | Marked to be included in the next commit |
| **Committed** | Safely stored in the local repository |

---

## 3. How Git Works Behind the Scenes

- **Snapshots, not differences.** Each commit stores a snapshot of your whole project at that moment. Unchanged files are just linked to the previous version, so it stays efficient.
- **Everything is identified by a hash.** Each commit gets a unique ID (a SHA hash such as `a1b2c3d`). Git uses it to detect corruption and to refer to a commit.
- **Commits form a chain.** Every commit points to its parent commit, which creates the project history.
- **A branch is just a movable pointer** to a commit. `main` points at your latest commit on that branch.
- **`HEAD`** is a pointer to the branch (or commit) you are currently on.

### Diagram: Commit history

```
  C1 <---- C2 <---- C3 <---- C4        <- main
                      ^
                      |
                      +---- C5 <---- C6   <- feature
                                       ^
                                      HEAD (you are here)
```

### The hidden `.git` folder

When you create a repository, Git makes a hidden folder called `.git`. It contains the whole history, the staging area, branches and the repo's configuration. If you delete `.git`, the folder stops being a repository (your files stay, but the history is lost).

---

## 4. Global Configuration (First-Time Setup)

Before your first commit, tell Git who you are. This information is saved in every commit you make.

### Install and check

```bash
git --version
```

### Set your identity (global)

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### Other useful global settings

```bash
# Use "main" as the default branch name for new repos
git config --global init.defaultBranch main

# Choose your editor for commit messages (example: VS Code)
git config --global core.editor "code --wait"

# Colored output
git config --global color.ui auto
```

### View your configuration

```bash
git config --list              # all settings
git config --global --list     # only global settings
git config user.name           # one value
```

### The three configuration levels

| Level | Flag | Applies to | Stored in |
|---|---|---|---|
| **System** | `--system` | Every user on the machine | Git's install folder (e.g., `/etc/gitconfig` on Linux) |
| **Global** | `--global` | All repos of the current user | `~/.gitconfig` |
| **Local** | `--local` (default) | One repository only | `.git/config` inside the repo |

More specific levels override less specific ones: **local > global > system**.

```
   system  (all users)
      |   overridden by
      v
   global  (~/.gitconfig, your user)
      |   overridden by
      v
   local   (.git/config, this repo)
```

**Tip:** To use a different email for just one project, run `git config user.email "work@company.com"` (without `--global`) inside that repo.

---

## 5. Create a Local Repository (Step by Step)

### Step 1: Create a project folder

```bash
mkdir my-project
cd my-project
```

### Step 2: Initialize the repository

```bash
git init
```

This creates the hidden `.git` folder. Your folder is now a Git repository.

### Step 3: Create a file

```bash
echo "# My Project" > README.md
```

### Step 4: Check the status

```bash
git status
```

`README.md` shows as **untracked**.

### Step 5: Stage the file

```bash
git add README.md      # stage one file
git add .              # stage everything in the folder
```

Run `git status` again. The file is now **staged**.

### Step 6: Commit

```bash
git commit -m "Add README"
```

The snapshot is now saved in your **local repository**.

### Step 7: View the history

```bash
git log
git log --oneline
```

### Complete workflow at a glance

```
   mkdir my-project && cd my-project
                |
                v
            git init            -> creates .git (empty repository)
                |
                v
         edit / create files    -> Working Directory
                |
                v
            git add             -> Staging Area
                |
                v
           git commit           -> Local Repository
                |
                v
          (repeat the cycle)
```

---

## 6. Connect to a Remote Repository (GitHub, etc.)

1. Create an empty repository on GitHub (or GitLab).
2. Link it to your local repo and push:

```bash
git branch -M main
git remote add origin https://github.com/<your-username>/my-project.git
git push -u origin main
```

- `git remote add origin <url>` gives the remote a short name (`origin`).
- `git push -u origin main` uploads your commits and remembers the link, so later you can just run `git push`.

To copy an existing remote repo to your machine instead:

```bash
git clone https://github.com/<user>/<repo>.git
```

---

## 7. Everyday Commands Cheat Sheet

| Command | What it does |
|---|---|
| `git init` | Create a new local repository |
| `git status` | Show the state of your files |
| `git add <file>` / `git add .` | Stage changes |
| `git commit -m "message"` | Save staged changes as a commit |
| `git log --oneline` | Show commit history |
| `git diff` | Show unstaged changes |
| `git diff --staged` | Show staged changes |
| `git restore --staged <file>` | Unstage a file (keeps your edits) |
| `git restore <file>` | Discard your edits to a file (cannot be undone) |
| `git branch` | List branches |
| `git switch -c <name>` | Create and switch to a new branch |
| `git switch <name>` | Switch to an existing branch |
| `git merge <name>` | Merge a branch into the current one |
| `git remote -v` | Show configured remotes |
| `git push` | Upload local commits to the remote |
| `git pull` | Download and merge changes from the remote |
| `git clone <url>` | Copy a remote repo to your machine |

### Ignoring files with `.gitignore`

Create a file named `.gitignore` in the project root to tell Git which files to skip (secrets, build output, dependencies):

```
node_modules/
.env
*.log
```

### Writing good commit messages

- Keep the first line short (about 50 characters) and in the present tense: `Add login page`
- Explain what changed and why, not how
- Commit small, related changes together

---

## 8. Summary

- Git tracks your project in **four areas**: Working Directory → Staging Area → Local Repository → Remote Repository.
- `git add` moves changes to the staging area, `git commit` saves them locally, `git push` shares them.
- **Global config** (`git config --global`) stores your name and email once for all your repos; **local config** overrides it for a single repo.
- Create a local repo with `git init`, then repeat the cycle: **edit → add → commit**.

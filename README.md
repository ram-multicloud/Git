# Git Concepts in Diagrams

A visual companion to the Git guide. Every diagram is written in [Mermaid](https://mermaid.js.org), which renders automatically on GitHub, GitLab, VS Code (with a Mermaid extension), Obsidian, and most Markdown viewers.

## Contents

1. [Centralized vs Distributed Version Control](#1-centralized-vs-distributed-version-control)
2. [The Four Areas of Git](#2-the-four-areas-of-git)
3. [File Lifecycle](#3-file-lifecycle)
4. [Git Object Model](#4-git-object-model)
5. [Branching](#5-branching)
6. [Merge: Fast-Forward](#6-merge-fast-forward)
7. [Merge: Three-Way](#7-merge-three-way)
8. [Merge Conflict Resolution Flow](#8-merge-conflict-resolution-flow)
9. [Rebase](#9-rebase)
10. [Merge vs Rebase](#10-merge-vs-rebase)
11. [Cherry-Pick](#11-cherry-pick)
12. [Reset Modes](#12-reset-modes)
13. [Revert](#13-revert)
14. [Which Undo Command Should I Use?](#14-which-undo-command-should-i-use)
15. [Fetch, Pull, and Push](#15-fetch-pull-and-push)
16. [Stash](#16-stash)
17. [Tags and Releases](#17-tags-and-releases)
18. [Detached HEAD](#18-detached-head)
19. [Reflog Recovery](#19-reflog-recovery)
20. [Bisect](#20-bisect)
21. [Feature Branch Workflow](#21-feature-branch-workflow)
22. [Gitflow](#22-gitflow)
23. [GitHub Flow](#23-github-flow)
24. [Forking Workflow](#24-forking-workflow)
25. [Pull Request Lifecycle](#25-pull-request-lifecycle)
26. [Hooks](#26-hooks)
27. [Submodules](#27-submodules)
28. [Config Levels](#28-config-levels)

---

## 1. Centralized vs Distributed Version Control

In a **centralized** system, everyone depends on one server. In a **distributed** system like Git, everyone holds the full history.

```mermaid
flowchart TB
    subgraph CVCS["Centralized (SVN, Perforce)"]
        S["Central Server<br/>full history"]
        C1["Developer 1<br/>working files only"]
        C2["Developer 2<br/>working files only"]
        C3["Developer 3<br/>working files only"]
        C1 <--> S
        C2 <--> S
        C3 <--> S
    end
```

```mermaid
flowchart TB
    subgraph DVCS["Distributed (Git)"]
        R["Remote Repository<br/>full history"]
        D1["Developer 1<br/>full history copy"]
        D2["Developer 2<br/>full history copy"]
        D3["Developer 3<br/>full history copy"]
        D1 <--> R
        D2 <--> R
        D3 <--> R
        D1 <-.-> D2
    end
```

---

## 2. The Four Areas of Git

Changes move left to right as you stage, commit, and push.

```mermaid
flowchart LR
    WD["Working Directory<br/>files you edit"]
    SA["Staging Area<br/>next commit preview"]
    LR["Local Repository<br/>.git folder"]
    RR["Remote Repository<br/>GitHub / GitLab"]

    WD -->|"git add"| SA
    SA -->|"git commit"| LR
    LR -->|"git push"| RR
    RR -->|"git fetch"| LR
    RR -->|"git pull"| WD
    LR -->|"git checkout / switch"| WD
    SA -->|"git restore --staged"| WD
```

---

## 3. File Lifecycle

Every file in your project is always in one of these states.

```mermaid
stateDiagram-v2
    [*] --> Untracked: create new file
    Untracked --> Staged: git add
    Staged --> Unmodified: git commit
    Unmodified --> Modified: edit file
    Modified --> Staged: git add
    Staged --> Modified: git restore --staged
    Modified --> Unmodified: git restore
    Unmodified --> Untracked: git rm --cached
    Unmodified --> [*]: git rm
```

---

## 4. Git Object Model

Git stores four kinds of objects. A commit points to a tree (a folder snapshot), which points to blobs (file contents) and other trees.

```mermaid
flowchart TB
    C3["Commit 3<br/>message: Add search"]
    C2["Commit 2<br/>message: Add login"]
    C1["Commit 1<br/>message: Initial commit"]
    C3 -->|parent| C2
    C2 -->|parent| C1

    T3["Tree (root)"]
    C3 --> T3
    T3 --> B1["Blob: README.md"]
    T3 --> B2["Blob: app.py"]
    T3 --> T4["Tree: src/"]
    T4 --> B3["Blob: search.py"]
    T4 --> B4["Blob: login.py"]

    TAG["Tag: v1.0"]
    TAG --> C3
```

### Branches and HEAD are pointers

```mermaid
flowchart LR
    HEAD["HEAD"] --> main["branch: main"]
    main --> C3["commit C3"]
    feature["branch: feature"] --> C5["commit C5"]
    C3 --> C2["commit C2"]
    C5 --> C2
    C2 --> C1["commit C1"]
```

---

## 5. Branching

A branch is a lightweight pointer. Creating one costs almost nothing.

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature
    checkout feature
    commit id: "C"
    commit id: "D"
    checkout main
    commit id: "E"
```

Commands that produced this:

```bash
git switch -c feature     # branch from B
git commit                # C
git commit                # D
git switch main
git commit                # E
```

---

## 6. Merge: Fast-Forward

When `main` has no new commits, Git simply moves the pointer forward.

**Before**

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature
    checkout feature
    commit id: "C"
    commit id: "D"
    checkout main
```

**After `git merge feature`** (no merge commit is created; `main` now points to D)

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    commit id: "C"
    commit id: "D" tag: "main = feature"
```

---

## 7. Merge: Three-Way

When both branches have new commits, Git creates a **merge commit** with two parents.

**Before**

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature
    checkout feature
    commit id: "C"
    commit id: "D"
    checkout main
    commit id: "E"
```

**After `git merge feature`**

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature
    checkout feature
    commit id: "C"
    commit id: "D"
    checkout main
    commit id: "E"
    merge feature id: "M (merge commit)"
```

---

## 8. Merge Conflict Resolution Flow

```mermaid
flowchart TD
    A["git merge feature"] --> B{"Conflict?"}
    B -->|No| C["Merge completes automatically"]
    B -->|Yes| D["Git pauses and marks conflicts<br/>status shows UU files"]
    D --> E["Open each conflicted file"]
    E --> F["Edit to the final content<br/>remove the <<<<<<< ======= >>>>>>> markers"]
    F --> G["git add file"]
    G --> H{"More conflicted files?"}
    H -->|Yes| E
    H -->|No| I["git commit<br/>or git merge --continue"]
    I --> J["Merge complete"]
    D -.->|"change your mind"| K["git merge --abort"]
```

What a conflicted file looks like:

```mermaid
flowchart TB
    subgraph FILE["greeting.txt"]
        direction TB
        L1["<<<<<<< HEAD"]
        L2["Hello from main (your side)"]
        L3["======="]
        L4["Hello from feature (their side)"]
        L5[">>>>>>> feature"]
        L1 --- L2 --- L3 --- L4 --- L5
    end
```

---

## 9. Rebase

Rebase replays your commits on top of a new base, producing **new commits** (C' and D').

**Before `git rebase main` (run on feature)**

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature
    checkout feature
    commit id: "C"
    commit id: "D"
    checkout main
    commit id: "E"
    commit id: "F"
```

**After**

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    commit id: "E"
    commit id: "F"
    branch feature
    checkout feature
    commit id: "C-prime"
    commit id: "D-prime"
```

### Interactive rebase: squashing

```mermaid
flowchart LR
    subgraph BEFORE["Before: git rebase -i HEAD~3"]
        direction LR
        B1["Add search"] --> B2["wip"] --> B3["fix typo"]
    end
    subgraph AFTER["After: squash + fixup"]
        direction LR
        A1["Add search<br/>one clean commit"]
    end
    BEFORE ==> AFTER
```

---

## 10. Merge vs Rebase

```mermaid
flowchart TB
    subgraph M["Merge: preserves true history"]
        direction TB
        m1["Branches diverge and rejoin"]
        m2["Adds a merge commit"]
        m3["Original commits unchanged"]
        m4["Safe for shared branches"]
        m1 --> m2 --> m3 --> m4
    end
    subgraph R["Rebase: linear history"]
        direction TB
        r1["Commits replayed on new base"]
        r2["No merge commit"]
        r3["Commits get NEW hashes"]
        r4["Use only on private branches"]
        r1 --> r2 --> r3 --> r4
    end
```

---

## 11. Cherry-Pick

Copy one specific commit (E) onto another branch.

**Before**

```mermaid
gitGraph
    commit id: "A"
    branch feature
    checkout feature
    commit id: "D"
    commit id: "E"
    commit id: "F"
    checkout main
    commit id: "C"
```

**After `git cherry-pick E` on main**

```mermaid
gitGraph
    commit id: "A"
    branch feature
    checkout feature
    commit id: "D"
    commit id: "E"
    commit id: "F"
    checkout main
    commit id: "C"
    cherry-pick id: "E"
```

---

## 12. Reset Modes

Starting point: `A -> B -> C (HEAD)`. Running `git reset <mode> HEAD~1` moves the branch back to B. The modes differ in what happens to C's changes.

```mermaid
flowchart TB
    START["A --> B --> C (HEAD)<br/>git reset HEAD~1"]
    START --> SOFT["--soft"]
    START --> MIXED["--mixed (default)"]
    START --> HARD["--hard"]

    SOFT --> S1["Branch moves to B"]
    S1 --> S2["Changes stay STAGED"]
    S2 --> S3["Working files untouched"]

    MIXED --> M1["Branch moves to B"]
    M1 --> M2["Changes UNSTAGED"]
    M2 --> M3["Working files untouched"]

    HARD --> H1["Branch moves to B"]
    H1 --> H2["Staging cleared"]
    H2 --> H3["Working files overwritten<br/>CHANGES LOST"]
```

Where each mode leaves C's changes:

```mermaid
flowchart LR
    subgraph soft["--soft"]
        direction TB
        s1["Commit: removed"]
        s2["Staging: KEPT"]
        s3["Working dir: KEPT"]
    end
    subgraph mixed["--mixed"]
        direction TB
        x1["Commit: removed"]
        x2["Staging: cleared"]
        x3["Working dir: KEPT"]
    end
    subgraph hard["--hard"]
        direction TB
        h1["Commit: removed"]
        h2["Staging: cleared"]
        h3["Working dir: DISCARDED"]
    end
```

---

## 13. Revert

Revert adds a new commit that undoes an old one. History is preserved, so it is safe for shared branches.

**Before**

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    commit id: "C (bad)"
```

**After `git revert C`**

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    commit id: "C (bad)"
    commit id: "C-revert" tag: "undoes C"
```

---

## 14. Which Undo Command Should I Use?

```mermaid
flowchart TD
    START["I want to undo something"] --> Q1{"Is it committed?"}

    Q1 -->|"No"| Q2{"Is it staged?"}
    Q2 -->|"Yes"| A1["git restore --staged file"]
    Q2 -->|"No, just edited"| A2["git restore file"]
    Q2 -->|"New untracked file"| A3["git clean -n then git clean -f"]

    Q1 -->|"Yes"| Q3{"Is it pushed and shared?"}
    Q3 -->|"Yes"| A4["git revert commit"]
    Q3 -->|"No, local only"| Q4{"Keep the changes?"}
    Q4 -->|"Only fix message or add a file"| A5["git commit --amend"]
    Q4 -->|"Yes, keep staged"| A6["git reset --soft HEAD~1"]
    Q4 -->|"Yes, keep unstaged"| A7["git reset HEAD~1"]
    Q4 -->|"No, discard"| A8["git reset --hard HEAD~1<br/>DESTRUCTIVE"]
```

---

## 15. Fetch, Pull, and Push

```mermaid
sequenceDiagram
    participant WD as Working Directory
    participant LR as Local Repository
    participant RR as Remote (origin)

    Note over WD,RR: Sharing your work
    WD->>LR: git add + git commit
    LR->>RR: git push

    Note over WD,RR: Getting others' work (two steps)
    RR->>LR: git fetch (updates origin/main only)
    LR->>WD: git merge origin/main

    Note over WD,RR: Getting others' work (one step)
    RR->>LR: git pull = fetch
    LR->>WD: then merge (or rebase)
```

### Local branch vs remote-tracking branch

```mermaid
flowchart LR
    subgraph LOCAL["Your Machine"]
        main["main<br/>local branch"]
        om["origin/main<br/>remote-tracking<br/>(your last known copy)"]
    end
    subgraph REMOTE["GitHub"]
        rm["main<br/>actual remote branch"]
    end
    main -. "tracks" .-> om
    om <-->|"fetch / push"| rm
```

---

## 16. Stash

Shelve unfinished work, switch tasks, then bring it back.

```mermaid
flowchart TD
    A["Working on feature<br/>uncommitted edits"] --> B["Urgent bug reported!"]
    B --> C["git stash push -m 'wip'"]
    C --> D["Working directory is clean"]
    D --> E["git switch main<br/>fix the bug and commit"]
    E --> F["git switch feature"]
    F --> G["git stash pop"]
    G --> H["Edits restored<br/>continue working"]
```

```mermaid
flowchart LR
    WD["Working Directory<br/>+ Staging Area"] -->|"git stash"| ST[("Stash Stack<br/>stash@{0}<br/>stash@{1}<br/>stash@{2}")]
    ST -->|"git stash pop<br/>(removes from stack)"| WD
    ST -->|"git stash apply<br/>(keeps in stack)"| WD
```

---

## 17. Tags and Releases

```mermaid
gitGraph
    commit id: "Initial"
    commit id: "Add login" tag: "v0.1.0"
    commit id: "Add search"
    commit id: "Fix bug" tag: "v0.1.1"
    commit id: "Add payments"
    commit id: "Stable" tag: "v1.0.0"
```

Semantic versioning:

```mermaid
flowchart LR
    V["v 2 . 4 . 1"] --> MAJ["MAJOR = 2<br/>breaking changes"]
    V --> MIN["MINOR = 4<br/>new features, compatible"]
    V --> PAT["PATCH = 1<br/>bug fixes"]
```

---

## 18. Detached HEAD

Normally HEAD points to a branch. After checking out a commit directly, HEAD points straight at that commit.

```mermaid
flowchart TB
    subgraph NORMAL["Normal state"]
        direction LR
        H1["HEAD"] --> B1["main"] --> C1["commit C"]
    end
    subgraph DETACHED["Detached HEAD (git checkout a1b2c3d)"]
        direction LR
        H2["HEAD"] --> C2["commit B"]
        B2["main"] --> C3["commit C"]
    end
    NORMAL ==> DETACHED
```

```mermaid
flowchart TD
    D["Detached HEAD"] --> Q{"Made new commits<br/>you want to keep?"}
    Q -->|"Yes"| K["git switch -c new-branch"]
    Q -->|"No"| L["git switch main"]
```

---

## 19. Reflog Recovery

```mermaid
flowchart TD
    A["Commits: A, B, C"] --> B["git reset --hard HEAD~2<br/>B and C look lost"]
    B --> C["git reflog<br/>shows every HEAD position"]
    C --> D["Find the hash of C"]
    D --> E["git reset --hard hash<br/>or git switch -c rescue hash"]
    E --> F["Commits recovered"]
```

---

## 20. Bisect

Binary search through history to find the commit that introduced a bug.

```mermaid
flowchart TD
    S["git bisect start<br/>mark bad (now) and good (v1.0)"] --> M1["Git checks out the middle commit"]
    M1 --> T{"Test: is the bug present?"}
    T -->|"Yes: git bisect bad"| L["Search the older half"]
    T -->|"No: git bisect good"| R["Search the newer half"]
    L --> N{"One commit left?"}
    R --> N
    N -->|"No"| M1
    N -->|"Yes"| F["First bad commit found"]
    F --> X["git bisect reset"]
```

```mermaid
gitGraph
    commit id: "1 good" tag: "v1.0"
    commit id: "2 good"
    commit id: "3 good"
    commit id: "4 good"
    commit id: "5 BAD (culprit)"
    commit id: "6 bad"
    commit id: "7 bad"
    commit id: "8 bad" tag: "HEAD"
```

---

## 21. Feature Branch Workflow

```mermaid
flowchart TD
    A["git switch main<br/>git pull"] --> B["git switch -c feature/xyz"]
    B --> C["Edit, add, commit<br/>(repeat)"]
    C --> D["git push -u origin feature/xyz"]
    D --> E["Open Pull Request"]
    E --> F{"Review approved<br/>and checks pass?"}
    F -->|"No"| G["Push more commits"]
    G --> E
    F -->|"Yes"| H["Merge into main"]
    H --> I["Delete feature branch<br/>git pull on main"]
```

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature/login
    checkout feature/login
    commit id: "login form"
    commit id: "validation"
    checkout main
    branch feature/search
    checkout feature/search
    commit id: "search box"
    checkout main
    merge feature/login
    merge feature/search
    commit id: "release prep"
```

---

## 22. Gitflow

Long-lived `main` and `develop` branches, with feature, release, and hotfix branches around them.

```mermaid
gitGraph
    commit id: "init"
    branch develop
    checkout develop
    commit id: "dev setup"
    branch featureA
    checkout featureA
    commit id: "feature A work 1"
    commit id: "feature A work 2"
    checkout develop
    merge featureA
    branch release
    checkout release
    commit id: "release fixes"
    checkout main
    merge release tag: "v1.0.0"
    branch hotfix
    checkout hotfix
    commit id: "urgent patch"
    checkout main
    merge hotfix tag: "v1.0.1"
    checkout develop
    merge release
    merge hotfix
```

| Branch | Purpose | Branches from | Merges into |
|--------|---------|---------------|-------------|
| `main` | Production code | n/a | n/a |
| `develop` | Integration | `main` | `release` |
| `feature/*` | New features | `develop` | `develop` |
| `release/*` | Release prep | `develop` | `main` and `develop` |
| `hotfix/*` | Urgent fixes | `main` | `main` and `develop` |

---

## 23. GitHub Flow

A simpler workflow: `main` is always deployable.

```mermaid
flowchart LR
    A["Branch from main"] --> B["Commit changes"]
    B --> C["Open pull request"]
    C --> D["Discuss and review"]
    D --> E["Run tests on branch"]
    E --> F["Merge to main"]
    F --> G["Deploy"]
```

---

## 24. Forking Workflow

Used in open source, where contributors do not have write access to the original repository.

```mermaid
flowchart TB
    UP["upstream<br/>original repository<br/>(owner's GitHub)"]
    FORK["origin<br/>your fork<br/>(your GitHub)"]
    LOCAL["Local clone<br/>(your computer)"]

    UP -->|"1. Fork on GitHub"| FORK
    FORK -->|"2. git clone"| LOCAL
    LOCAL -->|"3. commit on a branch"| LOCAL
    LOCAL -->|"4. git push origin"| FORK
    FORK -->|"5. Open Pull Request"| UP
    UP -.->|"6. git fetch upstream<br/>keep your fork in sync"| LOCAL
```

---

## 25. Pull Request Lifecycle

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant GH as GitHub
    actor Rev as Reviewer
    participant CI as CI Pipeline

    Dev->>GH: git push feature branch
    Dev->>GH: Open pull request
    GH->>CI: Trigger tests and checks
    CI-->>GH: Report pass or fail
    GH->>Rev: Request review
    Rev->>GH: Comment / request changes
    Dev->>GH: Push fixes
    GH->>CI: Re-run checks
    CI-->>GH: Checks pass
    Rev->>GH: Approve
    Dev->>GH: Merge pull request
    GH-->>Dev: Branch merged, delete branch
```

---

## 26. Hooks

Hooks are scripts that run automatically at set points.

```mermaid
flowchart LR
    A["git commit"] --> B["pre-commit<br/>lint, tests"]
    B -->|"exit 0"| C["commit-msg<br/>validate message"]
    B -->|"exit 1"| X1["Commit blocked"]
    C -->|"exit 0"| D["Commit created"]
    C -->|"exit 1"| X2["Commit blocked"]
    D --> E["post-commit<br/>notify"]
    E --> F["git push"]
    F --> G["pre-push<br/>run test suite"]
    G -->|"exit 0"| H["Push to remote"]
    G -->|"exit 1"| X3["Push blocked"]
```

---

## 27. Submodules

A submodule embeds another repository at a specific commit.

```mermaid
flowchart TB
    MAIN["Main repository<br/>my-app"]
    MAIN --> SRC["src/"]
    MAIN --> LIBS["libs/awesome-lib<br/>(submodule)"]
    MAIN --> GM[".gitmodules<br/>records URL and path"]
    LIBS -. "pinned to commit a1b2c3d" .-> EXT["External repository<br/>awesome-lib on GitHub"]
```

---

## 28. Config Levels

Settings are read from three files; the most specific wins.

```mermaid
flowchart TB
    SYS["System<br/>/etc/gitconfig<br/>--system<br/>all users"]
    GLO["Global<br/>~/.gitconfig<br/>--global<br/>your user"]
    LOC["Local<br/>.git/config<br/>--local<br/>this repository"]
    SYS -->|"overridden by"| GLO
    GLO -->|"overridden by"| LOC
```

---

## Quick Visual Summary

```mermaid
flowchart TB
    subgraph DAILY["Daily loop"]
        direction LR
        P["pull"] --> E["edit"] --> AD["add"] --> CO["commit"] --> PU["push"]
    end
    subgraph BR["Branch loop"]
        direction LR
        NB["switch -c"] --> W["work + commit"] --> MG["merge / PR"] --> DB["delete branch"]
    end
    subgraph FIX["Rescue tools"]
        direction LR
        RS["restore"] --- RV["revert"] --- RF["reflog"]
    end
    DAILY --> BR --> FIX
```

*End of diagrams.*

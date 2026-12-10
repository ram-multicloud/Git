# Git Cherry-Pick: A Practical Guide

All commands and outputs in this guide were run in a real Git repository, so the hashes and messages you see are genuine output (your hashes will differ).

---

## 1. What is cherry-pick?

`git cherry-pick <commit>` **copies the changes introduced by one commit** and applies them as a **new commit** on your current branch.

- It does **not** move or merge the branch.
- It does **not** bring along the other commits around it.
- The new commit has the **same changes and message** but a **different hash** (different parent, so different commit).

```
git cherry-pick  =  "take just this one commit from somewhere else and replay it here"
```

### Cherry-pick vs merge vs rebase

| | Brings | History result |
|---|---|---|
| `merge` | **All** commits of another branch | Merge commit joins both histories |
| `rebase` | **All** your commits, replayed on a new base | Linear, commits rewritten |
| `cherry-pick` | **Only the commits you name** | New copy of each picked commit |

---

## 2. When to use it

- **Hotfix**: a bug fix was made on `feature`, and you need *only that fix* on `main` right now.
- **Backporting**: apply a fix from `main` to a release branch (`release/1.x`).
- **Wrong branch**: you committed on the wrong branch; copy it to the right one.
- **Salvage**: pull one good commit out of an abandoned branch.

**Avoid it** when you actually want the whole branch (use merge) or when you will later merge both branches (the same change then exists as two different commits, which can cause confusing conflicts or duplicate-looking history).

---

## 3. Example setup

We build this history. `main` has commits A and B. A `feature` branch adds C, D, E:

```
main      A --- B
                 \
feature           C --- D --- E
                  |     |     |
                login  bugfix dark
                (WIP)   fix   mode
```

| Commit | Message | Wanted on `main`? |
|---|---|---|
| A | Initial commit | already there |
| B | Add app.txt | already there |
| C | Add login feature (WIP) | No, unfinished |
| D | Fix null pointer bug | **Yes, urgent fix** |
| E | Add dark mode | Later |

**Goal:** get only **D** onto `main`, without C (unfinished) or E.

### Create the repo yourself (copy/paste)

```bash
mkdir cp-demo && cd cp-demo
git init -b main

echo "# My App" > README.md
git add . && git commit -m "A: Initial commit"
echo "line 1" > app.txt
git add . && git commit -m "B: Add app.txt"

git checkout -b feature
echo "login feature" > login.txt
git add . && git commit -m "C: Add login feature (WIP)"
echo "bugfix: null check" > bugfix.txt
git add . && git commit -m "D: Fix null pointer bug"
echo "dark mode" > theme.txt
git add . && git commit -m "E: Add dark mode"
```

---

## 4. Step by step: cherry-pick one commit

### Step 1: Go to the branch that should RECEIVE the commit

```bash
git checkout main
```

> Cherry-pick always applies onto the branch you are **currently on**.

### Step 2: Find the commit hash you want

```bash
git log feature --oneline
```

```
05111a3 E: Add dark mode
64c5292 D: Fix null pointer bug
95c82b1 C: Add login feature (WIP)
b409ce4 B: Add app.txt
f4411f2 A: Initial commit
```

The fix **D** is `64c5292`.

### Step 3: Cherry-pick it

```bash
git cherry-pick 64c5292
```

Real output:

```
[main 701bb1e] D: Fix null pointer bug
 Date: Tue Dec 1 10:00:00 2026 +0530
 1 file changed, 1 insertion(+)
 create mode 100644 bugfix.txt
```

Git created a **new commit `701bb1e`** on `main`.

### Step 4: Verify

```bash
git log --oneline --graph --all
```

Real output:

```
* 05111a3 E: Add dark mode
* 64c5292 D: Fix null pointer bug
* 95c82b1 C: Add login feature (WIP)
| * 701bb1e D: Fix null pointer bug      <-- the copy, on main
|/
* b409ce4 B: Add app.txt
* f4411f2 A: Initial commit
```

```bash
ls
```

```
README.md  app.txt  bugfix.txt
```

`bugfix.txt` is on `main`, but `login.txt` (C) and `theme.txt` (E) are **not**. 

### Diagram: before and after

**Before**

```
main      A --- B                       (HEAD)
                 \
feature           C --- D --- E
```

**After `git cherry-pick D` (on main)**

```
main      A --- B --- D'                (HEAD)     D' = copy of D, new hash 701bb1e
                 \
feature           C --- D --- E                    D  = original, hash 64c5292
```

`D` and `D'` have the same change and message but are **two separate commits**:

```bash
git log --format='%h %s' --all | grep "D: Fix"
```

```
701bb1e D: Fix null pointer bug
64c5292 D: Fix null pointer bug
```

### The same flow as a Mermaid diagram

```mermaid
gitGraph
   commit id: "A"
   commit id: "B"
   branch feature
   checkout feature
   commit id: "C (WIP)"
   commit id: "D (bugfix)"
   commit id: "E (dark mode)"
   checkout main
   cherry-pick id: "D (bugfix)"
```

---

## 5. Useful options

### `-x`: record where it came from (recommended for shared branches)

```bash
git cherry-pick -x 05111a3
git log -1 --format=%B
```

Real output:

```
E: Add dark mode

(cherry picked from commit 05111a3d55d4337fdd0bf933892e5eea3a196e8b)
```

The extra line makes it easy to trace the copy back to its original.

### `-n` / `--no-commit`: apply changes but do not commit

Useful to combine several picks into one commit, or to tweak before committing.

```bash
git cherry-pick -n <hash>
git status --short
```

```
A  c.txt
```

The change is staged, but no commit was created. Commit it yourself with `git commit`.

### `-e` / `--edit`: edit the commit message while picking

```bash
git cherry-pick -e <hash>
```

### Pick several commits

Specific commits (applied in the order you list them):

```bash
git cherry-pick <hashX> <hashY> <hashZ>
```

A **range** (`A..B` excludes A, includes B):

```bash
git cherry-pick feature~2^..feature      # inclusive of the commit at feature~2
```

Real run: with `feature` = C, D, E, F on top of A, this picked D, E, F:

```
* bda7810 (HEAD -> main) F
* c7263ef E
* 7f1c06f D
| * ac61752 (feature) F
| * d66dbb6 E
| * 03d9292 D
| * 0c37d40 C
|/
* 82961ef A
```

> Tip: `A..B` does **not** include `A`. To include `A`, write `A^..B`.

### Pick a merge commit

Merge commits have two parents, so tell Git which side to keep:

```bash
git cherry-pick -m 1 <merge-commit-hash>
```

`-m 1` means "treat parent 1 (the branch you merged *into*) as the mainline".

---

## 6. Handling conflicts

Conflicts happen when `main` and the picked commit changed the same lines.

### Example

```
main      A --- M          M: timeout = 60
            \
hotfix       H             H: timeout = 30
```

```bash
git checkout main
git cherry-pick hotfix
```

Real output:

```
Auto-merging config.txt
CONFLICT (content): Merge conflict in config.txt
error: could not apply 536588b... H: Raise timeout to 30
hint: After resolving the conflicts, mark them with
hint: "git add/rm <pathspec>", then run
hint: "git cherry-pick --continue".
hint: You can instead skip this commit with "git cherry-pick --skip".
hint: To abort and get back to the state before "git cherry-pick",
hint: run "git cherry-pick --abort".
```

### Step 1: See what is conflicted

```bash
git status --short
```

```
UU config.txt
```

### Step 2: Open the file and resolve the markers

```
<<<<<<< HEAD
timeout = 60
=======
timeout = 30
>>>>>>> 536588b (H: Raise timeout to 30)
retries = 3
```

- Above `=======` is **your current branch** (`HEAD`, i.e. `main`).
- Below it is **the commit being picked**.

Edit the file to the final result you want and delete the marker lines:

```
timeout = 45
retries = 3
```

### Step 3: Mark as resolved and continue

```bash
git add config.txt
git cherry-pick --continue
```

Real output:

```
[main e8d7525] H: Raise timeout to 30
 Date: Tue Dec 1 10:00:00 2026 +0530
 1 file changed, 1 insertion(+), 1 deletion(-)
```

Result:

```
* 536588b (hotfix) H: Raise timeout to 30
| * e8d7525 (HEAD -> main) H: Raise timeout to 30
| * c7f44e2 M: Raise timeout to 60
|/
* cae0db0 A: Add config
```

### Escape hatches

| Situation | Command |
|---|---|
| Give up, go back to how things were | `git cherry-pick --abort` |
| Skip this commit, continue with the rest (in multi-pick) | `git cherry-pick --skip` |
| Finish after fixing conflicts | `git add <files>` then `git cherry-pick --continue` |

### Flow of a conflicted cherry-pick

```mermaid
flowchart TD
    A[git cherry-pick hash] --> B{Conflict?}
    B -- No --> C[New commit created on current branch]
    B -- Yes --> D[Edit files, remove conflict markers]
    D --> E[git add files]
    E --> F[git cherry-pick --continue]
    F --> C
    B -- Yes, want to quit --> G[git cherry-pick --abort]
    G --> H[Back to the state before]
```

---

## 7. Undoing a cherry-pick

Made a mistake **after** the commit was created?

```bash
git reset --hard HEAD~1      # local only, not pushed yet
```

Already pushed and shared? Do not rewrite history; create a reverting commit instead:

```bash
git revert <cherry-picked-commit-hash>
```

---

## 8. Quick cheat sheet

```bash
git checkout <target-branch>          # 1. go where the commit should land
git log <source-branch> --oneline     # 2. find the hash
git cherry-pick <hash>                # 3. copy it here
git cherry-pick -x <hash>             #    ...and note the origin in the message
git cherry-pick <h1> <h2> <h3>        #    several specific commits
git cherry-pick A^..B                 #    a range, A and B included
git cherry-pick -n <hash>             #    apply but do not commit
git cherry-pick -m 1 <merge-hash>     #    pick a merge commit
git cherry-pick --continue            #    after resolving conflicts
git cherry-pick --abort               #    cancel
```

## 9. Best practices

1. **Use `-x`** on shared or release branches so the origin is traceable.
2. **Pick in order**: when picking several commits that depend on each other, apply the oldest first.
3. **Prefer merge/rebase** if you need most of a branch; cherry-pick is for *selective* changes.
4. **Do not cherry-pick then merge the same branch later without care**: the same change exists twice under different hashes. Git usually handles identical changes cleanly, but be ready for conflicts if the code diverged.
5. **Run your tests** after picking: a commit can depend on earlier commits you did not bring along.

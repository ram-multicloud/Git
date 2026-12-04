# Git: Fast-Forward, Merge, Rebase and Cherry-Pick

**How to read the diagrams:** each letter is a commit, time moves left to right, and a branch name points to its latest commit.

## Practice setup

Each example starts from a fresh practice repository. Run these lines first, in an empty folder outside any real project (Git 2.28 or newer).

```bash
mkdir git-demo && cd git-demo
git init -b main
echo "A" > a.txt && git add . && git commit -m "A"
echo "B" > b.txt && git add . && git commit -m "B"
```

For the next example, go back with `cd ..` and use a new folder name.

---

## 1. Fast-Forward Merge

This happens when `main` has **no new commits** since the feature branch was created. Git only moves the `main` pointer forward. No new commit is made.

**Before**

```text
A---B               <- main
     \
      C---D         <- feature
```

**After `git merge feature`**

```text
A---B---C---D       <- main, feature
```

**Example**

```bash
git switch -c feature
echo "C" > c.txt && git add . && git commit -m "C"
echo "D" > d.txt && git add . && git commit -m "D"

git switch main
git merge feature            # output says "Fast-forward"
git log --oneline --graph
```

**Options**

```bash
git merge --ff-only feature  # merge only if fast-forward is possible, else fail
git merge --no-ff feature    # always create a merge commit
```

With `--no-ff`, the history still shows that a branch existed:

```text
A---B-----------M   <- main
     \         /
      C-------D     <- feature
```

---

## 2. Git Merge (Three-Way Merge)

When **both branches have new commits**, Git combines them and creates a **merge commit** (`M`) with two parents.

**Before**

```text
A---B---E           <- main
     \
      C---D         <- feature
```

**After `git merge feature` (on main)**

```text
A---B---E-------M   <- main
     \         /
      C-------D     <- feature
```

**Example**

```bash
git switch -c feature
echo "C" > c.txt && git add . && git commit -m "C"
echo "D" > d.txt && git add . && git commit -m "D"

git switch main
echo "E" > e.txt && git add . && git commit -m "E"

git merge feature -m "M: merge feature"
git log --oneline --graph --all
```

**Squash merge** puts all the feature changes into one ordinary commit:

```bash
git merge --squash feature   # stages the changes, does not commit
git commit -m "Add feature"
```

- **Good:** keeps the true history and does not rewrite commits.
- **Bad:** many merge commits can make the log hard to read.

---

## 3. Git Rebase

Rebase **replays your commits on top of another branch**. The result is a straight line. The replayed commits are new ones with new hashes (`C'`, `D'`).

**Before**

```text
A---B---E           <- main
     \
      C---D         <- feature
```

**After `git rebase main` (on feature)**

```text
A---B---E           <- main
         \
          C'---D'   <- feature
```

**Example**

```bash
git switch -c feature
echo "C" > c.txt && git add . && git commit -m "C"
echo "D" > d.txt && git add . && git commit -m "D"

git switch main
echo "E" > e.txt && git add . && git commit -m "E"

git switch feature
git rebase main              # replay C and D on top of E

git switch main
git merge feature            # now a fast-forward
git log --oneline --graph
```

**Interactive rebase** lets you clean up commits before sharing them:

```bash
git rebase -i HEAD~2         # edit the last 2 commits
```

| Action   | Meaning                                            |
|----------|----------------------------------------------------|
| `pick`   | keep the commit                                    |
| `reword` | change the message                                 |
| `edit`   | stop to change the commit                          |
| `squash` | combine with the previous commit, keep messages    |
| `fixup`  | combine with the previous commit, drop its message |
| `drop`   | remove the commit                                  |

> **Golden rule:** avoid rebasing commits that other people are already using. It rewrites history.

If you rebase a branch you had already pushed, and you are the only one using it:

```bash
git push --force-with-lease
```

---

## 4. Git Cherry-Pick

Cherry-pick **copies the change from a chosen commit** onto your current branch. You get a new commit, and the original stays where it is.

**Before**

```text
A---B               <- main
     \
      C---D---E     <- feature
```

**After `git cherry-pick <hash of D>` (on main)**

```text
A---B---D'          <- main
     \
      C---D---E     <- feature
```

**Example**

```bash
git switch -c feature
echo "C" > c.txt && git add . && git commit -m "C"
echo "D" > d.txt && git add . && git commit -m "D: bug fix"
echo "E" > e.txt && git add . && git commit -m "E"

git log --oneline            # note the hash of D
git switch main
git cherry-pick feature~1    # feature~1 is D; you can also use its hash
git log --oneline
```

**Options**

```bash
git cherry-pick <h1> <h2>          # several commits
git cherry-pick <older>^..<newer>  # a range, including <older>
git cherry-pick -x <hash>          # record the original hash in the message
git cherry-pick -n <hash>          # apply the changes without committing
```

**Typical use:** moving one bug fix to a release branch without the rest of the feature.

---

## 5. Handling Conflicts

A conflict happens when Git cannot combine changes by itself, for example when two branches edit the same line.

```text
<<<<<<< HEAD
version on the current side
=======
version being applied
>>>>>>> feature
```

1. Run `git status` to find the conflicted files.
2. Edit each file and remove the markers.
3. Run `git add <file>`.
4. Continue or cancel:

| Operation   | Continue                     | Cancel                    |
|-------------|------------------------------|---------------------------|
| Merge       | `git merge --continue`       | `git merge --abort`       |
| Rebase      | `git rebase --continue`      | `git rebase --abort`      |
| Cherry-pick | `git cherry-pick --continue` | `git cherry-pick --abort` |

During a rebase, `HEAD` is the branch you are rebasing **onto**, and the other side is your own commit.

---

## 6. Quick Comparison

| Command      | What it does                  | New commits?         | Rewrites history? | Use when                         |
|--------------|-------------------------------|----------------------|-------------------|----------------------------------|
| Fast-forward | Moves the branch pointer      | No                   | No                | Target branch has not moved      |
| Merge        | Joins two branches            | One merge commit     | No                | Combining shared branches        |
| Rebase       | Replays commits on a new base | Yes, copies          | Yes               | Tidying your own branch          |
| Cherry-pick  | Copies selected commits       | Yes, copies          | No                | You need only specific commits   |

The "Merge" row refers to a three-way merge.

## Undo tip

`git reflog` shows where `HEAD` has been, so you can recover after a mistake:

```bash
git reflog
git reset --hard HEAD@{1}    # pick the right entry from reflog first
```

`reset --hard` discards uncommitted changes, so commit or stash them before running it.

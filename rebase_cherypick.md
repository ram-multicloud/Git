# Rebase a Public Repo into an Organization Repo

## Terms

| Name | Meaning |
|---|---|
| `upstream` | The original public repo |
| `origin` | Your organization's repo |

Replace `PUBLIC_OWNER`, `ORG_NAME` and `REPO` with your own values. The examples use `main`; use the repo's default branch if it is different.

## 1. First-time setup

Skip to step 2 if your org repo already contains the public code.

Create an **empty** repo in your organization (no README, license or .gitignore), then run:

```bash
git clone --bare https://github.com/PUBLIC_OWNER/REPO.git
cd REPO.git
git push https://github.com/ORG_NAME/REPO.git --all
git push https://github.com/ORG_NAME/REPO.git --tags
cd ..
```

If the project uses Git LFS, the LFS files must be copied separately.

> A GitHub fork also works, but a fork of a public repo cannot be made private. Use the steps above if the org repo must be private.

## 2. Clone the org repo and add the public remote

```bash
git clone https://github.com/ORG_NAME/REPO.git
cd REPO
git remote add upstream https://github.com/PUBLIC_OWNER/REPO.git
git remote -v
```

## 3. Rebase onto the public repo

Commit or stash your local changes first.

```bash
git fetch origin
git fetch upstream
git switch main
git pull --ff-only origin main

# Keep a backup
git branch backup-main

# Replay org commits on top of the public commits
git rebase upstream/main
```

If your org branch contains merge commits you want to keep, use `git rebase --rebase-merges upstream/main`.

## 4. Resolve conflicts

When Git stops on a conflict:

```bash
git status                # list conflicted files
# edit the files and remove <<<<<<< ======= >>>>>>> markers
git add <file>
git rebase --continue
```

Other options:

```bash
git rebase --skip         # drop the current commit
git rebase --abort        # cancel and return to the previous state
```

During a rebase, `ours` means the public (upstream) side and `theirs` means your org commit.

## 5. Push to the org repo

Test the code, then push:

```bash
git push --force-with-lease origin main
```

Rebase rewrites history, so a force push is needed if org commits were replayed. `--force-with-lease` refuses to overwrite remote changes you have not fetched. Avoid plain `--force`.

If branch protection blocks the push, ask a repo admin, or use the pull request method below.

## 6. Tell your team

Teammates with an old copy of `main` should save any local work, then run:

```bash
git fetch origin
git switch main
git reset --hard origin/main   # discards local commits and changes on main
```

## Alternative: merge through a pull request

For a shared `main` branch, merging is often safer because it does not rewrite history:

```bash
git fetch upstream
git switch -c sync-upstream origin/main
git merge upstream/main
git push -u origin sync-upstream
```

Open a pull request from `sync-upstream` to `main`, and merge it with a **merge commit** (not squash or rebase).

## Special case: no shared history

If the org repo was created by copying files rather than Git history, you can replay all its commits onto the public repo:

```bash
git fetch upstream
git switch main
git branch backup-main
git rebase --onto upstream/main --root
```

Expect many conflicts, especially on the first commit.

## Cherry-pick

`git cherry-pick` copies the changes from a specific commit onto your current branch as a **new commit** with a new hash. The original commit stays where it is.

Use it when you want only some commits, such as one bug fix from the public repo, instead of all of them.

```text
Before:
upstream/main:  A---B---C---D
main (org):     A---X

After "git cherry-pick C":
upstream/main:  A---B---C---D
main (org):     A---X---C'
```

`C'` has the change made in `C`, but not the changes made in `B` or `D`.

### Example 1: one bug fix from the public repo

```bash
git fetch upstream
git log --oneline upstream/main      # find the commit hash

git switch main
git pull --ff-only origin main
git switch -c hotfix-login

git cherry-pick -x a1b2c3d           # replace with your hash
git push -u origin hotfix-login      # then open a pull request
```

`-x` adds the original commit hash to the new commit message, so you can trace it later.

### Example 2: several commits

```bash
git cherry-pick a1b2c3d e4f5a6b      # list the oldest first
```

### Example 3: a range of commits

```bash
git cherry-pick a1b2c3d..e4f5a6b     # excludes a1b2c3d
git cherry-pick a1b2c3d^..e4f5a6b    # includes a1b2c3d
```

### Example 4: apply changes without committing

```bash
git cherry-pick -n a1b2c3d
git status                           # review or edit
git commit -m "Apply login fix from upstream"
```

### Example 5: a merge commit

```bash
git cherry-pick -m 1 <merge-commit-hash>
```

`-m 1` takes the changes relative to the first parent, usually the branch that was merged into.

### Conflicts

```bash
git status
# edit the conflicted files
git add <file>
git cherry-pick --continue

git cherry-pick --skip               # skip this commit
git cherry-pick --abort              # cancel everything
```

Here `ours` means your current branch and `theirs` means the commit being picked.

### Rebase, merge or cherry-pick?

| Command | What it does | Use when |
|---|---|---|
| `rebase` | Replays your commits on a new base | You want a straight history |
| `merge` | Joins two histories | The branch is shared |
| `cherry-pick` | Copies selected commits | You need only specific changes |

## Undo a bad rebase

```bash
git switch main
git reset --hard backup-main
# only if you already pushed:
git push --force-with-lease origin main
```

# Git Undo Guide: restore, reset and removing remote commits

## 1. The four places your changes live

```mermaid
flowchart LR
    W[Working tree] -- git add --> S[Staging area]
    S -- git commit --> L[Local repository]
    L -- git push --> R[Remote repository]
```

## 2. Moving back one stage at a time

```mermaid
flowchart RL
    R[Remote] -- "revert + push (safe)<br/>reset + force push (rewrites)" --> L[Local commit]
    L -- "git reset --soft HEAD~1" --> S[Staged]
    S -- "git restore --staged file" --> W[Modified]
    W -- "git restore file" --> C[Clean: change gone]
```

Plain text version:

```
 CLEAN  <───────────  MODIFIED  <───────────  STAGED  <───────────  COMMITTED
          restore                 restore                reset
          <file>                  --staged <file>        --soft HEAD~1
```

## 3. git restore (works on files)

| Command | What it does |
|---|---|
| `git restore app.js` | Discards unstaged edits, using the staged version |
| `git restore --staged app.js` | Unstages the file and keeps your edits |
| `git restore --staged --worktree app.js` | Discards both staged and unstaged edits |
| `git restore --source=HEAD~2 app.js` | Brings back the file as it was 2 commits ago |

**Warning:** discarded uncommitted edits usually cannot be recovered.

## 4. git reset (moves the branch pointer)

Starting history:

```
A --- B --- C   <- main, HEAD
```

After `git reset HEAD~1`:

```
A --- B         <- main, HEAD
        \
         C      (no longer on the branch, still findable in reflog)
```

| Mode | Commit C | Staging area | Working tree | C's changes end up |
|---|---|---|---|---|
| `--soft` | Removed from branch | Kept | Kept | Staged |
| `--mixed` (default) | Removed from branch | Reset | Kept | Modified, not staged |
| `--hard` | Removed from branch | Reset | Reset | Gone from your files |

`--hard` also destroys any other uncommitted changes to tracked files.

`git reset app.js` (with a file name) only unstages that file.

## 5. Removing a commit from the remote

```mermaid
flowchart TD
    Q{Do others use this branch?}
    Q -- Yes or not sure --> V[git revert, then git push]
    Q -- "No, only me" --> F[git reset or rebase,<br/>then push --force-with-lease]
```

### Option A: revert (safe for shared branches)

```bash
git revert <commit-hash>
git push
```

```
Before:  A --- B --- C
After:   A --- B --- C --- C'     (C' undoes C)
```

The old commit stays in history. For a merge commit, use `git revert -m 1 <hash>`.

### Option B: delete the latest commit

```bash
git switch main
git reset --hard HEAD~1            # use --soft to keep the changes
git push --force-with-lease
```

```
Before:  A --- B --- C    (local and remote)
After:   A --- B          (local and remote)
```

### Option C: delete an older commit

```bash
git rebase -i <commit-hash>~1      # change "pick" to "drop" on that line
git push --force-with-lease
```

Commits after the dropped one get new hashes. Resolve conflicts if asked, then run `git rebase --continue`.

### Why --force-with-lease?

It refuses to push if the remote has changed since you last fetched. Plain `--force` overwrites other people's commits without checking. Protected branches may block both.

### If you pushed a password or key

Revoke or rotate it immediately. Removing the commit is not enough, because copies may remain in clones, forks or the hosting service's cache.

## 6. Recovering after a mistake

```bash
git reflog                         # find the hash from before the reset
git branch rescue <hash>           # save it on a new branch
```

Reflog is local, entries expire, and it only covers work that was committed.

## 7. Quick reference

| I want to... | Command |
|---|---|
| Discard edits in a file | `git restore <file>` |
| Unstage a file | `git restore --staged <file>` |
| Undo last commit, keep staged | `git reset --soft HEAD~1` |
| Undo last commit, keep edits unstaged | `git reset HEAD~1` |
| Undo last commit and discard it | `git reset --hard HEAD~1` |
| Undo a pushed commit safely | `git revert <hash>` then `git push` |
| Erase a pushed commit | `git reset` then `git push --force-with-lease` |

# Git Tags: A Practical Guide

## What is a Git Tag?

A **tag** is a named, fixed pointer to a specific commit. Unlike a branch, a tag does **not move** when you make new commits. Tags are mostly used to mark important points in history, such as releases (`v1.0.0`).

| | Branch | Tag |
|---|---|---|
| Moves with new commits | Yes | No |
| Typical use | Ongoing work | Releases / milestones |
| Mutable | Yes | Should be treated as immutable |

---

## Types of Tags

### 1. Lightweight Tag
Just a name pointing to a commit. No extra metadata.

```bash
git tag v1.0.0
```

### 2. Annotated Tag (recommended)
Stores the tagger name, email, date, and a message. Can be signed (GPG). Use these for releases.

```bash
git tag -a v1.0.0 -m "Release version 1.0.0"
```

---

## Use Cases

- **Releases**: mark `v1.0.0`, `v2.1.3` etc. for production builds.
- **Rollback**: quickly check out or redeploy a known-good version.
- **CI/CD triggers**: pipelines that build and publish when a tag like `v*` is pushed.
- **Changelogs**: generate release notes between two tags (`git log v1.0.0..v1.1.0`).
- **Hotfix baselines**: branch off a released tag to patch production.
- **Auditing/compliance**: prove exactly which commit shipped.

---

## How Tags Work (Diagram)

```
Commit history (oldest → newest)

 A ──── B ──── C ──── D ──── E ──── F     ← main (branch moves forward)
        ▲             ▲
        │             │
     v1.0.0        v1.1.0                 ← tags (stay fixed on their commits)
```

```
Local repo                         Remote (origin)
──────────                         ───────────────
git tag -a v1.0.0 -m "..."
        │
        │  git push origin v1.0.0
        └───────────────────────────────►  tag v1.0.0 appears on remote
```

> Tags are **not** pushed automatically by `git push`. You must push them explicitly.

---

## Commands with Examples

### Create

```bash
# Lightweight tag on the current commit
git tag v1.0.0

# Annotated tag on the current commit
git tag -a v1.0.0 -m "Release 1.0.0"

# Tag a past commit
git tag -a v0.9.0 9fceb02 -m "Beta release"

# Signed tag (requires GPG key)
git tag -s v1.0.0 -m "Signed release"
```

### List and Inspect

```bash
git tag                      # list all tags
git tag -l "v1.*"            # filter with a pattern
git show v1.0.0              # show tag details and the commit
git tag -n                   # list tags with messages
git describe --tags          # nearest tag to the current commit
```

### Push

```bash
git push origin v1.0.0       # push one tag
git push origin --tags       # push all tags
git push origin --follow-tags  # push commits + annotated tags reachable from them
```

### Check Out a Tag

```bash
git checkout v1.0.0                    # detached HEAD (read-only exploring)
git switch -c hotfix-1.0.1 v1.0.0      # new branch starting at the tag
```

### Delete

```bash
# Delete locally
git tag -d v1.0.0

# Delete on the remote
git push origin --delete v1.0.0
# (older equivalent)
git push origin :refs/tags/v1.0.0
```

### Modify (Retag / Move a Tag)

Tags are meant to be immutable. If you must change one, **delete and recreate** it:

```bash
# Change the message or move to another commit (local)
git tag -fa v1.0.0 -m "Corrected message" <commit-hash>

# Update the remote (force required, and it rewrites shared history)
git push origin v1.0.0 --force
```

Or the explicit approach:

```bash
git tag -d v1.0.0
git push origin --delete v1.0.0
git tag -a v1.0.0 <new-commit> -m "New message"
git push origin v1.0.0
```

> ⚠️ Avoid moving tags that others have already fetched. Prefer creating a new tag (`v1.0.1`) instead.

### Rename a Tag

```bash
git tag new-name old-name
git tag -d old-name
git push origin new-name :old-name
```

---

## Release Workflow (Step by Step)

Uses [Semantic Versioning](https://semver.org): `MAJOR.MINOR.PATCH`.

```
 feature branches ──► main ──► tag vX.Y.Z ──► push tag ──► CI builds & publishes release
```

```bash
# 1. Make sure main is up to date and tests pass
git checkout main
git pull origin main

# 2. Create an annotated release tag
git tag -a v1.2.0 -m "Release 1.2.0: add search, fix login bug"

# 3. Push the tag
git push origin v1.2.0

# 4. (Optional) Create a GitHub release from the tag
gh release create v1.2.0 --title "v1.2.0" --notes "Release notes here"
# or auto-generate notes
gh release create v1.2.0 --generate-notes
```

### Hotfix on a released version

```bash
git switch -c hotfix/1.2.1 v1.2.0
# ...fix, commit...
git tag -a v1.2.1 -m "Hotfix 1.2.1"
git push origin hotfix/1.2.1 v1.2.1
```

---

## Making a "latest" Tag

Git has no built-in "latest" tag, but a common convention is a **moving tag** named `latest` that always points to the newest release (often used with Docker images and CI).

```bash
# Point `latest` at the newest release commit (force-move it)
git tag -fa latest -m "Latest release" v1.2.0^{commit}

# Update the remote
git push origin latest --force
```

Or simply tag the current commit:

```bash
git tag -fa latest -m "Latest release"
git push origin latest --force
```

To find the newest version tag automatically:

```bash
# Latest tag by version order
git tag --sort=-v:refname | head -n 1

# Latest tag reachable from current commit
git describe --tags --abbrev=0
```

> `latest` is a moving tag, so it breaks the "tags never change" rule. Use it for convenience pointers only; always deploy using the fixed version tag (`v1.2.0`) when you need reproducibility.

---

## Quick Cheat Sheet

| Task | Command |
|---|---|
| Create lightweight | `git tag v1.0.0` |
| Create annotated | `git tag -a v1.0.0 -m "msg"` |
| List | `git tag` |
| Show | `git show v1.0.0` |
| Push one | `git push origin v1.0.0` |
| Push all | `git push origin --tags` |
| Delete local | `git tag -d v1.0.0` |
| Delete remote | `git push origin --delete v1.0.0` |
| Modify/move | `git tag -fa v1.0.0 -m "msg" <commit>` |
| Latest tag | `git describe --tags --abbrev=0` |
| Move `latest` | `git tag -fa latest -m "msg" && git push origin latest --force` |

## Best Practices

- Use **annotated** tags for releases.
- Follow **semantic versioning** (`v1.2.3`).
- Don't rewrite tags that have been shared; publish a new version instead.
- Push tags explicitly, and let CI build from tags.

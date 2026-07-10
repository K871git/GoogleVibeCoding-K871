# Git Checkout (`git checkout`) — Complete Notes

## Current Scenario

Repository Name:

```text
Googlevibecoding-k871
```

Current Branch:

```text
main
```

Repository Status:

- Fresh repository
- No pending changes
- Up to date with GitHub

---

# Commands Overview

| Step | Command | Purpose | Example Output |
|------|---------|---------|----------------|
| 1 | `git branch` | Show all local branches | `* main` |
| 2 | `git status` | Check current branch and repository status | `On branch main` |
| 3 | `git checkout main` | Switch to the `main` branch | `Already on 'main'` |
| 4 | `git checkout -b day-01-foundations` | Create a new branch and switch to it | `Switched to a new branch 'day-01-foundations'` |
| 5 | `git branch` | Verify current branch | `* day-01-foundations` |
| 6 | `git status` | Verify repository status | `On branch day-01-foundations` |
| 7 | `git checkout main` | Return to the main branch | `Switched to branch 'main'` |
| 8 | `git checkout day-01-foundations` | Switch back to the feature branch | `Switched to branch 'day-01-foundations'` |

---

# Command 1

## Command

```bash
git branch
```

### Purpose

Shows all local branches.

### Explanation

- Lists every branch available in your local repository.
- The `*` symbol shows your current branch.
- Does not make any changes.

### Example Output

```text
* main
```

---

# Command 2

## Command

```bash
git status
```

### Purpose

Shows the current state of your repository.

### Explanation

- Displays your current branch.
- Shows whether files are modified.
- Shows staged files.
- Shows untracked files.
- Indicates if your branch is up to date with GitHub.

### Example Output

```text
On branch main

Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

---

# Command 3

## Command

```bash
git checkout main
```

### Purpose

Switches to the existing `main` branch.

### Explanation

- Moves you to the `main` branch.
- Changes your working directory to match the `main` branch.
- If you're already on `main`, Git simply confirms it.

### Example Output

```text
Already on 'main'
```

or

```text
Switched to branch 'main'
```

---

# Command 4

## Command

```bash
git checkout -b day-01-foundations
```

### Purpose

Creates a new branch and immediately switches to it.

### Explanation

This command performs **two actions**:

1. Creates a branch named `day-01-foundations`.
2. Switches your current branch to it.

Equivalent commands:

```bash
git branch day-01-foundations
git checkout day-01-foundations
```

### Example Output

```text
Switched to a new branch 'day-01-foundations'
```

---

# Command 5

## Command

```bash
git branch
```

### Purpose

Verify the active branch.

### Explanation

The `*` symbol now appears beside the new branch.

### Example Output

```text
* day-01-foundations
  main
```

---

# Command 6

## Command

```bash
git status
```

### Purpose

Verify the repository after switching branches.

### Explanation

Git now records all future commits in the new branch.

### Example Output

```text
On branch day-01-foundations

nothing to commit, working tree clean
```

---

# Command 7

## Command

```bash
git checkout main
```

### Purpose

Return to the main branch.

### Explanation

- Moves HEAD back to `main`.
- Working directory changes to match `main`.
- Files created only in another branch disappear until you switch back.

### Example Output

```text
Switched to branch 'main'
```

---

# Command 8

## Command

```bash
git checkout day-01-foundations
```

### Purpose

Switch back to the feature branch.

### Explanation

- Moves HEAD to `day-01-foundations`.
- Restores files that belong to that branch.

### Example Output

```text
Switched to branch 'day-01-foundations'
```

---

# Understanding `git checkout`

| Part | Meaning |
|------|---------|
| `git` | Run the Git program |
| `checkout` | Switch to another branch or commit |
| `-b` | Create a new branch before switching |
| `day-01-foundations` | Name of the new branch |

---

# What Happens Internally?

Before:

```text
HEAD
 ↓
main
 │
 ● Initial Commit
```

Run:

```bash
git checkout -b day-01-foundations
```

After:

```text
HEAD
 ↓
day-01-foundations
 │
 ● Initial Commit

main
 │
 ● Initial Commit
```

Both branches point to the same commit.

Only **HEAD** changes.

---

# What is HEAD?

HEAD is Git's pointer to your current branch.

| Situation | HEAD Points To |
|-----------|----------------|
| On `main` | `main` |
| On `day-01-foundations` | `day-01-foundations` |

Example:

```text
HEAD
 ↓
main
```

After checkout:

```text
HEAD
 ↓
day-01-foundations
```

---

# Without `-b`

## Command

```bash
git checkout feature-login
```

### Explanation

Git expects the branch to already exist.

If it doesn't:

```text
error: pathspec 'feature-login' did not match any file(s) known to git
```

---

# With `-b`

## Command

```bash
git checkout -b feature-login
```

### Explanation

Git:

1. Creates the branch.
2. Switches to it.

---

# Modern Alternative

| Old Command | New Command |
|-------------|-------------|
| `git checkout main` | `git switch main` |
| `git checkout -b feature` | `git switch -c feature` |

Both perform the same actions.

---

# Quick Practice

| Step | Command |
|------|----------|
| Check branches | `git branch` |
| Check status | `git status` |
| Switch to main | `git checkout main` |
| Create new branch | `git checkout -b day-01-foundations` |
| Verify branch | `git branch` |
| Create file | `echo "# Git Practice" > practice.md` |
| Check changes | `git status` |
| Stage file | `git add practice.md` |
| Commit | `git commit -m "Add practice file"` |
| Return to main | `git checkout main` |
| Return again | `git checkout day-01-foundations` |
| View commits | `git log --oneline` |

---

# Summary

| Command | Purpose |
|----------|---------|
| `git branch` | List local branches |
| `git status` | Show repository status |
| `git checkout main` | Switch to the `main` branch |
| `git checkout feature` | Switch to an existing branch |
| `git checkout -b feature` | Create and switch to a new branch |
| `git add .` | Stage all changes |
| `git commit -m "message"` | Save changes as a commit |
| `git log --oneline` | Show commit history |
| `git switch main` | Modern branch switching |
| `git switch -c feature` | Modern branch creation and switching |


## Command

```bash
git push origin -u <branch name>
```
so again next time i dont specify the `-u`.

publish or push changes to the branch.
# Merging Two GitHub Repositories with Different Histories

## Overview
This guide explains how to safely merge two GitHub repositories that have similar codebases but different commit histories. The objective is to integrate the `dev` branch from one repository (Fedtec) into another (Americorps), preserving both histories without force-pushing or overwriting.

---

## Repositories

- **Your repository (Fedtec-LLC)**  
  `git@github.com:Fedtec-LLC/fa-americorps-users.git`

- **Upstream repository (Americorps)**  
  `git@github.com:Americorps/fa-americorps-users.git`

---

## Goal
Push and merge the `dev` branch from your repo into the upstream Americorps repo, even though the histories are unrelated.

---

## Steps

### 1. Verify You Are in the Correct Repo
Make sure you're inside your **Fedtec** local repository.

```bash
git remote -v
```

Ensure `origin` points to:
```
git@github.com:Fedtec-LLC/fa-americorps-users.git
```

### 2. Add the Upstream Repository
Add the Americorps repository as a new remote:

```bash
git remote add americorps git@github.com:Americorps/fa-americorps-users.git
git fetch americorps
```

### 3. Backup Your `dev` Branch (Optional but Recommended)
Create a backup branch in case anything goes wrong:

```bash
git checkout dev
git checkout -b dev-backup
```

Switch back to the working branch:

```bash
git checkout dev
```

### 4. Merge the Upstream `dev` Branch
Use the following command to merge the unrelated history:

```bash
git merge americorps/dev --allow-unrelated-histories
```

If you want Git to favor changes from the upstream repo during conflicts:

```bash
git merge americorps/dev --allow-unrelated-histories -X theirs
```

### 5. Resolve Merge Conflicts (If Any)
If there are merge conflicts, Git will mark them like this:

```diff
<<<<<<< HEAD
// Your (Fedtec) version
=======
// Their (Americorps) version
>>>>>>> americorps/dev
```

Manually edit the files, remove conflict markers, and resolve differences. Then:

```bash
git add .
git commit
```

### 6. Push the Merged Branch
Push the result to your repo:

```bash
git push origin dev
```

Or push to the upstream Americorps repo (if you have permission):

```bash
git push americorps dev
```

---

## Summary Table

| Step | Command |
|------|---------|
| Add upstream repo | `git remote add americorps git@github.com:Americorps/fa-americorps-users.git` |
| Fetch branches | `git fetch americorps` |
| Backup current branch | `git checkout -b dev-backup` |
| Merge branches | `git merge americorps/dev --allow-unrelated-histories` |
| Resolve conflicts | Manually fix, then `git add .` + `git commit` |
| Push result | `git push origin dev` or `git push americorps dev` |

---

## Notes
- This method **preserves history** from both repositories.
- Avoid using `--force` unless absolutely necessary.
- You can use a merge strategy like `-X theirs` to reduce conflicts, but manual conflict resolution is still often required.

---

Prepared for collaboration across multiple GitHub organizations.


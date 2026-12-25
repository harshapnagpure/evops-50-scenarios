# Git – 10 Practical DevOps Scenarios

**Project:** DevOps 50 Scenarios  
**Category:** Git and GitHub  
**Environment:** Ubuntu WSL / VS Code Terminal  
**GitHub Repository:** https://github.com/harshapnagpure/evops-50-scenarios

---

## Scenario 1: Initialize a Git Repository

**Objective:** Create a local Git repository and track the first file.

**Commands:**
```bash
git init
git branch -M main
echo "Git practical scenario practice" > app.txt
git status
git add app.txt
git commit -m "Initial commit"
```

**What we learned:**
- `git init` initializes a Git repository.
- `git branch -M main` renames the current branch to main.
- `git add` stages files.
- `git commit` saves changes in Git history.

**Result:** Successfully initialized the repository and created the first commit.

---

## Scenario 2: Create and Switch Branches

**Objective:** Create a separate branch for feature development.

**Commands:**
```bash
git branch feature-login
git switch feature-login
git branch
```

**What we learned:**
- `git branch` lists branches.
- `git branch feature-login` creates a branch.
- `git switch` changes the current branch.

**Result:** Successfully created and switched to the feature-login branch.

---

## Scenario 3: Commit Feature Changes

**Objective:** Add a new feature and save it in Git history.

**Commands:**
```bash
echo "Login feature added" >> app.txt
git status
git add app.txt
git commit -m "Add login feature"
```

**What we learned:**
- How to modify tracked files.
- How to stage and commit feature changes.

**Result:** Login feature successfully committed.

---

## Scenario 4: Merge a Feature Branch into Main

**Objective:** Integrate feature development into the main branch.

**Commands:**
```bash
git switch main
git merge feature-login
git log --oneline --graph --all
```

**What we learned:**
- `git merge` combines changes from another branch.
- Fast-forward merge updates the main branch when possible.

**Result:** Successfully merged feature-login into main.

---

## Scenario 5: Resolve Git Merge Conflicts

**Objective:** Resolve conflicts when two branches modify the same file.

**Commands:**
```bash
git switch -c feature-update
```

Make changes to `app.txt` and commit:

```bash
git add app.txt
git commit -m "Update application by developer 1"
```

Make another change and commit on feature-update:

```bash
git add app.txt
git commit -m "Update application by developer 2"
```

Switch to main and make a conflicting change:

```bash
git switch main
git add app.txt
git commit -m "Update application on main branch"
git merge feature-update
```

Resolve the conflict manually in `app.txt`, then:

```bash
git add app.txt
git commit -m "Resolve merge conflict in app.txt"
git log --oneline --graph --all
```

**What we learned:**
- Why merge conflicts occur.
- How to identify conflict markers.
- How to resolve conflicts manually.
- How to complete a merge after resolution.

**Result:** Successfully resolved the merge conflict.

---

## Scenario 6: Revert a Git Commit

**Objective:** Undo a previous commit without deleting Git history.

**Commands:**
```bash
echo "Temporary feature for revert practice" >> app.txt
git add app.txt
git commit -m "Add temporary feature"
git revert HEAD
git log --oneline
```

**What we learned:**
- `git revert` creates a new commit that reverses an earlier commit.
- Previous commit history remains available.

**Result:** Successfully reverted the temporary feature commit.

---

## Scenario 7: Git Stash and Restore Changes

**Objective:** Temporarily save uncommitted changes.

**Commands:**
```bash
echo "Unfinished deployment feature" >> app.txt
git stash
git stash list
git stash pop
git status
```

**What we learned:**
- `git stash` temporarily saves uncommitted changes.
- `git stash list` displays saved stashes.
- `git stash pop` restores changes and removes the applied stash entry.

**Result:** Successfully saved and restored working changes.

---

## Scenario 8: Configure .gitignore

**Objective:** Prevent unnecessary files from being tracked by Git.

**Commands:**
```bash
touch debug.log
echo "*.log" > .gitignore
git status
git add .gitignore
git commit -m "Add gitignore to ignore log files"
```

**What we learned:**
- `.gitignore` specifies files Git should ignore.
- `*.log` ignores files ending in `.log`.

**Result:** Git ignored debug.log successfully.

---

## Scenario 9: Push Local Repository to GitHub

**Objective:** Upload the local repository to GitHub.

**Commands:**
```bash
git remote add origin https://github.com/harshapnagpure/evops-50-scenarios.git
git remote -v
git push -u origin main
```

**What we learned:**
- `git remote add` connects a local repository to GitHub.
- `git remote -v` displays remote URLs.
- `git push` uploads commits to the remote repository.
- `-u` sets the upstream branch.

**Result:** Successfully pushed the main branch to GitHub.

---

## Scenario 10: Create and Merge a Pull Request

**Objective:** Follow a feature branch workflow using GitHub Pull Requests.

**Commands:**
```bash
git switch -c feature-readme
echo "# DevOps 50 Scenarios" > README.md
echo "This repository contains practical Git scenarios." >> README.md
git add README.md
git commit -m "Add project README"
git push -u origin feature-readme
```

**GitHub steps:**
1. Open the GitHub repository.
2. Create a Pull Request.
3. Select `main` as the base branch.
4. Select `feature-readme` as the compare branch.
5. Create the Pull Request.
6. Review and merge the Pull Request.

**Final synchronization:**
```bash
git switch main
git pull origin main
git log --oneline --graph --all
git status
```

**What we learned:**
- Feature branch development.
- Pushing feature branches to GitHub.
- Creating and merging Pull Requests.
- Synchronizing local and remote branches.

**Result:** Successfully created and merged Pull Request #1.

---

## Final Project Verification

**GitHub Repository:** https://github.com/harshapnagpure/evops-50-scenarios

**Final commands:**
```bash
git log --oneline --graph --all
git status
git remote -v
```


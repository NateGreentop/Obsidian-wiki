# Git Basics - Quick Reference Guide

**Created**: 2026-01-16
**Purpose**: Quick reference for essential Git commands as you learn

---

## Essential Git Commands

### Setup & Configuration

```bash
# Check Git version
git --version

# Set your name (do this once)
git config --global user.name "Your Name"

# Set your email (do this once - use your GitHub email)
git config --global user.email "your.email@example.com"

# Check your config
git config --list
```

---

## Creating & Connecting Repositories

### Initialize a New Local Repository

```bash
# Navigate to your project folder
cd C:\Users\WEB5\Desktop\ClaudeProjects\Wiki_project

# Initialize Git (creates .git folder)
git init

# Add a remote (link to GitHub)
git remote add origin https://github.com/YOUR-USERNAME/REPO-NAME.git

# Verify remote was added
git remote -v
```

### Clone an Existing Repository

```bash
# Download a repository from GitHub
git clone https://github.com/USERNAME/REPO-NAME.git

# This creates a folder with the repo name
```

---

## Daily Workflow Commands

### Check Status

```bash
# See what files have changed
git status

# This is your most-used command - use it often!
```

### Stage Changes

```bash
# Stage a specific file
git add filename.txt

# Stage all changed files
git add .

# Stage all files in a folder
git add foldername/
```

### Commit Changes

```bash
# Commit staged changes with a message
git commit -m "Your descriptive message here"

# Good commit messages:
# "Add user login page"
# "Fix navigation bug on mobile"
# "Update README with installation instructions"

# Bad commit messages:
# "stuff"
# "changes"
# "asdf"
```

### Push to GitHub

```bash
# Push commits to GitHub (first time)
git push -u origin main

# Push commits to GitHub (after first time)
git push

# The -u flag sets "upstream" tracking
```

### Pull from GitHub

```bash
# Download changes from GitHub
git pull

# Use this when collaborating or working from multiple computers
```

---

## Checking History

```bash
# See commit history
git log

# See compact history (one line per commit)
git log --oneline

# See last 5 commits
git log -5

# Exit log view by pressing 'q'
```

---

## Branching Basics (For Later)

```bash
# See all branches
git branch

# Create a new branch
git branch feature-name

# Switch to a branch
git checkout feature-name

# Create and switch in one command
git checkout -b feature-name

# Merge a branch into current branch
git merge branch-name
```

---

## Common Situations

### "I made a mistake in my last commit message"

```bash
# Fix the last commit message (only if you haven't pushed yet)
git commit --amend -m "New message"
```

### "I want to see what changed in a file"

```bash
# See unstaged changes
git diff

# See staged changes
git diff --staged
```

### "I want to undo changes to a file"

```bash
# Discard changes in a file (CAREFUL - can't undo this)
git checkout -- filename.txt

# Unstage a file (keep the changes, just remove from staging)
git reset filename.txt
```

### "I want to see my remote repositories"

```bash
# List remote repositories
git remote -v

# origin is the default name for your main remote
```

---

## File States in Git

```
[Working Directory] ---(git add)---> [Staging Area] ---(git commit)---> [Repository]
         ↑                                                                      |
         |                                                                      |
         └-----------------------(git checkout)--------------------------------┘
```

**Untracked**: New files Git doesn't know about yet
**Modified**: Tracked files that have been changed
**Staged**: Files ready to be committed
**Committed**: Saved in Git history

---

## .gitignore File

Create a `.gitignore` file to tell Git which files to ignore:

```
# Example .gitignore contents

# OS files
.DS_Store
Thumbs.db

# Editor files
.vscode/
.idea/

# Dependencies
node_modules/

# Environment variables
.env

# Build outputs
dist/
build/
```

---

## Best Practices

1. **Commit often** - Small, focused commits are better than large ones
2. **Write clear messages** - Future you will thank present you
3. **Pull before you push** - Especially when collaborating
4. **Don't commit sensitive data** - Passwords, API keys, etc.
5. **Use .gitignore** - Keep repository clean
6. **Check status frequently** - `git status` is your friend

---

## Typical Workflow Example

```bash
# 1. Check current status
git status

# 2. Make changes to files...
# (edit code in your editor)

# 3. Check what changed
git status
git diff

# 4. Stage changes
git add .

# 5. Verify staged changes
git status

# 6. Commit with descriptive message
git commit -m "Add navigation menu to homepage"

# 7. Push to GitHub
git push

# 8. Verify on GitHub website
```

---

## Help & Resources

```bash
# Get help on any Git command
git help <command>
git <command> --help

# Example:
git help commit
```

**Official Git Documentation**: https://git-scm.com/doc
**GitHub Guides**: https://guides.github.com/

---

## Troubleshooting

### "Permission denied" when pushing

- Make sure you're logged into GitHub
- Check if you need to set up SSH keys or use HTTPS authentication
- May need to use a Personal Access Token instead of password

### "Your branch is ahead of origin/main"

- You have local commits not yet pushed to GitHub
- Run `git push` to upload them

### "Your branch is behind origin/main"

- GitHub has changes you don't have locally
- Run `git pull` to download them

### "Merge conflict"

- Two people changed the same lines of code
- Git doesn't know which version to keep
- You must manually resolve conflicts (we'll learn this later)

---

## Notes

*Add your own notes and learnings here as you practice*


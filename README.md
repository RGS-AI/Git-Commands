# Git & GitHub Guide for Students

This guide covers the most commonly used Git commands required throughout this project. Follow them in order if you're new to Git.

---

# Table of Contents

1. What is Git?
2. What is GitHub?
3. Install Git
4. Configure Git
5. Clone a Repository
6. Create a Branch
7. Check Status
8. Add Files
9. Commit Changes
10. Push Changes
11. Pull Latest Changes
12. Sync Your Branch
13. View History
14. Undo Changes
15. Delete Branch
16. Useful Git Commands
17. Best Practices
18. Common Errors & Fixes

---

# 1. What is Git?

Git is a **Version Control System (VCS)**.

It helps you:

- Track changes in code
- Restore previous versions
- Work with teammates
- Manage project history

Think of Git as the **"Save History"** of your project.

---

# 2. What is GitHub?

GitHub is a cloud platform where Git repositories are stored.

It allows you to:

- Backup code
- Collaborate with others
- Review code
- Share projects
- Deploy applications

---

# 3. Install Git

Download Git:

https://git-scm.com/downloads

Verify installation:

```bash
git --version
```

Example:

```bash
git version 2.45.0
```

---

# 4. Configure Git (First Time Only)

Tell Git who you are.

```bash
git config --global user.name "Your Name"
```

```bash
git config --global user.email "your_email@example.com"
```

Check configuration:

```bash
git config --list
```

---

# 5. Clone the Repository

Download the project to your computer.

```bash
git clone <repository-url>
```

Example:

```bash
git clone https://github.com/username/project-name.git
```

Move inside the project:

```bash
cd project-name
```

---

# 6. Create Your Own Branch

Never work directly on the main branch.

Create a new branch:

```bash
git checkout -b feature-name
```

Example:

```bash
git checkout -b data-cleaning
```

Check current branch:

```bash
git branch
```

---

# 7. Check Project Status

See modified files.

```bash
git status
```

This is the most frequently used Git command.

---

# 8. Add Files

Add a single file:

```bash
git add filename.py
```

Add multiple files:

```bash
git add file1.py file2.py
```

Add everything:

```bash
git add .
```

---

# 9. Commit Changes

Save changes with a meaningful message.

```bash
git commit -m "Added data preprocessing"
```

Good commit messages:

✅ Fixed missing values

✅ Added visualization notebook

✅ Updated README

Avoid:

❌ update

❌ changes

❌ final

---

# 10. Push Changes to GitHub

First push:

```bash
git push -u origin feature-name
```

After that:

```bash
git push
```

---

# 11. Pull Latest Changes

Before starting work each day:

```bash
git pull origin main
```

This keeps your project updated.

---

# 12. Switch Between Branches

List branches:

```bash
git branch
```

Move to another branch:

```bash
git checkout branch-name
```

Example:

```bash
git checkout main
```

---

# 13. Merge a Branch

Move to main:

```bash
git checkout main
```

Merge your feature:

```bash
git merge feature-name
```

Push updated main:

```bash
git push
```

---

# 14. View Commit History

Compact history:

```bash
git log --oneline
```

Detailed history:

```bash
git log
```

---

# 15. Undo Changes

Discard changes in one file:

```bash
git restore filename.py
```

Discard all unstaged changes:

```bash
git restore .
```

Unstage files:

```bash
git restore --staged filename.py
```

---

# 16. Delete a Branch

Delete local branch:

```bash
git branch -d feature-name
```

Force delete:

```bash
git branch -D feature-name
```

Delete remote branch:

```bash
git push origin --delete feature-name
```

---

# 17. Fetch Latest Updates

Download changes without merging.

```bash
git fetch
```

Useful when you only want to inspect updates.

---

# 18. Check Remote Repository

```bash
git remote -v
```

Output:

```
origin https://github.com/username/project.git
```

---

# 19. Rename Current Branch

```bash
git branch -M main
```

---

# 20. Create a New Repository

Initialize Git:

```bash
git init
```

Add remote:

```bash
git remote add origin <repository-url>
```

First push:

```bash
git add .
git commit -m "Initial commit"
git branch -M main
git push -u origin main
```

---

# 21. Ignore Files

Create a `.gitignore` file.

Example:

```
__pycache__/
.ipynb_checkpoints/
.env
venv/
*.csv
*.xlsx
```

This prevents unnecessary files from being uploaded.

---

# 22. Git Workflow (Recommended)

Every time you work:

```
Pull latest changes
       ↓
Create a new branch
       ↓
Write code
       ↓
git status
       ↓
git add .
       ↓
git commit
       ↓
git push
       ↓
Create Pull Request
       ↓
Merge into main
```

---

# 23. Useful Git Commands

| Command | Purpose |
|----------|---------|
| `git status` | Check current changes |
| `git add .` | Stage all files |
| `git commit -m "message"` | Save changes |
| `git push` | Upload code |
| `git pull` | Download latest changes |
| `git fetch` | Check remote updates |
| `git branch` | List branches |
| `git checkout branch-name` | Switch branches |
| `git log --oneline` | View commit history |
| `git remote -v` | Show GitHub repository |
| `git stash` | Temporarily save changes |
| `git stash pop` | Restore stashed work |
| `git diff` | View code differences |
| `git clone URL` | Download repository |

---

# 24. Common Errors

## Error

```
Permission denied (publickey)
```

Reason:

SSH key not configured.

Solution:

Configure SSH or use HTTPS repository URL.

---

## Error

```
Updates were rejected
```

Solution:

```bash
git pull origin main
```

Resolve conflicts, then push again.

---

## Error

```
Nothing to commit
```

Meaning:

No new changes were made.

---

## Error

```
Merge conflict
```

Meaning:

Two people modified the same lines.

Solution:

- Open conflicted files.
- Resolve conflicts manually.
- Commit the resolved changes.

---

# 25. Best Practices

- Pull before starting work.
- Create a new branch for each task.
- Write meaningful commit messages.
- Commit small, logical changes.
- Push regularly.
- Never commit passwords or API keys.
- Use `.gitignore` for unnecessary files.
- Review changes before pushing using `git diff`.

---

# 26. Git Cheat Sheet

```bash
# Clone project
git clone <repo-url>

# Go to project
cd project

# Create branch
git checkout -b feature-name

# Check changes
git status

# Add files
git add .

# Commit
git commit -m "Your message"

# Push
git push -u origin feature-name

# Pull latest code
git pull origin main

# Switch branch
git checkout main

# Merge
git merge feature-name

# View history
git log --oneline

# Delete branch
git branch -d feature-name

# Check remotes
git remote -v
```

---

# 27. Final Advice

Before pushing your work, always ask yourself:

- Did I pull the latest changes?
- Did I create a separate branch?
- Did I review my code?
- Is my commit message meaningful?
- Did I avoid committing sensitive files?

Following these simple habits will help you work confidently on both individual and team-based Data Science projects.

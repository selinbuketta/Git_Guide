# Git & GitHub Workflow Guide for Ubuntu/Linux
This file is a complete and professional Git guide that explains step-by-step commands from installation to push, with explanations and best practices — specifically for Ubuntu/Linux.

## 1. Install and Configure Git
```bash
# Update package lists
sudo apt update

# Install Git
sudo apt install git -y

# Verify installation
git --version
```

Configure Your Identity
```bash
git config --global user.name "Your Full Name"
git config --global user.email "your_email@example.com"
```

Recommended Settings 
```bash
# Use colored output for better readability
git config --global color.ui auto

# Set default branch name to main
git config --global init.defaultBranch main

# Set default editor (optional)
git config --global core.editor "code --wait"   # For VS Code
```
## 2. Create or Clone a Repository

Option A: Start from Scratch (New Local Repo)
```bash
# Navigate to your project folder
cd ~/projects
# Initialize git repository
git init
```

Option B: Clone Existing Repository from GitHub
```bash
git clone https://github.com/username/repository.git
cd repository
```

## 3. Connect Local Repo to GitHub

If you created the repository on GitHub first:
```bash
# Add GitHub as a remote origin
git remote add origin https://github.com/username/repository.git

# Verify remote URL
git remote -v
```

## 4. Manage .gitignore and Large Files

Before adding files, create a .gitignore file to exclude unnecessary or large files.

Example .gitignore can be found here: TODO

## 5. Check Repository Status
```bash
git status
```

## 6. Stage and Commit Changes
Stage files for commit
```bash
# Add all changes
git add .

# OR add specific files
git add file1.py file2.py
```
Commit with a clear message
```bash
git commit -m "Add data preprocessing script and update README"
```
## 7. Pull Updates Before You Push (Best Practice)

Always pull before pushing to avoid conflicts:
```bash
git pull origin main
```

## 8. Push Changes to GitHub
First push (for new repos)
```bash
git branch -M main
git push -u origin main
```
Subsequent pushes
```bash
git push
```


## 9. Review Commit History
```bash
# See history
git log

# One-line summary
git log --oneline

# Graph view
git log --graph --oneline --decorate --all

```



## 10. Useful Maintenance Commands
```bash
# Check remote info
git remote -v

# Remove remote
git remote remove origin

# Show configured global settings
git config --list

# Undo last commit (but keep changes)
git reset --soft HEAD~1

# Remove local branch
git branch -d branchname

# Switch branch
git checkout branchname

```
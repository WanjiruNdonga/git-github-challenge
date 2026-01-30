Git Challenge: Day 003 | The Commit Model

=========
Step 1: Understand Commits
========

Commit = snapshot of your project

Every commit captures the state of your staged files (index) and saves it in your local repository.

Git stages are:

- Working Directory → where you edit files
- Staging Area (Index) → files you “prepare” for commit (git add)
- Local Repository → actual snapshots (git commit)

========
GIT SETUP/CONFIGURATION
========

git init                 # Initialize a new Git repository
git config --global user.name "Your Name"    # Set your Git username
git config --global user.email "you@example.com" # Set your Git email
git clone <repo_url>     # Clone a remote repository locally

========
CHECKING STATUS/HISTORY
========

git status               # See which files are modified, staged, or untracked
git log                  # Show commit history (detailed)
git log --oneline        # Show commit history in short form
git diff                 # Show unstaged changes
git diff --staged        # Show staged changes

========
ADDING/STAGING CHANGES
========

git add <file>           # Stage a specific file
git add .                # Stage all changes in current directory
git restore <file>       # Discard changes in working directory
git restore --staged <file>  # Unstage a staged file

=======
COMMITTING CHANGES
=======

git commit -m "Message"          # Commit staged changes with a message
git commit --amend -m "New message"  # Edit the last commit message

========
GIT BRANCHES
========

Branch = A lightweight, movable pointer to a specific commit. Not a full copy of the repository!

Key Concepts:

Main/Master: Default branch (usually production-ready code)
Feature Branch: Isolated environment for new work
Branch Pointer: Moves forward with each new commit
Merge: Combine changes from one branch into another

========
BRANCH COMMANDS
========

git status           # See current branch and any changes
git branch           # List all branches, shows current branch with *
git branch <branch-name>        # Create a branch without switching
git checkout -b <branch-name>   # Create a branch AND switch to it
git switch -c <branch-name>     # Alternative for creating and switching
git checkout <branch-name>      # Switch to an existing branch
git switch <branch-name>        # Alternative modern command
git merge <branch-name>         # Merge another branch into current branch
git branch -d <branch-name>     # Delete a branch safely (only if merged)
git branch -D <branch-name>     # Force delete (even if unmerged)
git log --oneline --graph --all --decorate



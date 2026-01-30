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



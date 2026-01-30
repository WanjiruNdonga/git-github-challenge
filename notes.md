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


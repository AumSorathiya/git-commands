Git works the same on Kali Linux as on other Debian-based systems, with standard commands for repo management and GitHub workflows in full stack development. Here are essential commands to get started after installation. [github](https://github.com/git-guides/install-git)

## Basic Workflow Commands
```
git init                    # Initialize a new local repo
git clone <repo-url>        # Clone a GitHub repo (e.g., git clone https://github.com/user/project.git)
git status                  # Check repo status and changes
git add <file>              # Stage a file (or 'git add .' for all)
git add .                   # Stage all changes
git commit -m "Message"     # Commit staged changes
```

## Branch and Remote Commands
```
git branch                  # List branches
git checkout -b new-branch  # Create and switch to new branch
git push origin main        # Push to GitHub (use 'main' or 'master')
git pull                    # Fetch and merge remote changes
```

## Useful Checks
```
git log         # View commit history
git config --list  # Verify your user setup
```
Practice in a test repo cloned from GitHub for full stack projects. [geeksforgeeks](https://www.geeksforgeeks.org/git/basic-git-commands-with-examples/)

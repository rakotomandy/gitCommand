Open your project folder in the terminal. First, initialize Git:

git init

# This creates a hidden .git folder in your project, turning it into a Git repository so that Git can track all changes.

git status

# Shows the current state of the repository, including untracked files, modified files, and files staged for commit. This lets you know what will be included in your next commit.

git add .

# Adds all files and folders in the project to the staging area. Only files in the staging area will be included when you commit.

git commit -m "Initial Livewire CRUD project"

# Creates a snapshot of all staged files. The -m flag allows you to write a descriptive commit message for this snapshot.

git remote add origin https://github.com/YOUR_USERNAME/liveWireCrud.git

# Links your local Git repository to the GitHub repository. 'origin' is the remote name, and the URL points to your GitHub repository.

git branch -M main

# Renames your local branch to 'main'. GitHub now uses 'main' as the default branch.

git push -u origin main

# Pushes all your commits to GitHub on the 'main' branch. The -u flag sets the upstream branch, so future pushes can use just 'git push'.

# Note: GitHub no longer accepts passwords for HTTPS pushes. You need to use a Personal Access Token instead. Use your GitHub username as the username and the token as the password.

# Daily workflow after initial push:

git status

# Check which files are modified, untracked, or staged.

git add .

# Stage all changes.

git commit -m "Describe your changes here"

# Save a snapshot with a descriptive message.

git push

# Upload your changes to GitHub.

# Files typically excluded in Laravel projects (via .gitignore): .env, vendor/, node_modules/, storage/logs/. Always use .env.example for environment settings instead of pushing .env.

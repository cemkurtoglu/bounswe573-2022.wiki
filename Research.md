# Week 1

### What is Git, GitHub and its basic commands?

Git is a free distributed version control system that is installed locally. It enables developers to manage project's source code history. You can track your changes and revert to previous builts. Github however is a clous based platform that levarages git tools. It enables other developers to contribute to the project and creates a collaborative environment.

### _Basic Git CLI commands_

` git init ` creates a new local repository 

` git remote add origin "ssh repo url" ` adds the local git repo to github repository.

` git add .` stage all the changed files, ready for commit.

` git commit -m "Optional commit message" ` commit changes with a message.

` git status ` See the changed files.

` git push ` Push the local changes to Github

` git pull ` Pull the latest changes from the origin (Github) and merge locally.

` git checkout branchName ` Switch to a branch

` git checkout -b newBranchName ` create a new branch

` git branch ` monitor which branch you are currently at.
  
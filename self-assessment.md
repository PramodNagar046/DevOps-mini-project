DevOps mini project: student self-assessment
Pramod Nagar (Batch: NOV 2026)
Submission date: 7 December 2026

Core concepts and architecture





What is Git, and how is it different from GitHub?
Git is a version control system that runs on your own computer and tracks changes to code over time. GitHub is a website that hosts Git repositories online. It also adds things Git doesn't have on its own, like pull requests, issue tracking and team permissions.



What is the difference between the working directory, staging area, and repository?
The working directory is the folder on your computer where you create, edit and delete files. The staging area (also called the index) is where you collect the changes you want in the next commit and check them first. The repository is the .git folder. It holds every commit and the full history of the project.



What do 'git add' and 'git commit' do?
git add moves new or modified files from the working directory into the staging area. git commit takes whatever is in the staging area and saves it in the repository as a snapshot, with a commit message that says what changed.



How can you inspect unstaged changes?
Run git diff to see the line-by-line differences between the working directory and the staging area. git status lists which files have unstaged changes.

Branching and merging





Why do developers use branches?
A branch gives you a separate space to work on a new feature, a bug fix or an experiment, so the main codebase stays stable while you do it.



What happens when you merge a branch?
Git combines the commits and file changes from one branch into the branch you are currently on. For example, if you merge the feature login while in development, the login work ends up in development.



What causes a merge conflict?
Two branches change the same lines in the same file, or one branch deletes a file that the other one edited. Git can't tell which version to keep, so you have to choose.

Remote repositories and collaboration





What is a remote repository?
It is a copy of the project hosted on a server, for example, on GitHub, GitLab or Bitbucket. Team members push their commits to it and pull each other's work from it.



What is the difference between 'git fetch' and 'git pull'?
Git fetch downloads the latest changes from the remote but leaves your local files alone, so you can look at them first. Git pull downloads the changes and merges them into your current branch straight away. It is a fetch followed by a merge.



What is the difference between git clone and git pull?
git clone is used once to copy a whole remote repository to your machine for the first time. git pull is used afterwards, in a repository you already have, to bring in whatever has changed since your last sync.

Security and verification





Why should .env files and credentials be excluded from Git?
.env files hold secrets such as API keys, database passwords and encryption tokens. If you commit one, anyone with access to the repository can read them. The secrets also stay in the commit history after you delete the file in a later commit.



How do you verify that your working tree is clean?
Run git status. If nothing is modified or untracked, it prints "nothing to commit, working tree clean".


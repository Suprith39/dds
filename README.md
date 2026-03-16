A-1
Creating Local and Remote Repository using Git

Commands to demonstrate creating a project in local and remote repository using Git Bash and GitHub, applying the following commands:

init, status, log, add, commit, push, config, clone, reset.

First Time Pushing Code into a New Repository
Step 1: Configure Git
git config --global user.name "YourName"
git config --global user.email "your_email@example.com"
Step 2: Initialize Repository
git init
Step 3: Check Repository Status
git status
Step 4: Add Files
git add .
Step 5: Commit Files
git commit -m "Initial commit"
Step 6: View Commit History
git log
Step 7: Add Remote Repository
git remote add origin https://github.com/username/repository-name.git
Step 8: Push Code to GitHub
git push -u origin master
Step 9: Clone Repository
git clone https://github.com/username/repository-name.git
Step 10: Reset Commits
git reset --soft HEAD~1
git reset --hard HEAD~1
If the Repository Already Exists
Step 1: Configure Git
git config --global user.name "YourName"
git config --global user.email your_email@example.com
Step 2: Clone Repository
git clone https://github.com/username/repository-name.git
Step 3: Move to Repository Folder
cd repository-name
Step 4: Check Status
git status
Step 5: Add Files
git add .
Step 6: Commit Changes
git commit -m "Updated commit"
Step 7: View Commit Log
git log
Step 8: Push Changes
git push -u origin master
Step 9: Reset Commit (Soft)
git reset --soft HEAD~1
Step 10: Reset Commit (Hard)
git reset --hard HEAD~1
Errors and Solutions
Error	Solution
remote origin already exists	git remote remove origin
Add remote again	git remote add origin https://github.com/username/repo.git
Force update remote repository account	git remote set-url origin https://username@gitlab.com/username/project.git
A-2
GitHub Repository Operations

Demonstrate how to create a project in a remote repository and apply fork, merge, diff, merge conflict, branch, and pull request concepts.

Step 1: Create Repository in GitHub

Open GitHub

Click New Repository

Enter repository name: git-demo

Step 2: Clone Repository to Local System
git clone https://github.com/username/git-demo.git
cd git-demo
Step 3: Create a File and Write Content

Create a file named file1.txt

Hello GitHub
Step 4: Commit and Push
git add file1.txt
git commit -m "Initial commit"
git push origin main
Step 5: Create and Switch to Branch
git branch feature1
git checkout feature1
Step 6: Modify File in Feature Branch

Edit file1.txt and add another line.

Commit the changes:

git add file1.txt
git commit -m "Feature branch update"
git push origin feature1
Step 7: Show Difference Between Branches
git diff main feature1
Step 8: Create Merge Conflict
git checkout main

Edit file1.txt and add another line.

git add file1.txt
git commit -m "Main branch change"
git merge feature1
Step 9: Resolve Conflict

Open file1.txt and resolve the conflict.

git add file1.txt
git commit -m "Merge conflict resolved"
git push origin main
Step 10: Fork and Create Pull Request

Open repository in GitHub

Click Fork

Modify the file in forked repository

Click Pull Request

Click Create Pull Request to request merge into original repository

A-3
Integrating GitHub Repository with Jenkins for CI/CD
Requirements

GitHub repository containing Java or Python files

Jenkins installed

Official website:
https://www.jenkins.io

Unlock Jenkins

Open browser:

http://localhost:8080

Jenkins will ask for the Administrator password.

Get the password from:

C:\ProgramData\Jenkins\secrets\initialAdminPassword

Install Suggested Plugins.

I. Manual Build Creation
Steps

Open Jenkins

Click New Item

Enter project name

Select Freestyle Project

Click OK

Configure GitHub Repository

Go to:

Source Code Management → Git

Enter your repository URL.

Add Build Step

Go to:

Build → Add Build Step → Execute Windows Batch Command

Example commands:

echo Hello Jenkins
python file.py
java Program.java

Save the job and click Build Now.

II. Scheduled Build (Poll SCM)
Steps

Create Freestyle Project

Configure Git repository

Enable:

Build Triggers → Poll SCM

Add schedule:

* * * * *

Add build step:

Execute Windows Batch Command

Example:

echo Hello
python app.py

Save the job.

Jenkins will detect repository changes and automatically start the build.

III. Event-Based Automatic Build using GitHub Webhooks
Jenkins Configuration

Create Freestyle Project

Configure Git repository

Enable:

GitHub hook trigger for GITScm polling
Install and Run ngrok
ngrok http 8080
Configure Webhook in GitHub

Open repository

Go to Settings → Webhooks

Click Add Webhook

Payload URL:

http://ngrok_generated_IP/github-webhook/

Push changes to GitHub.

Jenkins will automatically start the build when the webhook is triggered.

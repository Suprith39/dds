# DevOps Lab Programs

## Program 1 – Creating Local and Remote Repository using Git

### Configure Git
```bash
git config --global user.name "YourName"
git config --global user.email "your_email@example.com"
```

### Initialize Repository
```bash
git init
```

### Check Repository Status
```bash
git status
```

### Add Files
```bash
git add .
```

### Commit Files
```bash
git commit -m "Initial commit"
```

### View Commit History
```bash
git log
```

### Add Remote Repository
```bash
git remote add origin https://github.com/username/repository-name.git
```

### Push Code to GitHub
```bash
git push -u origin master
```

### Clone Repository
```bash
git clone https://github.com/username/repository-name.git
```

### Reset Commits
```bash
git reset --soft HEAD~1
git reset --hard HEAD~1
```

---

# Program 2 – GitHub Repository Operations

### Clone Repository
```bash
git clone https://github.com/username/git-demo.git
cd git-demo
```

### Create File Content
```text
Hello GitHub
```

### Add, Commit and Push
```bash
git add file1.txt
git commit -m "Initial commit"
git push origin main
```

### Create and Switch Branch
```bash
git branch feature1
git checkout feature1
```

### Commit Changes in Feature Branch
```bash
git add file1.txt
git commit -m "Feature branch update"
git push origin feature1
```

### Show Difference Between Branches
```bash
git diff main feature1
```

### Merge Branch
```bash
git checkout main
git merge feature1
```

---

# Program 3 – Jenkins CI/CD Integration

### Start Jenkins
```text
http://localhost:8080
```

### Administrator Password Location
```text
C:\ProgramData\Jenkins\secrets\initialAdminPassword
```

### Example Build Commands
```bash
echo Hello Jenkins
python file.py
java Program.java
```

### Poll SCM Schedule
```bash
* * * * *
```

### Run ngrok
```bash
ngrok http 8080
```

### GitHub Webhook URL
```text
http://ngrok_generated_IP/github-webhook/
```

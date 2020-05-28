[Cheatsheet](https://github.github.com/training-kit/downloads/github-git-cheat-sheet.pdf)
**Git:**
- Create new branch:
    - [PROJECT] git checkout -b <branch_name>
- Switch to branch:
    - [PROJECT] git checkout <branch_name>
- Delete branch:
    - [PROJECT] git branch -d <branch_name>
- Update from remote repository:
    - [PROJECT] git pull <remote> <branch_name>
- Merge branch into active branch:
    - [PROJECT] git merge <branch_name>
- Check status:
    - [PROJECT] git status
- Unstage all changes that have been added to staging area:
    - [PROJECT] git reset .
- Undo most recent commit:
    - [PROJECT] git reset HEAD~1
- Fetch:
    - [PROJECT] git fetch <remote>
- Commit:
    - [PROJECT] git status
    - [PROJECT] git diff <file_name>
    - [PROJECT] git add <file_name>
    - [PROJECT] git status
    - [PROJECT] git commit -m “message”
    - [PROJECT] git status
    - [PROJECT] git push <remote> <branch_name>
    - Click on generated link to create merge request (MR)
- Create admin account:
    - [PROJECT] m2 admin:user:create
    - Fill in all the credentials
- Fetch:
    - [PROJECT] git fetch
- Change git user:
    - Local: (make sure you’re in local project directory)
        - git config user.name “Marjolein”
        - git config user.email marjolein.aardewijn@gmail.com    - Global:
        - git config --global user.name “MarjoleinAardewijn”
        - git config --global user.email marjolein.aardewijn@gmail.com
    - See changes:
        - [LOCAL] git config --edit
        - [GLOBAL] git config --global --edit (edited) 
GitLabGitLab
Sign in
Gitlab Bold
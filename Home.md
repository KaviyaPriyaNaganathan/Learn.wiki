Welcome to the Learn wiki!

**# **# Git Basics:****


**# Initialize a Repository:**
> git init

**#Add Files to Staging Area:**
> git add .   
> git add <filename>  
 
**## Commit Changes:**
> git commit -m "Initial commit"

**## Connect to a Remote Repository:**
> git remote add origin <remote_url>

**## Push Changes to Remote Repository:**
> git push -u origin main  

**## Manage Branches:**
> git branch -M main 
  
**## Branch Protection Rules:**
> Navigate to repository Settings → Branches.
> Add branch protection rules to prevent direct pushes to certain branches like main.

**## Modify Files and Create Pull Requests:**
> Create a new branch:
      > git checkout -b <branchname>
> Edit the file.
> Push changes to your branch and create a pull request on GitHub.


**# GitHub Actions**

name: Hello
on: push
jobs:
  hello:
    runs-on: ubuntu-latest
    steps:
      - name: Print HAI
        run: echo "HAi"
      
      - name: Create a file
        run: touch new.txt

      - name: List all directories again
        run: ls

![git-1](https://github.com/KaviyaPriyaNaganathan/Learn/assets/88760159/3bbe1db0-7cbf-4fe8-8ab7-6aec895cd677)


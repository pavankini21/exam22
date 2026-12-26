
# EXPERIMENT 1 - Git Setup
(
mkdir exp1
cd exp1
git init
git config user.name "Student"
git config user.email "student@gmail.com"
echo "Hello Git" > file.txt
git status
git add file.txt
git commit -m "First commit"
git log --oneline
)





# EXPERIMENT 2 - Branches
(
mkdir exp2
cd exp2
git init
git branch -M main
git config user.name "Student"
git config user.email "student@gmail.com"
echo "First file" > file.txt
git add .
git commit -m "First commit"
git branch feature
git switch feature
echo "New feature" > feature.txt
git add .
git commit -m "Feature added"
git status
git switch main
git merge feature
git log --oneline
)





# EXPERIMENT 3 - Stashing
(
mkdir exp3
cd exp3
git init
git config user.name "Student"
git config user.email "student@gmail.com"
echo "First file" > file.txt
git add .
git commit -m "First commit"
echo "New changes" >> file.txt
git stash
git status
git stash list
git stash apply
git status
)





# EXPERIMENT 4 - Cloning
(
mkdir exp4
cd exp4
git clone https://github.com/octocat/Hello-World.git
cd Hello-World
git status
git log --oneline
)





# EXPERIMENT 5 - Fetch and Rebase
(
mkdir exp5
cd exp5
git clone https://github.com/octocat/Hello-World.git
cd Hello-World
git fetch origin
git branch -r
echo "New changes" > newfile.txt
git add .
git commit -m "Local changes"
git rebase origin/HEAD
git status
git log --oneline
)





# EXPERIMENT 6 - Merge with Custom Message
(
mkdir exp6
cd exp6
git init
git branch -M main
git config user.name "Student"
git config user.email "student@gmail.com"
echo "First file" > file.txt
git add .
git commit -m "First commit"
git branch feature
git switch feature
echo "New feature" > feature.txt
git add .
git commit -m "Feature added"
git switch main
git merge --no-ff -m "Merging feature branch" feature
git status
git log --oneline
)





# EXPERIMENT 7 - Git Tags
(
mkdir exp7
cd exp7
git init
git config user.name "Student"
git config user.email "student@gmail.com"
echo "Hello Git" > file.txt
git add .
git commit -m "First commit"
git tag v1.0
git tag
git status
git log --oneline
)





# EXPERIMENT 8 - Cherry-pick
(
mkdir exp8
cd exp8
git init
git branch -M main
git config user.name "Student"
git config user.email "student@gmail.com"
echo "First file" > file.txt
git add .
git commit -m "First commit"
git branch feature
git switch feature
echo "New feature" > feature.txt
git add .
git commit -m "Feature added"
git switch main
git cherry-pick feature
git status
git log --oneline
)





# EXPERIMENT 9 - View Commit Details
(
mkdir exp9
cd exp9
git init
git config user.name "Student"
git config user.email "student@gmail.com"
echo "First file" > file.txt
git add .
git commit -m "First commit"
git show
git log --oneline
)





# EXPERIMENT 10 - Filter Commits
(
mkdir exp10
cd exp10
git init
git config user.name "Student"
git config user.email "student@gmail.com"
echo "First file" > file.txt
git add .
git commit -m "First commit"
echo "Second file" > file2.txt
git add .
git commit -m "Second commit"
git log --author="Student"
git log --since="1 week ago"
git status
)





# EXPERIMENT 11 - Last 5 Commits
(
mkdir exp11
cd exp11
git init
git config user.name "Student"
git config user.email "student@gmail.com"
echo "File 1" > file.txt
git add .
git commit -m "Commit 1"
echo "File 2" >> file.txt
git commit -am "Commit 2"
echo "File 3" >> file.txt
git commit -am "Commit 3"
echo "File 4" >> file.txt
git commit -am "Commit 4"
echo "File 5" >> file.txt
git commit -am "Commit 5"
echo "File 6" >> file.txt
git commit -am "Commit 6"
git log -5 --oneline
)





# EXPERIMENT 12 - Revert a Commit
(
mkdir exp12
cd exp12
git init
git config user.name "Student"
git config user.email "student@gmail.com"
echo "First file" > file.txt
git add .
git commit -m "First commit"
echo "Second change" >> file.txt
git add .
git commit -m "Second commit"
git revert HEAD --no-edit
git status
git log --oneline
)

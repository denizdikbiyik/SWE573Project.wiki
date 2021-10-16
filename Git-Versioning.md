# **Git Versioning Search Results**

In this page, Git as a Version Management System will be explained. 
1. First of all, below you can find some notes from Linux conference in 2013 whose title is [Git For Ages 4 and Up](https://www.youtube.com/watch?v=1ffBJ4sVUb4).
2. Then, there are some notes from [git --fast-version-control](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control) page. It explains about Version Control System (VCS).
3. A simple direction about new repository notes can be found which is based on [Intro To Github For Version Control](https://ourcodingclub.github.io/tutorials/git/) page.

## **Git For Ages 4 and Up**
* Git is written by Kernel developers for Linux Kernel Development. It is about Source Control Management (SCM). There are some phrases used for it.
### **init & clone**
* "git init" >>> starts a repository (initializes empty Git repository in the directory)
* "ls" >>> shows inside of a directory
* "tree .git/" >>> shows git tree
### **add & commit**
* "emacs foo" >>> edits a file called foo
* You can add a line like: "This is a line in my file."
* "git add foo" >>> adds the edited files
* "git commit" >>> adds foo to the repository
* **HEAD and MASTER** >>> add writes things to repository, commit creates a commit object and sticks label on it.
* Master is branch, head is where you're checked out.
### **diff & log & status**
* "emacs foo" >>> again edits foo file
* You can add another line like: "This is another line."
* "git status" >>> shows modified files
* "git add foo" >>> again adds the edited files
* "git commit" >>> again adds foo to the repository
* "emacs foo" >>> again edits foo file
* "git diff" >>> shows differences on the disk and the repository
* "git add foo" >>> again adds the edited files
* "git commit" >>> again adds foo to the repository
* You can add note for commit like: "Illustrating add again."
### **branch & checkout & merge**
* "git branch feature" >>> creates a new branch
* "git checkout feature" >>> changes the branch to where the commit will be done, it moves the head to that label
* "emacs bar" >>> edits bar file (Then, you can add lines.)
* "git add bar"
* "git commit" >>> after this, head will be in the same place with feature branch
* **ID** >>> contains content + author + date + log + previous commit
* Every id is unique.
* Every commit is unique.
* Commits never change.
* Staging allows to make some commits for really one together thing.
* "git checkout master" >>> moves head to the master
* "ls" >>> shows the content which is .git foo
* "git merge feature" >>> updates from commit, master gets the same content with feature
* **Basic lifecycle** is: "branch feature", "checkout feature", "edit-test-add-commit", "merge master", "test", "checkout master", and "merge feature".
* "git log --graph --pretty --all"
* "git log --graph --decorate --all" >>> shows a line with commit and id, has also labels
* You can add some new changes, then commit and merge again.
* "git reset --hard 8b899" >>> moves head and master back to that commit, but does not delete the last commit, they can be moved there again
* "git checkout feature" >>> in this time, because feature branch has still the last commit, when you move head there, you will go to the last commit
* "git merge master" >>> head and feature will be at the top, but master will be one step back
* "git checkout master"
* "git merge feature" >>> at this time, master will also be at the top
### **clone & push & fetch & pull**
* "ls"
* "mkdir work" >>> creates a new folder named work
* "mv .git/ bar foo work/" >>> moves these contents to the work folder
* "ls" >>> again shows the content
* "git status" >>> shows the status whose result is -On branch master, nothing to commit-
* "git log"
* "cd.."
* "ls"
* "git clone --bare work remote" >>> turns this into a remote repository
* "ls remote/" >>> shows inside of remote
* "tree" >>> shows the tree of this folder
* "rm -rf work/" >>> deletes work folder
* "git clone remote work" >>> clones remote to work
* "cd work/" >>> goes to the work folder
* "git log" >>> again shows the log
* "git remote -v" >>> the cloned is now origin
* "git log" >>> this will result now with origin/master and origin/HEAD >>> these are called tracking branches
* **Acyclic Graph**: Graph is just nodes and lines. Directed means that all the lines have directions. In this case the direction is down, they only go one way. A node only knows a commit only knows it's parent, it can't go that way. Acyclic means has no cycles.
* **With the new things lifecycle** is: "branch feature", "checkout feature", "edit-test-add-commit", "pull origin master", "test", and "push origin master".
* pull = fetch + merge
* "git clone remote other"
* "cd work/"
* "emacs baz"
* "git st"
* "git checkout -b bugfix" >>> creates branch and checkout to it
* "git add baz"
* "git commit" >>> master and head is there
* "git push origin bugfix"
* origin/branchname means switch, you are referring to that label
* origin branchname means for the remote called origin, and its branch on there
* "git merge master" >>> merges master into the current branch which is bugfix
* "git merge master bugfix" >>> merges master into the bugfix
* "git merge master feature" >>> merges master into the feature branch
* "git branch" >>> tells all the local branches
* "git branch -r" >>> tells all the remote branches
* "git branch -a"
* "git push origin" >>> will show an error says has no upstream branch ("git push --set-upstream origin bugfix")
* "git push -u origin bugfix" >>> branch bugfix set up to track remote branch bugfix from origin
* "less ~/.git"
* "less .git/config"
* "git log"
* "gitx"
* Two devs push to the same repo without pulling.
* "git tag v1.0 b0823"
* "git push origin --tags"
* "git co v1.0"
* "git reflog"
* "git st"
* "git co bugfix"
* "emacs foo"
* "git commit -a"
* "less foo"
* **Rebase**: creates new history
* "git rebase -i HEAD^^" >>> ^ is number of commits

## **git --fast-version-control**
* Version control is used for recording changes and getting them back later. In real life, people control the files and sometimes dublicate them with moving to another folder just to get a versioning process. For software development cycle, VCS is created to check the versions easily. Centralized Version Control Systems allows to work together with many people and have several versions on the system. Because this type also has some problems which makes collaborators not be able to add new version, Distributes Version Control Systems (DVCS) are created. Git is an example of these DVCS. It allows to see all the history. Cloning option also gives all history's copy. 

## **Intro To Github For Version Control**
* To create a new repository, you can click on the New button in the repositories page.
* After giving a name, you can make it public or private.
* Adding a readme file allows you to share some information about the project. Adding a gitignore file on the other side allows you to not share unnecessary files. You can select the template for the gitignore file according to your development language.
* After some changes, you can commit your files. 
* You can create folders and new files in your repository. It is your space to edit how you want to do.
* To get the repository folder to your local, you can use clone option.
* You can use the commands on the terminal to control over the repository.

# References: 
1. [Git For Ages 4 and Up](https://www.youtube.com/watch?v=1ffBJ4sVUb4)
2. [git --fast-version-control](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control)
3. [Intro To Github For Version Control](https://ourcodingclub.github.io/tutorials/git/)
4. One more beneficial source which is not used in this page: [Git — Version Control System](https://towardsdatascience.com/git-version-control-system-666a1ffd85d3)
### Git Basics

Git is a version control system. Github provides web hosting, issue tracking and collaborative support for git repositories. [This](http://git-scm.com/docs/gittutorial) tutorial should be consulted. 


### Git Terminology

The terminology associated with git can be confusing. 

Basic Setup
```
Repository (repo): The database storing the files.
Server: The computer storing the repo.
Client: The computer connecting to the repo.
Working Set/Working Copy: Your local directory of files, where you make changes.
Trunk/Main: The primary location for code in the repo. Think of code as a family tree — the trunk is the main line.
```
Basic Actions
```
Add: Put a file into the repo for the first time, i.e. begin tracking it with Version Control.
Revision: What version a file is on (v1, v2, v3, etc.).
Head: The latest revision in the repo.
Commit: commit your changes to the local repository
Push: push any commits or files to the remote repository
Pull: The opposite of push. Should be done whenever you want to get changes from the GitHub site.
Check out: Download a file from the repo.
Revert: Throw away your local changes and reload the latest version from the repository.
```
Advanced Actions

```
Branch: Create a separate copy of a file/folder for private use (bug fixing, testing, etc). Branch is both a verb (“branch the code”) and a noun (“Which branch is it in?”).
Diff/Change/Delta: Finding the differences between two files. Useful for seeing what changed between revisions.
Merge (or patch): Apply the changes from one file to another, to bring it up-to-date. For example, you can merge features from one branch into another. 
Conflict: When pending changes to a file contradict each other (both changes cannot be applied).
Resolve: Fixing the changes that contradict each other and checking in the correct version.
Locking: Taking control of a file so nobody else can edit it until you unlock it. Some version control systems use this to avoid conflicts.
Breaking the lock: Forcibly unlocking a file so you can edit it. It may be needed if someone locks a file and goes on vacation (or “calls in sick” the day Halo 3 comes out).
Check out for edit: Checking out an “editable” version of a file. Some VCSes have editable files by default, others require an explicit command.
```






### Development Philosophy

We have adopted the fork & pull method of development. For small changes, it is OK to commit straight to the dev branch. For larger changes- say a new feature or a fairly major bugfix, the user should make the change in their forked repository. Once the change is tested a pull request can be opened. It's also useful if one creates a new branch for each separate feature. 

[This link](https://help.github.com/articles/using-pull-requests) has more details on pull requests.

If possible, commits to the dev branch of either the main repository or your forked repository should be changes which one expects will actual be merged into the code. One does not need to commit every time one changes a line for a quick test hack.

You have a dev branch in your forked repository. Say you've created a new function which is to fix a bug or improve something in the code. Making the change in your dev branch is fine. You'd then hopefully run it with some standard models, test it and then make a pull request if you're confident it does what you expect.

Perhaps you want to hack the code to turn something off to test something, or add a few logging statements to check if the code is entering the routines you want. You don't really want to 'commit' these changes to your dev branch, or whatever branch contains your main coding effort, because then when you create a pull request or merge your changes to the main repository. So personally, if these changes are annoying to make locally, or you want to keep track, I just create a new branch off my developmental one called "test_x" or whatever, and then I can pull in the changes to iridis in the same way you've been doing.




### How To

**Make a minor change:**

```
git checkout dev
*make change*
git commit -am 'I made a small change'
git push origin dev
```

**Make a major change**

```
git checkout dev
git branch wonderful
git checkout wonderful
*Make and test changes in wonderful*
git checkout dev
git merge wonderful
*Resolve any problems*
git commit -am 'Description of changes'
git push origin dev
git branch -d wonderful
```

**Create a file:**

```
git checkout branch_name
cd folder/for/file                 # hopefully the folder is already tracked. if not, do git add folder/for/file
touch file
git add file
git commit -am 'Created file'
git push origin branch_name
```


**Create a folder in the stucture branch:**

```
git checkout structure
mkdir new_folder
touch new_folder/new_file.txt
git add new_folder            # means that every file in the folder not covered by .gitignore will be tracked by git
git commit -am 'I created a new folder and file'
git push origin structure
```

**Pull in changes from dev branch in the main repository into a branch in your forked repository:**

This can be useful if someone has fixed something you now want to use. This should also be done **very regularly** in the dev branch of a fork.

```
git checkout branch_name
git remote add upstream https://github.com/agnwinds/python  # only necessary the first time
git pull upstream dev
```

**Rename a branch, locally and remotely**

```
git branch -m dev dev-old       # rename dev locally
git push origin :master         # delete dev remotely
git push origin dev-old         # create master-old on remote

git checkout -b dev             # create a new local dev
git push remote dev             # create dev on remote
```

**Access Old Versions of Python: pre 78a**

Prior to Python 78b, the git repository was structured in a different way. This makes checking out old versions a little awkward, but the following set of commands will do it. Note that we need to clone a branch of the repository which contains all the old versions in their old formats and put this at a lower level than the source folder.

You will also need to install kpar as a library for versions pre 76b. There is a version on the releases page. 

```
mkdir $PYTHON/progs         # call this what you like, e.g. I call mine old_source. Don't track this with git!
cd $PYTHON/progs                        
git clone https://github.com/agnwinds/python -b old_versions     # clone the 'old versions' branch   
cd python              
git checkout v58                        # vXX checks out Python XX
make python
```  

One could also do this by downloading the tarballs from the Releases page.

I also plan on making a branch such as benchmark_versions which archives some of the important versions in the current directory style.
             